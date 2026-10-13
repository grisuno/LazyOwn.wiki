# Second Brain

*Last synthesized: 2026-10-13 | 1014 files | 24 concept pages | offline, zero tokens*

> Raw sources -> readmenator wiki -> links (Karpathy LLM Wiki Pattern, deterministic).
> Start here, then open one community page. Prefer grep over full reads.

## Vault Overview

The codebase centres on `logging.py`, [`utils.py`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/utils.py), `_base.py`. Architecturally it is 6 layers, dominant utility (620 files) across 24 import-based communities. Recorded risk surface: 0 security findings and 34 dependency cycles.

Surprising tissue lives between cli/commands, modules: lazyc2, modules: autonomous_daemon: 20 extracted cross-community imports and 0 inferred bridges. Follow `connections.json` sorted by strength before refactoring.

Open work clusters around documentation (87% file coverage), 0 security findings, 20 taint paths, and 5 suggested exploration questions in `queries.md`.

## Stats

| Metric | Value |
|--------|-------|
| Files | 1014 |
| Symbols | 19520 |
| Resolved imports | 4145 |
| Languages | asm, c, cpp, cs, h, js, lua, php, py, sh |
| Communities | 24 |
| Doc coverage | 87% (887/1014 files) |
| Security findings | 0 |
| Estimated read cost | ~760056 tokens (chars/4, offline so $0) |
| Large files (>256KB, maybe generated) | 9: [`lazyc2.py`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/lazyc2.py), `lazy_loop.py`, `lazyown_mcp.py`, `mcp_generated_tools.py`, `3d-force-graph-1.73.4.min.js` (+4 more) |

## Reading Order

1. Skim Stats and God Nodes below for blast radius.
2. Open the largest community page first, then follow Connections.
3. Use `queries.md` for the next question; log the answer there.

```
grep -rn '<keyword>' index.md community_*.md
readmenator query "<question>" --target LazyOwn
```

## Concept Wiki

- [cli/commands (139 files, cohesion 0.57)](community_0_cli_commands)
- [modules: lazyc2 (125 files, cohesion 0.50)](community_1_modules_lazyc2)
- [modules: autonomous_daemon (118 files, cohesion 0.53)](community_2_modules_autonomous_daemon)
- [cli: dashboard_tui (102 files, cohesion 0.54)](community_3_cli_dashboard_tui)
- [modules: lazy_loop (68 files, cohesion 0.60)](community_4_modules_lazy_loop)
- [lazygui/panels (54 files, cohesion 0.94)](community_5_lazygui_panels)
- [modules: estorides_importer (50 files, cohesion 0.47)](community_6_modules_estorides_importer)
- [static/js (29 files, cohesion 0.48)](community_7_static_js)
- [cli: banner_config (29 files, cohesion 0.46)](community_8_cli_banner_config)
- [skills/claude_md_orchestrator (17 files, cohesion 0.80)](community_9_skills_claude_md_orchestrator)
- [modules: surface_graph (15 files, cohesion 0.53)](community_10_modules_surface_graph)
- [modules: kerberos_core (7 files, cohesion 0.88)](community_11_modules_kerberos_core)
- [modules: saas_attacks (7 files, cohesion 0.86)](community_12_modules_saas_attacks)
- [skills/hermes-lazyown (7 files, cohesion 0.85)](community_13_skills_hermes_lazyown)
- [modules: polymorphic_engine (6 files, cohesion 0.83)](community_14_modules_polymorphic_engine)
- [contrib/legacy (5 files, cohesion 0.80)](community_15_contrib_legacy)
- [scripts: journal (3 files, cohesion 1.00)](community_16_scripts_journal)
- [modules/backdoor (2 files, cohesion 1.00)](community_17_modules_backdoor)
- [poc_tui (2 files, cohesion 1.00)](community_18_poc_tui)
- [scripts: check_contract_manifest (2 files, cohesion 1.00)](community_19_scripts_check_contract_manifest)
- [scripts: migrate_lazyown (2 files, cohesion 1.00)](community_20_scripts_migrate_lazyown)
- [test (2 files, cohesion 1.00)](community_21_test)
- [tools (2 files, cohesion 1.00)](community_22_tools)
- [orphans (221 files, cohesion 0.00)](community_23_orphans)

## God Nodes

| File | Score |
|------|-------|
| [`core/logging.py`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/core/logging.py) | 243.2 |
| [`utils.py`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/utils.py) | 212.4 |
| [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/cli/commands/_base.py) | 182.7 |
| [`skills/lazyown_mcp.py`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/skills/lazyown_mcp.py) | 182.0 (large, maybe generated) |
| [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/modules/lazy_loop.py) | 162.5 (large, maybe generated) |

## Strongest Connections

- 3 -> 0: depends_on (strength 0.9, EXTRACTED)
- 0 -> 4: depends_on (strength 0.9, EXTRACTED)
- 1 -> 6: depends_on (strength 0.9, EXTRACTED)
- 1 -> 8: depends_on (strength 0.9, EXTRACTED)
- 8 -> 0: depends_on (strength 0.9, EXTRACTED)
- 3 -> 1: depends_on (strength 0.9, EXTRACTED)
- 11 -> 0: depends_on (strength 0.9, EXTRACTED)
- 1 -> 0: depends_on (strength 0.9, EXTRACTED)
- 1 -> 2: depends_on (strength 0.9, EXTRACTED)
- 2 -> 0: depends_on (strength 0.9, EXTRACTED)

## Navigation Tips

- Obsidian Graph View works: every community page links back here.
- `connections.json` is machine-readable for GraphRAG pipelines.
- `REPORT.md` states what was extracted vs inferred and current limits.
- Regenerate offline: `readmenator . --rebuild` (no network, no tokens).
