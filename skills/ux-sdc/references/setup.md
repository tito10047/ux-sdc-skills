# Setup and Configuration

Read this when installing the bundle, when `config/packages/ux_sdc.yaml` needs a change, or when a page fails right after installation.

## Contents

- Requirements
- Installation with the Flex recipe
- Installation without the recipe
- Configuration reference
- `metadata_cache`
- What the bundle configures in other bundles
- Parameters
- CSP nonces
- Removing the bundle
- Setup problems

## Requirements

| | |
|---|---|
| PHP | 8.1+ |
| Symfony | 6.4, 7.x, 8.x, with TwigBundle and AssetMapper (Webpack Encore is not supported) |
| `symfony/ux-twig-component` | ^2.20 \| ^3.0 (keep both ranges when touching the bundle's `composer.json`) |
| Optional | `symfony/stimulus-bundle` (component controllers, loader), `symfony/ux-live-component`, `symfony/maker-bundle` (`make:sdc-component`), `symfonycasts/sass-bundle` ^0.10 (`Alert.scss`), `symfony/ux-icons` ^2.36.1 \| ^3.0 (component icons) |

## Installation with the Flex recipe

```bash
composer require tito10047/ux-sdc
```

The recipe (proposed to `symfony/recipes-contrib`; needs `extra.symfony.allow-contrib: true`) registers the bundle, creates `config/packages/ux_sdc.yaml` (`src_component/` ↔ `App\Component`), `config/routes/ux_sdc.yaml` (`type: ux_sdc` route import) and `src_component/`, adds `{{ render_component_assets() }}` after `{{ importmap('app') }}` in `templates/base.html.twig`, and enables the loader controller in `assets/controllers.json`.

One step stays manual, and the recipe prints it: the Composer PSR-4 entry (step 2 below) and `composer dump-autoload`. The loader controller is attached to `<body>` by the bundle itself (see [live-and-turbo.md](live-and-turbo.md#the-loader-controller)).

Before adding anything to an existing project, check `symfony.lock` for `tito10047/ux-sdc`, `config/packages/ux_sdc.yaml` and the `render_component_assets()` line in `base.html.twig`. A second placeholder is harmless (assets go to the first one) but noise.

## Installation without the recipe

1. **Bundle**: `Tito10047\UX\Sdc\SdcBundle::class => ['all' => true]` in `config/bundles.php`.
2. **PSR-4 mapping** in `composer.json`, then `composer dump-autoload`:

   ```json
   { "autoload": { "psr-4": { "App\\": "src/", "App\\Component\\": "src_component/" } } }
   ```

3. **Same pair in the bundle config**:

   ```yaml
   # config/packages/ux_sdc.yaml
   ux_sdc:
       ux_components_dir: '%kernel.project_dir%/src_component'
       component_namespace: 'App\Component'
   ```

   With `component_namespace` set, every class in the directory is an autowired, autoconfigured service. The directory may not exist yet; the bundle leaves it out of Twig and AssetMapper until it does, and a debug container picks it up when it appears (prod: `cache:clear`).

4. **Placeholder in `<head>`, after the import map** (component scripts are ES modules; an import map after a module script is ignored by browsers that do not merge import maps):

   ```twig
   {% block importmap %}{{ importmap('app') }}{% endblock %}
   {{ render_component_assets() }}
   ```

   A child template that overrides `{% block javascripts %}` must keep it with `{{ parent() }}`.

5. **Route import** for the `#[Route]` controllers next to components (`--action` pages):

   ```yaml
   # config/routes/ux_sdc.yaml
   ux_sdc:
       resource: .
       type: ux_sdc
   ```

   On Symfony 7.4+ a `config/routes.yaml` with `resource: routing.controllers` loads them too; having both registers each route once.

Nothing else: Twig paths, AssetMapper paths (templates excluded), Stimulus controller paths, the loader on `<body>` and, with sass-bundle, the Sass root are added by the bundle. Check with `php bin/console debug:sdc`, which reports a missing `component_namespace` under *Setup*.

## Configuration reference

`php bin/console config:dump-reference ux_sdc` prints the same with full descriptions.

```yaml
ux_sdc:
    ux_components_dir: '%kernel.project_dir%/src_component'
    # PSR-4 namespace of ux_components_dir. Null registers no services, prepends no
    # twig_component defaults and sets no {{ controller }}.
    component_namespace: null
    # Find <ShortClassName>.css / .js / .html.twig next to the class (and the .css/.js
    # named after an anonymous component's template). #[Asset] works either way.
    auto_discovery: true
    # true: resolve metadata at container build into %kernel.cache_dir%/sdc_metadata.php
    # false: resolve on render; auto: false when kernel.debug, true otherwise. Not an env var.
    metadata_cache: auto
    # Keep *.twig of ux_components_dir out of the asset map (asset-map:compile).
    exclude_templates_from_asset_map: true
    stimulus:
        enabled: true          # add ux_components_dir to the Stimulus controller paths; false also works
        attach_loader: true    # put the loader controller on <body> of every page with the placeholder (needs StimulusBundle)
    routing:
        enabled: true          # the `ux_sdc` route import and routing.controllers (7.4+); false also works
    sass:
        enabled: true          # with symfonycasts/sass-bundle 0.10+: compile and load Alert.scss; false also works
    maker:
        css_layer: null        # e.g. 'components': make:sdc-component wraps the generated CSS in @layer; --css-layer overrides
    icons:                     # experimental; effective only with symfony/ux-icons >= 2.36.1 enabled
        enabled: true
        subdir: ''             # 'icons' → <Component>/icons/<name>.svg
        fallback_to_global: true
    # Marker render_component_assets() prints; must not occur in a page otherwise.
    placeholder: '<!-- __UX_TWIG_COMPONENT_ASSETS__ -->'
    # Service ID of a Csp\NonceProviderInterface; null = tags without nonce.
    csp_nonce_provider: null
```

## `metadata_cache`

`auto` follows `kernel.debug`, not the environment name: `dev` resolves on render, `prod` uses the build-time cache, a `staging` with `APP_DEBUG=1` resolves on render, a `test` kernel with debug on has no cache.

| | `false` (debug) | `true` (no debug) |
|---|---|---|
| Discovery | on render, cached per class for the PHP process | at container build, into `sdc_metadata.php` |
| New or removed CSS/JS/Twig file | next request (long-running worker: after restart) | `cache:clear` |
| Filesystem I/O per request | yes | none |

The option selects services at build time, so it cannot come from an environment variable. Both settings render identical pages. See [diagnostics.md](diagnostics.md) for the stale-cache and missing-file failures.

## What the bundle configures in other bundles

Prepended while `ux_components_dir` exists (`twig_component` part only with `component_namespace`):

```yaml
twig:
    paths:
        '<ux_components_dir>': ~             # templates addressed as UI/Alert/Alert.html.twig
        '<ux_components_dir>/': component    # also @component/...
framework:
    asset_mapper:
        paths:
            - '<ux_components_dir>'          # CSS/JS addressed as UI/Alert/Alert.css
            - '<bundle>/assets/controllers': '@tito10047/ux-sdc'
        excluded_patterns:
            - '<ux_components_dir>/*.twig'          # unless exclude_templates_from_asset_map: false
            - '<ux_components_dir>/{*/,}_*.scss'    # Sass partials, with sass-bundle
symfonycasts_sass:                                   # with sass-bundle 0.10+, unless the directory is listed already
    root_sass: ['%kernel.project_dir%/assets/styles/app.scss', '<ux_components_dir>/**/*.scss']
twig_component:
    defaults:
        'App\Component\': { template_directory: '' }
```

Do not declare the same namespace again under your own `twig_component.defaults`: your value fights the prepended one.

`stimulus.controller_paths` is **appended** by a compiler pass to what StimulusBundle resolved from your config (so its `assets/controllers` default survives), not prepended. `debug:config stimulus` therefore never shows the component directory; use `debug:sdc` to see whether a component controller is registered.

Nothing is prepended for routing: a bundle cannot add routes; the `type: ux_sdc` import or `routing.controllers` loads them.

## Parameters

| Parameter | Use |
|---|---|
| `%ux_sdc.ux_components_dir%` | public API; point your own services at the component directory |
| `%app.ui_components.dir%` | same value, **deprecated** (removed in 2.0) |

Every other parameter and every service in `src/` is `@internal`.

## CSP nonces

```yaml
ux_sdc:
    csp_nonce_provider: Tito10047\UX\Sdc\Csp\NelmioNonceProvider   # NelmioSecurityBundle with its csp feature on
```

Any service implementing `Tito10047\UX\Sdc\Csp\NonceProviderInterface` (`getScriptNonce(): ?string`, `getStyleNonce(): ?string`) works; it is asked on `kernel.response` at most once per tag kind, only for tags actually injected. A provider that keeps the nonce in a property must reset it between requests. Opt-in on purpose: a nonce in `script-src` makes browsers ignore `'unsafe-inline'`. Pass the same nonce to `{{ importmap('app', {nonce: csp_nonce('script')}) }}`. Fragments get no nonce in the header; the loader copies the page's.

## Removing the bundle

`composer remove tito10047/ux-sdc` reverts the recipe only. Before removing, take out a hand-attached `{{ stimulus_controller(sdc_loader_controller) }}` (else *Variable "sdc_loader_controller" does not exist*), a hand-added `render_component_assets()`, and move the components out of `ux_components_dir` or turn them into plain Twig components. Then delete `config/packages/ux_sdc.yaml`, `config/routes/ux_sdc.yaml` and the `@tito10047/ux-sdc` entry of `assets/controllers.json` if left behind.

## Setup problems

| Symptom | Cause → fix |
|---|---|
| No component is found by Twig | `component_namespace` null, or PSR-4 mismatch between `composer.json` and `ux_components_dir` → make them one pair, `composer dump-autoload` |
| `{{ controller }}` undefined everywhere, `debug:sdc` ⚠ under *Setup* | `component_namespace` null (only anonymous components work) |
| Components render with the wrong template | two Twig paths overlap, or your `twig_component.defaults` redeclares the namespace |
| New `src_component/` not seen in prod | directory created after the container was built → `cache:clear` |
| `make:sdc-component` stops with a settings hint | `component_namespace` not set, not autoloaded, or mapped elsewhere than `ux_components_dir` |
| Anything after a config change | `php bin/console lint:container` — the cheapest coherence check |
