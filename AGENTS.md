# UX SDC

This project uses [`tito10047/ux-sdc`](https://github.com/tito10047/ux-sdc) — Single Directory Components for Symfony UX. The `ux-sdc` agent skill is installed; load it before touching component directories, asset injection, or SDC configuration.

## Conventions

- One directory per component, holding `<Name>.php`, `<Name>.html.twig`, `<Name>.css` and optionally `<Name>_controller.js`
- Three top-level buckets: `UI/` (generic), `Layout/` (page furniture), `Page/` (one directory per route)
- **A component lives inside the component that owns it.** A section used only by `Homepage` goes in `Page/Homepage/Hero/`, not in a shared bucket; promote it to `Page/`, `UI/` or `Layout/` only when a second page needs it
- A page's Symfony controller is co-located: `Page/Homepage/HomepageAction.php` + `HomepageAction.html.twig`, generated with `make:sdc-component Page:Homepage --action`
- Generate nested sections with the same command: `make:sdc-component Page:Homepage:Hero`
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
- Component controller names keep their capitals (`UI--Calendar--Month`), which Stimulus does not expect: `xxxValueChanged()` never fires for a value in the markup (read `this.xValue` instead), and **outlet** properties collapse `--` to `-` and need bracket access: `this['UI-Calendar-MonthOutlet']`, `this['hasUI-Calendar-MonthOutlet']`
- `<Name>.js` is injected as a `<script type="module">` (1.0+; put `render_component_assets()` after `importmap()`); `<Name>_controller.js` is a lazily loaded Stimulus controller — never both for the same behaviour
- LiveComponents (and, 1.0+, Turbo Frames/Streams) need `<body {{ stimulus_controller(sdc_loader_controller) }}>` or their CSS never arrives after an AJAX re-render; it reads the JSON `X-SDC-Assets` header (`X-SDC-Assets-CSS`/`-JS` before 1.0)
- Component templates are kept out of `public/assets/` by the bundle from 1.0 (`ux_sdc.exclude_templates_from_asset_map`); before 1.0, exclude `*/src_component/*.html.twig` in `framework.asset_mapper.excluded_patterns`
- `--action` routes need an import: `config/routes/ux_sdc.yaml` with `resource: .` and `type: ux_sdc` (any Symfony version), or `resource: routing.controllers` in `config/routes.yaml` (Symfony 7.4+); without either the page 404s
- Adding a CSS file in prod requires `cache:clear` — with `ux_sdc.metadata_cache` on (`auto` = whenever `kernel.debug` is off, not by env name) metadata is resolved at container build time
- Debug a component with `php bin/console debug:sdc [name]` (1.0+): template, assets, controller and what keeps them from loading — not by reading `sdc_metadata.php`
- Debug one request with the web profiler's *UX SDC* panel (1.0+, debug): rendered components, the assets the response got and how, and that request's problems
- Anonymous components (template only) get the `.css`/`.js` named after the template from 1.0, and only inside `ux_components_dir`: `src_component/Notice/Notice.html.twig` is `<twig:Notice:Notice>`. No `{{ controller }}` for them; before 1.0 no assets at all
- `#[Asset]` without a `path` is a no-op; it does not enable auto-discovery
- Use high `priority` for resets and design tokens; everything defaults to `0`
- Application code uses only the public API (1.0+): the attributes, the `Stimulus` trait and `ComponentNamespaceInterface`, `NonceProviderInterface`, the `ux_sdc` config and `%ux_sdc.ux_components_dir%` (not the deprecated `%app.ui_components.dir%`). Registries, resolvers and listeners are `@internal` — inspect with `debug:sdc --format=json`, test through responses
