# UX SDC Gotchas & Debugging

Common pitfalls and their fixes.

---

## Component Controller Names Keep Their Capitals

The headline gotcha. StimulusBundle names a controller after its path and keeps the case, so `UI/Calendar/Month_controller.js` is registered as `UI--Calendar--Month` — and `{{ controller }}` has to match it. Stimulus expects lowercase identifiers: the browser lowercases attribute names, while Stimulus compares some of them with names built from the identifier as it is. Verified with Stimulus 3.2.2 in Chromium:

| Works | Broken |
|-------|--------|
| targets (also added later), actions, action parameters (matched case-insensitively), classes | **`xxxValueChanged()` is never called** when the value attribute is in the markup — not on connect, not after `this.xValue = …`, not after a Live re-render changes the attribute. Without the attribute it runs once, for the default |
| reading and writing values (`this.countValue`, `this.countValue = 2`) | changing an outlet's selector attribute after the host connected is ignored |
| outlets present in the markup, including `xxxOutletConnected` | outlet properties are not valid JS identifiers (below) |

### Values: read, do not react

```js
// ❌ never runs for a server-rendered data-UI--Calendar--Month-count-value
countValueChanged(value) { this.render(value); }

// ✅ read when needed, call the reaction yourself after a change
connect() { this.render(this.countValue); }
next() { this.countValue++; this.render(this.countValue); }
```

### Outlets: brackets, one dash

Stimulus derives outlet property names with `namespaceCamelize(name)` = `camelize(name.replace(/--/g, '-'))`, and `camelize` only removes a dash before a **lowercase** letter or digit. `UI--Calendar--Month` therefore becomes `UI-Calendar-Month` — dashes kept:

| Kind | Property / method |
|------|-------------------|
| controller | `this['UI-Calendar-MonthOutlet']` |
| all controllers | `this['UI-Calendar-MonthOutlets']` |
| element(s) | `this['UI-Calendar-MonthOutletElement']`, `this['UI-Calendar-MonthOutletElements']` |
| existence | `this['hasUI-Calendar-MonthOutlet']` |
| callbacks | `['UI-Calendar-MonthOutletConnected'](outlet, element)`, `['UI-Calendar-MonthOutletDisconnected'](outlet, element)` |

```js
// ❌ these properties do not exist
if (this.hasUICalendarMonthOutlet) {
    this.uiCalendarMonthOutlet.refresh();
}
```

```js
// ✅ declare the registered name, read with brackets and ONE dash
export default class extends Controller {
    static outlets = ['UI--Calendar--Month'];

    next() {
        if (this['hasUI-Calendar-MonthOutlet']) {
            this['UI-Calendar-MonthOutlet'].refresh();
        }
    }

    ['UI-Calendar-MonthOutletConnected'](outlet, element) {}
}
```

The rule: **the `static outlets` entry and the HTML attribute keep `--`; the property name uses a single `-`.** The attribute side needs nothing special:

```twig
<div {{ stimulus_controller(controller, {}, {}, {'UI--Calendar--Month': '.calendar-month'}) }}>
```

A lowercase segment camelizes: `UI--alert` → `UIAlertOutlet`. That does not fix values — the identifier still has capitals.

### When you need full Stimulus semantics

`xxxValueChanged()` or re-targeted outlets need a lowercase identifier, and StimulusBundle only produces one from a lowercase path. Move that controller to `assets/controllers/ui/calendar/month_controller.js` (registered as `ui--calendar--month`; properties `uiCalendarMonthOutlet`, `hasUiCalendarMonthOutlet`) and name it in the template with `stimulus_controller('ui/calendar/month')` instead of `{{ controller }}`. Writing a lowercase `data-controller="ui-calendar-month"` for a co-located controller does **not** work — nothing is registered under that name.

There is no `ux_sdc` option to lowercase `{{ controller }}`: the registered name comes from StimulusBundle (file path, no hook), and renaming only one side points at a controller that does not exist.

---

## Two Component Attributes on One Class

Each of `#[AsSdcComponent]`, `#[AsTwigComponent]` and `#[AsLiveComponent]` registers the class as a component. Stacking `#[AsLiveComponent]` with `#[AsSdcComponent]` makes the container fail at build time (`#[AsSdcComponent]` with `#[AsTwigComponent]` is redundant; on Symfony 8.1 it registers once, but do not rely on it):

```php
#[AsSdcComponent]
#[AsLiveComponent]
class Search {}
```

```
LogicException: Failed creating the "App\...\Search" component with the automatic
name "Search": another component already has this name. To fix this, give the
component an explicit name.
```

The error text suggests naming the component, which would silence the message while still registering it twice — do not. Remove one attribute.

The temptation is understandable: `#[AsSdcComponent]` carries the `css:` / `js:` arguments and `#[AsLiveComponent]` does not, so stacking looks like the way to get both. It is not — use `#[Asset]`, which is repeatable, registers nothing, and composes with any component attribute:

```php
#[AsLiveComponent]                            // ✅
#[Asset(path: 'styles/search.css')]
class Search {}
```

Equally, **neither attribute needs a companion**:

- `#[AsSdcComponent]` does not need `#[AsTwigComponent]`. It extends it, and `AttributeAutoconfigurationPass::findConfigurators()` walks up the attribute's class hierarchy, so the parent's autoconfigurator tags the service `twig.component`.
- `#[AsLiveComponent]` does not need `#[AsSdcComponent]`. It also extends `AsTwigComponent`, and SDC template mapping plus asset auto-discovery are driven by the class's *file location*, not by which component attribute it carries.

---

## Assets Not Injected

### Missing render_component_assets()

```twig
{# ❌ No placeholder in the response -> AssetResponseListener finds nothing to replace #}
<head>
    <title>{{ title }}</title>
</head>

{# ✅ #}
<head>
    <title>{{ title }}</title>
    {{ render_component_assets() }}
</head>
```

The function only emits a marker string; the response listener does the real work. From 1.0, in debug, a full HTML page (one with `</head>`) that renders components with assets but has no marker logs a warning on the `ux_sdc` channel:

> The page "/shop" renders components with assets (UI/Alert/Alert.css, …), but has no "<!-- __UX_TWIG_COMPONENT_ASSETS__ -->" placeholder, so none of them is loaded. Call {{ render_component_assets() }} inside the <head> of the base layout.

Fragments without a `<head>` (htmx partials) and Live / Turbo Frame / Turbo Stream responses are not reported (from 1.0 they get the `X-SDC-Assets` header instead). Without debug nothing is logged. Confirm with `curl -s http://localhost:8000/ | grep __UX_TWIG_COMPONENT_ASSETS__` — if the marker is still in the output, the listener never ran; if neither the marker nor any `<link>` is there, the template never called the function.

### Component script breaks the import map

From 1.0 component scripts are `<script type="module">`. An import map has to come before every module script of the page; a browser that does not merge import maps ignores a later one, and then **every** bare import fails — the application's own `app.js` included (*Failed to resolve module specifier "@hotwired/stimulus"*).

```twig
{# ❌ component modules before the import map #}
{{ render_component_assets() }}
{% block importmap %}{{ importmap('app') }}{% endblock %}

{# ✅ #}
{% block importmap %}{{ importmap('app') }}{% endblock %}
{{ render_component_assets() }}
```

In debug the bundle logs *injects component scripts, which are ES modules, before its import map*. Watch child templates that override `{% block javascripts %}` or `{% block head %}`: the order is the one in the final HTML.

### Component script stopped working after upgrading to 1.0

Before 1.0 scripts were classic `<script src>`; from 1.0 they are modules — deferred, strict mode, own scope. A script that used `document.write`, relied on running before the body is parsed, or declared top-level `var`/`function` for other scripts to call breaks. Fix the script (`window.myFn = …`, or `export` and `import` it), or opt out:

```php
#[Asset('Legacy/legacy.js', attributes: ['type' => false])] // classic <script>
```

Not `nomodule`: browsers with module support never run a `nomodule` script.

### Sub-request or non-HTML response

HTML rewriting is skipped unless `$event->isMainRequest()`. A placeholder rendered inside an ESI/`render()` sub-request is never replaced. Put it in the main layout.

### Component outside ux_components_dir

Single-directory components are supported **inside `ux_components_dir`** — the one directory the bundle registers as both a Twig path and an AssetMapper path. A co-located template is addressed by its Twig name (relative to its Twig path), a co-located CSS/JS file by its AssetMapper logical path (relative to its AssetMapper path). A file without such a name is **left out**. The common non-SDC layout hits this:

```text
src/Twig/Components/Alert.php
src/Twig/Components/Alert.css   ❌ not loaded: src/Twig/Components is no AssetMapper path
```

From 1.0, in debug, each such file logs a warning:

> Component "App\Twig\Components\Alert": "/app/src/Twig/Components/Alert.css" next to the class is outside every AssetMapper path (/app/assets, /app/src_component), so it is not loaded with the component. Move the component into the directory configured as "ux_sdc.ux_components_dir", add its directory to "framework.asset_mapper.paths", or reference the file by its AssetMapper logical path with #[Asset].

`debug:sdc` lists the same problems for the component, in either pipeline. (A template outside every Twig path gets a similar warning, *outside every Twig path*, pointing at the `template` argument of `#[AsTwigComponent]`. Before 1.0 both kinds of file were named relative to a Twig path.) With `metadata_cache: true` the files are resolved at build time, when there is no logger yet: the warning goes to `var/cache/<env>/*Compiler.log` (debug containers only), shown in the profiler under *Logs › Container*. Fix: move the component into `ux_components_dir`, or keep it and declare the asset explicitly with a path AssetMapper knows (`#[Asset(path: 'styles/alert.css')]` for `assets/styles/alert.css`). Before 1.0 the file was registered under its bare name (`Alert.css`) and produced a 404 without any message.

A directory of your own works when it is **both** a Twig path and an AssetMapper path. Each kind of path names files with its own namespace — they are independent:

```yaml
twig:
    paths: { '%kernel.project_dir%/lib/ui': ui }          # Badge.html.twig -> @ui/Badge/Badge.html.twig
framework:
    asset_mapper:
        paths: { lib/ui: ui }                              # Badge.css -> ui/Badge/Badge.css
        excluded_patterns: ['%kernel.project_dir%/lib/ui/*.twig']   # keep templates out of public/assets/
```

The classes there still have to be registered as services (`component_namespace` only covers `ux_components_dir`) and need an explicit component name unless a `twig_component.defaults` entry covers their namespace. A directory that is only a Twig path (`templates/`) gets its template found, but its CSS/JS left out (with the warning above).

### Filename does not match the class

Auto-discovery looks for exactly `<ShortClassName>.css` / `.js` / `.html.twig` next to the class file.

```text
src_component/UI/Alert/
├── Alert.php
├── alert.css      ❌ lowercase -> not found
├── styles.css     ❌ different name -> not found
└── Alert.css      ✅
```

Renaming the class means renaming all four files. For a name you cannot change, declare it explicitly:

```php
#[AsSdcComponent(css: 'UI/Alert/styles.css')]
```

### Bare #[Asset] does nothing

```php
#[Asset]                              // ❌ no path -> skipped entirely
#[Asset(path: 'vendor/x.css')]        // ✅
```

Auto-discovery is controlled by `ux_sdc.auto_discovery`, not by the presence of `#[Asset]`. Adding the attribute to "enable" discovery is a misconception; the attribute is only for assets that are *not* co-located.

### Asset type: fonts, images, URLs without an extension

From 1.0 an `#[Asset]` is one of four types — `css`, `js`, `font`, `image` (`Asset::CSS` … `Asset::IMAGE`). Without `type`, the extension of the path tells it: `.css`; `.js`/`.mjs`; `.woff2`/`.woff`/`.ttf`/`.otf`; `.avif`/`.webp`/`.png`/`.jpg`/`.jpeg`/`.gif`/`.svg` (a URL's query string does not count). Fonts and images are **only preloaded** — `<link rel="preload" as="font" type="font/woff2" crossorigin>` / `as="image"` plus the same `Link` header — the component's CSS (`@font-face`, `url('./Inter.woff2')`) or `<img>` still uses them. They are not sent to fragments (`X-SDC-Assets`).

A path that tells no type (`https://cdn.example.com/lib`, `https://fonts.googleapis.com/css2?family=Inter`) or an unknown `type` fails the container build — or the render with `metadata_cache: false` — with *An #[Asset] of the component "App\…" is invalid: …*. Declare it: `#[Asset('https://fonts.googleapis.com/css2?family=Inter', type: 'css')]`.

Before 1.0: everything without `type` but `.css` was a **script** (`#[Asset('fonts/x.woff2')]` → `<script src="…woff2">` + `as="script"` preload), and any explicit type other than `css`/`js` dropped the asset silently. Load fonts from CSS there.

### Component never rendered

The registry is filled at render time. A component behind a false condition contributes no CSS — that is the feature, but it also means `{% if false %}` in a layout is a plausible cause of "my CSS vanished".

---

## Template Not Found / Wrong Template

Template mapping needs the `.html.twig` to sit under a **Twig path**. Since 1.0 the bundle takes the paths from Twig's own filesystem loader — `twig.default_path`, every `twig.paths` entry, bundle `templates/` directories, `ux_components_dir` — in both pipelines. The template is named relative to its path, with `@namespace/` in front for a namespaced one (`'%kernel.project_dir%/lib/ui': ui` → `@ui/Badge/Badge.html.twig`). A path in the main namespace wins over a namespaced one (so `ux_components_dir`, registered both plain and as `@component`, gives plain names), then the shortest name. A component directory outside every Twig path gets no template override and falls back to the UX TwigComponent default of `template_directory` + name — in debug with a warning (see [Component outside ux_components_dir](#component-outside-ux_components_dir)).

Before 1.0: a namespaced `twig.paths` entry produced a name without the `@ns/` prefix ("Unable to find template"), and only `%kernel.project_dir%/src_component`, `twig.default_path`, `ux_components_dir` and `twig.paths` were looked at.

**An explicit template wins.** `#[AsSdcComponent(template: '...')]` (likewise `#[AsTwigComponent]`, `#[AsLiveComponent]`, or a `template` on a hand-written `twig.component` tag, and `FromMethod`) is rendered even when a `<ShortClassName>.html.twig` sits next to the class; that file is then not looked up at all. CSS/JS next to the class are still loaded. Before 1.0 the co-located file silently replaced the explicit template — if an explicit template "is ignored" on an older version, that is why: rename or delete the co-located file.

If a component renders the wrong template, two Twig paths probably overlap — flatten the Twig path configuration.

---

## Namespace / Directory Mapping

### PSR-4 must match the bundle config

`component_namespace` and `ux_components_dir` are one PSR-4 pair, and Composer needs the identical mapping:

```yaml
ux_sdc:
    ux_components_dir: '%kernel.project_dir%/src_component'
    component_namespace: 'App\Component'
```

```json
{ "autoload": { "psr-4": { "App\\Component\\": "src_component/" } } }
```

```text
src_component/UI/Alert/Alert.php   ->   namespace App\Component\UI\Alert;
```

A mismatch — say `ux_components_dir: src_component/Component` with Composer mapping `src_component/` — leaves classes either unautoloadable or registered under the wrong name. Run `composer dump-autoload` after any change.

### Null component_namespace disables three things at once

No auto-registration of component services, no prepended `twig_component.defaults`, and `{{ controller }}` throws. If components are not found at all, check this first.

### Do not redeclare the namespace

The bundle prepends `twig_component.defaults: { 'App\Component\': { template_directory: '' } }`. Declaring the same namespace in your own `twig_component.yaml` with a different `template_directory` fights it.

---

## Component Name Surprises

`App\Component\UI\Alert\Alert` is `<twig:UI:Alert:Alert />`, not `<twig:Alert />`. The duplicated leaf is inherent to one-directory-per-component. If the tag is too long:

```php
#[AsSdcComponent('Alert')]   // <twig:Alert />
```

This is safe — template and asset discovery use the class's file location, not the component name. It does **not** change `{{ controller }}`, which is always derived from the FQCN.

---

## Stimulus Controllers

### Component controllers and assets/controllers/

From 1.0 the bundle adds `ux_components_dir` to the controller paths StimulusBundle resolved from your configuration, so `assets/controllers/` (StimulusBundle's default, or whatever your `stimulus.yaml` lists) keeps working next to the component controllers. A directory you already list is not added twice; `ux_sdc.stimulus: false` opts out. `debug:config stimulus` shows only your own configuration — the component directory is not part of it.

**Before 1.0** the bundle prepended `stimulus.controller_paths`, which suppressed StimulusBundle's default and silently unregistered every controller in `assets/controllers/`. The workaround was to list it yourself; after upgrading, a `stimulus.yaml` that only does this can go:

```yaml
# config/packages/stimulus.yaml
stimulus:
    controller_paths:
        - '%kernel.project_dir%/assets/controllers'
```

### `{{ controller }}` is undefined, or names the wrong controller

From 1.0 the bundle sets `controller` for every component in `component_namespace`; the class needs nothing. When it is still missing or wrong:

- **Undefined** — `component_namespace` is null, or the class is outside it (a component registered from `src/Twig/Components/`, a library directory). Those have no controller in the component directory to name.
- **Not the expected name** — the component exposes its own `controller` (public property, `#[ExposeInTemplate]`, the `Stimulus` trait); that one wins. With the trait, a subclass gets its *parent's* name (`self::class`).
- **No such controller in the browser** — the JS file is not `<Class>_controller.js` next to the class (`alert_controller.js` next to `Alert.php` registers `…--alert`, not `…--Alert`).

**Before 1.0** the variable came only from the `Stimulus` trait, which needs `implements ComponentNamespaceInterface` as well — the trait alone throws `LogicException: Component namespace is not set.` That still holds from 1.0 for anyone using the trait for `getController()` in PHP:

```php
// ❌ LogicException: Component namespace is not set.
class Alert
{
    use Stimulus;
}

// ✅ 1.0: nothing needed for {{ controller }}
#[AsSdcComponent]
class Alert
{
}

// ✅ before 1.0, or for getController() in PHP
#[AsSdcComponent]
class Alert implements ComponentNamespaceInterface
{
    use Stimulus;
}
```

### `Alert.js` vs `Alert_controller.js`

Two different mechanisms with one letter of difference in effect:

| File | Mechanism | Result |
|---|---|---|
| `Alert.js` | SDC auto-discovery | `<script src>` injected into `<head>` |
| `Alert_controller.js` | Stimulus controller paths | Registered as a Stimulus controller, lazily loaded |

Do not create both for the same behaviour, and do not expect `Alert_controller.js` to appear in `<head>` — it is loaded by the Stimulus loader on demand. If a Stimulus controller is not loading, the cause is `stimulus.enabled: false` or a missing `symfony/stimulus-bundle`, never SDC asset discovery.

### `{{ }}` in an attribute name of a nested `<twig:…>`

```twig
{# ❌ Twig\Error\SyntaxError: Expected attribute name when parsing the "<twig:UI:Button:Button" syntax #}
<twig:UI:Button:Button data-{{ controller }}-target="submit" />

{# ✅ the controller name in a value is fine, in a name it needs the spread #}
<twig:UI:Button:Button
    data-action="click->{{ controller }}#save"
    {{ ...stimulus_target(controller, 'submit') }}
/>
```

The HTML component syntax reads an attribute name literally; `{{ }}` is only interpolated in values. `{{ ...expr }}` merges any iterable (a `stimulus_*()` result, a hash with computed keys like `('data-' ~ controller ~ '-target'): 'submit'`) into the child's attributes. The child has to render `{{ attributes }}` on the element meant to be the target. Full pattern: [patterns.md](patterns.md#nested-component-as-a-stimulus-target-or-action).

### Uppercase in data attribute names

`data-UI--Alert--Alert-target` looks wrong but works: HTML attribute names are matched case-insensitively. Still, keep generating them from `{{ controller }}` rather than typing them — hand-written casing drifts.

---

## Maker

### `"make:sdc-component" is not meant to be run in non-interactive mode`

```
 [WARNING] "make:sdc-component" is not meant to be run in non-interactive mode.
```

Printed by MakerBundle itself (`MakerCommand::initialize()`, 1.68 checked) for **every** `make:*` command run with `--no-interaction` / `-n` or without a TTY — scripts, CI, agents. Nothing is skipped: the files are generated as the flags say (`--stimulus`, `--action`, `--route-path`, `--layout`; without a flag, no controller and no action). Treat it as noise; do not add `--stimulus` or rerun interactively "to fix it". The bundle cannot suppress it.

### Component name is a PHP reserved word

The last segment of the name becomes the class name, unvalidated:

```bash
php bin/console make:sdc-component UI:List     # final class List  → PHP Parse error: unexpected token "list", expecting identifier
php bin/console make:sdc-component UI:String   # final class String → Fatal error: Cannot use "String" as a class name as it is reserved
```

The maker writes the files and reports success; the first request (or `cache:clear`, `lint:container`) fails. Delete the directory and choose another name. Rejected by PHP 8.x as a class name:

| Kind | Names |
|---|---|
| Keywords (parse error) | `Abstract`, `And`, `Array`, `As`, `Break`, `Callable`, `Case`, `Catch`, `Class`, `Clone`, `Const`, `Continue`, `Declare`, `Default`, `Die`, `Do`, `Echo`, `Else`, `ElseIf`, `Empty`, `EndDeclare`, `EndFor`, `EndForeach`, `EndIf`, `EndSwitch`, `EndWhile`, `Eval`, `Exit`, `Extends`, `Final`, `Finally`, `Fn`, `For`, `Foreach`, `Function`, `Global`, `Goto`, `If`, `Implements`, `Include`, `IncludeOnce`, `InstanceOf`, `InsteadOf`, `Interface`, `Isset`, `List`, `Match`, `Namespace`, `New`, `Or`, `Print`, `Private`, `Protected`, `Public`, `Readonly`, `Require`, `Return`, `Static`, `Switch`, `Throw`, `Trait`, `Try`, `Unset`, `Use`, `Var`, `While`, `Xor`, `Yield` |
| Reserved type names (compile error) | `Bool`, `False`, `Float`, `Int`, `Iterable`, `Mixed`, `Never`, `Null`, `Object`, `Parent`, `Self`, `String`, `True`, `Void` |

Case does not matter (`List`, `LIST`, `list` are all rejected). Namespace segments are free since PHP 8.0 (`UI:List:Items` is `App\Component\UI\List\Items` and compiles), but a directory called `List` next to a class `Items` still confuses readers — prefer `ItemList`, `TodoList`, `StringField`, `DefaultLayout`, `ClassBadge`, `Switcher`. `Enum`, `Resource` and `Numeric` are accepted by PHP; `Str::asClassName()` also turns `date-picker` into `DatePicker`, so a lowercase or dashed name is not the problem, only the resulting word.

### Component CSS loads but never applies

`debug:sdc` shows the stylesheet, the Network tab shows it loaded, yet the rules do nothing while the same selector in `app.css` wins — the component file wraps its rules in `@layer components { … }` and `app.css` is unlayered. A layered rule loses to **every** unlayered one, whatever its specificity (`!important` reverses the order, which is no fix). Projects scaffolded before 1.0 have the wrapper in every generated stylesheet; from 1.0 the maker generates unlayered CSS. Remove the wrapper, or layer the whole application and declare the order once (`@layer reset, tokens, components;`) — see [patterns](patterns.md#design-tokens-and-global-css-first). Never half-way.

### Generated page: route, layout, block

From 1.0 `--action` derives the route from the name (`Page:Homepage` → `/homepage`, `app_homepage`; `Page:Blog:BlogPost` → `/blog/blog-post`, `app_blog_blog_post`; a leading `Page` is dropped, nothing else) and extends `layout.html.twig` with its `content` block when Twig finds that template, else `base.html.twig` with `body`. Two stops to know: *The action template has no layout to extend* (neither template exists → `--layout=…`) and *has none of the blocks "content", "body"* (add one, or `--layout`). Before 1.0 every page got `/en`, `app.<name>`, and `layout.html.twig`/`content` unconditionally — a page that 404s or renders blank right after generating on an old version is that. `--route-path` must start with `/`.

---

## Routes from `--action` Controllers Need One Import

No bundle can add routes on its own: the router loads only what `config/routes*` imports. Co-located controllers in `src_component/` are loaded by either of these, and having both is harmless (the same route name is registered once):

```yaml
# config/routes/ux_sdc.yaml -- the bundle's route import, any Symfony version (ux-sdc 1.0+)
ux_sdc:
    resource: .
    type: ux_sdc
```

```yaml
# config/routes.yaml -- the default of applications created with Symfony 7.4+
controllers:
    resource: routing.controllers
```

`routing.controllers` covers them because the bundle registers every class under `component_namespace` as an autoconfigured service, which tags a `#[Route]` class `routing.controller`. An app on 6.4–7.3, or one whose `routes.yaml` still imports `../src/Controller/` by path, needs the `ux_sdc` file. The Flex recipe (proposed to `symfony/recipes-contrib`) creates it on install; `make:sdc-component --action` prints it after generating (from 1.0, when `config/routes/ux_sdc.yaml` already exists, it says so instead).

Still 404? `php bin/console debug:router app_homepage`. Then check `component_namespace` is set (without it the import loads nothing) and `ux_sdc.routing.enabled` is not `false` (that empties the import and keeps the classes out of `routing.controllers`; an explicit `resource: {path: ../src_component/, namespace: App\Component}, type: attribute` import still works). Before 1.0 there is no `ux_sdc` type: import the directory by path as above.

---

## Dev vs Prod Divergence

### Stale prod metadata

With `metadata_cache` on — the default whenever debug is off — all discovery happened at container build time. Adding `Alert.css` to an existing component and deploying without clearing the cache ships nothing:

```bash
php bin/console cache:clear
```

Any "works in dev, not in prod" asset report starts here. From 1.0, `APP_ENV=prod php bin/console debug:sdc <Component>` shows what the cache holds for the component: a co-located file missing from its row was added after the build.

### sdc_metadata.php missing at runtime

With `metadata_cache` on, the container build always writes `%kernel.cache_dir%/sdc_metadata.php`. If it is not there when a page renders — the cache was warmed on a build machine and the file did not make it into the artefact, or the runtime cache directory differs from the build one (`APP_CACHE_DIR`, `getCacheDir()` override) — every component renders without CSS/JS. From 1.0 this logs an **error in every environment**, debug or not (pages are still delivered, no exception):

> The component metadata cache "/app/var/cache/prod/sdc_metadata.php" does not exist, so no component gets its CSS, JS or co-located template. The file is written when the container is compiled: run "bin/console cache:warmup" where the application runs (or ship the file with the rest of the cache), and make sure the runtime cache directory is the one the container was built with (e.g. the same APP_CACHE_DIR).

Before 1.0 the registry silently treated the missing file as "no metadata".

### SdcMetadataRegistry is empty without the metadata cache

`ux_sdc.metadata_cache` decides, not the environment name. With `false` — and with the default `auto` whenever `kernel.debug` is on — `AssetComponentCompilerPass` deletes `sdc_metadata.php` and `SdcExtension` removes `ComponentRenderListener`, so the registry returns `[]` from `getAssets()` and `null` from `getTemplate()` for every component (before 1.0: `null` from `getMetadata()`). The registry is `@internal` from 1.0 — prefer `debug:sdc --format=json` or assertions on the response (see *api.md → Testing*). Code or tests that still read it need the cache on:

```yaml
# config/packages/test/ux_sdc.yaml
ux_sdc:
    metadata_cache: true
```

A `test` environment with debug on (Symfony's default) is affected from 1.0 on; before 1.0 the switch was `kernel.environment === 'dev'`, so `test` always had the cache. The option cannot be an env var — it selects services when the container is built.

### Runtime resolution caches per class per process

`ComponentMetadataResolver` caches what it resolved per class for the life of the PHP process (so each "outside every Twig path" warning is logged once per process, too). Under PHP-FPM that is one request, so a file created mid-request is not seen until the next one. Under a long-running worker (FrankenPHP worker mode, RoadRunner) a new file is not seen until the worker restarts.

---

## Component Twig Templates Land in public/assets/

`ux_components_dir` is registered as an AssetMapper path so `Alert.css` can be served — which would also put `Alert.html.twig` in the asset map, and `asset-map:compile` would write it into `public/assets/` and `manifest.json`, making your templates publicly readable.

**From 1.0 the bundle prevents this itself**: it adds the directory's `*.twig` files (nested directories included) to `framework.asset_mapper.excluded_patterns`, next to any patterns you define. `ux_sdc.exclude_templates_from_asset_map: false` turns that off. If you upgraded, the manual pattern below is redundant and can go.

**Before 1.0** you had to exclude them yourself:

```yaml
# config/packages/asset_mapper.yaml
framework:
    asset_mapper:
        excluded_patterns:
            - '*/src_component/*.html.twig'
```

Verify with `php bin/console debug:asset-map | grep twig` — it should print nothing. `.php` files are skipped by AssetMapper itself. The patterns are globs where `*` crosses `/`.

A dot-directory *above* `ux_components_dir` (`/srv/.sites/app/src_component`) is fine — the literal dot in the pattern matches. A template in a dot-directory *below* it (`src_component/.drafts/X.html.twig`) is not matched by the pattern, but AssetMapper skips dot-directories anyway unless `framework.asset_mapper.exclude_dotfiles` is `false`.

---

## Anonymous Component Without CSS/JS

From 1.0 an anonymous component (a template, no class) gets the stylesheet and script **named after its template, next to it**: `Notice/Notice.html.twig` → `Notice/Notice.css`, `Notice/Notice.js`; `Notice/index.html.twig` → `index.css`, `index.js`. Before 1.0 it got nothing at all ([#3](https://github.com/tito10047/ux-sdc/issues/3)) — use a class with `#[AsSdcComponent]` there.

Where the template lives decides whether that works:

```text
src_component/Notice/Notice.html.twig   <twig:Notice:Notice>   CSS/JS loaded (ux_components_dir is an AssetMapper path)
templates/components/Card.html.twig     <twig:Card>            template found, Card.css left out: templates/ is no AssetMapper path
```

- **In `ux_components_dir`** the bundle (1.0+) makes Twig Components find anonymous components named after their path, like a class there would be — `Notice/Notice.html.twig` is `Notice:Notice`, not `Notice`. Twig Components' own `anonymous_template_directory` is looked up first, and a class of the same name wins over both.
- **A template next to a PHP file of the same name is no anonymous component** — it belongs to that class, whatever the class is. The page `Page/Homepage/HomepageAction.html.twig` that `--action` generates next to `HomepageAction.php` is not `<twig:Page:Homepage:HomepageAction>` (*Unknown component*), not listed by `debug:sdc` and not in the metadata cache. To make a template a component, give it its own name, or a component class.
- **In `templates/components/`** (Flex default `anonymous_template_directory`) the CSS/JS next to the template is outside every AssetMapper path: left out, with the usual debug warning and a ⚠ in `debug:sdc` (*next to the template is outside every AssetMapper path*). Move the component into `ux_components_dir`.
- **No `{{ controller }}`** for anonymous components — the bundle cannot tell where the template file lives without a filesystem lookup on every render. Write the name: `{{ stimulus_controller('Notice--Notice') }}` for `src_component/Notice/Notice_controller.js`. Inside a class component, `controller` in an embedded anonymous component is the parent's (inherited context).
- **`auto_discovery: false`** leaves them without assets — there is no attribute to declare any with.
- **With `metadata_cache: true`**, a CSS/JS file or anonymous component added after the build needs `cache:clear`, as for classes. `debug:sdc` (which lists them, marked `(anonymous)`) builds its list of anonymous components with the container in both modes.

---

## Component Icons

Experimental in 1.0 (`icons` options, `sdc:` names and `ux:sdc:icons:import` may change in a minor release). The feature is **silently off** when `symfony/ux-icons` is older than 2.36.1 (no `IconFactory`), not installed, or installed without UXIconsBundle enabled — the bundle removes its icon services instead of failing. First check: `composer show symfony/ux-icons` and `debug:container ux_sdc.icons.registry`.

### The global icon renders instead of the component's

- **Template outside `ux_components_dir`.** Only templates whose file sits under the component directory are rewritten. A component class in `src/Twig/Components/` with its template in `templates/components/` gets no component icons (the class's directory does not matter, the template's does). Move the component.
- **Compiled before the feature was on.** The rewrite happens at Twig compile time; a template compiled earlier keeps the bare name. `cache:clear` once after enabling (also after changing `icons.subdir`).
- **The name is not a constant.** `ux_icon(iconName)`, `ux_icon('arrow-' ~ dir)`, `<twig:ux:icon :name="icon" />` are left alone and resolve globally. Use the full name in the expression (`'sdc:ui:alert:arrow-' ~ dir`) or branch on constants.
- **The name is an alias** (`ux_icons.aliases`). Aliases are resolved before any registry sees the name and are deliberately not rewritten.
- **The name is prefixed** (`mdi:home`). Prefixed names are global by definition.
- **The file is in a subfolder** but `icons.subdir` is `''` (or the reverse). The lookup is `<Component>[/<subdir>]/<name>.svg`, nothing else.
- **The file name does not match ux-icons' rule** — lowercase letters, digits and dashes (`Arrow.svg`, `arrow_right.svg` are never found). A directory segment that cannot be kebab-cased into `[a-z0-9-]+` disables component icons for that directory.

### `The component icon "sdc:…" does not exist`

`fallback_to_global: false` and the bare name has no file in the component directory. Add the file (`ux:sdc:icons:import`), or keep the fallback. With `ux_icons.ignore_not_found: true` the icon is skipped instead.

### A borrowed icon breaks after a rename

`sdc:ui:alert:arrow` is built from the directory path. Renaming `Alert/` to `Notice/`, or moving it into `Layout/`, changes the full name for every template that borrows it; the owner's bare `ux_icon('arrow')` keeps working. Share icons through `assets/icons/`, not through borrowing.

### `ux:sdc:icons:import` complains

- *"…" is neither a component nor a directory inside "…"* — pass a directory relative to `ux_components_dir` (`UI/Alert`) or an exact component name (`UI:Alert:Alert`, not `Alert`).
- *does not live in the components directory* — the component name resolved to a class outside `ux_components_dir`; its templates would not be rewritten anyway.
- *The --as option can be used with a single icon only* / *is not a valid icon name* — one icon per `--as`, lowercase-digits-dashes.
- *Skipped …, … already exists (use --force)* — not an error; the existing file is kept.
- The command is missing from `list` — ux-icons' Iconify service is absent (ux-icons too old, or the bundle disabled).

### Icon set named `sdc`

The `sdc` prefix is reserved for component icons; a `ux_icons.icon_sets.sdc` entry may carry `icon_attributes` for them (`class: icon`), but a *registry* or icon directory of that name is shadowed — the component registry sits at priority 20, ahead of the local (10) and Iconify (−10) registries.

### Cache warmup on ux-icons 2

Only ux-icons 3 lets bundles add icons to `cache:warmup` / `ux:icons:warm-cache`; on 2.x a component icon is cached on its first render. Not a bug; upgrade for warm caches in prod.

---

## Where Assets Do Not Arrive (current limitations)

True as of 1.0; the bundle lists the same in `docs/known-limitations.md`.

- **Anonymous components before 1.0** (template only, no class) get no co-located assets. From 1.0 they get the `.css`/`.js` named after the template, next to it — see [Anonymous component without CSS/JS](#anonymous-component-without-cssjs).
- **Turbo Frames / Streams before 1.0**: only Live requests got asset headers, so a component first appearing in a frame or stream arrived unstyled unless the host page already had its assets. From 1.0 they get `X-SDC-Assets` and the loader handles `turbo:before-fetch-response`.
- **Turbo Streams over WebSocket/SSE** (Mercure, `<turbo-stream-source>`): no HTTP response, no header — a component first appearing that way is unstyled unless the page has its assets.
- **Fragments render before their CSS loads**: neither Live nor Turbo waits for the stylesheets the loader adds; a brief unstyled flash is possible.
- **Live re-renders before 1.0** dropped every `#[Asset]` attribute (`defer`, `integrity`, `media`, …) and inserted every script as classic, without nonce. From 1.0 the header carries the attributes.
- **`StreamedResponse`**: components rendered while streaming register after `kernel.response` — no assets, no `Link` header.
- **ESI** fragments are separate main requests; their components' assets never reach the including page. Sub-requests (`render(controller())`) are fine — they share the registry with the main request.

---

## Asset Ordering & Duplication

### Priority, not declaration order

`getSortedAssets()` sorts by **descending** priority; everything defaults to `0` and keeps insertion order within the same priority. For a reset or token file that must come first, give it a high priority rather than relying on which component rendered first:

```php
#[Asset(path: 'styles/tokens.css', priority: 100)]
```

### Same path rendered twice

Dedup keys on path + type + serialised attributes. These are two entries:

```php
#[Asset(path: 'a.css')]
#[Asset(path: 'a.css', attributes: ['media' => 'print'])]
```

Sometimes intended; usually a copy-paste bug.

---

## Live Component Issues

### Component appears unstyled after an AJAX re-render

Assets are sent in the `X-SDC-Assets` header (before 1.0: `X-SDC-Assets-CSS` / `X-SDC-Assets-JS`) on Live responses instead of being injected into HTML, because there is no `<head>` in the fragment. The loader controller has to be mounted:

```twig
<body {{ stimulus_controller(sdc_loader_controller) }}>
```

Check the Network tab: if the header is on the response but no `<link>` appears in `<head>`, the loader is not mounted (or, before 1.0, `@symfony/ux-live-component` is missing from the importmap). A `[ux-sdc] The X-SDC-Assets header is not of version 1` console warning means the loader JS and the bundle are of different versions (a copied/vendored controller).

### Only on the initial render

A component that *first* appears through a Live re-render (modal content, a lazily revealed panel) has no chance to get its CSS into the initial `<head>`. That is exactly the case the loader exists for — the pattern is not optional for such components.

### Headers absent entirely

The listener recognises a Live request by `application/vnd.live-component+html` in the request `Accept` (from 1.0 also among other types) or as the response `Content-Type`. Live sets that Content-Type on its responses, so a proxy rewriting `Accept` no longer matters from 1.0; before 1.0 it made the listener treat the request as a page and do nothing. From 1.0 any HTML response without the placeholder gets the header anyway.

### Nothing in the registry

If no component in the Live request declared assets, no header is set at all — an absent header is not necessarily a bug.

---

## Turbo Issues (1.0+)

### Component in a Turbo Frame / Stream is unstyled

The frame or stream response should carry `X-SDC-Assets` (Network tab). If it does, the loader is not mounted on `<body>`. If it does not: a frame request must have the `Turbo-Frame` header (Turbo sends it for frame navigations and frame form submissions, not for `target="_top"`); a stream response must be `text/vnd.turbo-stream.html` or have the `turbo_stream` request format (`$request->setRequestFormat(TurboBundle::STREAM_FORMAT)`). Streams over Mercure/SSE carry no headers at all.

### Stylesheet disappears after a Turbo Drive navigation

Intended: component stylesheets carry `data-turbo-track="dynamic"`, and Turbo 8 removes those the new page's `<head>` does not have. If the new page needs it, a component on it must render (or the page must link it). A stylesheet that must survive navigation: `attributes: ['data-turbo-track' => false]`. Never `'reload'` — the set differs per page, so every navigation would reload.

### 502 "upstream sent too big header"

nginx (PHP-FPM `fastcgi_buffer_size`, `proxy_buffer_size`; 4k/8k default for all headers) rejected the response. A fragment rendering dozens of components with assets makes `X-SDC-Assets` long; in debug the bundle warns above 2 KB. Raise the buffer (`fastcgi_buffer_size 16k;`) or render fewer components per fragment.

### Code reading `X-SDC-Assets-CSS` / `-JS` stopped working after upgrading to 1.0

Replaced by one JSON header `X-SDC-Assets` (`{"v":1,"assets":[{"type","href","attributes"}]}`); see *api.md → Fragment Response Header*.

---

## Container & Linting

To point your own configuration at the component directory, use the parameter `ux_sdc.ux_components_dir` (public API):

```yaml
services:
    App\Something:
        arguments:
            $dir: '%ux_sdc.ux_components_dir%'
```

`app.ui_components.dir` holds the same value but is **deprecated since 1.0** (reading it triggers *The parameter "app.ui_components.dir" is deprecated, use "ux_sdc.ux_components_dir" instead.*) and is removed in 2.0: a bundle must not define `app.*` parameters. Before 0.4 the bundle also registered a service of that name with `string` as its class, which broke `lint:container`.

Run `php bin/console lint:container` after changing SDC configuration — it is the cheapest check that the prepended Twig/AssetMapper/Stimulus config is still coherent.

---

## Debugging Checklist

Start with `debug:sdc` (ux-sdc 1.0+). It lists every component as the bundle renders it — template and where it comes from, CSS/JS with public paths and where each was declared, the `{{ controller }}` name and whether StimulusBundle has it, routes of the controllers next to the class — and flags (⚠) what keeps a part from loading: a file outside every Twig/AssetMapper path, an asset path the asset map does not know, a missing template, a template using `{{ controller }}` without such a controller. It reads the metadata the pages use, so `APP_ENV=prod php bin/console debug:sdc` shows the build-time cache — and whether it is stale.

```bash
# What does each component get, and what is wrong with it? (1.0+)
php bin/console debug:sdc
php bin/console debug:sdc Alert            # name or class, or part of it: one match = details
php bin/console debug:sdc --format=json    # for scripts
php bin/console debug:sdc --strict         # exit 1 on a problem, for CI

# For one request (1.0+): the web profiler's "UX SDC" panel — rendered components,
# the assets of the response and how they were sent, the problems of that request

# Is the component registered, and under what name? Its props:
php bin/console debug:twig-component

# Is the CSS a mapped asset? Are templates leaking?
php bin/console debug:asset-map | grep -i alert

# Is the component's Stimulus controller registered under the name {{ controller }} produces?
php bin/console debug:sdc UI:Alert:Alert        # "Stimulus controller" column / JSON stimulus_controller.registered
# NOT debug:config stimulus: it prints only your own controller_paths and never the component directory,
# which a compiler pass appends afterwards -- its output says nothing about component controllers (1.0+)

# Which listener is active?
php bin/console debug:event-dispatcher kernel.response
php bin/console debug:container --tag=kernel.event_listener | grep Sdc

# What did the bundle log while rendering? (channel ux_sdc with Monolog; warnings in debug only)
grep -E 'outside every (Twig|AssetMapper) path|placeholder|not in the asset map|metadata cache' var/log/dev.log
# ... and at build time, with metadata_cache: true in debug (also profiler > Logs > Container)
grep AssetComponentCompilerPass var/cache/dev/*Compiler.log

# Before 1.0 there is no debug:sdc: read what the compiler pass recorded (metadata_cache on only)
# [FQCN => [asset, ...], 'FQCN_template' => 'name']
cat var/cache/prod/sdc_metadata.php

# Did a co-located --action controller register its route?
php bin/console debug:router | grep -i homepage

# Is the container sound after a config change?
php bin/console lint:container
```

| Symptom | First suspect |
|---|---|
| `another component already has this name` | Two component attributes stacked on one class |
| Marker visible in HTML source | Response listener skipped (sub-request, or body rewritten later) |
| No marker, no `<link>` | `render_component_assets()` not called (debug log: *has no "…" placeholder*) |
| Debug log: *outside every Twig path* / *outside every AssetMapper path* | Component lives outside `ux_components_dir`; move it, make its directory a Twig + AssetMapper path, or use `#[Asset]` |
| Debug log: *is not in the asset map* (or ⚠ in `debug:sdc`) | Typo in an `#[Asset]`/`#[AsSdcComponent]` path, or a file AssetMapper does not serve; use the logical path from `debug:asset-map`, or a URL |
| *An #[Asset] of the component "…" is invalid* (container build or render) | 1.0+: `#[Asset]` path without a known extension and no `type`, or `type` not `css`/`js`/`font`/`image` |
| Error log: *component metadata cache … does not exist* | Cache not warmed where the app runs, or a different runtime cache dir |
| Works in dev, not prod | Stale `sdc_metadata.php` → `cache:clear`; `APP_ENV=prod php bin/console debug:sdc` shows what prod has |
| `LogicException: Component namespace is not set` | `use Stimulus` without `implements ComponentNamespaceInterface` |
| `Variable "controller" does not exist` | Class outside `component_namespace`, or no `component_namespace`; before 1.0, no `Stimulus` trait |
| Component not found by Twig | `component_namespace` null, or PSR-4 mismatch |
| Anonymous component renders, its CSS does not load | ux-sdc < 1.0; or the template is outside `ux_components_dir` (`templates/components/`), see [Anonymous component without CSS/JS](#anonymous-component-without-cssjs) |
| `Unknown component "Notice"` for `src_component/Notice/Notice.html.twig` | The name follows the path: `<twig:Notice:Notice>` (1.0+); before 1.0 only `anonymous_template_directory` was searched |
| CSS missing only after a Live update | `sdc_loader_controller` not on `<body>` |
| CSS missing only in a Turbo Frame/Stream | before 1.0: unsupported; 1.0+: loader not on `<body>`, or response without `Turbo-Frame` / stream type (no `X-SDC-Assets` header) |
| Stylesheet gone after Turbo navigation | `data-turbo-track="dynamic"` (1.0+) — the new page does not render the component |
| *Failed to resolve module specifier* on every page after 1.0 | `render_component_assets()` before `{{ importmap() }}` (debug log: *before its import map*) |
| Component script with `import` throws *Cannot use import statement outside a module* | ux-sdc < 1.0 (classic scripts), or the asset sets `'type' => false` |
| CSP blocks component `<script>`/`<link>` | No `ux_sdc.csp_nonce_provider` (1.0+; `Csp\NelmioNonceProvider` for Nelmio) |
| `undefined` outlet in a Stimulus controller | Dot access instead of bracket access on the mangled name (`this['UI-Calendar-MonthOutlet']`) |
| `xxxValueChanged()` never runs in a component controller | Capitals in the identifier; read the value instead, or move the controller to a lowercase path in `assets/controllers/` |
| Controllers in `assets/controllers/` never fire | ux-sdc < 1.0 without `assets/controllers` in `config/packages/stimulus.yaml` |
| `--action` page 404s | No `type: ux_sdc` import (or `routing.controllers` on 7.4+), or `ux_sdc.routing.enabled: false` |
| Every page fails: *The "…/src_component" directory does not exist* | ux-sdc < 1.0 installed before `ux_components_dir` exists: create it. From 1.0 a missing directory is left out; in prod, `cache:clear` once it exists |
| Templates visible under `/assets/` | ux-sdc < 1.0 without `excluded_patterns`, or `exclude_templates_from_asset_map: false` |
| `[WARNING] "make:sdc-component" is not meant to be run in non-interactive mode` | MakerBundle's generic `--no-interaction` warning; files are generated as the flags say — ignore |
| Generated class: *unexpected token "list", expecting identifier* / *Cannot use "String" as a class name as it is reserved* | The component name is a PHP keyword or reserved type — rename (see [Maker](#component-name-is-a-php-reserved-word)) |
| Component CSS loads but `app.css` always wins | `@layer components { … }` in the component file (pre-1.0 scaffold) against an unlayered `app.css` — remove the wrapper or layer everything |
| `Expected attribute name when parsing the "<twig:…" syntax` | `{{ }}` in an attribute *name* of a nested component — spread it: `{{ ...stimulus_target(controller, 'x') }}` |
| `--action` page at `/en`, route `app.<name>`, blank page | ux-sdc < 1.0 maker; from 1.0 the route is derived from the name and the layout detected |
| Component icon renders the global one / *Unable to find icon* | ux-icons < 2.36.1 or bundle off; template outside `ux_components_dir`; compiled before enabling (`cache:clear`); non-constant, aliased or prefixed name — see [Component Icons](#component-icons) |
| `The component icon "sdc:…" does not exist` | `fallback_to_global: false` and no `<name>.svg` in the component directory |
