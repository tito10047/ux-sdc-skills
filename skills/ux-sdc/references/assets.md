# Assets: Declaration, Injection, CSS and Scripts

Read this when declaring a stylesheet, script, font or image for a component, when an asset is not injected or loads but does not apply, when a component script needs `import`, or when the page has a Content Security Policy.

## Contents

- What a page gets
- `#[Asset]`
- Scripts are ES modules
- Fonts and images
- Priority and deduplication
- Component CSS and cascade layers
- Patterns: design tokens, third-party library, media-specific stylesheet
- Problems

## What a page gets

`{{ render_component_assets() }}` prints a placeholder. On `kernel.response` (main request, HTML, not streamed) it is replaced with the tags of the components that **actually rendered**, sorted by descending priority:

```html
<link rel="stylesheet" href="/assets/UI/Alert/Alert-9c2e1d0.css" data-turbo-track="dynamic">
<script src="/assets/UI/Alert/Alert-3b1f2a4.js" type="module"></script>
```

plus a `Link: <…>; rel="preload"; as="style"` header for stylesheets and classic scripts (not module scripts). An asset is injected once however many components ask for it; a component behind a false condition contributes nothing; a page without the placeholder gets nothing (and a debug warning). Fragments (Live, Turbo, partials) get the `X-SDC-Assets` header instead — see [live-and-turbo.md](live-and-turbo.md).

## `#[Asset]`

Repeatable, `TARGET_CLASS`, composes with any component attribute. For assets that are **not** co-located; it does not switch discovery on or off.

```php
use Tito10047\UX\Sdc\Attribute\Asset;

#[Asset(
    path: 'vendor/flatpickr.css',   // AssetMapper logical path or URL; required (a bare #[Asset] is skipped)
    type: null,                     // 'css' | 'js' | 'font' | 'image' (Asset::CSS …); from the extension when null
    priority: 0,                    // higher renders earlier
    attributes: [],                 // extra tag attributes: true = bare, false/null = omitted
)]
```

| Extension | Type | Rendered as |
|---|---|---|
| `.css` | `css` | `<link rel="stylesheet">` + `Link` preload |
| `.js`, `.mjs` | `js` | `<script type="module">`; classic with `'type' => false` (+ `Link` preload) |
| `.woff2`, `.woff`, `.ttf`, `.otf` | `font` | `<link rel="preload" as="font" type="font/woff2" crossorigin>` + `Link` header, nothing else |
| `.avif`, `.webp`, `.png`, `.jpg`, `.jpeg`, `.gif`, `.svg` | `image` | `<link rel="preload" as="image" type="image/…">` + `Link` header |

A path whose extension tells no type (`https://fonts.googleapis.com/css2?family=Inter`, a URL without extension) needs `type:`, or the container build (or the render with `metadata_cache: false`) fails with *An #[Asset] of the component "…" is invalid*. A query string does not count as an extension.

`attributes` override what the bundle sets: `'type' => false` (classic script), `'nonce' => false`, `'data-turbo-track' => false`, `'crossorigin' => false`. Values are HTML-escaped and rendered `name="value"`.

```php
#[AsSdcComponent(css: 'UI/Alert/alert.theme.css')]            // extra stylesheet, forced type css
#[Asset('vendor/flatpickr.css', priority: 20)]
#[Asset('UI/Invoice/Invoice.print.css', attributes: ['media' => 'print'])]
#[Asset('https://cdn.example.com/chart.umd.js', type: 'js', attributes: ['type' => false, 'defer' => true])]
#[Asset('UI/Hero/Inter.woff2')]
final class Hero {}
```

## Scripts are ES modules

Every component script — discovered `Alert.js`, `js:`, `#[Asset]` — is `<script type="module">`: it can `import` from the import map and from files next to it, runs after parsing, in strict mode, with its own scope (a top-level `var` is not a global). Consequences:

- `render_component_assets()` must come **after** `{{ importmap() }}`; the bundle warns in debug when it is not. A module before the import map breaks every bare import of the page, the application's `app.js` included.
- Relative imports (`import './format.js'`) work because the bundle lists every component module in the import map under its unversioned URL, so AssetMapper maps what they import. Bare imports still need `importmap:require`. The entries are the same on every page (a fragment may insert any component later); `importmap.php` is not changed. In production run `asset-map:compile` after changing a component script.
- A UMD build or a script relying on globals: `attributes: ['type' => false]`. Never `nomodule` — module-capable browsers skip it.
- A module runs once per page load, not once per render: Turbo visits, frames and Live re-renders bring new elements without running it again. Code that sets up an element belongs in `Alert_controller.js` (`connect()` / `disconnect()`), not in `Alert.js`.

## Fonts and images

`#[Asset]` of type `font`/`image` only **preloads**; the component's CSS (`@font-face { src: url('./Inter.woff2') }`, AssetMapper rewrites the URL) or template still uses the file. Fonts get `crossorigin` (browsers fetch fonts in CORS mode; without it the preload is not reused). Preload only what the page uses right away; a responsive `<img>` needs `imagesrcset`/`imagesizes` in `attributes`. Fonts and images are not listed in `X-SDC-Assets`.

## Priority and deduplication

Sorted by **descending** `priority`, insertion order within the same priority; everything defaults to `0`. Deduplicated by path + type + attributes: the same path with different `attributes` is two tags; re-adding with a higher priority raises it.

## Component CSS and cascade layers

Component stylesheets are **unlayered** (what the maker generates): `.alert { … }`, kebab-cased from the class name. A rule inside `@layer` loses to *every* unlayered rule whatever its specificity, so a layered component rule never beats Flex's unlayered `app.css`. Unlayered and loaded after the application's styles, it wins at equal specificity.

Use layers only when the **whole** application orders its styles with them: declare the order once in a file that always loads first, and wrap every component's rules yourself.

```css
/* assets/styles/tokens.css, loaded by the shell component with priority 900 */
@layer reset, tokens, components, utilities;
```

```css
/* src_component/UI/Alert/Alert.css */
@layer components { .alert { padding: .75rem 1rem; } }
```

Never mix: one layered component in an unlayered application is the component whose CSS loads but does nothing.

## Patterns

**Design tokens first.** The component that wraps every page carries the shared files with a high priority, so they sort before component CSS at `0`:

```php
#[AsSdcComponent]
#[Asset('styles/reset.css', priority: 1000)]
#[Asset('styles/tokens.css', priority: 900)]
final class Shell {}
```

**Third-party library.** Vendor CSS via `#[Asset]` ships only on pages with the component; the JS side belongs in `DatePicker_controller.js` as a normal import, not in `#[Asset]`:

```php
#[AsSdcComponent]
#[Asset('vendor/flatpickr/flatpickr.min.css', priority: 50)]
final class DatePicker {}
```

**Media-specific stylesheet.** `Invoice.css` is discovered; the variant needs the attribute:

```php
#[Asset('UI/Invoice/Invoice.print.css', attributes: ['media' => 'print'])]
```

## Problems

| Symptom | Cause → fix |
|---|---|
| Marker `<!-- __UX_TWIG_COMPONENT_ASSETS__ -->` visible in the HTML | response listener skipped: sub-request (ESI, `render()`), non-HTML, streamed body → put the placeholder in the main layout |
| No marker, no `<link>`; debug log *has no "…" placeholder* | `render_component_assets()` not called in `<head>` |
| *Failed to resolve module specifier "@hotwired/stimulus"* on every page | placeholder before `{{ importmap() }}` (debug log: *before its import map*) |
| Component script: *Cannot use import statement outside a module* | `'type' => false` on that asset |
| Legacy script broke after 1.0 (globals, `document.write`) | it is a module now → fix it or `attributes: ['type' => false]` |
| *An #[Asset] of the component "…" is invalid* | no `type` and the path tells none, or an unknown type |
| Debug log *is not in the asset map*, ⚠ in `debug:sdc` | typo in a logical path, or a file AssetMapper does not serve → use the path from `debug:asset-map`, or a URL |
| CSS loads but `app.css` always wins | `@layer` wrapper in the component file against an unlayered `app.css` → remove it or layer everything |
| Bare `#[Asset]` "does nothing" | it has no path; discovery is `auto_discovery`, not the attribute |
| Same stylesheet twice | same path with different `attributes` |
| Stylesheet disappears after a Turbo visit | `data-turbo-track="dynamic"` — intended, see [live-and-turbo.md](live-and-turbo.md) |
| CSP blocks the injected tags | set `csp_nonce_provider`, see [setup.md](setup.md#csp-nonces) |
| Templates visible under `/assets/` | `exclude_templates_from_asset_map: false` → `debug:asset-map \| grep twig` should print nothing |
