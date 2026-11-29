# Diagnostics: `debug:sdc`, Profiler, Logs, Dev vs Prod, Testing

Read this when something does not load and the cause is not obvious, when prod behaves differently from dev, or when writing tests for component assets.

## Contents

- Start with `debug:sdc`
- Web profiler panel
- Log messages
- Dev vs prod divergence
- Testing
- Internal services (for stack traces only)
- Checklist and symptom table

## Start with `debug:sdc`

```bash
php bin/console debug:sdc                   # every component: template, CSS, JS, preloads, Stimulus controller, ⚠ problems
php bin/console debug:sdc Alert             # name or class, exact or substring; one match → detail (public paths, sources, routes)
php bin/console debug:sdc --format=json     # for scripts and tests
php bin/console debug:sdc --strict          # exit 1 on any problem, for CI (new checks may appear in minor releases)
APP_ENV=prod php bin/console debug:sdc      # what the build-time cache holds — a stale cache shows here
```

It reads the metadata the pages use, lists anonymous components `(anonymous)` and bundle components, reports a missing `component_namespace` under *Setup* (no class registered, no `{{ controller }}`, no routes; fails `--strict`), and flags: a co-located file outside every Twig/AssetMapper path, an asset path the asset map does not know, a missing template, a template using `{{ controller }}` with no such registered controller, an `Alert.scss` nothing compiles, a `.css` shadowed by a `.scss`, an `#[Asset(component:)]` naming no component. Props and hooks: `debug:twig-component`. Stimulus wiring: **this command**, not `debug:config stimulus` (which never lists the component directory).

JSON: top-level `metadata_cache` and `setup {component_namespace, ux_components_dir, problems}`; per component: `name`, `class` (null when anonymous), `template {name, origin: co-located|explicit|method|default|anonymous|renderer, found}`, `assets[] {path, public_path, type, source: discovered|#[Asset]|#[AsSdcComponent]|#[Asset(component)], priority, attributes, mapped}`, `stimulus_controller {name, set_by_component, used, registered}`, `routes[] {name, path}`, `problems[]`.

## Web profiler panel

*UX SDC* panel (debug + profiler enabled): components the request rendered with their assets and sources; how the response got each asset (tags, `Link` preload, preload tag, `X-SDC-Assets` entry, or nothing and why — not HTML, streamed, sub-request); the request's problems (no placeholder, import map after the modules, asset not in the asset map, header over 2 KB, files left out, assets registered after the response). The toolbar turns yellow on a problem. In a test: `$client->enableProfiler()`, then `$client->getProfile()->getCollector('ux_sdc')`.

## Log messages

Channel `ux_sdc` with Monolog, through the application `logger`. Every message says what to change.

| Level | When |
|---|---|
| warning, debug only | co-located file outside every Twig/AssetMapper path (at build time with the cache on: `var/cache/<env>/*Compiler.log`, profiler › Logs › Container) |
| warning, debug only | HTML page with `</head>` and component assets but no placeholder |
| warning, debug only | asset path not in the asset map (URLs excepted) |
| warning, debug only | import map after `render_component_assets()` |
| warning, debug only | `X-SDC-Assets` longer than 2 KB |
| **error, always** | `metadata_cache` on but `sdc_metadata.php` missing — pages render without component CSS/JS |

```bash
grep -E 'outside every (Twig|AssetMapper) path|placeholder|not in the asset map|metadata cache|import map' var/log/dev.log
```

## Dev vs prod divergence

**Stale cache.** With `metadata_cache` on (default without debug) discovery happened at container build. A CSS file added and deployed without `cache:clear` ships nothing. Every "works in dev, not in prod" asset report starts here; `APP_ENV=prod bin/console debug:sdc <Component>` shows the cached rows.

**`sdc_metadata.php` missing at runtime.** Cache warmed on a build machine and not shipped, or a different runtime cache dir (`APP_CACHE_DIR`, `getCacheDir()`): every component renders without assets and the error above is logged on every request. Run `cache:warmup` where the app runs, or ship the file.

**Registry empty without the cache.** With `metadata_cache: false` (debug, including a default `test` kernel) the metadata registry is empty by design; code or tests reading it need `ux_sdc.metadata_cache: true` in `config/packages/test/ux_sdc.yaml`. Prefer response assertions or `debug:sdc --format=json` — the registry is `@internal`.

**Per-process resolution.** With the cache off, metadata is resolved once per class per PHP process: under PHP-FPM that is one request; a long-running worker (FrankenPHP, RoadRunner) sees a new file after a restart.

## Testing

Assert on what the browser gets — identical in both pipelines:

```php
$client->request('GET', '/');
$this->assertSelectorExists('head link[rel="stylesheet"][href*="/UI/Alert/Alert-"]');
$this->assertStringContainsString('rel="preload"; as="style"', (string) $client->getResponse()->headers->get('Link'));
```

Or on `debug:sdc --format=json` through `CommandTester`:

```php
$tester = new CommandTester((new Application(self::$kernel))->find('debug:sdc'));
$tester->execute(['name' => 'UI:Alert:Alert', '--format' => 'json']);
$component = json_decode($tester->getDisplay(), true)['components'][0];
$this->assertSame('UI/Alert/Alert.css', $component['assets'][0]['path']);
$this->assertSame([], $component['problems']);
```

Live components: assert on the header, `json_decode($testComponent->response()->headers->get('X-SDC-Assets'), true)['assets']`.

## Internal services (for stack traces only)

All `@internal`; never inject or call them.

| Class | Role |
|---|---|
| `EventListener\ComponentRenderListener` / `DevComponentRenderListener` | render listener with the cache on / off (exactly one is registered); registers assets, swaps in the co-located template, sets `controller` |
| `EventListener\AssetResponseListener` | `kernel.response` (priority 64): tags, `Link` headers, or `X-SDC-Assets` |
| `Service\ComponentMetadataResolver`, `Runtime\SdcMetadataRegistry` | resolve metadata on render / read `sdc_metadata.php` |
| `CompilerPass\AssetComponentCompilerPass` | collects Twig/AssetMapper paths, dumps or deletes the cache |
| `Service\AssetRegistry` | per-request asset collection, deduplicated; only `isolate()` is public API |
| `Mailer\AssetIsolatingBodyRenderer` | wraps `TemplatedEmail` rendering in `isolate()` |
| `Twig\ComponentDirectoryTemplateFinder` | finds anonymous components in `ux_components_dir` |
| `Icons\*` | component icons |

## Checklist and symptom table

```bash
php bin/console debug:sdc [name] [--strict]            # 1. what each component gets and what is wrong
php bin/console debug:twig-component                   # 2. registered? under which name? props
php bin/console debug:asset-map | grep -i alert         # 3. CSS mapped? templates leaking?
php bin/console debug:router | grep -i homepage         # 4. --action route loaded?
php bin/console lint:container                          # 5. config coherent after a change?
curl -s http://localhost:8000/ | grep __UX_TWIG_COMPONENT_ASSETS__   # marker still in the output = listener skipped
```

| Symptom | First suspect → where |
|---|---|
| `another component already has this name` | two component attributes → [components.md](components.md) |
| Marker visible / no marker and no `<link>` | listener skipped / placeholder missing → [assets.md](assets.md) |
| Works in dev, not prod | stale `sdc_metadata.php` → `cache:clear` |
| Error log *metadata cache … does not exist* | cache not warmed where the app runs |
| `Variable "controller" does not exist`, `Component namespace is not set`, outlet `undefined`, `xxxValueChanged` silent | → [stimulus.md](stimulus.md) |
| *Expected attribute name when parsing the "<twig:…" syntax* | `{{ }}` in a nested component's attribute name → spread, [stimulus.md](stimulus.md) |
| CSS missing only after a Live update / in a frame; stylesheet gone after a Turbo visit; 502 too big header | → [live-and-turbo.md](live-and-turbo.md) |
| *Failed to resolve module specifier*, *Cannot use import statement*, *#[Asset] … is invalid*, CSS loads but never applies | → [assets.md](assets.md) |
| Maker warning, parse error in a generated class, page 404 or blank | → [maker.md](maker.md) |
| Global icon instead of the component's, `component icon … does not exist` | → [icons.md](icons.md) |
| Nothing found, wrong template, PSR-4 doubts, `debug:sdc` ⚠ *Setup*, `lint:container` | → [setup.md](setup.md) |
| `Alert.scss` not loaded, *run sass:build*, PDF/e-mail/cached fragment and assets | → [assets.md](assets.md) |
| Anything that only happens on ux-sdc 0.4 | → [upgrade-from-0.4.md](upgrade-from-0.4.md) |
