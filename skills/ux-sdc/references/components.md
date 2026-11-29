# Components: Attributes, Naming, Files, Structure

Read this when creating or moving a component, choosing between `#[AsSdcComponent]`, `#[AsTwigComponent]` and `#[AsLiveComponent]`, when a template or co-located file is not picked up, or when deciding where a component belongs.

## Contents

- Component attributes: exactly one per class
- Naming
- Co-located files
- Templates
- Where components can live
- Anonymous components
- Project structure convention
- Composition and slots
- Migrating a classic component
- Problems

## Component attributes: exactly one per class

```php
use Tito10047\UX\Sdc\Attribute\AsSdcComponent;

#[AsSdcComponent(
    name: null,       // default: FQCN minus component_namespace, "\" → ":"
    template: null,   // default: <ShortClassName>.html.twig next to the class; when set, it wins
    css: null,        // extra stylesheet, AssetMapper logical path
    js: null,         // extra script, AssetMapper logical path
    // exposePublicProps, attributesVar: inherited from AsTwigComponent
)]
final class Alert {}
```

`#[AsSdcComponent]` extends `#[AsTwigComponent]`; `#[AsLiveComponent]` does too. Symfony's attribute autoconfiguration walks the attribute's class hierarchy, so each alone tags the service `twig.component`. Template mapping and asset discovery follow the class's **file location**, not the attribute.

| Need | Attribute |
|---|---|
| Static component, co-located files only | `#[AsSdcComponent]` (or plain `#[AsTwigComponent]`) |
| Static component with extra `css:` / `js:` paths | `#[AsSdcComponent(css: …, js: …)]` |
| Reactive component | `#[AsLiveComponent]`, plus `#[Asset]` for anything not co-located |

Never stack two of them. `#[AsSdcComponent]` + `#[AsLiveComponent]` fails the container build:

```
LogicException: Failed creating the "App\…\Search" component with the automatic
name "Search": another component already has this name.
```

The message suggests an explicit name; that would register the class twice. Remove one attribute. `#[Asset]` (see [assets.md](assets.md)) is repeatable, registers nothing, and composes with any of the three.

## Naming

The component name is the FQCN minus `component_namespace`, `\` → `:`:

| Class | Tag | `{{ controller }}` |
|---|---|---|
| `App\Component\UI\Alert\Alert` | `<twig:UI:Alert:Alert />` | `UI--Alert--Alert` |
| `App\Component\Page\Homepage\Hero\Hero` | `<twig:Page:Homepage:Hero:Hero />` | `Page--Homepage--Hero--Hero` |

The repeated leaf (`Alert:Alert`) is the price of one directory per component. `#[AsSdcComponent('Alert')]` shortens the tag to `<twig:Alert />` without touching discovery (file location) or `{{ controller }}` (FQCN).

## Co-located files

Next to `Alert.php` the bundle looks for exactly these names, case-sensitive:

| File | Role |
|---|---|
| `Alert.html.twig` | template |
| `Alert.css` | stylesheet, injected when the component renders |
| `Alert.scss` | instead of `Alert.css`, with `symfonycasts/sass-bundle` 0.10+; wins over a `.css` next to it (see [assets.md](assets.md#sass-stylesheets-alertscss)) |
| `Alert.js` | module script, injected when the component renders |
| `Alert_controller.js` | Stimulus controller, loaded lazily by StimulusBundle (**not** injected) |
| `*.svg` | component icons (experimental, see [icons.md](icons.md)) |

`alert.css` and `styles.css` are not found; renaming the class means renaming the files. One stylesheet and one script are discovered; declare further files with `#[Asset]` by logical path (`#[Asset('UI/Alert/Alert.print.css', attributes: ['media' => 'print'])]`). `auto_discovery: false` turns discovery off for classes and leaves anonymous components without assets.

## Templates

An explicit `template:` on any component attribute (or a `twig.component` tag) **wins** over a co-located `Alert.html.twig`, which is then not looked up; CSS/JS next to the class are still loaded. Without it, the co-located template is named relative to the Twig path it sits in (`UI/Alert/Alert.html.twig`; `@ns/…` for a namespaced path, the main namespace wins).

## Where components can live

Co-located files are addressed by the name they have where they are served from: the template by its Twig name, CSS/JS by their AssetMapper logical path. `ux_components_dir` is registered as both, which is why components belong there. Elsewhere:

- `src/Twig/Components/Alert.php` + `Alert.css`: the component works, the CSS is **left out** (no AssetMapper path) with a debug warning and a ⚠ in `debug:sdc`. Fix: move it, or `#[Asset('styles/alert.css')]` for a file under `assets/`.
- A directory of your own works when it is both a Twig path and an AssetMapper path (each with its own namespace), its templates are excluded from the asset map, and its classes are registered as services with explicit names:

  ```yaml
  twig:      { paths: { '%kernel.project_dir%/lib/ui': ui } }          # @ui/Badge/Badge.html.twig
  framework: { asset_mapper: { paths: { lib/ui: ui }, excluded_patterns: ['%kernel.project_dir%/lib/ui/*.twig'] } }  # ui/Badge/Badge.css
  ```

- `templates/` alone: template found, CSS/JS left out.

## Anonymous components

A template without a class gets the `.css`/`.js` named after it, next to it, and is found in `ux_components_dir` by path:

```text
src_component/Notice/Notice.html.twig   →  <twig:Notice:Notice />   (Notice/index.html.twig → <twig:Notice />)
```

- Twig Components' `anonymous_template_directory` (`templates/components/`) is looked up first and a class of the same name wins over both. A template there gets no CSS (`templates/` is no AssetMapper path).
- A template next to a PHP file of the same name belongs to that class and is **no component**: `Page/Homepage/HomepageAction.html.twig` next to `HomepageAction.php` is not `<twig:Page:Homepage:HomepageAction>`.
- No `{{ controller }}`: name the controller yourself, `{{ stimulus_controller('Notice--Notice') }}`. Inside a class component, `controller` in an embedded anonymous component is the parent's.
- With `metadata_cache: true`, a new anonymous component or asset needs `cache:clear`; `debug:sdc` lists them `(anonymous)` after a rebuild.
- **Partials**: a template whose *file name* starts with `_` (`Feed/_row.html.twig`, `Feed/_stream.html.twig`) is an ordinary template, not a component — `include('Feed/_row.html.twig')`, `$twig->render('Feed/_stream.html.twig')`. `<twig:Feed:_row>` does not exist, a `_row.css` is never loaded; components a partial renders get their assets as usual. Only the file name counts, a `_partials/` directory still holds components. Same convention as Sass partials.

## Project structure convention

Three buckets; depth states ownership:

```text
src_component/
├── UI/        Button, Badge, LocaleSwitcher     generic, no domain knowledge
├── Layout/    TopBar, Footer                   page furniture
└── Page/
    └── Homepage/
        ├── Homepage.php / .html.twig / .css   the page component
        ├── HomepageAction.php / .html.twig    the route, co-located (make:sdc-component Page:Homepage --action)
        ├── Hero/                              private to Homepage
        ├── Projects/
        └── CTA/
```

**A component lives inside the component that owns it.** `Hero` exists only for `Homepage`, so it is `Page/Homepage/Hero/`; when a second page needs it, move it up to `Page/`, `UI/` or `Layout/`. The page fetches data and passes it down; sections stay dumb and trivially previewable. Deleting `Page/Homepage/` removes route, page, sections, markup, styles, behaviour and icons in one `rm -r`. Long tags (`<twig:Page:Homepage:Hero:Hero />`) are written once, inside `Homepage.html.twig`. Add a flat `Component/` bucket only for feature blocks several pages share that are neither `UI/` nor `Layout/`.

## Composition and slots

Plain TwigComponent; SDC adds nothing:

```twig
<twig:UI:Card:Card>
    <twig:block name="header"><twig:UI:Badge:Badge label="Draft" /></twig:block>
    <twig:block name="content"><p>{{ post.excerpt }}</p></twig:block>
</twig:UI:Card:Card>
```

`Card.css`, `Badge.css` and the outer component's CSS are each injected once. Props, `PreMount`/`PostMount`, `ExposeInTemplate`, `{% props %}`: see the twig-component skill.

## Migrating a classic component

From `src/Twig/Components/Alert.php` + `templates/components/Alert.html.twig` + `assets/styles/components/_alert.scss` + `assets/controllers/alert_controller.js`:

1. Create `src_component/UI/Alert/`, `git mv` the four files to `Alert.php`, `Alert.html.twig`, `Alert.css`, `Alert_controller.js`.
2. Namespace `App\Component\UI\Alert`; `#[AsTwigComponent]` → `#[AsSdcComponent]` (optional, documents intent); drop `template:`.
3. **Remove the `@import` from `app.scss`/`app.css`** — otherwise the CSS ships globally *and* per component.
4. Tag `<twig:Alert />` → `<twig:UI:Alert:Alert />`, or keep it with `#[AsSdcComponent('Alert')]`.
5. `data-controller="alert"` → `{{ controller }}` (now `UI--Alert--Alert`).
6. `php bin/console debug:sdc Alert`.
7. Optional: an SVG in `assets/icons/` used only here moves next to the class; `ux_icon('close')` keeps working.

Migrate `UI/` leaves first: fewest inbound references, each one shrinks the global stylesheet.

## Problems

| Symptom | Cause → fix |
|---|---|
| `another component already has this name` | two component attributes on one class → remove one |
| `Unknown component "Alert"` | the name is `UI:Alert:Alert` (every namespace level), or `component_namespace`/PSR-4 mismatch |
| `Unknown component "Notice"` for `src_component/Notice/Notice.html.twig` | the name follows the path: `Notice:Notice` |
| CSS next to the class not loaded, debug log *outside every AssetMapper path* | component outside `ux_components_dir` → move it or `#[Asset]` |
| Template next to the class ignored | an explicit `template:` wins → remove it or the file |
| `Alert.css` present but nothing injected | name mismatch (`alert.css`), or the component never rendered on that page |
| Anonymous component renders, its CSS does not | template in `templates/components/` → move to `ux_components_dir` |
| `Unknown component "Feed:_row"` | `_`-prefixed templates are partials → `include()` it |
