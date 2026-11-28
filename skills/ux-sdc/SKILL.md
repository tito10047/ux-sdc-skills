---
name: ux-sdc
description: 'Single Directory Components for Symfony UX (tito10047/ux-sdc): one directory per component holding its PHP class, Twig template, CSS, JS, Stimulus controller and icons, auto-registered, with per-render asset injection. Use when creating or restructuring components into their own directories, when a component CSS/JS file is not injected, when configuring ux_components_dir / component_namespace, when deriving Stimulus controller names or passing targets to nested components, when SDC assets must load after a LiveComponent re-render or in a Turbo Frame/Stream, or when an SVG icon belongs in the component directory. Triggers: AsSdcComponent, Tito10047\UX\Sdc, ux_sdc, render_component_assets(), sdc_loader_controller, make:sdc-component, debug:sdc, X-SDC-Assets, src_component, ux:sdc:icons:import, sdc: icon names. Not for plain TwigComponent/LiveComponent questions unrelated to file co-location or per-component assets, nor for Drupal SDC.'
license: MIT
metadata:
  author: Jozef Môstka
  url: https://github.com/tito10047
  version: "0.2.0"
---

# UX SDC

`tito10047/ux-sdc` (1.0) puts everything a Symfony UX component needs into one directory and ships each file only to the pages that render the component:

```text
src_component/UI/Alert/
├── Alert.php            #[AsSdcComponent] → <twig:UI:Alert:Alert />
├── Alert.html.twig      template, found by location
├── Alert.css            injected into <head> when Alert renders
├── Alert_controller.js  Stimulus controller UI--Alert--Alert, lazy
└── close.svg            icon, <twig:ux:icon name="close" /> in Alert.html.twig (experimental)
```

It is an organisation and asset-delivery layer. Rendering, props, slots and reactivity stay plain TwigComponent / LiveComponent / Stimulus — use those skills for them.

## Setup in five steps

Check what the Flex recipe already did (`symfony.lock`, `config/packages/ux_sdc.yaml`, `base.html.twig`) before adding anything. Details and the full option list: [references/setup.md](references/setup.md).

1. `composer require tito10047/ux-sdc` (bundle registered by Flex).
2. `composer.json`: `"App\\Component\\": "src_component/"`, then `composer dump-autoload`.
3. `config/packages/ux_sdc.yaml`: `ux_components_dir: '%kernel.project_dir%/src_component'`, `component_namespace: 'App\Component'` — the same PSR-4 pair.
4. `templates/base.html.twig`, in `<head>`, **after** `{{ importmap('app') }}`: `{{ render_component_assets() }}`.
5. `config/routes/ux_sdc.yaml` with `resource: .`, `type: ux_sdc` (or `routing.controllers` on Symfony 7.4+).

Live Components or Turbo: also `<body {{ stimulus_controller(sdc_loader_controller) }}>`.

## Rules that prevent most failures

**Structure**

- One directory per component; co-located files are named exactly after the class: `Alert.css` is found, `alert.css` and `styles.css` are not.
- Three buckets: `UI/` (generic), `Layout/` (furniture), `Page/<Page>/` (one per route, controller co-located). **A component lives inside the component that owns it**: `Page/Homepage/Hero/` until a second page needs `Hero`. Pages fetch data, sections stay dumb.
- Component names include every level: `App\Component\Page\Homepage\Hero\Hero` → `<twig:Page:Homepage:Hero:Hero />`. Shorten with `#[AsSdcComponent('Hero')]` if needed; discovery follows the file, not the name.
- **Exactly one component attribute per class.** `#[AsSdcComponent]` extends `#[AsTwigComponent]`; `#[AsLiveComponent]` alone also gets SDC discovery. Stacking fails the container with *another component already has this name*. Extra assets go on repeatable `#[Asset]`.
- Component CSS is **unlayered** (`.alert {}`); a rule inside `@layer` loses to every unlayered rule of `app.css`. Layer only when the whole application is layered.

**Assets**

- `{{ render_component_assets() }}` in `<head>` of the main layout, after the import map, or nothing is ever injected. Scripts are ES modules.
- Only components that **rendered** ship assets; a `{% if false %}` branch ships nothing.
- `#[Asset('path')]` is for files that are not co-located (vendor CSS, fonts, images). Without a `path` it is a no-op; the type comes from the extension or `type:`.
- Live Components and Turbo Frames/Streams get assets through the `X-SDC-Assets` header; the loader on `<body>` applies it. Without it, a component first shown in a fragment is unstyled.

**Stimulus**

- Every component in `component_namespace` has `{{ controller }}` (no trait, no interface). Build every attribute from it: `stimulus_controller(controller)`, `data-action="click->{{ controller }}#x"`, `data-{{ controller }}-target="y"`.
- On a nested `<twig:…>`, an action is a plain attribute; a **target needs the spread** because `{{ }}` is not allowed in an attribute name: `{{ ...stimulus_target(controller, 'submit') }}`.
- Names keep their capitals (`UI--Alert--Alert`), so `xxxValueChanged()` never fires for a value in the markup (read `this.xValue` instead) and outlet properties need brackets: `this['UI-Calendar-MonthOutlet']`.
- `Alert.js` (injected module, runs once per page) and `Alert_controller.js` (Stimulus, `connect()` per element) are different things; never both for one behaviour.

**Tooling**

- Diagnose with `php bin/console debug:sdc [name]` first (template, assets, controller, routes, ⚠ problems); then the profiler's *UX SDC* panel. Not `debug:config stimulus`, not `sdc_metadata.php`.
- Prod uses a build-time metadata cache: a new CSS file needs `cache:clear`. "Works in dev, not in prod" is a stale cache until proven otherwise.
- `make:sdc-component` warns *not meant to be run in non-interactive mode* under `--no-interaction` — MakerBundle noise, ignore it. It does not validate the name: never a PHP keyword or reserved type (`List`, `Class`, `Default`, `Switch`, `String`, `Object`, `Null`…).
- Application code uses only the public API: the attributes, `Stimulus` trait + `ComponentNamespaceInterface`, `NonceProviderInterface`, the `ux_sdc` config, `%ux_sdc.ux_components_dir%`, `render_component_assets()`, `X-SDC-Assets` v1, the route import, `debug:sdc` / `make:sdc-component`. Everything else in `src/` is `@internal`. Component icons are experimental.

## Creating a component

```bash
php bin/console make:sdc-component UI:Alert --stimulus          # UI/Alert/{Alert.php,Alert.html.twig,Alert.css,Alert_controller.js}
php bin/console make:sdc-component Page:Homepage --action       # + HomepageAction.php (#[Route('/homepage')]) + HomepageAction.html.twig
php bin/console make:sdc-component Page:Homepage:Hero           # a section private to Homepage
```

By hand, the same four files:

```php
// src_component/UI/Alert/Alert.php
namespace App\Component\UI\Alert;

use Tito10047\UX\Sdc\Attribute\AsSdcComponent;

#[AsSdcComponent]
final class Alert
{
    public string $type = 'info';
    public string $message = '';
}
```

```twig
{# src_component/UI/Alert/Alert.html.twig #}
<div {{ attributes.defaults({ class: 'alert alert-' ~ type }).defaults(stimulus_controller(controller)) }}>
    {{ message }}
    <button type="button" data-action="click->{{ controller }}#close">&times;</button>
</div>
```

```css
/* src_component/UI/Alert/Alert.css */
.alert { padding: .75rem 1rem; border-radius: .25rem; }
```

```js
// src_component/UI/Alert/Alert_controller.js
import { Controller } from '@hotwired/stimulus';

/* stimulusFetch: 'lazy' */
export default class extends Controller {
    close() { this.element.remove(); }
}
```

Render it anywhere: `<twig:UI:Alert:Alert type="success" message="Saved." />`. The page gets `<link rel="stylesheet" href="/assets/UI/Alert/Alert-….css" data-turbo-track="dynamic">` and a `Link: …; rel="preload"; as="style"` header; a page without an Alert gets neither.

## Quick reference

```
#[AsSdcComponent(name:, template:, css:, js:)]   register; infers template, CSS, JS from the file location
#[AsLiveComponent]                               reactive; SDC discovery still applies — never stack with the above
#[Asset(path, type:, priority:, attributes:)]    repeatable; css|js|font|image; higher priority renders earlier
{{ controller }}                                  Stimulus controller name of the current component
{{ ...stimulus_target(controller, 'x') }}         target on a nested <twig:…>
{{ render_component_assets() }}                   placeholder in <head>, after importmap()
<body {{ stimulus_controller(sdc_loader_controller) }}>   loader for Live / Turbo fragments
<twig:ux:icon name="arrow" />                    in a component template: its own arrow.svg, else the global icon
sdc:ui:alert:arrow                                the same icon from any template
ux:sdc:icons:import UI/Alert mdi:home            import Iconify icons into the component directory
make:sdc-component UI:Alert [--stimulus] [--action] [--route-path=/x] [--layout=t.html.twig]
debug:sdc [name] [--format=json] [--strict]       what each component gets and what is wrong
ux_sdc.metadata_cache: auto|true|false           build-time cache (prod) vs on-render discovery (debug)
```

## When to read which reference

Each file is self-contained, has a table of contents and ends with a symptom table.

- **Installing, configuring, `ux_sdc.yaml`, CSP nonces, what the bundle prepends, `metadata_cache`** → [references/setup.md](references/setup.md)
- **Creating or moving a component, choosing the attribute, naming, templates, anonymous components, where components may live, project structure, migrating classic components** → [references/components.md](references/components.md)
- **Declaring or debugging CSS/JS/fonts/images, `#[Asset]`, ES modules and imports, cascade layers, design tokens, vendor libraries** → [references/assets.md](references/assets.md)
- **Anything with `_controller.js`: `{{ controller }}`, targets and actions on nested components, value callbacks, outlets, controller paths** → [references/stimulus.md](references/stimulus.md)
- **Unstyled component after a Live re-render, in a Turbo Frame/Stream or after a Drive visit; the `X-SDC-Assets` header; deferred components** → [references/live-and-turbo.md](references/live-and-turbo.md)
- **Before running `make:sdc-component`; generated page 404s or blank; maker warnings; names PHP rejects** → [references/maker.md](references/maker.md)
- **An SVG icon in the component directory, `sdc:` names, `ux:sdc:icons:import`** → [references/icons.md](references/icons.md)
- **`debug:sdc`, profiler panel, log messages, dev-vs-prod divergence, testing, the symptom table across all areas** → [references/diagnostics.md](references/diagnostics.md)
- **Only if `composer show tito10047/ux-sdc` is below 1.0, or when upgrading** → [references/upgrade-from-0.4.md](references/upgrade-from-0.4.md)

## See also

- **twig-component** — props, slots, hooks, anonymous components; `#[AsSdcComponent]` inherits all of it.
- **live-component** — `LiveProp`, `LiveAction`, `data-model`; SDC only changes where files live and how assets arrive.
- **stimulus** — controller anatomy; SDC decides the *name*, the controller is ordinary Stimulus.
- **ux-icons** — `ux_icon()`, icon sets, aliases; SDC adds the component-directory lookup and `sdc:` names.
