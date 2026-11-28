# UX SDC API Reference

Namespace: `Tito10047\UX\Sdc`. Package: `tito10047/ux-sdc`.

## Public API (1.0+)

From 1.0 the bundle follows semver for this, and only this (bundle README, *Backward compatibility*):

- **Configuration:** the `ux_sdc` options, defaults and accepted values; the parameter `ux_sdc.ux_components_dir`.
- **PHP:** `Attribute\AsSdcComponent`, `Attribute\Asset` (+ `CSS`, `JS`, `FONT`, `IMAGE`), the `Twig\Stimulus` trait, `Twig\ComponentNamespaceInterface`, `Csp\NonceProviderInterface`, `Csp\NelmioNonceProvider` (as a value of `csp_nonce_provider`), `SdcBundle` + `SdcBundle::STIMULUS_CONTROLLER`.
- **Twig:** `render_component_assets()`, the `sdc_loader_controller` global, the `controller` variable and its naming rule, component and co-located file naming.
- **HTTP:** the `X-SDC-Assets` header, format `v: 1`, and the loader controller that reads it.
- **Routing / logging / console:** the `type: ux_sdc` route import; the `ux_sdc` log channel; names, arguments and options of `debug:sdc` and `make:sdc-component`, plus the exit codes and JSON structure of `debug:sdc`.

Not covered, and free to change in a minor release: the experimental [component icons](#component-icons-10-experimental) (the `icons` options, the `sdc:` icon names, `ux:sdc:icons:import`), the code `make:sdc-component` generates, the text output of `debug:sdc`, the wording of log messages, service IDs, other parameters and the metadata cache format.

Everything else in `src/` is `@internal` — every service in [Services](#services) below included. It is documented here to explain behaviour and to read stack traces; do not inject, call, extend or construct it in application code (it may change in a minor release). Declare assets with `#[Asset]`, inspect components with `debug:sdc --format=json`, test through responses.


---

## AsSdcComponent Attribute

`Tito10047\UX\Sdc\Attribute\AsSdcComponent` extends `Symfony\UX\TwigComponent\Attribute\AsTwigComponent`, so the service is tagged `twig.component` through the normal UX autoconfiguration and every TwigComponent feature applies.

```php
use Tito10047\UX\Sdc\Attribute\AsSdcComponent;

#[AsSdcComponent(
    name: null,                   // defaults to FQCN minus component_namespace, "\" -> ":"
    template: null,               // defaults to <ShortClassName>.html.twig next to the class; when set, it wins (since 1.0)
    exposePublicProps: true,      // inherited from AsTwigComponent
    attributesVar: 'attributes',  // inherited from AsTwigComponent
    css: null,                    // AssetMapper logical path, registered with type "css"
    js: null,                     // AssetMapper logical path, registered with type "js"
)]
class Alert {}
```

`TARGET_CLASS`, not repeatable. `css` / `js` are added *in addition to* anything auto-discovery finds.

### Exactly one component attribute per class

A component carries **one** of `#[AsSdcComponent]`, `#[AsTwigComponent]` or `#[AsLiveComponent]` — never two.

`#[AsSdcComponent]` alone is enough to register the component. You do **not** add `#[AsTwigComponent]` next to it: Symfony's `AttributeAutoconfigurationPass::findConfigurators()` walks up the attribute's own class hierarchy, so a subclass of `AsTwigComponent` reuses the parent's autoconfigurator and the service is tagged `twig.component`:

```php
if (class_exists($attributeName) && $parent = get_parent_class($attributeName)) {
    return $configurators[$attributeName] = $this->findConfigurators($configurators, $parent);
}
```

`#[AsLiveComponent]` alone is likewise enough — it also extends `AsTwigComponent`, so it is tagged `twig.component` too, and SDC template mapping and asset auto-discovery apply to it without any SDC-specific attribute.

Verified by dumping the `twig.component`-tagged services of a booted kernel:

```
SdcComponent            attrs=[AsSdcComponent]         twig.component=YES
LiveComponentWithAsset  attrs=[AsLiveComponent,Asset]  twig.component=YES
```

Stacking `#[AsLiveComponent]` with `#[AsSdcComponent]` **breaks the container**, because each one registers the class as a component (`#[AsTwigComponent]` next to `#[AsSdcComponent]` is merely redundant on Symfony 8.1 — still, never stack):

```php
#[AsSdcComponent]   // ❌
#[AsLiveComponent]
class Stacked {}
```

```
LogicException: Failed creating the "...\Stacked" component with the automatic
name "Stacked": another component already has this name.
```

So: pick the attribute by what the component needs to *be*.

| Need | Attribute |
|---|---|
| Static component, explicit `css:` / `js:` paths | `#[AsSdcComponent(css: ..., js: ...)]` |
| Static component, co-located files only | `#[AsSdcComponent]` or plain `#[AsTwigComponent]` |
| Reactive component | `#[AsLiveComponent]` — plus `#[Asset]` for any non-co-located asset |

`#[Asset]` is the one attribute that composes freely: it is repeatable and carries no component registration, so it can sit alongside any of the three.

---

## Asset Attribute

`Tito10047\UX\Sdc\Attribute\Asset` — `TARGET_CLASS`, `IS_REPEATABLE`.

```php
use Tito10047\UX\Sdc\Attribute\Asset;

#[Asset(
    path: null,        // AssetMapper logical path; REQUIRED in practice (see below)
    type: null,        // 'css' | 'js' | 'font' | 'image' (Asset::CSS …); from the extension when null
    priority: 0,       // higher renders earlier
    attributes: [],    // extra HTML attributes on the <link> / <script> tag
)]
```

`type` (1.0+) is validated in the constructor: an unknown type, an empty path, or no `type` with a path whose extension is not one of `.css`, `.js`/`.mjs`, `.woff2`/`.woff`/`.ttf`/`.otf`, `.avif`/`.webp`/`.png`/`.jpg`/`.jpeg`/`.gif`/`.svg` throws `InvalidArgumentException`, which the resolver re-throws naming the component — the container build fails (or the render, with `metadata_cache: false`). The properties are read-only; `$type` is the type the asset loads as. `font` and `image` are preload-only: `<link rel="preload" as="font|image" type="<MIME of the extension>">` (+ `crossorigin` for a font, which browsers fetch in CORS mode) and the same `Link` header; never in `X-SDC-Assets`. Before 1.0 a path without `type` that was not `.css` became a script, and other types were dropped silently.

`attributes` follow the Twig component convention — `true` renders a bare attribute, `false`/`null` leave it out — and override what the bundle sets itself. From 1.0 that is `type="module"` on every script and, with `csp_nonce_provider`, `nonce` on every tag: `'type' => false` makes a classic script, `'type' => 'text/javascript'` is kept as it is, `'nonce' => false` drops the nonce.

```php
#[Asset(path: 'vendor/flatpickr.css', priority: 20)]
#[Asset(path: 'vendor/flatpickr.js', priority: 20)]
#[Asset(path: 'print.css', type: 'css', attributes: ['media' => 'print'])]
#[Asset(path: 'analytics.js', attributes: ['defer' => 'defer', 'async' => 'async'])]
#[Asset(path: 'DatePicker/Inter.woff2')]                         // preloaded font (1.0+)
class DatePicker {}
```

**`#[Asset]` without a `path` is a no-op.** `ComponentMetadataResolver::collectExplicitAssets()` skips any `Asset` whose `path` is null. Auto-discovery does not need the attribute and is not triggered by it — a bare `#[Asset]` on a component simply does nothing.

Attribute values are escaped with `htmlspecialchars(..., ENT_QUOTES)` and rendered as `name="value"`.

---

## `{{ controller }}`, Stimulus Trait & ComponentNamespaceInterface

From 1.0 both render listeners set `controller` in the variables of `PreRenderEvent` for every non-anonymous component whose class starts with `component_namespace` — no trait, no interface. The name comes from the internal `Tito10047\UX\Sdc\Service\StimulusControllerNameResolver`. Not set when:

- `component_namespace` is null, or the class is outside it;
- the component exposes `controller` itself: a public property (with `exposePublicProps`, the default) or an `#[ExposeInTemplate]` property/method named `controller` — the `Stimulus` trait is one.

Anything else already in the variables is overwritten: an embedded component (`<twig:X>…</twig:X>`) receives the context of the template around it, so the `controller` found there belongs to the parent component or the page.

```php
namespace Tito10047\UX\Sdc\Twig;

interface ComponentNamespaceInterface
{
    public function setComponentNamespace(string $namespace): void;
    public function getController(): string;
}
```

`Tito10047\UX\Sdc\Twig\Stimulus` implements both methods and exposes the result to Twig:

```php
#[ExposeInTemplate('controller')]
public function getController(): string
```

Derivation (variable and trait alike): the class name with the `component_namespace` prefix removed, `\` → `--`, `_` → `-`, case kept — what StimulusBundle's `ControllersMapGenerator` registers for the `<Class>_controller.js` next to the class (relative path, `_controller.js` dropped, `/` → `--`, `_` → `-`). The trait uses the class that declares `use Stimulus` (`self::class`), so a subclass shares its parent's name; the variable uses the rendered class.

| `component_namespace` | Class | `{{ controller }}` |
|---|---|---|
| `App\Component\` | `App\Component\UI\Alert\Alert` | `UI--Alert--Alert` |
| `App\Component\` | `App\Component\Search` | `Search` |
| `App\Component\` | `App\Component\UI\Date_Picker\Date_Picker` | `UI--Date-Picker--Date-Picker` (before 1.0: `UI--Date_Picker--Date_Picker`) |

For the trait both pieces are required: the trait gives the methods, the interface is what `ComponentRenderListener` / `DevComponentRenderListener` check with `instanceof` before calling `setComponentNamespace()`. Trait alone → `LogicException: Component namespace is not set`. From 1.0 `getController()` on a class outside the namespace throws too (before: the whole class name with `--`).

Also honoured on controllers: the render listeners subscribe to `kernel.controller` and inject the namespace into any controller implementing the interface. Before 1.0 only with `symfony/ux-live-component` installed (the tag was added only when `AsLiveComponent` existed).

---

## Twig

### render_component_assets()

```twig
<head>
    {{ render_component_assets() }}
</head>
```

Emits the configured placeholder string (`is_safe: html`). It renders *nothing useful on its own* — `AssetResponseListener` substitutes the real tags on `kernel.response`. Consequences: the call must land in the final HTML of the **main** request, and anything that post-processes or caches the body before `kernel.response` will see the raw marker.

### sdc_loader_controller

A Twig global holding `SdcBundle::STIMULUS_CONTROLLER` = `tito10047--ux-sdc--sdc-loader`.

```twig
<body {{ stimulus_controller(sdc_loader_controller) }}>
```

---

## Services

All `@internal` from 1.0 (see [Public API](#public-api-10)).

| Service | Role |
|---|---|
| `Tito10047\UX\Sdc\Service\AssetRegistry` | Per-request collection of assets to inject |
| `Tito10047\UX\Sdc\Service\ComponentMetadataResolver` | Resolves CSS/JS/Twig for a class (build time, or on render with `metadata_cache: false`) |
| `Tito10047\UX\Sdc\Runtime\SdcMetadataRegistry` | Lazy reader of the generated cache file (empty with `metadata_cache: false`) |
| `Tito10047\UX\Sdc\EventListener\ComponentRenderListener` | Render listener with `metadata_cache: true` (default without debug) |
| `Tito10047\UX\Sdc\EventListener\DevComponentRenderListener` | Render listener with `metadata_cache: false` (default with debug) |
| `Tito10047\UX\Sdc\EventListener\AssetResponseListener` | Injects tags / sets Live headers |
| `Tito10047\UX\Sdc\Twig\AssetExtension` | `render_component_assets()`, `sdc_loader_controller` |
| `Tito10047\UX\Sdc\Twig\ComponentDirectoryTemplateFinder` | 1.0+, `@internal`: decorates `ux.twig_component.component_template_finder` so that anonymous components are found in `ux_components_dir` too (`Notice/Notice.html.twig` = `Notice:Notice`); a template next to a PHP file of its name (`HomepageAction.html.twig` + `HomepageAction.php`) belongs to that class and is not found |

### AssetRegistry

```php
public function addAsset(string $path, string $type, int $priority = 0, array $attributes = []): void;

/** @return array<int, array{path: string, type: string, priority: int, attributes: array}> */
public function getSortedAssets(): array;   // descending priority

public function clear(): void;
```

Internal (1.0+): declare assets with `#[Asset]` / `#[AsSdcComponent]` instead of calling `addAsset()`. Deduplication key is `path|type` plus a serialisation of `attributes` when non-empty. Re-adding the same asset with a higher priority raises the stored priority; nothing else is merged. The same path with *different* attributes is two entries and renders twice.

### SdcMetadataRegistry

```php
/** @return list<array{path: string, type: string, priority: int, attributes: array, source: string}> */
public function getAssets(string $class): array;   // [] when none

public function getTemplate(string $class): ?string; // Twig name of the co-located template

public function getComponentMetadata(string $class): ComponentMetadata; // all of it, problems included

// 1.0+: an anonymous component, by its template as Twig Components names it
// (ComponentMetadata::getTemplate() of TwigComponent, e.g. 'Notice/Notice.html.twig')
public function getAnonymousComponentMetadata(string $template): ComponentMetadata; // template always null
```

Backed by `%kernel.cache_dir%/sdc_metadata.php`, shaped `['components' => [FQCN => ['assets' => [...], 'template' => ?string, 'problems' => [...]]], 'anonymous' => [template => ['assets' => [...], 'problems' => [...]]]]`; `source` of an asset is `discovered`, `#[Asset]` or `#[AsSdcComponent]`. Use `bin/console debug:sdc` to read it rather than the file. Unknown classes and templates, and everything with `metadata_cache: false` (the default in debug), give `[]` / `null` / an empty `ComponentMetadata`. With the cache on and the file missing it logs an error (see [gotchas](gotchas.md#sdc_metadataphp-missing-at-runtime)) instead of failing.

Internal and `final` (1.0+): `debug:sdc --format=json` is the supported way to read the same data. Since 1.0. Before 1.0 there was a single `getMetadata(string $componentFccn): array|string|null`, with the template under a `<FQCN>_template` key, and nothing for anonymous components.

### ComponentMetadataResolver

```php
public function resolve(string $class): ComponentMetadata; // readonly $assets, ?string $template, $problems

// 1.0+, anonymous components: the .css/.js named after the template, next to it
public function resolveAnonymous(string $template): ComponentMetadata;

// 1.0+: the real path a Twig name stands for, looked up like Twig's FilesystemLoader (null when none)
public function locateTemplate(string $template): ?string;
```

Since 1.0 (before: `resolveMetadata($class, $componentName, &$allMetadata)`). Results are cached per class (and per anonymous template) for the life of the process. The template gets its Twig name (relative to its Twig path, `@ns/`-prefixed for a namespaced one; the main namespace wins), CSS/JS their AssetMapper logical path (relative to their AssetMapper path, namespace-prefixed). A co-located template outside every Twig path, or CSS/JS outside every AssetMapper path, is left out and recorded in `ComponentMetadata::$problems` (PSR-3 message + context, `getProblemMessages()` interpolated) — what `debug:sdc` shows — and, in debug, logged as a warning. For a component registered with an explicit template, `template` is `null` and the co-located one is not looked up.

Constructor (wired by the bundle; `AssetComponentCompilerPass` fills the roots in):

```php
new ComponentMetadataResolver(
    array $twigRoots,        // like twig.paths: list of dirs, or dir => namespace (null = main)
    array $assetRoots,       // like framework.asset_mapper.paths: list of dirs, or dir => namespace ('' = none)
    bool $autoDiscoveryEnabled,
    ?LoggerInterface $logger = null,
    bool $debug = false,
    array $classesWithExplicitTemplate = [], // FQCNs whose twig.component tag names a template
);
```

### Logging

The bundle logs through the optional `logger` service, on the `ux_sdc` channel with MonologBundle. Messages use PSR-3 placeholders (`{component}`, `{file}`, `{path}`, …) and say what to change. In debug: a file next to a class outside every Twig/AssetMapper path, a page without the placeholder, and (1.0+) a component asset path the asset map does not know — URLs (`https://…`, `//…`, `/…`, `data:`) are linked as they are on purpose and not reported. See the [debugging checklist](gotchas.md#debugging-checklist).

### debug:sdc

`php bin/console debug:sdc [name] [--format=txt|json] [--strict]` (1.0+) — every component, anonymous ones included (`class: null`, template origin `anonymous`, no routes, no `controller`), with its template (origin `co-located`, `explicit`, `method`, `default`, `anonymous`), assets (logical path, public path, type — `font`/`image` in a *Preload* column, 1.0+ — source), `{{ controller }}` name and whether StimulusBundle maps it, routes of controllers in the class's namespace, and `problems`. `name` matches a component name or class exactly, else as a case-insensitive substring; a single match prints a detail table. Exit code 0 like other `debug:*` commands; `--strict` returns 1 when any problem is found. The list of anonymous components is made when the container is built: one added since is listed after a rebuild (it renders with its assets before that with `metadata_cache: false`). Props and hooks: `debug:twig-component`.

### Web profiler panel

*UX SDC* panel and toolbar item (1.0+), registered only when `kernel.debug` is on and the FrameworkBundle profiler is enabled (`framework.profiler`; WebProfilerBundle renders it). Per request: rendered components (name, class or anonymous, template, render count) with the assets each asked for and their `source`; the assets of the response with public path and how they were emitted — `<link rel="stylesheet">`, `<script type="module">`, `<script>`, `<link rel="preload">` (with or without `Link: preload`), an `X-SDC-Assets` entry (`css`/`module`/`script`), or not at all (not HTML, streamed, sub-request — a sub-request's components are listed in the main request's profile); which components asked for each asset; problems: page without the placeholder, import map after the modules, asset not in the asset map, asset of a type the bundle does not load, `X-SDC-Assets` over 2 KB, the component's metadata `problems`, a component with assets rendered after the response got them (streamed body). Collector id `ux_sdc`, template `@Sdc/data_collector/ux_sdc.html.twig`. Outside the profiler there is no collector and nothing is recorded. In a test: `$client->enableProfiler()` (or `framework.profiler.collect: true`), then `$client->getProfile()->getCollector('ux_sdc')`.

---

## Events & Lifecycle

| Phase | Hook | What happens |
|---|---|---|
| Container build (always) | `AssetComponentCompilerPass` | Collects the Twig paths (from Twig's filesystem loader), the AssetMapper paths (from its repository), both with namespaces, and the components registered with an explicit template, and hands them to the runtime `ComponentMetadataResolver` |
| Container build (always, 1.0+) | `AssetComponentCompilerPass` | Lists the anonymous component templates (`anonymous_template_directory` of each main Twig path, `components/` of each namespaced one, all of `ux_components_dir`), minus the templates of component classes, for `debug:sdc`. Runs after TwigComponentPass (priority -8) |
| Container build (`metadata_cache` true) | `AssetComponentCompilerPass` | Scans `twig.component`-tagged services and the anonymous templates, resolves metadata, dumps `sdc_metadata.php`; files it has to leave out go to the container compiler log |
| Container build (`metadata_cache` false) | `AssetComponentCompilerPass` | Deletes a leftover `sdc_metadata.php` and returns |
| Container build (1.0+, with ux-icons ≥ 2.36.1 enabled) | `ComponentIconsCompilerPass` | Keeps the icon services only when UXIconsBundle is enabled; hands the configured `ux_icons.aliases` to the node visitor (an alias keeps its name); on ux-icons 3 tags the component icon finder for the cache warmer; drops `ux:sdc:icons:import` without the Iconify service |
| Twig compile (1.0+, icons on) | `ComponentIconNodeVisitor` | In a template under `ux_components_dir`, rewrites the constant first argument of `ux_icon()` and the constant `name` of `component('ux:icon', {…})` (`<twig:ux:icon>`) to `sdc:<dir>:<icon>` |
| `kernel.controller` | both render listeners | Inject namespace into `ComponentNamespaceInterface` controllers |
| `PostMountEvent` | both render listeners | Inject namespace into the component; prod also registers assets |
| `PreRenderEvent` | both render listeners | Override the template with the co-located one (never an explicit `template:`); register assets; set `controller` (1.0+) |
| `PreRenderEvent`, anonymous component (1.0+) | both render listeners | Register the assets next to the template (`$metadata->getTemplate()`); no template change, no `controller` |
| `kernel.response` (priority 64) | `AssetResponseListener` | Replace placeholder + add `Link` preload headers (stylesheets and classic scripts; never module scripts, 1.0+; fonts and images as `<link rel="preload">` + header, 1.0+), or, for fragments (Live, Turbo Frame/Stream, HTML without the placeholder), set `X-SDC-Assets` (1.0+; before: `X-SDC-Assets-CSS`/`-JS` for Live only). Asks the `csp_nonce_provider` for the nonces of the tags it injects; in debug, warns when the page's `<script type="importmap">` comes after the placeholder (1.0+) |

Before 1.0, both listeners skipped anonymous components (no assets).

---

## Fragment Response Header (`X-SDC-Assets`, 1.0+)

`AssetResponseListener` decides per main HTML response (Content-Type containing `html`; without one, the mime type of the request format):

| Response | Assets |
|---|---|
| Live re-render: request `Accept` lists `application/vnd.live-component+html` (also among other types), or the response has that Content-Type | header |
| Turbo Frame: request has `Turbo-Frame` | header — even a whole page with the placeholder (Turbo drops its `<head>`); the content is left alone |
| Turbo Stream: response `text/vnd.turbo-stream.html`, or request format `turbo_stream` (ux-turbo registers it; `framework.request.formats` otherwise) | header |
| anything else with the placeholder (page, Turbo Drive visit, form submission answered with a page) | tags |
| anything else without the placeholder (htmx partial, `fetch()`) | header (+ the debug *no placeholder* warning when the content has `</head>`) |

Sub-requests, non-HTML, streamed responses and an empty registry get neither. The nonce provider is never asked for the header.

```
X-SDC-Assets: {"v":1,"assets":[{"type":"css","href":"/assets/Search-a1b2c3.css","attributes":{"data-turbo-track":"dynamic"}},{"type":"module","href":"/assets/Search-d4e5f6.js"},{"type":"script","href":"https://cdn.example.com/x.js","attributes":{"type":"text/javascript","defer":true}}]}
```

- `v`: format version (`AssetResponseListener::HEADER_VERSION`, `1`); the loader ignores (with `console.warn`) any other.
- `type`: `css` | `module` | `script`; `href`: public path or URL. Entries are in full-page tag order, de-duplicated by type + href.
- `attributes` (omitted when empty): exactly the full-page tag's attributes after `rel`/`href`/`src` and a module's `type="module"`, in render order; string or `true` (bare). Nonce omitted — the client uses the page's — unless the asset sets its own (`"nonce":"…"`) or `false`.
- `json_encode` with `JSON_UNESCAPED_SLASHES | JSON_INVALID_UTF8_SUBSTITUTE`: non-ASCII as `\u` escapes, so the value is ASCII.
- In debug a value over 2 KB logs a warning: nginx + PHP-FPM answers 502 *upstream sent too big header* past `fastcgi_buffer_size` (4k/8k default, all headers together).

The loader controller (`assets/controllers/sdc_loader_controller.js`, exposed to AssetMapper as `@tito10047/ux-sdc/sdc_loader_controller.js`) listens for `live:connect` / `live:disconnect` and `turbo:before-fetch-response` on `document` (capture phase), registers one `render:started` hook per Live component (removed again on `live:disconnect` and when the loader disconnects), and for each response with the header appends any missing element to `<head>`. Existence is tested by resolving `href` with `new URL(href, document.baseURI)` and comparing it exactly with the `href` / `src` of every `link[rel~="stylesheet"]` / `script[src]` in the document. Elements are built with `setAttribute` in the server's order (`rel`, `href`, nonce, attributes / `src`, `type`, nonce, attributes) so Turbo Drive, which compares `<head>` elements by `outerHTML`, sees them as the server's tags. Scripts get `async = false` (unless `async` is an attribute), so they run in header order. The nonce is the page's: the `nonce` property of the first `script[nonce]` (scripts; falling back to Turbo's `<meta name="csp-nonce">`) or `link[nonce], style[nonce]` (stylesheets). No dependency on `@symfony/ux-live-component` or `@hotwired/turbo`; with Flex it is enabled in `assets/controllers.json` on install.

Before 1.0: Live requests only (exact `Accept` match), comma-separated `X-SDC-Assets-CSS` / `X-SDC-Assets-JS` with paths only; every script inserted as classic, no nonce, no other attribute.

---

## Maker

```bash
php bin/console make:sdc-component [name] [--stimulus] [--action] [--route-path=PATH] [--layout=TEMPLATE]
```

`name` accepts `:` or `/` as a separator (`UI:Alert`, `UI/Alert`); each segment is turned into a class name. Generated under `<ux_components_dir>/<SubPath>/<Name>/`:

| File | Always | Notes |
|---|---|---|
| `<Name>.php` | yes | `#[AsSdcComponent] final class <Name> {}` (1.0+; before: non-final, and with `--stimulus` also `implements ComponentNamespaceInterface` + `use Stimulus`) |
| `<Name>.html.twig` | yes | `<div {{ attributes.defaults({class: 'kebab-case'}) }}>` with a Twig comment inside; `.defaults(stimulus_controller(controller))` appended with `--stimulus` (1.0+; before: `snake_case` class and an HTML comment that reached every page) |
| `<Name>.css` | yes | `.kebab-case { }`, **unlayered** (1.0+; before: `@layer components { .snake_case {} }`, which lost to every unlayered rule of `app.css`) |
| `<Name>_controller.js` | `--stimulus` | `/* stimulusFetch: 'lazy' */`, empty `connect()`, a comment saying that `…ValueChanged()` callbacks do not fire for the capitalised name (1.0+; before: `console.log` in `connect()`) |
| `<Name>Action.php` | `--action` | invokable `AbstractController` with a `#[Route]` |
| `<Name>Action.html.twig` | `--action` | extends the application's layout, renders the component |

Interactive mode asks about Stimulus (default yes) and Action (default no). Non-interactive mode generates neither unless the flag is given. `--route-path` and `--layout` imply `--action`. `--stimulus` without StimulusBundle stops the command (the template would call `stimulus_controller()`); without the option, the question is not asked and a note says why.

**`--no-interaction` prints a warning you can ignore.** `MakerCommand::initialize()` of MakerBundle (1.68 checked) prints `[WARNING] "make:sdc-component" is not meant to be run in non-interactive mode.` for every maker run without a terminal. It is not from this bundle, nothing is skipped, and the files are generated as the flags say. Scripts and agents should expect it on stderr and go on.

**Each `name` segment is passed through `Str::asClassName()` and not validated further.** The last one is the class name: a PHP keyword or reserved type name (`List`, `Class`, `Default`, `Switch`, `Match`, `Fn`, `Array`, `Static`, `String`, `Int`, `Object`, `Null`, `Mixed`, `Self`, …) is written as `final class List` and the generated file fails to parse or compile. The maker does not refuse it (MakerBundle's `Validator::validateClassName()` would, but `generateClass()` is called directly) — choose another name; the list is in [gotchas](gotchas.md#component-name-is-a-php-reserved-word).

Requires `symfony/maker-bundle` and `component_namespace`. The maker stops before writing anything when `component_namespace` is null, not autoloaded by Composer, or mapped by Composer's PSR-4 to another directory than `ux_components_dir` — the message names the setting to fix.

### Nesting

Every segment before the last becomes a directory and a namespace level, to any depth:

| Command | Directory | Class | Tag |
|---|---|---|---|
| `make:sdc-component Alert` | `<dir>/Alert/` | `App\Component\Alert\Alert` | `<twig:Alert:Alert />` |
| `make:sdc-component UI:Button` | `<dir>/UI/Button/` | `App\Component\UI\Button\Button` | `<twig:UI:Button:Button />` |
| `make:sdc-component Page:Homepage:Hero` | `<dir>/Page/Homepage/Hero/` | `App\Component\Page\Homepage\Hero\Hero` | `<twig:Page:Homepage:Hero:Hero />` |

This is what makes page-local component nesting practical — generate a page's private sections directly into the page's own directory.

### --action

Adds two files that turn the component into a routed page:

```php
// <dir>/Page/Homepage/HomepageAction.php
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
{# <dir>/Page/Homepage/HomepageAction.html.twig #}
{% extends 'base.html.twig' %}

{% block body %}
    <twig:Page:Homepage:Homepage />
{% endblock %}
```

Details that matter:

- Route path: the component name, each segment kebab-cased, without a leading `Page` (`Page:Blog:BlogPost` → `/blog/blog-post`, `Admin:Dashboard` → `/admin/dashboard`). Route name as `make:controller` derives it (`app_blog_blog_post`). `--route-path=/` overrides the path.
- Layout: `layout.html.twig` if Twig finds one, else `base.html.twig`; block `content` if that template has it (also inherited), else `body`. On a Flex skeleton: `base.html.twig` / `body`, as above. `--layout=admin.html.twig` overrides. No template or neither block → the maker stops.
- The `render()` argument is `<SubPath>/<Name>/<Name>Action.html.twig`, resolvable because `ux_components_dir` is registered as an unnamed Twig path.
- The rendered tag is the component's full name including every path segment, so the wrapper and the component always agree.
- The class name is `<Name>Action`, so it is not itself a component — it carries no `AsTwigComponent` attribute and never appears in the SDC metadata.
- The route is loaded by the bundle's route import (`config/routes/ux_sdc.yaml`: `resource: .`, `type: ux_sdc`) or, on Symfony 7.4+, by `resource: routing.controllers`. See the routing gotcha.

---

## Component Icons (1.0+, experimental)

Off unless `symfony/ux-icons` ≥ 2.36.1 (the release with `IconFactory`) is installed **and** UXIconsBundle is enabled; `ux_sdc.icons.enabled: false` turns it off. Everything in `Tito10047\UX\Sdc\Icons\*` is `@internal`; the public surface — the `sdc:` names, the rewrite, the command and the options — is experimental (may change in a minor release).

### Resolution

In a template whose file is under `ux_components_dir`, a **constant** icon name without a prefix is rewritten at compile time to the component's full name; everything else is left as written:

| Written in `UI/Alert/Alert.html.twig` | Compiled to | Renders |
|---|---|---|
| `ux_icon('arrow')`, `<twig:ux:icon name="arrow" />` | `sdc:ui:alert:arrow` | `UI/Alert/arrow.svg`; else (with `fallback_to_global`) the global `arrow`; else `IconNotFoundException` |
| `ux_icon('mdi:home')` | unchanged | the global icon |
| an alias from `ux_icons.aliases` | unchanged | the alias (aliases are resolved before any registry) |
| `ux_icon(iconName)` (variable) | unchanged | the global icon — pass the full name in the variable if the component's is wanted |
| `ux_icon('sdc:form:text-input:eye')` | unchanged | `Form/TextInput/eye.svg` from anywhere |

The rewrite follows the file the name is *written* in: an icon inside a block passed to another component still belongs to the template that wrote it. Templates outside `ux_components_dir` (`templates/`, bundles) are never rewritten. A `subdir` moves the lookup to `<Component>/<subdir>/<icon>.svg`.

### Full names

`sdc:` + the directory path relative to `ux_components_dir`, each segment kebab-cased (`FormInput` → `form-input`, `HTMLEditor` → `html-editor`; `_`, ` ` and `.` become `-`), joined with `:`, + the icon name. Icon names and segments must match `[a-z0-9]+(-[a-z0-9]+)*` — a directory that cannot be expressed that way gets no component icons. The registry maps the kebab-cased segments back to the real directory names by scanning the tree once per process. The `sdc` prefix is reserved: do not configure an icon set of that name. It sits in the ux-icons registry chain at priority 20, before the local (10) and Iconify (-10) registries, so a `sdc:` name never reaches them.

### `ux:sdc:icons:import`

```bash
php bin/console ux:sdc:icons:import <component> <prefix:name>... [--as=NAME] [--force|-f]
```

- `component`: a directory relative to `ux_components_dir` (`UI/Alert`), an absolute directory inside it, or a component name (`UI:Alert:Alert`, resolved through the component factory to the class's directory; a component outside `ux_components_dir` is refused).
- `names`: Iconify names (`mdi:home`); an unknown set or icon is reported and the exit code is failure, the rest is still imported.
- `--as`: the file name to save under; only with a single icon; must match the icon-name rule.
- `--force`: overwrite an existing `<name>.svg`; otherwise it is skipped with a note.
- Writes `<component dir>[/<subdir>]/<name>.svg` and prints both the bare usage (`<twig:ux:icon name="arrow" />`) and the full name for other templates. Needs ux-icons' Iconify service (the command is removed when it is absent). `ux:icons:import` is unchanged and still writes to `ux_icons.icon_dir`.

### Cache

Component icons go through ux-icons' icon cache like any other. On ux-icons 3 the bundle tags a finder for `cache:warmup` / `ux:icons:warm-cache`; on 2.x an icon is cached on first render. Because the rewrite is part of the compiled template, enabling the feature (or changing `subdir`) on an application with compiled templates needs a `cache:clear`.

---

## Configuration Reference

Full descriptions: `php bin/console config:dump-reference ux_sdc`, or the bundle's `docs/configuration.md`.

```yaml
ux_sdc:
    ux_components_dir: '%kernel.project_dir%/src_component'   # scalar
    component_namespace: null                                  # scalar, nullable
    auto_discovery: true                                       # boolean
    metadata_cache: auto                                       # 'auto' | true | false (1.0+), no env vars
    exclude_templates_from_asset_map: true                     # boolean (1.0+)
    stimulus:
        enabled: true                                          # canBeDisabled()
    routing:
        enabled: true                                          # canBeDisabled() (1.0+): the `ux_sdc` route import, and routing.controllers on 7.4+
    icons:                                                     # experimental (1.0+); effective only with symfony/ux-icons >= 2.36.1 enabled
        enabled: true                                          # canBeDisabled()
        subdir: ''                                             # folder inside the component, e.g. 'icons'
        fallback_to_global: true                               # bare name the component lacks → ux_icons.icon_dir
    placeholder: '<!-- __UX_TWIG_COMPONENT_ASSETS__ -->'       # scalar, not empty
    csp_nonce_provider: null                                   # service ID of a Csp\NonceProviderInterface (1.0+)
```

### CSP nonces (1.0+)

```php
namespace Tito10047\UX\Sdc\Csp;

interface NonceProviderInterface
{
    public function getScriptNonce(): ?string; // asked only when the response gets a <script>
    public function getStyleNonce(): ?string;  // asked only when it gets a <link rel="stylesheet">
}
```

Called on `kernel.response` of the main request (priority 64), at most once per kind. Return the nonce this response's `Content-Security-Policy` allows, or `null` for none; a provider storing it in a property must reset it between requests. `Tito10047\UX\Sdc\Csp\NelmioNonceProvider` is registered when NelmioSecurityBundle is enabled and wraps `nelmio_security.csp_listener` (`getNonce('script'|'style')`), which needs Nelmio's `csp` feature; Nelmio adds the nonce to its header at priority 0, after the bundle asked. Not automatic: a nonce in `script-src` disables `'unsafe-inline'`.

### Parameters set by the extension

Only `ux_sdc.ux_components_dir` is public API; the others are internal.

| Parameter | Value |
|---|---|
| `ux_sdc.ux_components_dir` | as configured |
| `ux_sdc.component_namespace` | normalised with a single trailing `\`, or `null` |
| `ux_sdc.auto_discovery` | as configured |
| `ux_sdc.routing.enabled` | as configured (1.0+) |
| `app.ui_components.dir` | the same value; **deprecated** since 1.0 (reading it triggers a deprecation), removed in 2.0 — use `ux_sdc.ux_components_dir` |

### Configuration prepended into other bundles

`SdcExtension::prepend()` contributes the following; the `<ux_components_dir>` entries only while that directory exists, the `twig_component` part only with `component_namespace` set:

```yaml
twig:
    paths:
        '<ux_components_dir>': ~            # unnamed path
        '<ux_components_dir>/': component   # @component namespace

framework:
    asset_mapper:
        paths:
            - '<ux_components_dir>'
            - '<bundle>/assets/controllers': '@tito10047/ux-sdc'
        excluded_patterns:                  # unless exclude_templates_from_asset_map: false
            - '<realpath of ux_components_dir>/*.twig'

twig_component:
    defaults:
        'App\Component\':
            template_directory: ''
```

A directory that does not exist yet (right after install, before the first component) is left out of Twig and AssetMapper, both of which throw on a missing path — before 1.0 that broke every page. The container tracks its existence (a `FileExistenceResource`, as TwigBundle does for `templates/`), so a debug container is rebuilt as soon as it is created; a prod container built without it needs `cache:clear`. The classes in it are registered on that rebuild too.

A consequence of prepending rather than appending: do not redeclare the same namespace under your own `twig_component.defaults`; your own value would fight the prepended one.

`stimulus.controller_paths` is **not** prepended. With `stimulus.enabled` (default) and StimulusBundle on AssetMapper, a compiler pass appends `<ux_components_dir>` to the paths StimulusBundle resolved from your config — its `%kernel.project_dir%/assets/controllers` default included — unless you already list it, and skips it while the directory does not exist. `debug:config stimulus` therefore shows only your own paths. Before 1.0 the key was prepended, which dropped that default; see [gotchas](gotchas.md#component-controllers-and-assetscontrollers).

---

## Testing

Assert on what the browser gets — the same in both metadata pipelines:

```php
$client->request('GET', '/');
$this->assertSelectorExists('head link[rel="stylesheet"][href*="/Alert/Alert-"]');
$this->assertStringContainsString('rel="preload"; as="style"', (string) $client->getResponse()->headers->get('Link'));
```

Or on `debug:sdc --format=json` (public API), e.g. in a CI step or with `CommandTester`:

```php
$tester = new CommandTester((new Application(self::$kernel))->find('debug:sdc'));
$tester->execute(['name' => 'UI:Alert:Alert', '--format' => 'json']);
$component = json_decode($tester->getDisplay(), true)['components'][0];
$this->assertSame('UI/Alert/Alert.css', $component['assets'][0]['path']);
$this->assertSame([], $component['problems']);
```

`SdcMetadataRegistry` is still a public service, but `@internal` from 1.0 — reading it in a test ties the test to the cache format. If you do, boot with `ux_sdc.metadata_cache: true`: with `auto`, a `test` kernel with debug on (Symfony's default) resolves metadata on render and the registry is empty. Before 1.0 the `test` environment always had the cache.

For Live components, assert on headers rather than HTML:

```php
$response = $testComponent->response();
$assets = json_decode($response->headers->get('X-SDC-Assets'), true)['assets']; // 1.0+
$this->assertSame('css', $assets[0]['type']);
```

---

## Requirements

| | |
|---|---|
| PHP | >= 8.1 |
| Symfony | 6.4 / 7.x / 8.x |
| `symfony/ux-twig-component` | ^2.13 \| ^3.0 |
| Required | `symfony/asset`, `symfony/asset-mapper`, `symfony/framework-bundle`, `symfony/web-link` |
| Optional | `symfony/ux-live-component`, `symfony/stimulus-bundle`, `symfony/maker-bundle`, `symfony/ux-icons` ^2.36.1 \| ^3.0 (component icons) |

The bundle deliberately supports both Symfony UX 2 and 3; keep that range open when touching its `composer.json`.
