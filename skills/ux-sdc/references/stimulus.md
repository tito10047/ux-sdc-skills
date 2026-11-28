# Stimulus: `{{ controller }}`, Targets, Outlets, Nested Components

Read this when a component has a `_controller.js`, when `{{ controller }}` is undefined or names the wrong controller, when a value callback or outlet does not work, or when a nested `<twig:…>` must become a target or action of its parent.

## Contents

- The `controller` variable
- Building attributes from it
- Nested component as target or action (spread)
- Controller names keep their capitals
- Outlets between two components
- `Alert.js` vs `Alert_controller.js`
- Controller paths
- Problems

## The `controller` variable

Every component whose class is in `component_namespace` gets `controller` in its template — LiveComponents too, on every re-render. Nothing on the class. The value is what StimulusBundle registers for the `<Class>_controller.js` next to it: the path below `ux_components_dir`, `/` → `--`, `_` → `-`, **case kept**.

| Class | `{{ controller }}` | File |
|---|---|---|
| `App\Component\UI\Alert\Alert` | `UI--Alert--Alert` | `UI/Alert/Alert_controller.js` |
| `App\Component\UI\Date_Picker\Date_Picker` | `UI--Date-Picker--Date-Picker` | `UI/Date_Picker/Date_Picker_controller.js` |

Not set when `component_namespace` is null, the class is outside it, or the component is anonymous (name it yourself: `stimulus_controller('Notice--Notice')`). A `controller` the component exposes itself (public property, `#[ExposeInTemplate]`, the `Stimulus` trait) is kept; one inherited from the surrounding template by an embedded `<twig:X>…</twig:X>` is replaced.

For the name in **PHP** (`$this->getController()`) use the `Tito10047\UX\Sdc\Twig\Stimulus` trait together with `implements Tito10047\UX\Sdc\Twig\ComponentNamespaceInterface` — the interface is how the namespace is injected; the trait alone throws `LogicException: Component namespace is not set.` Works on `Action` controllers too (injected on `kernel.controller`). A subclass using the trait gets its parent's name.

## Building attributes from it

```twig
<div {{ attributes.defaults(stimulus_controller(controller)) }}>
    <button data-action="click->{{ controller }}#toggle">Toggle</button>
    <div data-{{ controller }}-target="panel" hidden>{% block content %}{% endblock %}</div>
</div>

{# values #}
<div {{ attributes.defaults({
    'data-controller': controller,
    ('data-' ~ controller ~ '-url-value'): path('app_search'),
}) }}>
```

```js
// Alert_controller.js
import { Controller } from '@hotwired/stimulus';

/* stimulusFetch: 'lazy' */
export default class extends Controller {
    static targets = ['panel'];
    toggle() { this.panelTarget.hidden = !this.panelTarget.hidden; }
}
```

Always generate the attributes from `{{ controller }}`; hand-typed `UI--Alert--Alert` drifts.

## Nested component as target or action (spread)

Attributes that are not props of a child `<twig:…>` land in its `attributes` and are rendered where the child prints `{{ attributes }}`. An **action** is a plain attribute (the controller name is in the value). A **target** has the controller name in the attribute *name*, and the HTML syntax accepts no `{{ }}` there — spread an iterable instead:

```twig
{# Form.html.twig — controller is the Form's; the Button's root becomes its "submit" target #}
<form {{ attributes.defaults(stimulus_controller(controller)) }}>
    <twig:UI:Button:Button
        label="Save"
        data-action="click->{{ controller }}#save"
        {{ ...stimulus_target(controller, 'submit') }}
    />
</form>

{# without StimulusBundle's helpers #}
<twig:UI:Button:Button label="Save" {{ ...{
    ('data-' ~ controller ~ '-target'): 'submit',
    'data-action': 'click->' ~ controller ~ '#save',
} }} />
```

```twig
{# Button.html.twig — the attributes passed down must land on the element meant to be the target #}
<button {{ attributes.defaults({ type: 'button', class: 'btn' }) }}>{{ label }}</button>
```

- The spread is compiled in the **parent's** template, so `controller` is the parent's; inside `Button.html.twig` the same variable is the Button's own. Never pass `controller` down as a prop for the child to build the attributes.
- Several targets: `stimulus_target(controller, 'submit save')` (space-separated), or several spreads; every `stimulus_*()` result is iterable.
- `data-{{ controller }}-target="x"` on a `<twig:…>` tag fails with *Expected attribute name when parsing the "<twig:UI:Button:Button" syntax*.

## Controller names keep their capitals

StimulusBundle registers `UI--Calendar--Month` as written, and Stimulus expects lowercase identifiers (Stimulus 3.2, verified):

| Works | Broken |
|---|---|
| targets (also added later), actions, action parameters, classes | **`xxxValueChanged()` is never called** when the value attribute is in the markup — not on connect, not after `this.xValue = …`, not after a Live re-render (without the attribute it runs once, for the default) |
| reading and writing values (`this.countValue`) | changing an outlet's selector attribute after the host connected is ignored |
| outlets present in the markup, `…OutletConnected` callbacks | outlet properties are not valid identifiers (below) |

**Values: read, do not react.**

```js
// ❌ never runs for a server-rendered data-UI--Calendar--Month-count-value
countValueChanged(value) { this.render(value); }

// ✅
connect() { this.render(this.countValue); }
next() { this.countValue++; this.render(this.countValue); }
```

**Outlets: brackets, one dash.** Stimulus builds the property with `camelize(name.replace(/--/g, '-'))`, and `camelize` only removes a dash before a lowercase letter or digit, so `UI--Calendar--Month` becomes `UI-Calendar-Month`:

| Kind | Property / method |
|---|---|
| controller(s) | `this['UI-Calendar-MonthOutlet']`, `this['UI-Calendar-MonthOutlets']` |
| element(s) | `this['UI-Calendar-MonthOutletElement']`, `…Elements` |
| existence | `this['hasUI-Calendar-MonthOutlet']` |
| callbacks | `['UI-Calendar-MonthOutletConnected'](outlet, element)`, `…Disconnected` |

The `static outlets` entry and the HTML attribute keep `--`; the property uses one `-`. `this.hasUICalendarMonthOutlet` does not exist.

**When full Stimulus semantics are needed** (value callbacks, re-targeted outlets): put that controller under a lowercase path in `assets/controllers/ui/calendar/month_controller.js` (registered `ui--calendar--month`, properties `uiCalendarMonthOutlet`) and name it with `stimulus_controller('ui/calendar/month')` instead of `{{ controller }}`. A lowercase `data-controller` for a co-located file names nothing; there is no option to lowercase `{{ controller }}` (StimulusBundle derives the name from the path).

## Outlets between two components

```twig
{# Toolbar.html.twig — the attribute keeps the double dashes #}
<div {{ attributes.defaults(stimulus_controller(controller, {}, {}, {'UI--Calendar--Month--Month': '[data-controller~="UI--Calendar--Month--Month"]'})) }}>
    <button data-action="click->{{ controller }}#next">Next month</button>
</div>
```

```js
// Toolbar_controller.js
const MONTH = 'UI-Calendar-Month-Month';

export default class extends Controller {
    static outlets = ['UI--Calendar--Month--Month'];

    next() {
        if (this[`has${MONTH}Outlet`]) this[`${MONTH}Outlet`].refresh();
    }
}
```

When the component only needs to *notify*, a browser event sidesteps the naming: `this.dispatch('next', { prefix: 'calendar' })` and `data-action="calendar:next@window->{{ controller }}#onNext"`.

## `Alert.js` vs `Alert_controller.js`

| File | Mechanism | Result |
|---|---|---|
| `Alert.js` | asset discovery | `<script type="module">` in `<head>`, runs once per page load |
| `Alert_controller.js` | Stimulus controller paths | registered controller, lazy, `connect()` per element |

Never both for the same behaviour; element setup belongs in the controller. A controller that does not load is a Stimulus problem (`stimulus.enabled: false`, StimulusBundle missing), never asset discovery.

## Controller paths

The bundle appends `ux_components_dir` to the controller paths StimulusBundle resolved from your config, so `assets/controllers/` keeps working with no `stimulus.yaml`; `ux_sdc.stimulus: false` opts out. `debug:config stimulus` shows only your own paths — check a component controller with `debug:sdc UI:Alert:Alert` (column *Stimulus controller*, JSON `stimulus_controller.registered`).

## Problems

| Symptom | Cause → fix |
|---|---|
| `Variable "controller" does not exist` | class outside `component_namespace`, or namespace null, or anonymous component |
| `LogicException: Component namespace is not set` | `use Stimulus` without `implements ComponentNamespaceInterface` |
| Controller never connects | file not `<Class>_controller.js` next to the class (`alert_controller.js` registers `…--alert`), or the component exposes its own `controller` |
| `xxxValueChanged()` never runs | capitals in the identifier → read the value, or move the controller to `assets/controllers/` |
| `undefined` outlet | dot access on the mangled name → `this['UI-Calendar-MonthOutlet']` |
| *Expected attribute name when parsing the "<twig:…" syntax* | `{{ }}` in an attribute name → `{{ ...stimulus_target(controller, 'x') }}` |
| Target on a nested component not found | the child renders `{{ attributes }}` on another element, or `controller` was passed as a prop |
