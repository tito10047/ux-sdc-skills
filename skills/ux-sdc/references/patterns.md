# UX SDC Patterns

Real-world structures for an SDC codebase.

---

## Recommended Project Structure

Group by role, and **nest each page's private parts inside that page's directory**. Three top-level buckets, with depth used to express ownership:

```text
src_component/
├── UI/                           Generic, reusable, no domain knowledge
│   ├── Button/
│   ├── Badge/
│   └── LocaleSwitcher/
├── Layout/                       Structural page furniture
│   ├── TopBar/
│   └── Footer/
└── Page/                         One directory per page
    ├── Homepage/
    │   ├── Homepage.php          the page component
    │   ├── Homepage.html.twig
    │   ├── Homepage.css
    │   ├── HomepageAction.php    the route, co-located
    │   ├── HomepageAction.html.twig
    │   ├── Hero/                 private to Homepage
    │   ├── Projects/
    │   └── CTA/
    └── Contact/
        ├── Contact.php
        ├── ContactAction.php
        └── Form/
```

```yaml
ux_sdc:
    ux_components_dir: '%kernel.project_dir%/src_component'
    component_namespace: 'App\Component'
```

```json
{ "autoload": { "psr-4": { "App\\": "src/", "App\\Component\\": "src_component/" } } }
```

The nesting rule is the whole point: **a component lives inside the component that owns it.** `Hero` exists only for `Homepage`, so it sits in `Page/Homepage/Hero/`. The moment a second page needs it, it moves up — to `Page/` if two pages share it, to `UI/` or `Layout/` if it has become generic. Directory depth is a readable statement about reuse, and "where does this belong" has one answer instead of a judgement call.

Names follow the directory path, since the component name is the FQCN minus `component_namespace` with `\` → `:`:

| Directory | Class | Tag |
|---|---|---|
| `UI/Button/` | `App\Component\UI\Button\Button` | `<twig:UI:Button:Button />` |
| `Layout/TopBar/` | `App\Component\Layout\TopBar\TopBar` | `<twig:Layout:TopBar:TopBar />` |
| `Page/Homepage/` | `App\Component\Page\Homepage\Homepage` | `<twig:Page:Homepage:Homepage />` |
| `Page/Homepage/Hero/` | `App\Component\Page\Homepage\Hero\Hero` | `<twig:Page:Homepage:Hero:Hero />` |

Two consequences worth accepting up front:

- **Tags get long.** `<twig:Page:Homepage:Hero:Hero />` is verbose, but it is only ever written once — inside `Homepage.html.twig`, next to the directory it names. Shorten a frequently used `UI/` component with an explicit name (`#[AsSdcComponent('Button')]`) rather than flattening the structure.
- **Stimulus controller names get long too** — `Page--Homepage--Hero--Hero`. Always generate them from `{{ controller }}`, never by hand, and see the outlet pattern below and [the capitals gotcha](gotchas.md#component-controller-names-keep-their-capitals).

The payoff is deletion: removing `Page/Homepage/` removes the route, the page, its three sections, their markup, styles and behaviour, in one `rm -r`, with nothing left behind in a global stylesheet or a routing file.

Add a flat `Component/` bucket only if feature blocks are genuinely shared by several pages and belong to neither `UI/` nor `Layout/`; with page-local nesting most projects never need it.

---

## Building a Page: the `--action` Workflow

This is the core loop of an SDC codebase. The Symfony controller lives **inside** the page component's directory; it only routes and renders a thin wrapper, while every piece of logic and markup stays in components.

### Step 1 — scaffold the page and its route

```bash
php bin/console make:sdc-component Page:Homepage --action
```

`--action` adds two files to the usual four:

```text
src_component/Page/Homepage/
├── Homepage.php                # the page component
├── Homepage.html.twig          # where the page is composed
├── Homepage.css
├── Homepage_controller.js      # with --stimulus
├── HomepageAction.php          # the route
└── HomepageAction.html.twig    # extends the layout, renders the component
```

The generated action, verbatim apart from formatting:

```php
// src_component/Page/Homepage/HomepageAction.php
namespace App\Component\Page\Homepage;

use Symfony\Bundle\FrameworkBundle\Controller\AbstractController;
use Symfony\Component\HttpFoundation\Response;
use Symfony\Component\Routing\Attribute\Route;

final class HomepageAction extends AbstractController
{
    #[Route('/homepage', name: 'app_homepage')]
    public function __invoke(): Response
    {
        return $this->render('Page/Homepage/HomepageAction.html.twig');
    }
}
```

```twig
{# src_component/Page/Homepage/HomepageAction.html.twig #}
{% extends 'base.html.twig' %}

{% block body %}
    <twig:Page:Homepage:Homepage />
{% endblock %}
```

The route path comes from the component name without the leading `Page` (`Page:Blog:BlogPost` → `/blog/blog-post`; `--route-path` overrides it). The wrapper extends `layout.html.twig` with its `content` block when the application has one, otherwise Flex's `base.html.twig` with `body` (`--layout` overrides it) — so a project that wants a content area around every page creates `templates/layout.html.twig` once, and every page generated afterwards uses it.

The `render()` path works because the bundle registers `ux_components_dir` as an unnamed Twig path, so `Page/Homepage/HomepageAction.html.twig` resolves straight out of the component tree. The route is loaded by the bundle's `type: ux_sdc` route import, or on Symfony 7.4+ by `resource: routing.controllers`, which picks it up because `SdcExtension` autoconfigures every class under `ux_components_dir` — see [gotchas.md](gotchas.md).

### Step 2 — generate the sections the page is composed of

The maker nests to any depth, so the page's private parts are created straight into its directory:

```bash
php bin/console make:sdc-component Page:Homepage:Hero
php bin/console make:sdc-component Page:Homepage:Projects
php bin/console make:sdc-component Page:Homepage:CTA
```

```text
src_component/Page/Homepage/
├── Homepage.php
├── Homepage.html.twig
├── HomepageAction.php
├── HomepageAction.html.twig
├── Hero/
│   ├── Hero.php
│   ├── Hero.html.twig
│   └── Hero.css
├── Projects/
└── CTA/
```

### Step 3 — compose them in the page component

```twig
{# src_component/Page/Homepage/Homepage.html.twig #}
<div {{ attributes.defaults({ class: 'homepage' }) }}>
    <twig:Page:Homepage:Hero :headline="headline" />

    <twig:Page:Homepage:Projects :projects="this.featuredProjects" />

    <twig:Page:Homepage:CTA />
</div>
```

```php
// src_component/Page/Homepage/Homepage.php
namespace App\Component\Page\Homepage;

use App\Repository\ProjectRepository;
use Tito10047\UX\Sdc\Attribute\AsSdcComponent;

#[AsSdcComponent]
class Homepage
{
    public string $headline = 'Welcome';

    public function __construct(
        private readonly ProjectRepository $projects,
    ) {}

    public function getFeaturedProjects(): array
    {
        return $this->projects->findFeatured();
    }
}
```

Each section's CSS is injected independently, so the homepage ships exactly `Homepage.css` + `Hero.css` + `Projects.css` + `CTA.css` and nothing else. A section hidden behind a condition that did not run contributes no CSS at all.

### Where the data should live

Fetch in the page component and pass down, as above — the page is the single place that talks to repositories, and `Hero` / `Projects` / `CTA` stay dumb and trivially previewable. Inject a repository into a section only when it owns a genuinely independent concern (a live-updating panel, say).

Keep the `Action` class free of dependencies and untested; test the page component instead. A one-line controller that only picks a template has nothing worth asserting.

---

## Component with a Stimulus Controller

```text
src_component/UI/Dropdown/
├── Dropdown.php
├── Dropdown.html.twig
├── Dropdown.css
└── Dropdown_controller.js
```

```php
namespace App\Component\UI\Dropdown;

use Tito10047\UX\Sdc\Attribute\AsSdcComponent;

#[AsSdcComponent] // {{ controller }} is set by the bundle; before 1.0 add the Stimulus trait + ComponentNamespaceInterface
class Dropdown
{
    public string $label = '';
    public bool $closeOnSelect = true;
}
```

```twig
{# Dropdown.html.twig -- everything derives from {{ controller }} #}
<div {{ attributes.defaults({
    class: 'dropdown',
    'data-controller': controller,
    ('data-' ~ controller ~ '-close-on-select-value'): closeOnSelect ? 'true' : 'false',
}) }}>
    <button
        data-action="click->{{ controller }}#toggle"
        data-{{ controller }}-target="trigger"
    >{{ label }}</button>

    <div data-{{ controller }}-target="panel" hidden>
        {% block content %}{% endblock %}
    </div>
</div>
```

```js
// Dropdown_controller.js
import { Controller } from '@hotwired/stimulus';

/* stimulusFetch: 'lazy' */
export default class extends Controller {
    static targets = ['trigger', 'panel'];
    static values = { closeOnSelect: Boolean };

    toggle() {
        this.panelTarget.hidden = !this.panelTarget.hidden;
    }
}
```

`Dropdown.css` is injected into `<head>`; `Dropdown_controller.js` is loaded lazily by the Stimulus loader. Neither needs a line of configuration.

---

## Nested Component as a Stimulus Target or Action

A parent component's controller often needs to reach an element that another component renders — a `UI:Button` that submits the parent `Form`, a `UI:Panel` the parent toggles. Do not reach into the child's markup from the child side; hand the Stimulus attributes down from the parent, where `controller` is the parent's name.

```text
src_component/UI/Form/
├── Form.php
├── Form.html.twig
└── Form_controller.js        → UI--Form--Form
src_component/UI/Button/
├── Button.php
└── Button.html.twig          renders {{ attributes }} on its root
```

```twig
{# Form.html.twig #}
<form {{ attributes.defaults(stimulus_controller(controller)) }}>
    {% block content %}{% endblock %}

    <twig:UI:Button:Button
        label="Save"
        data-action="click->{{ controller }}#save"
        {{ ...stimulus_target(controller, 'submit') }}
    />
</form>
```

```twig
{# Button.html.twig — the attributes passed down end up on this element #}
<button {{ attributes.defaults({ type: 'button', class: 'btn' }) }}>{{ label }}</button>
```

```js
// Form_controller.js
export default class extends Controller {
    static targets = ['submit'];

    save() { this.submitTarget.disabled = true; /* … */ }
}
```

Why the two forms differ:

- `data-action="click->{{ controller }}#save"` is an ordinary attribute: the controller name is only in the **value**, and the HTML syntax interpolates `{{ }}` in values.
- A target puts the controller name in the attribute **name** (`data-UI--Form--Form-target="submit"`), and the pre-lexer accepts no `{{ }}` there (*Expected attribute name when parsing the "<twig:UI:Button:Button" syntax*). `{{ ...expr }}` spreads any iterable into the child's attributes: a `stimulus_target()` / `stimulus_action()` / `stimulus_controller()` result, or a hash with computed keys.

```twig
{# equivalent, without StimulusBundle's helpers #}
<twig:UI:Button:Button label="Save" {{ ...{
    ('data-' ~ controller ~ '-target'): 'submit',
    'data-action': 'click->' ~ controller ~ '#save',
} }} />
```

Rules of thumb:

- The spread is compiled into the **parent's** template, so `controller` is the parent's. Inside `Button.html.twig` the same variable is the Button's own controller — never pass `controller` down as a prop expecting the child to build the attributes; the names would be the child's.
- The child must render `{{ attributes }}` (or `attributes.defaults(...)`) on exactly the element meant to be the target. A child that renders `attributes` on a wrapper makes the wrapper the target.
- Several targets or actions: several spreads, or one `stimulus_target(controller, 'submit save')` (space-separated target names). Every `stimulus_*()` result is iterable, so each can be spread as it is.

---

## Outlets Between Two SDC Components

Outlets need care because SDC controller names keep their capitals — see [gotchas.md](gotchas.md#component-controller-names-keep-their-capitals) for why (the same cause stops `xxxValueChanged()` callbacks). The working shape:

```text
src_component/UI/Calendar/
├── Month/
│   ├── Month.php
│   ├── Month.html.twig
│   └── Month_controller.js
└── Toolbar/
    ├── Toolbar.php
    ├── Toolbar.html.twig
    └── Toolbar_controller.js
```

`App\Component\UI\Calendar\Month\Month` → controller `UI--Calendar--Month--Month`.

```twig
{# Toolbar.html.twig -- the attribute keeps the double dashes #}
<div {{ attributes.defaults({
    'data-controller': controller,
    ('data-' ~ controller ~ '-UI--Calendar--Month--Month-outlet'): '[data-controller~="UI--Calendar--Month--Month"]',
}) }}>
    <button data-action="click->{{ controller }}#next">Next month</button>
</div>
```

```js
// Toolbar_controller.js
import { Controller } from '@hotwired/stimulus';

export default class extends Controller {
    static outlets = ['UI--Calendar--Month--Month'];

    next() {
        // Property names collapse "--" to "-": bracket access is mandatory.
        if (this['hasUI-Calendar-Month-MonthOutlet']) {
            this['UI-Calendar-Month-MonthOutlet'].refresh();
        }
    }
}
```

Define the names once as constants if a controller talks to several outlets:

```js
const MONTH = 'UI-Calendar-Month-Month';

export default class extends Controller {
    static outlets = ['UI--Calendar--Month--Month'];

    get month() { return this[`${MONTH}Outlet`]; }
    get hasMonth() { return this[`has${MONTH}Outlet`]; }

    next() {
        if (this.hasMonth) this.month.refresh();
    }
}
```

When a component only needs to *notify* rather than call methods, a browser event is simpler and sidesteps the naming entirely:

```js
this.dispatch('next', { prefix: 'calendar', detail: { delta: 1 } });
```

```twig
<div data-action="calendar:next@window->{{ controller }}#onNext">
```

---

## Component-Local Icons (1.0+, experimental)

With `symfony/ux-icons` 2.36.1+ an icon that only one component uses goes next to that component instead of into `assets/icons/`:

```bash
php bin/console ux:sdc:icons:import UI/Alert mdi:alert-circle --as=icon
php bin/console ux:sdc:icons:import UI/Alert mdi:close
```

```text
src_component/UI/Alert/
├── Alert.php
├── Alert.html.twig
├── Alert.css
├── icon.svg
└── close.svg
```

```twig
{# Alert.html.twig — bare names resolve to the files next to this template first #}
<div {{ attributes.defaults({ class: 'alert alert-' ~ type }) }}>
    <twig:ux:icon name="icon" class="alert__icon" />
    {{ message }}
    <button type="button" class="alert__close">{{ ux_icon('close') }}</button>
</div>
```

Deleting `UI/Alert/` now also deletes its icons — the same deletion story as for CSS and controllers. Three habits keep it tidy:

- **Keep icon names generic inside the component** (`icon`, `close`, `arrow`): the full name is already unique (`sdc:ui:alert:icon`), so `alert-close.svg` is redundant.
- **Promote shared icons to `assets/icons/`.** A second component borrowing `sdc:ui:alert:close` ties itself to the `UI/Alert/` directory name; when two components need the same icon, move it to the global directory and both keep using the bare name (it falls back to the global icon).
- **Dynamic names need the full name.** `ux_icon(type == 'error' ? 'error' : 'info')` is not a constant and resolves globally — either write `ux_icon(type == 'error' ? 'sdc:ui:alert:error' : 'sdc:ui:alert:info')` or branch with `{% if %}` around two constant calls.

Page-local sections follow the same rule: `Page/Homepage/Hero/hero-badge.svg` is `sdc:page:homepage:hero:hero-badge` and lives and dies with `Hero/`.

---

## Design Tokens and Global CSS First

Per-component CSS still needs a predictable base. Attach shared files with a high priority so they sort ahead of everything:

```php
// src_component/Layout/Shell/Shell.php
namespace App\Component\Layout\Shell;

#[AsSdcComponent]
#[Asset(path: 'styles/reset.css', priority: 1000)]
#[Asset(path: 'styles/tokens.css', priority: 900)]
class Shell {}
```

Because `Shell` wraps every page, its assets are always registered, and descending priority puts them before component CSS that defaults to `0`.

Component stylesheets are **unlayered** — what the maker generates from 1.0, and what the bundle's docs recommend. A rule inside `@layer` loses to *every* unlayered rule, whatever its specificity; against the unlayered `app.css` of a Flex application a layered component rule never applies. Unlayered and loaded after the application's styles (the placeholder sits after the import map), a component rule wins at equal specificity, which is the behaviour people expect from "the component's own CSS".

Reach for cascade layers only when the *whole* application orders its styles with them. Then declare the order once, in the token file that always loads first, and wrap every component's rules yourself — the maker writes none:

```css
/* assets/styles/tokens.css — loaded by Shell with priority 900 */
@layer reset, tokens, components, utilities;
```

```css
/* src_component/UI/Alert/Alert.css */
@layer components {
    .alert { padding: .75rem 1rem; }
}
```

Mixing is the trap: one layered component in an otherwise unlayered application is the component whose CSS "loads but does not apply" (see [gotchas](gotchas.md#component-css-loads-but-never-applies)). Projects generated before 1.0 have `@layer components { … }` in every component file — either remove the wrapper everywhere or layer `app.css` too.

---

## Wrapping a Third-Party Library

```php
namespace App\Component\UI\DatePicker;

use Tito10047\UX\Sdc\Attribute\AsSdcComponent;
use Tito10047\UX\Sdc\Attribute\Asset;

#[AsSdcComponent]
#[Asset(path: 'vendor/flatpickr/flatpickr.min.css', priority: 50)]
class DatePicker
{
    public string $name = 'date';
    public ?string $minDate = null;
}
```

The vendor CSS ships only on pages with a date picker. The JS side belongs in `DatePicker_controller.js` as a normal importmap dependency — use `#[Asset]` for stylesheets and for scripts that genuinely must be a plain `<script>` tag, not for anything the Stimulus controller can `import`.

```twig
<input
    type="text"
    name="{{ name }}"
    {{ attributes.defaults({
        'data-controller': controller,
        ('data-' ~ controller ~ '-min-date-value'): minDate,
    }) }}
>
```

---

## Live Component as an SDC Component

A Live component nests exactly like a static one — here it is a section of the catalogue page:

```text
src_component/Page/Catalog/ProductSearch/
├── ProductSearch.php
├── ProductSearch.html.twig
├── ProductSearch.css
└── ProductSearch_controller.js   (optional)
```

```php
namespace App\Component\Page\Catalog\ProductSearch;

use App\Repository\ProductRepository;
use Symfony\UX\LiveComponent\Attribute\AsLiveComponent;
use Symfony\UX\LiveComponent\Attribute\LiveProp;
use Symfony\UX\LiveComponent\DefaultActionTrait;

#[AsLiveComponent]
class ProductSearch
{
    use DefaultActionTrait;

    #[LiveProp(writable: true, url: true)]
    public string $query = '';

    public function __construct(
        private readonly ProductRepository $products,
    ) {}

    public function getResults(): array
    {
        return $this->products->search($this->query);
    }
}
```

```twig
{# {{ attributes }} carries both the live controller and ours #}
<div {{ attributes.defaults({ class: 'product-search' }) }}>
    <input type="search" data-model="debounce(300)|query">

    <div data-loading="addClass(opacity-50)">
        {% for product in this.results %}
            <twig:UI:ProductCard:ProductCard :product="product" />
        {% endfor %}
    </div>
</div>
```

No `#[AsSdcComponent]` and no `#[Asset]` are needed — auto-discovery already sees `ProductSearch.css`. `{{ attributes }}` must be rendered on the root element for Live to work at all; `attributes.defaults()` preserves what Live injected.

Note the nested `<twig:UI:ProductCard:ProductCard />`: on the initial page load its CSS is injected normally, and on each AJAX re-render it arrives via the `X-SDC-Assets` header (`X-SDC-Assets-CSS` before 1.0) — which only works if `<body>` carries the loader:

```twig
<body {{ stimulus_controller(sdc_loader_controller) }}>
```

---

## Deferred Live Component

```twig
{# in Page/Dashboard/Dashboard.html.twig -- CSS arrives with the deferred response #}
<twig:Page:Dashboard:Metrics:Metrics defer>
    <twig:UI:Spinner:Spinner />
</twig:Page:Dashboard:Metrics:Metrics>
```

The placeholder is rendered inline on the main response, so `Spinner.css` is in the initial `<head>`; `Dashboard.css` arrives with the deferred fragment's headers. This is the pattern that most visibly breaks without `sdc_loader_controller`.

---

## Nested Components and Slots

Composition is plain TwigComponent — SDC adds nothing and takes nothing away:

```twig
{# src_component/UI/Card/Card.html.twig #}
<div {{ attributes.defaults({ class: 'card' }) }}>
    <header class="card__header">{% block header %}{% endblock %}</header>
    <div class="card__body">{% block content %}{% endblock %}</div>
</div>
```

```twig
<twig:UI:Card:Card>
    <twig:block name="header">
        <twig:UI:Badge:Badge type="warning" label="Draft" />
    </twig:block>

    <twig:block name="content">
        <p>{{ post.excerpt }}</p>
    </twig:block>
</twig:UI:Card:Card>
```

`Card.css`, `Badge.css` and the outer component's CSS are all registered, deduplicated, and injected once.

---

## Conditional and Media-Specific Stylesheets

```php
#[AsSdcComponent]
#[Asset(path: 'Invoice.print.css', type: 'css', attributes: ['media' => 'print'])]
class Invoice {}
```

`Invoice.css` (auto-discovered) renders without attributes of its own; `Invoice.print.css` renders as `<link rel="stylesheet" href="..." media="print">` (from 1.0 both also get `data-turbo-track="dynamic"`, before `media`). The auto-discovery naming rule means only the exact `Invoice.css` is found automatically — any variant needs the explicit attribute.

---

## Migrating a Classic Component to SDC

Before:

```text
src/Twig/Components/Alert.php
templates/components/Alert.html.twig
assets/styles/components/_alert.scss   (imported by app.scss)
assets/controllers/alert_controller.js
```

After:

```text
src_component/UI/Alert/
├── Alert.php
├── Alert.html.twig
├── Alert.css
└── Alert_controller.js
```

Steps:

1. Create the directory and `git mv` the four files, renaming them to the short class name.
2. Change the namespace to `App\Component\UI\Alert`; swap `#[AsTwigComponent]` for `#[AsSdcComponent]` (optional, but it documents the intent) and drop any `template:` argument.
3. Remove the `@import` of the old stylesheet from `app.scss`/`app.css`. This is the step people forget — leave it in and the CSS ships globally *and* per component.
4. Update the tag: `<twig:Alert />` → `<twig:UI:Alert:Alert />`, or keep the short tag with `#[AsSdcComponent('Alert')]`.
5. If the old Stimulus controller was referenced as `data-controller="alert"`, move it next to the class as `Alert_controller.js` and switch the template to `{{ controller }}` — the identifier is now `UI--Alert--Alert` (before 1.0 the class also needs `implements ComponentNamespaceInterface` + `use Stimulus`).
6. `php bin/console debug:sdc Alert` (1.0+) to confirm the name, the co-located template, the mapped CSS and the controller in one go; before 1.0, `debug:twig-component` for the name, then `debug:asset-map | grep Alert` to confirm the CSS is mapped and the template is not.
7. Optional (1.0+, ux-icons 2.36.1+): an SVG in `assets/icons/` that only this component uses moves next to the class; the bare `ux_icon('close')` in the template keeps working and now finds the local file first.

Migrate leaf components (`UI/`) first: they have the fewest inbound references, and each one you move shrinks the global stylesheet.
