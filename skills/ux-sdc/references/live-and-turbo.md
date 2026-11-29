# Live Components and Turbo

Read this when a component appears unstyled after a Live re-render, inside a Turbo Frame or Stream, or after a Turbo Drive visit, and when writing a Live component inside `ux_components_dir`.

## Contents

- The loader controller
- Live component in an SDC directory
- The `X-SDC-Assets` header
- Turbo Drive, Frames, Streams
- Deferred component
- Limitations
- Problems

## The loader controller

A fragment response (Live re-render, Turbo Frame, Turbo Stream, htmx partial) has no `<head>` to patch, so its component assets travel in the `X-SDC-Assets` header and a Stimulus controller shipped with the bundle appends the missing `<link>`/`<script>` to `<head>`.

**The bundle attaches it itself**: every page with the placeholder gets `data-controller="tito10047--ux-sdc--sdc-loader"` added to its `<body>` tag, next to controllers already there. Nothing is added when the page already names the loader anywhere, has no `<body>` or no placeholder, is a fragment, StimulusBundle is missing, or `ux_sdc.stimulus.attach_loader: false`. Then attach it yourself, once:

```twig
<body {{ stimulus_controller(sdc_loader_controller) }}>
```

Attached twice it still listens once. Flex enables the controller in `assets/controllers.json` (`@tito10047/ux-sdc` → `sdc_loader`, eager); without Flex add that entry, or nothing connects. It depends only on Stimulus and reacts to `live:connect` / `live:disconnect` (hooking `render:started`) and `turbo:before-fetch-response`; it does nothing without Live or Turbo. New elements get the page's CSP nonce (read from an existing `script[nonce]` / `link[nonce]`, or Turbo's `<meta name="csp-nonce">`). Without the loader (entry missing from `controllers.json`, or `attach_loader: false` and nothing attached), a component that first appears through a fragment renders unstyled — modals, lazily revealed panels, deferred components.

## Live component in an SDC directory

```php
// src_component/Page/Catalog/ProductSearch/ProductSearch.php
#[AsLiveComponent]          // no SDC attribute: ProductSearch.html.twig / .css / .js are discovered by location
final class ProductSearch
{
    use DefaultActionTrait;

    #[LiveProp(writable: true, url: true)]
    public string $query = '';
}
```

```twig
<div {{ attributes.defaults({ class: 'product-search' }) }}>   {# attributes carries live + ours #}
    <input type="search" data-model="debounce(300)|query">
    {% for product in this.results %}
        <twig:UI:ProductCard:ProductCard :product="product" />
    {% endfor %}
</div>
```

`{{ controller }}` is set on every re-render; on the root it sits next to `live` (`data-controller="Page--Catalog--ProductSearch--ProductSearch live"`). On the initial render `ProductCard.css` goes into `<head>`; on each re-render it arrives via the header and the loader. Extra non-co-located assets: `#[Asset]`, never `#[AsSdcComponent]` stacked on the class.

## The `X-SDC-Assets` header

Decided per main HTML response:

| Response | Gets |
|---|---|
| Live re-render (`Accept` lists `application/vnd.live-component+html`, or that Content-Type) | header |
| Turbo Frame request (`Turbo-Frame` header) — even a whole page with the placeholder, since Turbo drops its `<head>` | header |
| Turbo Stream (`text/vnd.turbo-stream.html`, or request format `turbo_stream`) | header |
| any other response **with** the placeholder (page, Drive visit, form answered with a page) | tags |
| any other HTML response **without** it (htmx partial, your own `fetch()`) | header |

Sub-requests, non-HTML, streamed responses, redirects, 204/304, empty bodies and an empty registry get neither. A failed request's assets are discarded on `kernel.exception`; the error page gets only its own.

```
X-SDC-Assets: {"v":1,"assets":[
  {"type":"css","href":"/assets/UI/Alert/Alert-9c2e.css","attributes":{"data-turbo-track":"dynamic"}},
  {"type":"module","href":"/assets/UI/Alert/Alert-3b1f.js"},
  {"type":"script","href":"https://cdn.example.com/x.js","attributes":{"defer":true}}]}
```

- `v`: `1`; the loader warns and ignores any other (`[ux-sdc] The X-SDC-Assets header is not of version 1` = bundle and JS of different versions).
- `type`: `css` | `module` | `script`; unknown types are skipped. Fonts and images are never listed.
- `attributes`: the full-page tag's attributes after `rel`/`href`/`src` and `type="module"`; string or `true`. No nonce unless the asset sets its own (or `false`).
- ASCII JSON, in full-page order, deduplicated. Reading it from your own script: resolve `href` against the document, skip what `link[rel~=stylesheet]`/`script[src]` already has, build the element attribute by attribute in that order (Turbo compares `<head>` elements by markup).
- In debug a value over 2 KB logs a warning: nginx + PHP-FPM answers *502 upstream sent too big header* past `fastcgi_buffer_size` (4k/8k default for all headers). Raise it (`fastcgi_buffer_size 16k;`) or render fewer components per fragment.

## Turbo Drive, Frames, Streams

- **Drive** merges the next page's `<head>`, so pages need nothing special. Component stylesheets carry `data-turbo-track="dynamic"`, which makes Turbo 8 **remove** the stylesheets the next page does not render (a modal's `body { overflow: hidden }` would otherwise follow the user). Per asset opt-out: `attributes: ['data-turbo-track' => false]`. Never `"reload"`: the set differs per page, every visit would reload. Scripts get no mark and run once per page load.
- **Frames / Streams** get the header; the loader applies it on `turbo:before-fetch-response`, before Turbo renders. A frame request must carry `Turbo-Frame` (not sent for `target="_top"`); a stream response must be `text/vnd.turbo-stream.html` or set `$request->setRequestFormat(TurboBundle::STREAM_FORMAT)`.

## Deferred component

```twig
<twig:Page:Dashboard:Metrics:Metrics defer>
    <twig:UI:Spinner:Spinner />
</twig:Page:Dashboard:Metrics:Metrics>
```

The spinner is in the initial response (its CSS in `<head>`); `Metrics.css` arrives with the deferred fragment's header. The pattern that most visibly breaks without the loader.

## Limitations

- Fragments render before their stylesheets load; a brief unstyled flash is possible (neither Live nor Turbo waits).
- Turbo Streams over WebSocket/SSE (Mercure, `<turbo-stream-source>`) carry no headers: a component first appearing that way is unstyled unless a component on the page names it with `#[Asset(component: FeedItem::class)]` (see [assets.md](assets.md#assets-of-components-inserted-later-assetcomponent)).
- Cached fragments (`{% cache %}`, cache pools, HTTP-cached sub-requests) register assets only when rendered, not when served from the cache; render components outside the cached part or name them with `#[Asset(component:)]`.
- `StreamedResponse`: components rendered while streaming register after `kernel.response`; no assets.
- ESI fragments are separate main requests; their assets never reach the including page. `render(controller())` sub-requests are fine.

## Problems

| Symptom | Check → fix |
|---|---|
| Unstyled after a Live re-render / in a frame | Network tab: header present but no `<link>` added → loader not connected (`@tito10047/ux-sdc` missing from `controllers.json`, `attach_loader: false` without manual attach, no StimulusBundle); header absent → no component with assets rendered, or not recognised as a fragment (see table) |
| Component appended over SSE / Mercure unstyled | no HTTP response → `#[Asset(component: …)]` on a component of the page |
| Works on first render, unstyled when first shown later (modal, panel, `defer`) | the loader is mandatory for this |
| Stylesheet gone after a Drive visit | intended `data-turbo-track="dynamic"`; render the component on that page or opt the asset out |
| 502 *upstream sent too big header* | header over the proxy buffer → raise `fastcgi_buffer_size` / `proxy_buffer_size` |
| Console *header is not of version 1* | vendored/copied loader JS older than the bundle → reinstall the asset |
| Code reading `X-SDC-Assets-CSS` / `-JS` | pre-1.0 headers; see [upgrade-from-0.4.md](upgrade-from-0.4.md) |
