# Component Icons (experimental)

Read this when an SVG icon should live in a component's directory, when `ux_icon('x')` in a component template renders the global icon instead of the local file, or when using `ux:sdc:icons:import`.

Needs `symfony/ux-icons` 2.36.1+ or 3.x with its bundle enabled; otherwise the feature is **silently off** (the bundle removes its icon services). Experimental: the `icons` options, the `sdc:` names and the command are outside the 1.0 backward-compatibility promise.

## Contents

- Usage
- Resolution rules
- Full names
- `ux:sdc:icons:import`
- Configuration and cache
- Pattern: component-local icons
- Problems

## Usage

```text
src_component/UI/Alert/
├── Alert.php
├── Alert.html.twig
└── arrow.svg
```

```twig
{# Alert.html.twig #}
<twig:ux:icon name="arrow" class="w-4" />   {# UI/Alert/arrow.svg #}
{{ ux_icon('arrow') }}                      {# the same #}
{{ ux_icon('star') }}                       {# no star.svg here → global assets/icons/star.svg #}
<twig:ux:icon name="mdi:home" />            {# prefixed → global, untouched #}
```

There is no new Twig function. When Twig **compiles** a template under `ux_components_dir`, a node visitor rewrites a constant bare name to the component's full name (`'arrow'` → `'sdc:ui:alert:arrow'`); a registry in the ux-icons chain (priority 20, before the local and Iconify registries) serves `sdc:` names from the component directory with a fallback to the global icon. Rendering does no extra work. After enabling the feature or changing `subdir`, run `cache:clear` so compiled templates are rebuilt.

## Resolution rules

| Written in `UI/Alert/Alert.html.twig` | Resolves to |
|---|---|
| `ux_icon('arrow')`, `<twig:ux:icon name="arrow" />` | `UI/Alert/arrow.svg`, else the global `arrow` (`fallback_to_global`), else `IconNotFoundException` |
| `mdi:home` (prefixed) | the global icon, untouched |
| an alias from `ux_icons.aliases` | the alias, untouched |
| `ux_icon(iconName)`, `ux_icon('arrow-' ~ dir)`, `<twig:ux:icon :name="x" />` | **global** — not a constant, nothing is rewritten; use the full name in the expression |
| `sdc:form:text-input:eye` | `Form/TextInput/eye.svg`, from any template |

The lookup follows the file the name is *written* in (an icon in a block passed to another component still belongs to the writer). Templates outside `ux_components_dir` are never rewritten. Icon file names: lowercase letters, digits, dashes (`Arrow.svg`, `arrow_right.svg` are never found).

## Full names

`sdc:` + the directory path relative to `ux_components_dir`, each segment kebab-cased (`FormInput` → `form-input`, `HTMLEditor` → `html-editor`; `_`, space, `.` → `-`), joined with `:`, + the icon:

| File | Full name |
|---|---|
| `UI/Alert/arrow.svg` | `sdc:ui:alert:arrow` |
| `Form/TextInput/eye.svg` | `sdc:form:text-input:eye` |
| `logo.svg` (top level) | `sdc:logo` |

The name follows the directory: rename or move `Alert/` and every template that borrows `sdc:ui:alert:arrow` breaks (the owner's bare `arrow` keeps working). An icon several components share belongs in `assets/icons/`. The `sdc` prefix is reserved; do not configure an icon set or directory of that name (`ux_icons.icon_sets.sdc.icon_attributes` for default attributes is fine).

## `ux:sdc:icons:import`

```bash
php bin/console ux:sdc:icons:import UI/Alert mdi:home mdi:close            # → UI/Alert/home.svg, close.svg
php bin/console ux:sdc:icons:import UI:Alert:Alert tabler:arrow-right --as=arrow   # component name; --as needs one icon
php bin/console ux:sdc:icons:import UI/Alert mdi:home --force               # overwrite
```

`component` is a directory relative to `ux_components_dir` or an exact component name (`UI:Alert:Alert`, not `Alert`); a component outside the directory is refused. Existing files are skipped without `--force`. It prints the bare usage and the full name. `ux:icons:import` is unchanged and writes to `ux_icons.icon_dir`.

## Configuration and cache

```yaml
ux_sdc:
    icons:
        enabled: true
        subdir: ''                # 'icons' → UI/Alert/icons/arrow.svg
        fallback_to_global: true  # false: a bare name the component lacks throws
ux_icons:
    icon_sets:
        sdc: { icon_attributes: { class: 'icon' } }
```

ux-icons' cache, `ignore_not_found` and `default_icon_attributes` apply. ux-icons 3 includes component icons in `cache:warmup` / `ux:icons:warm-cache`; on 2.x an icon is cached on first render. In debug, component icons are read from their file on every render, so an edited SVG shows at once; an edited *global* icon in `assets/icons/` still needs `bin/console cache:pool:clear .ux_icons.cache`.

## Pattern: component-local icons

Keep names generic inside the component (`icon`, `close`, `arrow`): the full name is already unique. Promote an icon to `assets/icons/` the moment a second component needs it; both keep using the bare name through the fallback. Branch dynamic icons on constants (`{% if %}` around two `ux_icon()` calls) or write the full name into the expression. Page-local sections follow the same rule: `Page/Homepage/Hero/badge.svg` is `sdc:page:homepage:hero:badge`.

## Problems

| Symptom | Cause → fix |
|---|---|
| Global icon rendered instead of the local file | ux-icons < 2.36.1 or bundle disabled (`debug:container ux_sdc.icons.registry`); template outside `ux_components_dir`; template compiled before enabling → `cache:clear`; non-constant, aliased or prefixed name; `subdir` mismatch; file name not lowercase-digits-dashes |
| `The component icon "sdc:…" does not exist` | `fallback_to_global: false` and no file → import it or keep the fallback |
| Borrowed icon broke | its component directory was renamed → use `assets/icons/` for shared icons |
| `… is neither a component nor a directory inside …` | pass `UI/Alert` or the exact name `UI:Alert:Alert` |
| `ux:sdc:icons:import` missing from `list` | no Iconify service (ux-icons too old or bundle off) |
| Edited SVG not showing | component icon: a stale compiled template (`cache:clear`); global icon: `cache:pool:clear .ux_icons.cache` |
