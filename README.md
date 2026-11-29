# UX SDC Agent Skills

An AI agent skill for [`tito10047/ux-sdc`](https://github.com/tito10047/ux-sdc) — the Symfony bundle that implements the **Single Directory Component** pattern for Symfony UX.

Give your coding agent accurate knowledge of how SDC components are discovered, how their assets reach the browser, and which traps the bundle sets along the way — instead of letting it guess from the package name.

## What it covers

| Area | Contents |
|---|---|
| Setup | `ux_components_dir` ↔ `component_namespace` PSR-4 pairing, the `render_component_assets()` placeholder after the import map, the route import, the full `ux_sdc` configuration, `metadata_cache`, CSP nonces |
| Components | one attribute per class, name derivation (`App\Component\UI\Alert\Alert` → `<twig:UI:Alert:Alert />`), exact-filename discovery, anonymous components, the `UI/` / `Layout/` / `Page/` structure with page-local nesting, migration |
| Assets | `#[Asset]` (css/js/font/image, priority, attributes), `#[Asset(component:)]` for components inserted later, `AssetRegistry::isolate()`, Sass through sass-bundle, ES module scripts and relative imports, unlayered component CSS vs cascade layers, design tokens, vendor libraries |
| Stimulus | `{{ controller }}` without trait or interface, targets on nested `<twig:…>` via `{{ ...spread }}`, what capitals in controller names break (value callbacks, outlet properties), controller paths |
| Live Components & Turbo | the loader the bundle attaches to `<body>`, the `X-SDC-Assets` header, Turbo Drive `data-turbo-track`, Frames and Streams, SSE, deferred components |
| Maker | `make:sdc-component` and `--action` pages (derived route, detected layout), `--css-layer`, the page workflow, MakerBundle's harmless `--no-interaction` warning, the PHP reserved words it refuses |
| Icons | component-local SVG icons (experimental): bare names rewritten at compile time, `sdc:` full names, `ux:sdc:icons:import` |
| Diagnostics | `debug:sdc` first (also for Stimulus wiring), the profiler panel, log messages, stale metadata cache in prod, testing, a symptom table |
| Upgrade | everything that differs on ux-sdc 0.4 and what to change for 1.0 |

Every claim in the skill was verified against the bundle's source and against Symfony's own code.

## Install

### Claude Code

```
/plugin marketplace add tito10047/ux-sdc-skills
/plugin install ux-sdc-skills
```

### Other agents

The skill is a plain directory of Markdown following the [agentskills.io](https://agentskills.io) layout. Clone it and point your tool at `skills/ux-sdc/`:

```bash
git clone https://github.com/tito10047/ux-sdc-skills.git
```

`AGENTS.md`, `CLAUDE.md` and `llms.txt` are provided for agents that read those conventions.

## Layout

```text
skills/ux-sdc/
├── SKILL.md                      Overview, setup, the rules that prevent most failures, quick reference, navigation
└── references/                   One file per domain, loaded on demand; each has a table of contents and a symptom table
    ├── setup.md                  Installation, configuration reference, metadata_cache, CSP, what the bundle prepends
    ├── components.md             Attributes, naming, co-located files, templates, anonymous components, structure, migration
    ├── assets.md                 #[Asset], #[Asset(component:)], isolate(), Sass, ES modules, fonts/images, cascade layers
    ├── stimulus.md               {{ controller }}, nested targets via spread, capitals (values, outlets), controller paths
    ├── live-and-turbo.md         Loader controller, X-SDC-Assets header, Turbo Drive/Frames/Streams, deferred components
    ├── maker.md                  make:sdc-component, --action pages, the page workflow, warnings, names PHP rejects
    ├── icons.md                  Component-local SVG icons (experimental), sdc: names, ux:sdc:icons:import
    ├── diagnostics.md            debug:sdc, profiler panel, logs, dev vs prod, testing, symptom table
    └── upgrade-from-0.4.md       Everything that differs on 0.4 and what to change when upgrading
```

`SKILL.md` (about 150 lines) is what the agent loads first; it says which reference to read for which task, following the [Agent Skills](https://agentskills.io/specification) guidance on progressive disclosure.

## Companion skills

This skill covers only what SDC adds. For the Symfony UX packages underneath it — TwigComponent, LiveComponent, Stimulus, Turbo, UX Icons, UX Map — use [`smnandre/symfony-ux-skills`](https://github.com/smnandre/symfony-ux-skills).

## License

MIT. See [LICENSE](LICENSE).
