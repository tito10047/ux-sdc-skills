# ux-sdc 0.4 and Upgrading to 1.0

Read this only when `composer show tito10047/ux-sdc` reports a version below 1.0, or when upgrading. Everything else in this skill describes 1.0; the bundle's own `UPGRADE.md` has the full list.

## Contents

- Behaviour that differs in 0.4
- Breaking changes when upgrading
- Things to delete after upgrading

## Behaviour that differs in 0.4

| Area | 0.4 | 1.0 |
|---|---|---|
| `{{ controller }}` | only with `use Stimulus;` **and** `implements ComponentNamespaceInterface` on the class (the trait alone throws); `_` kept in the name (`UI--Date_Picker--Date_Picker`) | set for every class in `component_namespace`; `_` → `-` |
| Namespace injection into `Action` controllers | only with `symfony/ux-live-component` installed | always |
| Stimulus controller paths | `stimulus.controller_paths` **prepended**, which dropped StimulusBundle's `assets/controllers` default: your own controllers stopped loading unless you listed `%kernel.project_dir%/assets/controllers` in `config/packages/stimulus.yaml` | appended; nothing to configure |
| Templates in `public/assets/` | you had to add `'*/src_component/*.html.twig'` to `framework.asset_mapper.excluded_patterns` | excluded by the bundle |
| Component scripts | classic `<script src>`; `import` failed | ES modules |
| Live re-render assets | `X-SDC-Assets-CSS` / `X-SDC-Assets-JS`, comma-separated paths, Live only, exact `Accept` match; scripts inserted classic, no attributes, no nonce | one JSON `X-SDC-Assets` header, also Turbo Frames/Streams and partials |
| Turbo Frames / Streams | unsupported: a component first appearing in a frame arrived unstyled | header + loader |
| Loader controller | attached by hand on `<body>` | attached by the bundle to every page with the placeholder (`stimulus.attach_loader`); a manual attach is kept |
| Sass next to a component | compile `Alert.scss` to `Alert.css` yourself | `Alert.scss` loaded through sass-bundle 0.10+ |
| `#[Asset(component:)]`, `AssetRegistry::isolate()`, `_`-prefixed partials, `--css-layer`, reserved-word check in the maker | absent | present |
| `#[Asset]` types | anything but `.css` became a `<script>` (a `.woff2` too); other `type` values dropped silently | `css`/`js`/`font`/`image`, validated |
| Metadata pipeline | by environment name: only `dev` resolved on render, everything else used the cache | `metadata_cache: auto` = `!kernel.debug` |
| Co-located file naming | by bare file name; a file outside the asset map got a broken `<link>` (404, no message); a namespaced Twig path produced a wrong template name | by Twig name / AssetMapper logical path; a file without one is left out and reported |
| Explicit `template:` | silently replaced by a co-located `.html.twig` | explicit wins |
| Anonymous components | no assets at all ([#3](https://github.com/tito10047/ux-sdc/issues/3)); only `anonymous_template_directory` searched | assets next to the template; found in `ux_components_dir` by path |
| Missing `ux_components_dir` | every page failed: *The "…/src_component" directory does not exist* → create it | left out until it exists |
| Missing `sdc_metadata.php` | treated as "no metadata", silently | error logged on every request |
| Maker | non-final class; with `--stimulus` the trait + interface; `@layer components { .snake_case {} }`; HTML comment in the template; `console.log` in the controller; `--action` always `/en`, route `app.<name>`, `layout.html.twig`/`content` unconditionally; assumed `App\Component` without `component_namespace`; `--stimulus` generated a template that failed without StimulusBundle | see [maker.md](maker.md) |
| `debug:sdc`, profiler panel, `ux_sdc` log channel, `type: ux_sdc` route import, `routing.enabled`, `csp_nonce_provider`, `exclude_templates_from_asset_map`, component icons | absent | present |
| Routes of `--action` controllers | import the directory by path: `resource: {path: ../src_component/, namespace: App\Component}, type: attribute` | `type: ux_sdc` |
| Public API | undefined | defined; everything else `@internal` |
| `SdcMetadataRegistry` | `getMetadata(string $class): array\|string\|null`, template under `<FQCN>_template`; `test` env always had the cache | `getAssets()`, `getTemplate()`, `getComponentMetadata()`, `getAnonymousComponentMetadata()`; internal |
| Parameter | `app.ui_components.dir` (before 0.4 also a service of that name, which broke `lint:container`) | `ux_sdc.ux_components_dir`; the old one deprecated, removed in 2.0 |

Debugging on 0.4 without `debug:sdc`: `debug:twig-component` for the name, `debug:asset-map | grep Alert` for the CSS, and `cat var/cache/prod/sdc_metadata.php` (`[FQCN => [asset, …], 'FQCN_template' => 'name']`) for what the compiler pass recorded.

## Breaking changes when upgrading

1. **Scripts are modules.** Move `render_component_assets()` after `{{ importmap() }}`. A script that used globals or `document.write` needs fixing or `attributes: ['type' => false]`.
2. **One `X-SDC-Assets` header.** Code reading `X-SDC-Assets-CSS` / `-JS` must parse `{"v":1,"assets":[{type,href,attributes}]}`.
3. **Asset types validated.** `#[Asset]` of a font or an extension-less URL needs `type:`; a font previously loaded as `<script>` now preloads.
4. **Metadata pipeline by debug flag.** An environment that is not `dev` but runs with debug on now resolves on render; a `test` kernel loses the cache unless `metadata_cache: true`.
5. **`data-turbo-track="dynamic"` on stylesheets.** Turbo 8 removes component stylesheets the next page does not render; opt an asset out with `'data-turbo-track' => false` if it must persist.
6. **Co-located files named by where they are served from.** A component outside `ux_components_dir` whose CSS "worked" with a 404 now gets no tag and a warning — move it or use `#[Asset]`.
7. **`_` → `-` in controller names.** A hand-written `data-controller="UI--Date_Picker--Date_Picker"` must become `UI--Date-Picker--Date-Picker` (through `{{ controller }}` it already is).
8. **`Stimulus::getController()` throws** on a class outside `component_namespace`.
9. **Internal classes `final`**, `SdcMetadataRegistry` / `ComponentMetadataResolver` API and the cache format changed.
10. **Maker** stops on inconsistent configuration and on `--stimulus` without StimulusBundle; nothing to do for pages already generated.

## Things to delete after upgrading

- `config/packages/stimulus.yaml` that only lists `%kernel.project_dir%/assets/controllers`.
- The `'*/src_component/*.html.twig'` entry in `framework.asset_mapper.excluded_patterns`.
- `use Stimulus;` + `implements ComponentNamespaceInterface` on components that only needed `{{ controller }}` (keep them where `getController()` is called in PHP).
- `@layer components { … }` wrappers in generated component CSS, unless the whole application is layered (see [assets.md](assets.md#component-css-and-cascade-layers)).
- Any `%app.ui_components.dir%` → `%ux_sdc.ux_components_dir%`.
- A directory import of `src_component/` in `config/routes.yaml` once `config/routes/ux_sdc.yaml` exists (harmless to keep).
