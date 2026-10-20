# Second Brain

*Last synthesized: 2026-10-19 | 1116 files | 25 concept pages | offline, zero tokens*

> Raw sources -> readmenator wiki -> links (Karpathy LLM Wiki Pattern, deterministic).
> Start here, then open one community page. Prefer grep over full reads.

## Vault Overview

The codebase centres on `logging.py`, [`utils.py`](https://github.com/grisuno/LazyOwn/blob/5f10e2fad6eab99d413e7b05f0f036188c284bf8/utils.py), `lazy_loop.py`. Architecturally it is 6 layers, dominant utility (663 files) across 25 import-based communities. Recorded risk surface: 0 security findings and 77 dependency cycles.

Surprising tissue lives between modules: autonomous_daemon, cli/commands, cli: 20 extracted cross-community imports and 0 inferred bridges. Follow `connections.json` sorted by strength before refactoring.

Open work clusters around documentation (88% file coverage), 0 security findings, 20 taint paths, and 5 suggested exploration questions in `queries.md`.

## Stats

| Metric | Value |
|--------|-------|
| Files | 1116 |
| Symbols | 20876 |
| Resolved imports | 4708 |
| Languages | asm, c, cpp, cs, h, js, lua, php, py, sh |
| Communities | 25 |
| Doc coverage | 88% (987/1116 files) |
| Security findings | 0 |
| Estimated read cost | ~807531 tokens (chars/4, offline so $0) |
| Large files (>256KB, maybe generated) | 9: [`lazyc2.py`](https://github.com/grisuno/LazyOwn/blob/5f10e2fad6eab99d413e7b05f0f036188c284bf8/lazyc2.py), `lazy_loop.py`, `lazyown_mcp.py`, `mcp_generated_tools.py`, `3d-force-graph-1.73.4.min.js` (+4 more) |

## Reading Order

1. Skim Stats and God Nodes below for blast radius.
2. Open the largest community page first, then follow Connections.
3. Use `queries.md` for the next question; log the answer there.

```
grep -rn '<keyword>' index.md community_*.md
readmenator query "<question>" --target LazyOwn
```

## Concept Wiki

- [modules: autonomous_daemon (166 files, cohesion 0.56)](community_0_modules_autonomous_daemon)
- [cli/commands (165 files, cohesion 0.55)](community_1_cli_commands)
- [cli (113 files, cohesion 0.55)](community_2_cli)
- [modules: lazy_loop (111 files, cohesion 0.59)](community_3_modules_lazy_loop)
- [modules: lazyc2 (82 files, cohesion 0.50)](community_4_modules_lazyc2)
- [static/js (56 files, cohesion 0.48)](community_5_static_js)
- [lazygui/panels (54 files, cohesion 0.94)](community_6_lazygui_panels)
- [modules: lazyown_facts (29 files, cohesion 0.41)](community_7_modules_lazyown_facts)
- [modules: surface_graph (15 files, cohesion 0.50)](community_8_modules_surface_graph)
- [modules: dashboard_engine (13 files, cohesion 0.39)](community_9_modules_dashboard_engine)
- [skills/claude_md_orchestrator (13 files, cohesion 0.78)](community_10_skills_claude_md_orchestrator)
- [skills/hermes-lazyown (12 files, cohesion 0.57)](community_11_skills_hermes_lazyown)
- [modules: opsec_scorer (9 files, cohesion 0.53)](community_12_modules_opsec_scorer)
- [modules: kerberos_core (7 files, cohesion 0.88)](community_13_modules_kerberos_core)
- [modules: saas_attacks (7 files, cohesion 0.86)](community_14_modules_saas_attacks)
- [modules: polymorphic_engine (6 files, cohesion 0.83)](community_15_modules_polymorphic_engine)
- [contrib/legacy (5 files, cohesion 0.80)](community_16_contrib_legacy)
- [tests (4 files, cohesion 1.00)](community_17_tests)
- [scripts: journal (3 files, cohesion 1.00)](community_18_scripts_journal)
- [modules/backdoor (2 files, cohesion 1.00)](community_19_modules_backdoor)
- [poc_tui (2 files, cohesion 1.00)](community_20_poc_tui)
- [scripts: check_contract_manifest (2 files, cohesion 1.00)](community_21_scripts_check_contract_manifest)
- [scripts: migrate_lazyown (2 files, cohesion 1.00)](community_22_scripts_migrate_lazyown)
- [tools (2 files, cohesion 1.00)](community_23_tools)
- [orphans (236 files, cohesion 0.00)](community_24_orphans)

## God Nodes

| File | Score |
|------|-------|
| [`core/logging.py`](https://github.com/grisuno/LazyOwn/blob/5f10e2fad6eab99d413e7b05f0f036188c284bf8/core/logging.py) | 285.2 |
| [`utils.py`](https://github.com/grisuno/LazyOwn/blob/5f10e2fad6eab99d413e7b05f0f036188c284bf8/utils.py) | 218.4 |
| [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/5f10e2fad6eab99d413e7b05f0f036188c284bf8/modules/lazy_loop.py) | 207.3 (large, maybe generated) |
| [`skills/lazyown_mcp.py`](https://github.com/grisuno/LazyOwn/blob/5f10e2fad6eab99d413e7b05f0f036188c284bf8/skills/lazyown_mcp.py) | 200.6 (large, maybe generated) |
| [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/5f10e2fad6eab99d413e7b05f0f036188c284bf8/cli/commands/_base.py) | 186.7 |

## Strongest Connections

- 2 -> 1: depends_on (strength 0.9, EXTRACTED)
- 7 -> 0: depends_on (strength 0.9, EXTRACTED)
- 2 -> 0: depends_on (strength 0.9, EXTRACTED)
- 1 -> 5: depends_on (strength 0.9, EXTRACTED)
- 1 -> 7: depends_on (strength 0.9, EXTRACTED)
- 2 -> 3: depends_on (strength 0.9, EXTRACTED)
- 13 -> 1: depends_on (strength 0.9, EXTRACTED)
- 5 -> 0: depends_on (strength 0.9, EXTRACTED)
- 5 -> 3: depends_on (strength 0.9, EXTRACTED)
- 4 -> 1: depends_on (strength 0.9, EXTRACTED)

## Navigation Tips

- Obsidian Graph View works: every community page links back here.
- `connections.json` is machine-readable for GraphRAG pipelines.
- `REPORT.md` states what was extracted vs inferred and current limits.
- Regenerate offline: `readmenator . --rebuild` (no network, no tokens).
