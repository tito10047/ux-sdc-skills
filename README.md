# UX SDC Agent Skills

An AI agent skill for [`tito10047/ux-sdc`](https://github.com/tito10047/ux-sdc) — the Symfony bundle that implements the **Single Directory Component** pattern for Symfony UX.

Give your coding agent accurate knowledge of how SDC components are discovered, how their assets reach the browser, and which traps the bundle sets along the way — instead of letting it guess from the package name.

## What it covers

| Area | Contents |
|---|---|
| Setup | `ux_components_dir` ↔ `component_namespace` PSR-4 pairing, the `render_component_assets()` placeholder, Stimulus controller paths, excluding templates from the public asset map |
| Conventions | `UI/` / `Layout/` / `Page/` layout with page-local nesting, component name derivation (`App\Component\UI\Alert\Alert` → `<twig:UI:Alert:Alert />`), exact-filename auto-discovery |
| Page workflow | `make:sdc-component Page:Homepage --action`, co-located controllers, nested sections, the derived route (`/homepage`) and detected layout, and the routing config that makes it work |
| Maker | what each generated file looks like (unlayered CSS, `final` class), MakerBundle's harmless `--no-interaction` warning, and the PHP reserved words a component must not be named after |
| Assets | `#[AsSdcComponent(css:, js:)]`, repeatable `#[Asset]`, priority, HTML attributes, ES module scripts, font/image preloads, CSP nonces, `AssetRegistry` dedup, `Link: preload` headers |
| Stimulus | `{{ controller }}` and how it is named (from 1.0 without the `Stimulus` trait + `ComponentNamespaceInterface`), targets/actions/values, passing a target or action to a nested `<twig:…>` with the `{{ ...spread }}`, and what capitals in controller names break (value callbacks, outlet property names) |
| Icons | component-local SVG icons (1.0+, experimental): the compile-time rewrite of bare names, `sdc:` full names, `ux:sdc:icons:import`, the `ux_sdc.icons` options and their failure modes |
| Live Components & Turbo | the `X-SDC-Assets` header (JSON, 1.0+; `X-SDC-Assets-CSS` / `-JS` before), the `sdc_loader_controller`, Turbo Frames/Streams and `data-turbo-track`, deferred components |
| Dev vs prod | `metadata_cache`: compiler-pass metadata cache vs runtime resolution, chosen by `kernel.debug` rather than the environment name, and why "works in dev, not in prod" is almost always a stale cache |
| Diagnostics | `debug:sdc` (the first command to run, also for Stimulus wiring — not `debug:config stimulus`), the `ux_sdc` log channel and the web profiler panel |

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
├── SKILL.md                  Core concepts, setup, naming, assets, Stimulus, Live
└── references/
    ├── api.md                Attributes, services, events, Twig, maker, config
    ├── patterns.md           Project structure, page actions, outlets, Live, migration
    └── gotchas.md            Failure modes, root causes, debugging checklist
```

`SKILL.md` is what the agent loads first; the references are read on demand.

## Companion skills

This skill covers only what SDC adds. For the Symfony UX packages underneath it — TwigComponent, LiveComponent, Stimulus, Turbo, UX Icons, UX Map — use [`smnandre/symfony-ux-skills`](https://github.com/smnandre/symfony-ux-skills), whose structure this repository follows.

## License

MIT. See [LICENSE](LICENSE).
