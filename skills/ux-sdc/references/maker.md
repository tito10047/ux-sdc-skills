# `make:sdc-component` and the Page Workflow

Read this before running `make:sdc-component`, when a generated page 404s or renders blank, or when the maker stops or warns.

## Contents

- Command and options
- Generated files
- Nesting
- `--action`: a routed page
- The page workflow
- Non-interactive mode prints a warning
- Names PHP rejects (the maker refuses them)
- Problems

## Command and options

```bash
php bin/console make:sdc-component [name] [--stimulus] [--action] [--route-path=PATH] [--layout=TEMPLATE] [--css-layer=LAYER]
```

| Option | Effect |
|---|---|
| `name` | `UI:Alert` or `UI/Alert`; every segment but the last becomes a directory and namespace level. Asked when omitted. |
| `--stimulus` | also `<Name>_controller.js`. Asked interactively (default yes); never generated with `--no-interaction`. Fails without StimulusBundle (the template would call `stimulus_controller()`). |
| `--action` | also a routed page: `<Name>Action.php` + `<Name>Action.html.twig`. Asked interactively (default no). |
| `--route-path=/x` | route path instead of the derived one; implies `--action`; must start with `/`. |
| `--layout=admin.html.twig` | template the page extends instead of the detected one; implies `--action`. |
| `--css-layer=components` | wrap the generated CSS rule in `@layer components { … }` (`components.ui` for a sublayer); default from `ux_sdc.maker.css_layer`; `--css-layer=` (empty) forces no layer. Declare the layer order in the application's styles yourself. |

Needs `symfony/maker-bundle` and `component_namespace`. The maker stops before writing anything when `component_namespace` is null, not autoloaded, or mapped by Composer to another directory than `ux_components_dir` — the message names the setting to fix.

## Generated files

`make:sdc-component UI:Alert --stimulus` writes `src_component/UI/Alert/`:

| File | Content |
|---|---|
| `Alert.php` | `#[AsSdcComponent] final class Alert {}` in `App\Component\UI\Alert` |
| `Alert.html.twig` | `<div {{ attributes.defaults({class: 'alert'}).defaults(stimulus_controller(controller)) }}>` with a Twig comment (the `.defaults(stimulus_controller(controller))` part only with `--stimulus`) |
| `Alert.css` | `.alert { }` — **unlayered** by default, kebab-cased class (`DatePicker` → `.date-picker`); wrapped in `@layer X { }` with `--css-layer` / `maker.css_layer`; see [assets.md](assets.md#component-css-and-cascade-layers) |
| `Alert_controller.js` | `/* stimulusFetch: 'lazy' */`, empty `connect()`, a comment that `…ValueChanged()` does not fire for the capitalised name |

The generated code is not covered by the bundle's BC promise; edit it freely.

## Nesting

| Command | Directory | Tag |
|---|---|---|
| `make:sdc-component Alert` | `Alert/` | `<twig:Alert:Alert />` |
| `make:sdc-component UI:Button` | `UI/Button/` | `<twig:UI:Button:Button />` |
| `make:sdc-component Page:Homepage:Hero` | `Page/Homepage/Hero/` | `<twig:Page:Homepage:Hero:Hero />` |

Any depth, which is what makes page-local sections practical (see [components.md](components.md#project-structure-convention)).

## `--action`: a routed page

```bash
php bin/console make:sdc-component Page:Homepage --action
```

adds to `src_component/Page/Homepage/`:

```php
// HomepageAction.php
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
{# HomepageAction.html.twig #}
{% extends 'base.html.twig' %}
{% block body %}<twig:Page:Homepage:Homepage />{% endblock %}
```

- **Route path**: the name, each segment kebab-cased, a leading `Page` dropped — `Page:Homepage` → `/homepage`, `Page:Blog:BlogPost` → `/blog/blog-post`, `Admin:Dashboard` → `/admin/dashboard`. **Route name** as `make:controller` would give it: `app_homepage`, `app_blog_blog_post`. `--route-path=/` for the front page.
- **Layout**: `layout.html.twig` if Twig finds it, else `base.html.twig`; **block** `content` if that template has it (also inherited), else `body`. Flex skeleton: `base.html.twig` / `body`. Create `templates/layout.html.twig` with a `content` block once and every later page uses it. Neither template, or neither block → the maker stops and says so.
- `render()` resolves `Page/Homepage/HomepageAction.html.twig` because `ux_components_dir` is a Twig path. The page template is **not** an anonymous component (it sits next to `HomepageAction.php`).
- **Route loading**: the `type: ux_sdc` import or `routing.controllers` (7.4+), see [setup.md](setup.md#installation-without-the-recipe). The maker prints the import, or says it is there when `config/routes/ux_sdc.yaml` exists. With `ux_sdc.routing.enabled: false` it prints a plain `type: attribute` import of the directory instead.

## The page workflow

1. `make:sdc-component Page:Homepage --action` — the page and its route.
2. `make:sdc-component Page:Homepage:Hero`, `…:Projects`, `…:CTA` — its sections, straight into its directory.
3. Compose in `Homepage.html.twig`; fetch data in `Homepage.php` and pass it down:

```twig
<div {{ attributes.defaults({ class: 'homepage' }) }}>
    <twig:Page:Homepage:Hero :headline="headline" />
    <twig:Page:Homepage:Projects :projects="this.featuredProjects" />
    <twig:Page:Homepage:CTA />
</div>
```

The page ships exactly `Homepage.css` + `Hero.css` + `Projects.css` + `CTA.css`. Keep the `Action` class dependency-free and untested; test the page component. Inject a repository into a section only when it owns an independent concern.

## Non-interactive mode prints a warning

```
 [WARNING] "make:sdc-component" is not meant to be run in non-interactive mode.
```

MakerBundle prints this for **every** `make:*` command run with `--no-interaction`, `-n`, or without a TTY (scripts, CI, agents). Nothing is skipped: the files are generated as the flags say; without `--stimulus` / `--action` there is no controller and no page. Ignore it; do not rerun interactively or add flags because of it.

## Names PHP rejects (the maker refuses them)

The last segment becomes the class name, and the class, directory and files share it. A PHP keyword or reserved type name would be `final class List`, which breaks every command and page (every class in `ux_components_dir` is a service). The maker **refuses it before writing anything** — as an argument and at its own name prompt, which asks again:

```
"List" is a reserved keyword and thus cannot be used as class name in PHP. The class of a component is
named like its directory and its files (List/List.php, List.html.twig, List.css), so the component needs another name.
```

Pick another name up front rather than discover it there:

| Rejected (any case) | |
|---|---|
| Keywords | `Abstract` `And` `Array` `As` `Break` `Callable` `Case` `Catch` `Class` `Clone` `Const` `Continue` `Declare` `Default` `Die` `Do` `Echo` `Else` `ElseIf` `Empty` `EndDeclare` `EndFor` `EndForeach` `EndIf` `EndSwitch` `EndWhile` `Eval` `Exit` `Extends` `Final` `Finally` `Fn` `For` `Foreach` `Function` `Global` `Goto` `If` `Implements` `Include` `InstanceOf` `InsteadOf` `Interface` `Isset` `List` `Match` `Namespace` `New` `Or` `Print` `Private` `Protected` `Public` `Readonly` `Require` `Return` `Static` `Switch` `Throw` `Trait` `Try` `Unset` `Use` `Var` `While` `Xor` `Yield` |
| Reserved types | `Bool` `False` `Float` `Int` `Iterable` `Mixed` `Never` `Null` `Object` `Parent` `Self` `String` `True` `Void` |

Use `ItemList`, `TodoList`, `StringField`, `DefaultLayout`, `ClassBadge`, `Switcher`. `Enum`, `Resource`, `Numeric` are accepted. A reserved word as a *directory* segment (`UI:List:Item`) is accepted and compiles on PHP 8. A class written by hand with such a name (no maker) still fails with *unexpected token "list", expecting identifier* / *Cannot use "String" as a class name as it is reserved*.

## Problems

| Symptom | Cause → fix |
|---|---|
| `[WARNING] … not meant to be run in non-interactive mode` | MakerBundle, harmless |
| *"X" is a reserved keyword and thus cannot be used as class name* | the maker refused a reserved word → another name |
| Hand-written class: *unexpected token "list"* / *Cannot use "String" as a class name* | reserved word → rename class, directory and files |
| *The cascade layer "…" is not a layer name* | `--css-layer` / `maker.css_layer` must be CSS identifiers, dots for sublayers |
| *The "name" argument is required in non-interactive mode* | pass the name with `--no-interaction` |
| Page 404s | route not loaded → `config/routes/ux_sdc.yaml` (or `routing.controllers` on 7.4+); `debug:router app_homepage`; `ux_sdc.routing.enabled` not `false` |
| *The action template has no layout to extend* | neither `layout.html.twig` nor `base.html.twig` → `--layout=` |
| *has none of the blocks "content", "body"* | add one to the layout or `--layout=` |
| *--stimulus generates a template that calls stimulus_controller()* | install `symfony/stimulus-bundle` or drop `--stimulus` |
| Class written to another directory than template and CSS | `component_namespace` ↔ PSR-4 mismatch (the maker now stops before writing) |
| Page at `/en`, route `app.<name>`, blank page | generated by ux-sdc < 1.0, see [upgrade-from-0.4.md](upgrade-from-0.4.md) |
