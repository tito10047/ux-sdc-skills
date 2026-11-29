# UX SDC

This project uses [`tito10047/ux-sdc`](https://github.com/tito10047/ux-sdc) — Single Directory Components for Symfony UX. The `ux-sdc` agent skill is installed; load it before touching component directories, asset injection, or SDC configuration.

## Conventions

- One directory per component, holding `<Name>.php`, `<Name>.html.twig`, `<Name>.css` (or `<Name>.scss` with `symfonycasts/sass-bundle` 0.10+, compiled by `sass:build`; it wins over a `.css` next to it) and optionally `<Name>_controller.js`. Files starting with `_` are partials (`_tokens.scss`, `_row.html.twig`), never assets or components
- Three top-level buckets: `UI/` (generic), `Layout/` (page furniture), `Page/` (one directory per route)
- **A component lives inside the component that owns it.** A section used only by `Homepage` goes in `Page/Homepage/Hero/`, not in a shared bucket; promote it to `Page/`, `UI/` or `Layout/` only when a second page needs it
- A page's Symfony controller is co-located: `Page/Homepage/HomepageAction.php` + `HomepageAction.html.twig`, generated with `make:sdc-component Page:Homepage --action`
- Generate nested sections with the same command: `make:sdc-component Page:Homepage:Hero`
- `--action` derives the route from the name (`Page:Homepage` → `/homepage`, `app_homepage`; leading `Page` dropped) and extends `layout.html.twig`/`content` if present, else `base.html.twig`/`body`; `--route-path` and `--layout` override
- The last name segment is the PHP class name; the maker refuses a PHP keyword or reserved type (`List`, `Class`, `Default`, `Switch`, `Match`, `String`, `Int`, `Object`, `Null`…) — choose `ItemList`, `StringField` up front
- With `--no-interaction` MakerBundle prints `"make:sdc-component" is not meant to be run in non-interactive mode` — harmless, the flags decide what is generated; ignore it
- Component CSS is unlayered by default (`.alert {}`, kebab-cased class); a layered rule loses to every unlayered one, so use `@layer` only when the whole application is layered — then set `ux_sdc.maker.css_layer: components` (or `--css-layer`) so the maker wraps generated CSS
- Pages fetch data and pass it down; sections stay dumb
- Auto-discovery matches the **exact short class name** — `Alert.css` is found, `alert.css` and `styles.css` are not
- `component_namespace` and `ux_components_dir` are one PSR-4 pair, and `composer.json` must declare the same mapping
- Component tags include every namespace level: `App\Component\Page\Homepage\Hero\Hero` → `<twig:Page:Homepage:Hero:Hero />`
- `#[AsSdcComponent]` extends `#[AsTwigComponent]` — props, slots and hooks behave exactly as in Symfony UX
- **Exactly one component attribute per class.** `#[AsSdcComponent]` needs no `#[AsTwigComponent]`, and `#[AsLiveComponent]` needs no `#[AsSdcComponent]`; `#[AsLiveComponent]` stacked with `#[AsSdcComponent]` fails the container with "another component already has this name", and `#[AsTwigComponent]` next to `#[AsSdcComponent]` is redundant. Use repeatable `#[Asset]` for extra assets on a Live component

## Key rules

- `{{ render_component_assets() }}` must be in `<head>` of the main layout, or no asset is ever injected
- From 1.0 the bundle adds `ux_components_dir` to the Stimulus controller paths next to `assets/controllers`; no `stimulus.yaml` needed. Before 1.0, declare `%kernel.project_dir%/assets/controllers` in `config/packages/stimulus.yaml` or your own controllers stop loading
- From 1.0 every component in `component_namespace` gets `{{ controller }}` — no trait, no interface. Before 1.0 it needs `use Stimulus;` **and** `implements ComponentNamespaceInterface`; the trait alone throws `LogicException` (still true from 1.0, for anyone who uses the trait for `getController()` in PHP)
- Build Stimulus attributes from `{{ controller }}`: `data-action="click->{{ controller }}#toggle"`, `data-{{ controller }}-target="content"`
- On a nested `<twig:…>`, an action is a plain attribute (`data-action="click->{{ controller }}#save"`) but a target needs the spread, because `{{ }}` is not allowed in an attribute name: `{{ ...stimulus_target(controller, 'submit') }}` or `{{ ...{('data-' ~ controller ~ '-target'): 'submit'} }}`; the child must render `{{ attributes }}` on its root
- Component controller names keep their capitals (`UI--Calendar--Month`), which Stimulus does not expect: `xxxValueChanged()` never fires for a value in the markup (read `this.xValue` instead), and **outlet** properties collapse `--` to `-` and need bracket access: `this['UI-Calendar-MonthOutlet']`, `this['hasUI-Calendar-MonthOutlet']`
- `<Name>.js` is injected as a `<script type="module">` (1.0+; put `render_component_assets()` after `importmap()`); `<Name>_controller.js` is a lazily loaded Stimulus controller — never both for the same behaviour
- LiveComponents and Turbo Frames/Streams get their CSS after an AJAX re-render through the JSON `X-SDC-Assets` header, applied by the loader controller the bundle attaches to `<body>` itself (`ux_sdc.stimulus.attach_loader`; it must be enabled in `assets/controllers.json`). Attach `{{ stimulus_controller(sdc_loader_controller) }}` by hand only with `attach_loader: false`. A component arriving over SSE/Mercure or from a cached fragment needs `#[Asset(component: Item::class)]` on a component of the page
- Rendering components into a PDF, export or stored string goes inside `AssetRegistry::isolate(fn () => ...)`, or their CSS lands on the page; `TemplatedEmail` is isolated automatically
- Component templates are kept out of `public/assets/` by the bundle from 1.0 (`ux_sdc.exclude_templates_from_asset_map`); before 1.0, exclude `*/src_component/*.html.twig` in `framework.asset_mapper.excluded_patterns`
- `--action` routes need an import: `config/routes/ux_sdc.yaml` with `resource: .` and `type: ux_sdc` (any Symfony version), or `resource: routing.controllers` in `config/routes.yaml` (Symfony 7.4+); without either the page 404s
- Adding a CSS file in prod requires `cache:clear` — with `ux_sdc.metadata_cache` on (`auto` = whenever `kernel.debug` is off, not by env name) metadata is resolved at container build time
- Debug a component with `php bin/console debug:sdc [name]` (1.0+): setup (missing `component_namespace`), template, assets, controller (and whether StimulusBundle registered it) and what keeps them from loading — not by reading `sdc_metadata.php`, and not with `debug:config stimulus`, which never lists the component directory
- Debug one request with the web profiler's *UX SDC* panel (1.0+, debug): rendered components, the assets the response got and how, and that request's problems
- Anonymous components (template only) get the `.css`/`.js` named after the template from 1.0, and only inside `ux_components_dir`: `src_component/Notice/Notice.html.twig` is `<twig:Notice:Notice>`. No `{{ controller }}` for them; before 1.0 no assets at all
- `#[Asset]` without a `path` is a no-op; it does not enable auto-discovery
- Component icons (1.0+, experimental, needs `symfony/ux-icons` 2.36.1+): an `arrow.svg` next to the class is what a constant bare `<twig:ux:icon name="arrow" />` / `ux_icon('arrow')` in that component's template renders, falling back to `assets/icons/`; elsewhere use the full name `sdc:ui:alert:arrow` (directory path kebab-cased). Import with `ux:sdc:icons:import UI/Alert mdi:home [--as=name] [--force]`; `cache:clear` after enabling; a variable icon name resolves globally; there is no `sdc_icon()` function
- Use high `priority` for resets and design tokens; everything defaults to `0`
- Application code uses only the public API (1.0+): the attributes, the `Stimulus` trait and `ComponentNamespaceInterface`, `NonceProviderInterface`, `AssetRegistry::isolate()`, the `ux_sdc` config and `%ux_sdc.ux_components_dir%` (not the deprecated `%app.ui_components.dir%`). Registries, resolvers and listeners are `@internal` — inspect with `debug:sdc --format=json`, test through responses
