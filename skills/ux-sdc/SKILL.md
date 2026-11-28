---
name: ux-sdc
description: 'tito10047/ux-sdc -- Single Directory Components for Symfony UX: one directory per component holding its PHP class, Twig template, CSS and JS, with automatic registration, template mapping and per-render asset injection into <head>. Use when restructuring components so each lives in its own directory, when a component CSS/JS file is not injected, when configuring ux_components_dir / component_namespace, when deriving Stimulus controller names, when SDC assets must load after a LiveComponent AJAX re-render or in a Turbo Frame/Stream, when an SVG icon should live in the component directory (sdc: icon names, ux:sdc:icons:import), or when a nested <twig:…> component must become a Stimulus target/action of its parent. Code triggers: AsSdcComponent, Tito10047\UX\Sdc, ux_sdc, render_component_assets(), sdc_loader_controller, make:sdc-component, debug:sdc, ComponentNamespaceInterface, X-SDC-Assets, data-turbo-track, src_component, ux:sdc:icons:import, sdc:, ux_sdc.icons. Also trigger when the user asks "how do I keep component PHP, Twig and CSS in one folder", "why is my component CSS not loaded", "how do I scaffold an SDC component", "how do I keep an icon next to my component", "why is make:sdc-component warning about non-interactive mode". Do NOT trigger for plain TwigComponent/LiveComponent questions unrelated to co-locating files or per-component assets, or for Drupal SDC.'
license: MIT
metadata:
  author: Jozef Môstka
  url: https://github.com/tito10047
  version: "0.1.0"
---

# UX SDC

`tito10047/ux-sdc` is a Symfony bundle that implements the **Single Directory Component** pattern on top of Symfony UX. Each component is a directory:

```text
src_component/
└── UI/
    └── Alert/
        ├── Alert.php            # auto-registered component class
        ├── Alert.html.twig      # auto-mapped template
        ├── Alert.css            # auto-injected stylesheet
        └── Alert_controller.js  # auto-registered Stimulus controller
```

Nothing in that directory is wired by hand. The bundle discovers the class, maps the template by file location, and injects `Alert.css` into `<head>` **only on pages where `Alert` was actually rendered**.

## When to Use UX SDC

Use it when component files are scattered across `src/Twig/Components/`, `templates/components/` and `assets/`, and that spread is the problem — you want one folder per component and per-component CSS that ships only when the component renders.

It is an *organisational and asset-delivery* layer, not a rendering layer. Rendering, props, slots, actions and reactivity all stay plain Symfony UX: `#[AsSdcComponent]` extends `#[AsTwigComponent]`, and `#[AsLiveComponent]` components work inside SDC directories unchanged. If the question is about how components render rather than where their files live, it is a TwigComponent / LiveComponent question.

## Installation

```bash
composer require tito10047/ux-sdc
```

A Flex recipe (`tito10047/ux-sdc` 1.0) is proposed to `symfony/recipes-contrib`. Once it is merged — and with `extra.symfony.allow-contrib: true` — it registers the bundle, creates `config/packages/ux_sdc.yaml` (`src_component/` ↔ `App\Component`), `config/routes/ux_sdc.yaml` (`type: ux_sdc` route import) and `src_component/`, and adds `{{ render_component_assets() }}` after `{{ importmap('app') }}` in `templates/base.html.twig`. Flex itself enables the loader controller in `assets/controllers.json`. **What the recipe cannot do**, and prints: the Composer PSR-4 entry (step 1, `composer.json` only) and, for Live Components / Turbo, the loader on `<body>` (step 4).

When helping with a setup, check what is already there (`config/packages/ux_sdc.yaml`, `symfony.lock` entry `tito10047/ux-sdc`, the line in `base.html.twig`) before adding anything: a second `render_component_assets()` is harmless (assets go to the first placeholder) but noise. Without Flex or before the recipe is available, do all steps below by hand, starting with the bundle:

```php
// config/bundles.php
return [
    // ...
    Tito10047\UX\Sdc\SdcBundle::class => ['all' => true],
];
```

### 1. Map the namespace to the directory

The `component_namespace` ↔ `ux_components_dir` pair must be a **1:1 PSR-4 mapping**, and Composer must know about it too:

```json
{
    "autoload": {
        "psr-4": {
            "App\\": "src/",
            "App\\Component\\": "src_component/"
        }
    }
}
```

```yaml
# config/packages/ux_sdc.yaml
ux_sdc:
    ux_components_dir: '%kernel.project_dir%/src_component'
    component_namespace: 'App\Component'
```

Run `composer dump-autoload` after editing `composer.json`.

### 2. Add the asset placeholder

```twig
{# templates/base.html.twig #}
<head>
    {# ... #}
    {% block importmap %}{{ importmap('app') }}{% endblock %}
    {{ render_component_assets() }}
</head>
```

Without this call nothing is ever injected — see [Gotchas](references/gotchas.md). Keep it **after** `{{ importmap() }}`: from 1.0 component scripts are ES modules, and an import map that comes after a module script breaks every bare import of the page — see [gotchas](references/gotchas.md#component-script-breaks-the-import-map).

### 3. Stimulus controllers live in both places

From ux-sdc 1.0 the bundle adds `ux_components_dir` to StimulusBundle's controller paths *next to* yours, so `assets/controllers/` keeps working with no `stimulus.yaml` (opt out: `ux_sdc.stimulus: false`). Before 1.0, declare `assets/controllers` yourself — see [gotchas](references/gotchas.md#component-controllers-and-assetscontrollers).

### 4. (Live Components and Turbo Frames/Streams only) Add the loader controller

```twig
<body {{ stimulus_controller(sdc_loader_controller) }}>
```

### 5. Templates stay out of the public asset map

`ux_components_dir` is added to AssetMapper's paths so that `Alert.css` can be served. From ux-sdc 1.0 the bundle also excludes the directory's `*.twig` files, so `asset-map:compile` does not publish them (opt out: `ux_sdc.exclude_templates_from_asset_map: false`). Before 1.0, add the exclusion yourself — see [gotchas](references/gotchas.md#component-twig-templates-land-in-publicassets).

## Quick Reference

```
#[AsSdcComponent]                      Register; infers name, template, CSS, JS
#[AsSdcComponent(css: 'x.css')]        Explicit AssetMapper path, forced type css
#[AsLiveComponent]                     Reactive; SDC discovery still applies
                                       ONE component attribute per class -- never stack
#[Asset(path: 'y.css', priority: 10)]  Repeatable; registers nothing; composes with any
{{ controller }}                       Stimulus controller name, in Twig (any class in component_namespace)
use Stimulus;                          getController() in PHP; needs the interface below
implements ComponentNamespaceInterface Lets the bundle inject the namespace (before 1.0: both
                                       required for {{ controller }})
{{ render_component_assets() }}        Placeholder in <head> where assets land
{{ sdc_loader_controller }}            Global: the bundle's loader controller name
make:sdc-component UI:Alert            Scaffold a component directory
make:sdc-component Page:Home --action  Scaffold a page plus its co-located route (/home, layout detected)
debug:sdc [name] [--strict]            What each component gets, and what keeps it from loading (1.0+)
<twig:ux:icon name="arrow" />          In a component template: its own arrow.svg, else the global icon (1.0+, experimental)
sdc:ui:alert:arrow                     The same icon by its full name, from any template
ux:sdc:icons:import UI/Alert mdi:home  Import Iconify icons into the component directory
Profiler panel "UX SDC"                What one request rendered, loaded, and got wrong (1.0+, debug)
<twig:Notice:Notice />                 Anonymous: src_component/Notice/Notice.html.twig + .css/.js (1.0+)
```

## Project Structure

Group by role, and nest each page's private parts **inside that page's directory**. Depth states ownership:

```text
src_component/
├── UI/                        Generic: Button, Badge, LocaleSwitcher
├── Layout/                    Furniture: TopBar, Footer
└── Page/
    └── Homepage/
        ├── Homepage.php       the page component
        ├── Homepage.html.twig where the page is composed
        ├── Homepage.css
        ├── HomepageAction.php the route, co-located
        ├── HomepageAction.html.twig
        ├── Hero/              private to Homepage
        ├── Projects/
        └── CTA/
```

A component lives inside the component that owns it. `Hero` exists only for `Homepage`, so it sits in `Page/Homepage/Hero/`; the moment a second page needs it, it moves up to `Page/`, `UI/` or `Layout/`. Deleting `Page/Homepage/` deletes the route, the page, its sections, their markup, styles and behaviour in one `rm -r`.

See [patterns.md](references/patterns.md) for the full convention and its trade-offs.

## Creating a Component

```bash
php bin/console make:sdc-component UI:Alert
```

Creates `<ux_components_dir>/UI/Alert/` with `Alert.php`, `Alert.html.twig`, `Alert.css`, and optionally `Alert_controller.js` (`--stimulus`). `:` and `/` both work as separators, and every segment before the last becomes a directory and a namespace level — to any depth, which is what makes page-local nesting practical:

```bash
php bin/console make:sdc-component Page:Homepage:Hero   # -> Page/Homepage/Hero/
```

In non-interactive mode neither the Stimulus controller nor the Action is generated unless the flag is passed. MakerBundle then prints a yellow `"make:sdc-component" is not meant to be run in non-interactive mode.` before anything happens — its generic warning for every `make:*` command run with `--no-interaction`. The files are generated exactly as the flags say; **ignore it**.

**The last segment becomes the class name, and PHP must accept it.** The maker does not check: `make:sdc-component UI:List` writes `final class List` and the file does not parse (*syntax error, unexpected token "list", expecting identifier*); `UI:String` writes a class PHP refuses as a reserved type (*Cannot use "String" as a class name as it is reserved*). Never name a component `List`, `Class`, `Default`, `Switch`, `Match`, `Fn`, `Function`, `Array`, `Static`, `Print`, `Echo`, `New`, `Use`, `Return`, `String`, `Int`, `Float`, `Bool`, `Object`, `Mixed`, `Null`, `True`, `False`, `Void`, `Never`, `Iterable`, `Self`, `Parent` or any other PHP keyword or type name — `ItemList`, `TodoList`, `StringField`, `DefaultLayout` instead. A reserved word as a *directory* segment (`List:Items`) is accepted by PHP 8; avoid it anyway, it is confusing. The full list is in [gotchas](references/gotchas.md#component-name-is-a-php-reserved-word).

### Routed pages: `--action`

```bash
php bin/console make:sdc-component Page:Homepage --action
```

Adds `HomepageAction.php` (an `AbstractController` with a `#[Route]`) and `HomepageAction.html.twig` (extends the layout, renders `<twig:Page:Homepage:Homepage />`) to the component's own directory. The controller only routes; all logic and markup stay in the component. Then generate the page's sections with `Page:Homepage:Hero` and compose them inside `Homepage.html.twig`.

The route path is the name without the leading `Page` (`/homepage`, name `app_homepage`; `--route-path` to change it), and the wrapper extends `layout.html.twig` / `content` when the app has one, else Flex's `base.html.twig` / `body` (`--layout` to change it). One thing the generator leaves for you, and prints after generating:

- The route needs an import: `config/routes/ux_sdc.yaml` with `resource: .` and `type: ux_sdc`, or, on Symfony 7.4+, `resource: routing.controllers` in `config/routes.yaml` — see [gotchas.md](references/gotchas.md).

By hand:

```php
// src_component/UI/Alert/Alert.php
namespace App\Component\UI\Alert;

use Tito10047\UX\Sdc\Attribute\AsSdcComponent;

#[AsSdcComponent]
class Alert
{
    public string $type = 'info';
    public string $message = '';
}
```

```twig
{# src_component/UI/Alert/Alert.html.twig #}
<div {{ attributes.defaults({ class: 'alert alert-' ~ type }) }}>
    {{ message }}
</div>
```

```css
/* src_component/UI/Alert/Alert.css */
.alert { padding: .75rem 1rem; border-radius: .25rem; }
```

Component CSS is **unlayered**, like what the maker generates from 1.0 (`.alert {}`, kebab-cased from the class name): a rule inside `@layer` loses to every unlayered rule of the application, whatever its specificity, so a layered component stylesheet would never beat Flex's `app.css`. Loaded after the application's styles (the placeholder sits after the import map), an unlayered rule wins at equal specificity. Wrap component rules in `@layer components { … }` only in an application that orders *all* its styles with layers — see [patterns](references/patterns.md#design-tokens-and-global-css-first). Before 1.0 the maker generated `@layer components { .snake_case {} }`.

## Component Attributes

Use **exactly one** component attribute per class. `#[AsLiveComponent]` stacked with `#[AsSdcComponent]` fails the container with *"another component already has this name"*; `#[AsTwigComponent]` next to `#[AsSdcComponent]` is redundant (on Symfony 8.1 it happens to register once — do not rely on it).

| Need | Attribute |
|---|---|
| Static component with explicit asset paths | `#[AsSdcComponent(css: 'x.css', js: 'x.js')]` |
| Static component, co-located files only | `#[AsSdcComponent]` (or plain `#[AsTwigComponent]`) |
| Reactive component | `#[AsLiveComponent]` |
| Any extra asset, alongside any of the above | `#[Asset(path: ...)]` — repeatable, registers nothing |

`#[AsSdcComponent]` extends `#[AsTwigComponent]`, and `#[AsLiveComponent]` does too. Symfony's attribute autoconfiguration walks up the attribute's class hierarchy, so each of them is tagged `twig.component` by itself — **no companion attribute is needed or allowed**:

```php
#[AsSdcComponent]                        // ✅ registered
class Alert {}

#[AsLiveComponent]                       // ✅ registered, and SDC discovery applies
#[Asset(path: 'styles/search.css')]      //    #[Asset] composes freely
class Search {}

#[AsSdcComponent] #[AsLiveComponent]     // ❌ LogicException at container build
class Broken {}
```

Template mapping and asset auto-discovery follow the class's **file location**, not which component attribute it carries — so a plain `#[AsLiveComponent]` inside `ux_components_dir` gets both for free. The flip side: co-located files are supported **inside `ux_components_dir`** (or a directory you register as both a Twig path and an AssetMapper path). A component left in `src/Twig/Components/` keeps working as a Twig component, but its sibling `Alert.css` is not loaded — from 1.0 a debug-mode warning says so (see [gotchas](references/gotchas.md#component-outside-ux_components_dir)). An explicit `template:` argument always wins over a co-located `.html.twig` (since 1.0).

## Naming

The component name is the FQCN with the `component_namespace` prefix stripped and `\` replaced by `:`:

| Class | Tag | Stimulus controller |
|---|---|---|
| `App\Component\UI\Alert\Alert` | `<twig:UI:Alert:Alert />` | `UI--Alert--Alert` |
| `App\Component\Layout\TopBar\TopBar` | `<twig:Layout:TopBar:TopBar />` | `Layout--TopBar--TopBar` |
| `App\Component\Page\Homepage\Hero\Hero` | `<twig:Page:Homepage:Hero:Hero />` | `Page--Homepage--Hero--Hero` |

The repeated leaf (`Alert:Alert`) is the price of one-directory-per-component. Shorten the tag with an explicit name — template and asset discovery are driven by file location, not by the name, so this is safe:

```php
#[AsSdcComponent('Alert')]   // <twig:Alert />
```

## Asset Discovery

Two independent mechanisms feed the same registry.

**Auto-discovery** (on by default) looks next to the class file for exactly `<ShortClassName>.css`, `<ShortClassName>.js` and `<ShortClassName>.html.twig`. The match is exact and case-sensitive: `Alert.css` is found, `alert.css` and `styles.css` are not.

**Explicit declaration** via attributes, for assets that are not co-located — a shared stylesheet, a vendored library, a design-token file:

```php
#[AsSdcComponent(css: 'styles/alert.css', js: 'js/alert.js')]
#[Asset(path: 'vendor/tooltip.css', priority: 10)]
#[Asset(path: 'print.css', type: 'css', attributes: ['media' => 'print'])]
#[Asset(path: 'Alert/Inter.woff2')]   // font: preloaded only (1.0+)
class Alert {}
```

Paths are **AssetMapper logical paths**, resolved through `AssetMapperInterface::getAsset()`. Higher `priority` renders earlier; the default is `0`.

**Anonymous components** (1.0+): a template without a class gets the `.css`/`.js` named after the template, next to it. In `ux_components_dir` the bundle makes them findable by path — `src_component/Notice/Notice.html.twig` + `Notice.css` is `<twig:Notice:Notice>` (Twig Components' `anonymous_template_directory` first; a class of the same name wins; a template next to a PHP file of its name, like the `--action` page `HomepageAction.html.twig`, belongs to that class and is no component). No `{{ controller }}` for them; an anonymous component in `templates/components/` finds its template but not its CSS. Before 1.0 anonymous components got no assets — see [gotchas](references/gotchas.md#anonymous-component-without-cssjs).

`Alert_controller.js` is deliberately *not* an injected asset. It is picked up as a Stimulus controller because the bundle registers `ux_components_dir` as a Stimulus controller path. That split is the point of the bundle's "no phantom controllers" claim: CSS arrives via the registry, Stimulus behaviour via the Stimulus loader, and neither needs an empty controller file just to `import` a stylesheet.

## Asset Injection

1. A component renders → the active render listener pushes its asset paths into `AssetRegistry` (deduplicated by path + type + attributes).
2. On `kernel.response`, `AssetResponseListener` replaces the placeholder with `<link rel="stylesheet" data-turbo-track="dynamic">` (the attribute 1.0+, for Turbo Drive) / `<script src type="module">` tags, sorted by descending priority. From 1.0 **every** component script (discovered, `js:`, `#[Asset]`) is an ES module — it can `import` from the importmap and from files next to it, runs after parsing, in strict mode, with its own scope. Opt a classic script out with `#[Asset('…', attributes: ['type' => false])]` (UMD builds, scripts relying on globals); never `nomodule`, which modern browsers skip entirely. Before 1.0 every script was a classic `<script src>`, so a component script with `import` failed.
3. It also adds `Link: <path>; rel=preload; as=style|script` headers for stylesheets and classic scripts so the browser starts fetching before it parses the HTML. Module scripts get none from 1.0 (`as=script` would double-download them; a `modulepreload` header would race the import map). From 1.0 an `#[Asset]` of type `font`/`image` (`.woff2`, `.avif`, … by extension) is only preloaded — `<link rel="preload" as="font" type="font/woff2" crossorigin>` plus the same `Link` header — so declare a component's font there instead of only relying on CSS discovering it late. An `#[Asset]` path whose extension tells no type (a URL like `…/css2?family=Inter`) needs an explicit `type`, or the build fails; before 1.0 it silently became a `<script>`.
4. With `ux_sdc.csp_nonce_provider` set (1.0+), every injected tag gets the response's CSP nonce: `Tito10047\UX\Sdc\Csp\NelmioNonceProvider` for NelmioSecurityBundle's `csp` feature, or any service implementing `Csp\NonceProviderInterface`. Opt-in on purpose — a nonce in `script-src` makes browsers ignore `'unsafe-inline'`. Also pass it to `{{ importmap('app', {nonce: csp_nonce('script')}) }}`.

If no component on the page declared assets, the placeholder is replaced with an empty string — it never leaks into the output.

## Stimulus Integration

From 1.0 every component whose class is in `component_namespace` gets a `controller` variable — LiveComponents too, on every re-render. Nothing on the class:

```php
#[AsSdcComponent]
class Alert
{
}
```

The value is the name StimulusBundle registers for the `Alert_controller.js` next to the class: its path below `ux_components_dir` with `/` → `--` and `_` → `-`, case kept (`UI/Alert/Alert.php` → `UI--Alert--Alert`, `UI/Date_Picker/Date_Picker.php` → `UI--Date-Picker--Date-Picker`). A component that exposes its own `controller` (public property, `#[ExposeInTemplate]`) keeps it; one inherited from the surrounding template by an embedded `<twig:X>…</twig:X>` is replaced. No `component_namespace`, or a class outside it → no variable (Twig reports it as undefined).

The `Stimulus` trait is still there for `getController()` in PHP. It needs `implements ComponentNamespaceInterface` next to it — the interface is how the bundle hands it the namespace; the trait alone throws `LogicException: Component namespace is not set.` **Before 1.0** that pair was the only way to get `{{ controller }}`, and `_` stayed `_` in the name (fine through `stimulus_controller()`, which converts it; wrong in a hand-written `data-controller`).

```twig
<div {{ attributes.defaults(stimulus_controller(controller)) }}>
```

Everything else in the template is built from that same `controller` variable:

```twig
<div {{ attributes.defaults(stimulus_controller(controller)) }}>
    <button data-action="click->{{ controller }}#toggle">Toggle</button>

    <div data-{{ controller }}-target="content">...</div>
</div>
```

```twig
{# passing values #}
<div {{ attributes.defaults({
    'data-controller': controller,
    ('data-' ~ controller ~ '-url-value'): path('app.search'),
}) }}>
```

**A nested `<twig:…>` as target or action of the parent's controller.** Attributes that are not props of the child land in its `attributes` and are rendered on its root element. An action is a plain attribute, because only its *value* contains `{{ controller }}`. A target attribute has the controller in its *name* (`data-UI--Form--Form-target`), and the HTML syntax accepts no `{{ }}` in an attribute name (*Expected attribute name when parsing the "<twig:…" syntax*) — use the `{{ ...expr }}` spread, which merges any iterable into the child's attributes:

```twig
{# Form.html.twig — the Button's root element becomes Form's "submit" target #}
<twig:UI:Button:Button
    label="Save"
    data-action="click->{{ controller }}#save"
    {{ ...stimulus_target(controller, 'submit') }}
/>

{# the same with computed keys, when StimulusBundle's helpers do not fit #}
<twig:UI:Button:Button label="Save" {{ ...{
    ('data-' ~ controller ~ '-target'): 'submit',
    'data-action': 'click->' ~ controller ~ '#save',
} }} />
```

`controller` here is the *parent's* (the spread is compiled in the parent's template); inside `Button.html.twig` the same variable names the Button's own controller. The child must render `{{ attributes }}` on its root — `attributes.defaults(...)` keeps them. See [patterns](references/patterns.md#nested-component-as-a-stimulus-target-or-action).

**Controller names keep their capitals, and Stimulus expects lowercase.** `UI--Calendar--Month` is what StimulusBundle registers, so `{{ controller }}` must be that too — with two consequences (Stimulus 3.2):

- `xxxValueChanged()` is never called when the value attribute is in the markup (also not after `this.xValue = …` or a Live re-render). Reading and writing `this.xValue` works: read it where you need it and call the reaction yourself.
- Outlet properties collapse `--` to `-` and keep the capitals, so they need brackets:

```js
static outlets = ['UI--Calendar--Month'];

if (this['hasUI-Calendar-MonthOutlet']) {
    this['UI-Calendar-MonthOutlet'].refresh();
}
```

Targets, actions, parameters and classes are fine. A controller that needs value callbacks belongs under a lowercase path in `assets/controllers/` (`stimulus_controller('ui/calendar/month')`). See [Gotchas](references/gotchas.md#component-controller-names-keep-their-capitals) for the full table and the outlet property names.

`ComponentNamespaceInterface` + `use Stimulus` also work on controllers (`Action` classes): the namespace is injected on `kernel.controller`, so a page-level `HomepageAction` can compute a controller name in PHP. Before 1.0 that injection only happened with `symfony/ux-live-component` installed.

## Live Components

A LiveComponent in an SDC directory needs no SDC-specific attribute — auto-discovery already sees its files:

```php
// src_component/UI/Search/Search.php
namespace App\Component\UI\Search;

use Symfony\UX\LiveComponent\Attribute\AsLiveComponent;
use Symfony\UX\LiveComponent\DefaultActionTrait;

#[AsLiveComponent]
class Search
{
    use DefaultActionTrait;
}
```

On the **initial render** assets go into `<head>` as usual. On an **AJAX re-render** there is no `<head>` to patch, so `AssetResponseListener` detects the Live request (`Accept: application/vnd.live-component+html`) and answers with one header instead (1.0+; JSON, versioned, ASCII-only):

```
X-SDC-Assets: {"v":1,"assets":[{"type":"css","href":"/assets/Search-a1b2c3.css","attributes":{"data-turbo-track":"dynamic"}},{"type":"module","href":"/assets/Search-d4e5f6.js"}]}
```

`type` is `css`, `module` or `script` (classic, `'type' => false`); `attributes` are those of the full-page tag (`defer`, `integrity`, `media`, …) minus the nonce. Before 1.0 it was comma-separated `X-SDC-Assets-CSS` / `X-SDC-Assets-JS` (paths only).

The bundle's `sdc_loader_controller` hooks `live:connect` → `render:started` (and, 1.0+, `turbo:before-fetch-response`), reads the header off the response and appends any missing `<link>` / `<script>` to `<head>` — built attribute by attribute like the full-page tag, with the CSP nonce it finds on the page's own elements (1.0+). This is the only piece that must be wired manually:

```twig
<body {{ stimulus_controller(sdc_loader_controller) }}>
```

Without it, a component that first appears through a Live re-render (a modal, a lazily revealed panel) renders unstyled.

### Turbo (1.0+)

- **Drive**: full pages get tags; Turbo merges `<head>`. Component stylesheets carry `data-turbo-track="dynamic"`, so Turbo 8 removes those the next page does not render (opt out per asset: `attributes: ['data-turbo-track' => false]`; never `"reload"`). Keep `render_component_assets()` in `<head>`.
- **Frames / Streams**: a `Turbo-Frame` request (even when answered with a whole page with the placeholder), a `text/vnd.turbo-stream.html` response or the `turbo_stream` request format gets the `X-SDC-Assets` header instead of tags; the same loader adds the missing assets on `turbo:before-fetch-response`.
- Any other HTML response **without** the placeholder (htmx partial, your own `fetch()`) also gets the header — read it yourself if you insert fragments without Turbo/Live.

## Component Icons (1.0+, experimental)

An SVG used by one component can live in that component's directory instead of `assets/icons/`. Needs `symfony/ux-icons` 2.36.1+ or 3.x with its bundle enabled; without it the feature is silently off. **Experimental**: the `icons` options, the `sdc:` names and `ux:sdc:icons:import` are outside the 1.0 backward-compatibility promise.

```text
src_component/UI/Alert/
├── Alert.php
├── Alert.html.twig
├── Alert.css
└── arrow.svg          ← used by Alert only
```

```twig
{# Alert.html.twig: a bare, constant name is looked up in the component's directory first #}
<twig:ux:icon name="arrow" class="w-4" />   {# UI/Alert/arrow.svg #}
{{ ux_icon('arrow') }}                      {# the same #}
{{ ux_icon('star') }}                       {# no star.svg here: the global assets/icons/star.svg (fallback_to_global) #}
<twig:ux:icon name="mdi:home" />            {# prefixed: global, untouched #}
```

There is no new Twig function: the bundle rewrites the constant name when Twig **compiles** a template that lives in `ux_components_dir` — `'arrow'` in `UI/Alert/Alert.html.twig` becomes `'sdc:ui:alert:arrow'`, and a registry in the ux-icons chain serves `sdc:` names from the component directory, falling back to the global icon. Rendering does no extra work, templates outside `ux_components_dir` are never touched, and a variable name (`ux_icon(iconName)`) is not rewritten: it resolves globally. After enabling the feature, `cache:clear` once so existing templates compile again.

Every component icon also has a **full name**, usable from any template: `sdc:` + the directory path below `ux_components_dir`, each segment kebab-cased, `:`-joined + the icon — `UI/Alert/arrow.svg` → `sdc:ui:alert:arrow`, `Form/TextInput/eye.svg` → `sdc:form:text-input:eye`, `UI/HTMLEditor/bold.svg` → `sdc:ui:html-editor:bold`, a top-level `src_component/logo.svg` → `sdc:logo`. The name follows the directory: rename or move `Alert/` and every borrower breaks — an icon several components share belongs in `assets/icons/`.

```bash
php bin/console ux:sdc:icons:import UI/Alert mdi:home mdi:close        # → UI/Alert/home.svg, close.svg
php bin/console ux:sdc:icons:import UI:Alert:Alert tabler:arrow-right --as=arrow   # by component name; --as needs exactly one icon
php bin/console ux:sdc:icons:import UI/Alert mdi:home --force          # overwrite an existing file
```

`ux:icons:import` always writes to the global directory, hence the bundle's own command (same Iconify service). Icons are saved under their bare name, which is how the template asks for them; icon file names follow ux-icons' rule — lowercase letters, digits, dashes. Do not name an icon set `sdc`: the prefix is reserved.

```yaml
ux_sdc:
    icons:
        enabled: true             # false turns the feature off
        subdir: ''                # 'icons' → UI/Alert/icons/arrow.svg
        fallback_to_global: true  # false: a bare name the component lacks is an IconNotFoundException
ux_icons:
    icon_sets:
        sdc: { icon_attributes: { class: 'icon' } }   # attributes for every component icon
```

ux-icons' cache, `ignore_not_found` and `default_icon_attributes` apply as to any icon; on ux-icons 3 component icons are part of `cache:warmup` / `ux:icons:warm-cache`, on 2.x each is cached on first render. See [gotchas](references/gotchas.md#component-icons) for what goes wrong.

## Dev vs Prod: `metadata_cache`

`ux_sdc.metadata_cache` picks the metadata pipeline: `auto` (default), `true` or `false`. `auto` follows `kernel.debug`, **not** the environment name — debug on → `false`, debug off → `true`. So `dev` gets runtime resolution, `prod` gets the cache, and a `staging` or `prod_debug` environment gets whatever its `APP_DEBUG` says.

| `metadata_cache` | `false` (debug on, with `auto`) | `true` (debug off, with `auto`) |
|---|---|---|
| Listener | `DevComponentRenderListener` | `ComponentRenderListener` |
| Discovery | `ComponentMetadataResolver` on render, cached per class for the life of the process | pre-built `%kernel.cache_dir%/sdc_metadata.php` |
| New CSS file | picked up on the next request (worker mode: after the worker restarts) | requires `cache:clear` |
| Filesystem I/O | yes | none after the first `require` |

`SdcExtension` resolves the option once at build time and registers exactly one of the two listeners; `AssetComponentCompilerPass` dumps the cache when it is `true` and *deletes* any leftover cache file when it is `false`. So `SdcMetadataRegistry` is empty whenever the cache is off — never read it in code that must work in both modes. The option cannot come from an env var (it selects services at build time); `kernel.debug` bound to an env var is read when the container is built.

Before 1.0 the switch was `kernel.environment === 'dev'`: only an environment named exactly `dev` resolved on render, everything else used the cache, debug or not.

## Configuration

```yaml
ux_sdc:
    # Root directory for component discovery
    ux_components_dir: '%kernel.project_dir%/src_component'

    # PHP namespace mapped 1:1 onto ux_components_dir. Null disables
    # auto-registration, the twig_component defaults, and {{ controller }}.
    component_namespace: null

    # Find <ShortClassName>.css / .js / .html.twig next to the class
    auto_discovery: true

    # Metadata pipeline: true = build-time cache, false = resolve on render,
    # auto = !kernel.debug (1.0+; before 1.0 it followed kernel.environment)
    metadata_cache: auto

    # Register ux_components_dir as a Stimulus controller path
    stimulus:
        enabled: true

    # Load the #[Route] controllers of ux_components_dir through the
    # `type: ux_sdc` route import (and routing.controllers on 7.4+) (1.0+)
    routing:
        enabled: true

    # Keep the *.twig files of ux_components_dir out of the asset map (1.0+)
    exclude_templates_from_asset_map: true

    # Experimental (1.0+): SVG icons in the component directory, with ux-icons 2.36.1+
    icons:
        enabled: true
        subdir: ''                 # 'icons' → <Component>/icons/<name>.svg
        fallback_to_global: true   # unknown bare name → the global icon

    # HTML marker that render_component_assets() emits and the response
    # listener replaces
    placeholder: '<!-- __UX_TWIG_COMPONENT_ASSETS__ -->'

    # Service ID of a Csp\NonceProviderInterface; its CSP nonces go on the
    # injected tags (1.0+). Tito10047\UX\Sdc\Csp\NelmioNonceProvider for Nelmio.
    csp_nonce_provider: null
```

The bundle prepends config for you: Twig paths for `ux_components_dir` (unnamed and as `@component`), the directory in `framework.asset_mapper.paths` (its `*.twig` files excluded) — both only once the directory exists, and a debug container picks it up when it appears — and — given `component_namespace` — `twig_component.defaults` with `template_directory: ''`. The Stimulus controller path is not prepended: a compiler pass appends `ux_components_dir` to the paths StimulusBundle resolved from your config, so its `assets/controllers` default survives.

Because it *prepends* rather than appends, do not declare the same namespace again under your own `twig_component.defaults`. Nothing is prepended for routing: co-located `--action` controllers are loaded by the `type: ux_sdc` route import, or by `routing.controllers` on Symfony 7.4+.

## Key Principles

**One directory, one component, exact filenames.** Discovery is a filename match against the short class name. Rename the class and you rename four files; that is the trade for zero configuration.

**Assets are per-render, not per-page-definition.** The registry is filled by components that actually rendered, so a conditional branch that never ran ships no CSS. Equally: a component rendered only inside a Live re-render needs the loader controller, or its CSS never arrives.

**Production does no discovery.** With `metadata_cache` on (the default without debug), everything is resolved in `AssetComponentCompilerPass` at container build time. If prod behaves differently from dev, the metadata cache is stale — clear it before debugging anything else.

**Only the public API is stable (1.0+).** Attributes, the `Stimulus` trait, `ComponentNamespaceInterface`, `NonceProviderInterface`, the `ux_sdc` config, `%ux_sdc.ux_components_dir%`, `render_component_assets()`, the `X-SDC-Assets` v1 header, the `ux_sdc` route import and log channel, and the `debug:sdc`/`make:sdc-component` interfaces. Registries, resolvers, listeners and compiler passes are `@internal`: never call them from application code. `%app.ui_components.dir%` is deprecated (removed in 2.0). The component icons feature (`icons` options, `sdc:` names, `ux:sdc:icons:import`) is experimental and outside the promise, as is the code the maker generates.

**`#[AsSdcComponent]` is `#[AsTwigComponent]`.** Props, slots, `PreMount`/`PostMount`, `ExposeInTemplate`, `{% props %}` of anonymous components — all unchanged. Reach for the TwigComponent and LiveComponent skills for those.

## References

- **Full API** (what is public API from 1.0, attributes and why one is enough, internal services, events, Twig functions, maker and `--action` and what it generates, component icons and `ux:sdc:icons:import`, config and what the bundle prepends): [references/api.md](references/api.md)
- **Patterns** (page-nesting convention, the `--action` page workflow, nested components as Stimulus targets/actions, Stimulus outlets, design tokens by priority and cascade layers, component-local icons, Live and deferred components, migration): [references/patterns.md](references/patterns.md)
- **Gotchas** (stacked attributes, missing placeholder, filename mismatches, the `--action` route import, maker warnings and reserved names, Stimulus controller paths, undefined `{{ controller }}`, capitals in controller names (value callbacks, outlet properties), `{{ }}` in a nested component's attribute name, stale prod cache, missing `sdc_metadata.php`, components outside `ux_components_dir`, asset map leakage, Live AJAX, anonymous components, component icons, the bundle's log messages, debugging checklist starting with `debug:sdc`): [references/gotchas.md](references/gotchas.md)

## See Also

- **twig-component** — props, slots, attributes, anonymous components. `#[AsSdcComponent]` inherits all of it.
- **live-component** — `LiveProp`, `LiveAction`, `data-model`, forms. SDC only changes where the files live and how assets reach the browser.
- **stimulus** — controller anatomy, targets, values. SDC decides the controller *name*; the controller itself is ordinary Stimulus.
- **ux-icons** — `ux_icon()`, icon sets, aliases, `ux:icons:import`/`lock`. SDC only adds the component-directory lookup and the `sdc:` names on top.
