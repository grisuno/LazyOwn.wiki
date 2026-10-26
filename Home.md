# Second Brain

*Last synthesized: 2026-10-26 | 1186 files | 24 concept pages | offline, zero tokens*

> Raw sources -> readmenator wiki -> links (Karpathy LLM Wiki Pattern, deterministic).
> Start here, then open one community page. Prefer grep over full reads.

## Vault Overview

The codebase centres on `logging.py`, [`utils.py`](https://github.com/grisuno/LazyOwn/blob/a2fa9e276b967bfff024185bccb62a4d52a96707/utils.py), `lazy_loop.py`. Architecturally it is 6 layers, dominant utility (700 files) across 24 import-based communities. Recorded risk surface: 0 security findings and 136 dependency cycles.

Surprising tissue lives between modules: autonomous_daemon, cli/commands, cli: 20 extracted cross-community imports and 0 inferred bridges. Follow `connections.json` sorted by strength before refactoring.

Open work clusters around documentation (89% file coverage), 0 security findings, 20 taint paths, and 5 suggested exploration questions in `queries.md`.

## Stats

| Metric | Value |
|--------|-------|
| Files | 1186 |
| Symbols | 22271 |
| Resolved imports | 5098 |
| Languages | asm, c, cpp, cs, h, js, lua, php, py, sh |
| Communities | 24 |
| Doc coverage | 89% (1060/1186 files) |
| Security findings | 0 |
| Estimated read cost | ~852687 tokens (chars/4, offline so $0) |
| Large files (>256KB, maybe generated) | 9: [`lazyc2.py`](https://github.com/grisuno/LazyOwn/blob/a2fa9e276b967bfff024185bccb62a4d52a96707/lazyc2.py), `lazy_loop.py`, `lazyown_mcp.py`, `mcp_generated_tools.py`, `3d-force-graph-1.73.4.min.js` (+4 more) |

## Reading Order

1. Skim Stats and God Nodes below for blast radius.
2. Open the largest community page first, then follow Connections.
3. Use `queries.md` for the next question; log the answer there.

```
grep -rn '<keyword>' index.md community_*.md
readmenator query "<question>" --target LazyOwn
```

## Concept Wiki

- [modules: autonomous_daemon (186 files, cohesion 0.57)](community_0_modules_autonomous_daemon)
- [cli/commands (155 files, cohesion 0.52)](community_1_cli_commands)
- [cli (126 files, cohesion 0.55)](community_2_cli)
- [modules: lazy_loop (126 files, cohesion 0.56)](community_3_modules_lazy_loop)
- [modules: lazyc2 (67 files, cohesion 0.47)](community_4_modules_lazyc2)
- [modules: world_model (63 files, cohesion 0.40)](community_5_modules_world_model)
- [lazygui/panels (54 files, cohesion 0.94)](community_6_lazygui_panels)
- [modules: lazyown_facts (46 files, cohesion 0.58)](community_7_modules_lazyown_facts)
- [static/js (28 files, cohesion 0.45)](community_8_static_js)
- [skills/claude_md_orchestrator (23 files, cohesion 0.73)](community_9_skills_claude_md_orchestrator)
- [core (22 files, cohesion 0.43)](community_10_core)
- [modules: opsec_scorer (14 files, cohesion 0.43)](community_11_modules_opsec_scorer)
- [modules: kerberos_core (7 files, cohesion 0.88)](community_12_modules_kerberos_core)
- [modules: saas_attacks (7 files, cohesion 0.86)](community_13_modules_saas_attacks)
- [modules: polymorphic_engine (6 files, cohesion 0.83)](community_14_modules_polymorphic_engine)
- [contrib/legacy (5 files, cohesion 0.80)](community_15_contrib_legacy)
- [tests (4 files, cohesion 1.00)](community_16_tests)
- [scripts: journal (3 files, cohesion 1.00)](community_17_scripts_journal)
- [modules/backdoor (2 files, cohesion 1.00)](community_18_modules_backdoor)
- [poc_tui (2 files, cohesion 1.00)](community_19_poc_tui)
- [scripts: check_contract_manifest (2 files, cohesion 1.00)](community_20_scripts_check_contract_manifest)
- [scripts: migrate_lazyown (2 files, cohesion 1.00)](community_21_scripts_migrate_lazyown)
- [tools (2 files, cohesion 1.00)](community_22_tools)
- [orphans (234 files, cohesion 0.00)](community_23_orphans)

## God Nodes

| File | Score |
|------|-------|
| [`core/logging.py`](https://github.com/grisuno/LazyOwn/blob/a2fa9e276b967bfff024185bccb62a4d52a96707/core/logging.py) | 311.2 |
| [`utils.py`](https://github.com/grisuno/LazyOwn/blob/a2fa9e276b967bfff024185bccb62a4d52a96707/utils.py) | 236.6 |
| [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/a2fa9e276b967bfff024185bccb62a4d52a96707/modules/lazy_loop.py) | 230.5 (large, maybe generated) |
| [`skills/lazyown_mcp.py`](https://github.com/grisuno/LazyOwn/blob/a2fa9e276b967bfff024185bccb62a4d52a96707/skills/lazyown_mcp.py) | 202.6 (large, maybe generated) |
| [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/a2fa9e276b967bfff024185bccb62a4d52a96707/cli/commands/_base.py) | 194.7 |

## Strongest Connections

- 2 -> 1: depends_on (strength 0.9, EXTRACTED)
- 1 -> 3: depends_on (strength 0.9, EXTRACTED)
- 7 -> 3: depends_on (strength 0.9, EXTRACTED)
- 7 -> 0: depends_on (strength 0.9, EXTRACTED)
- 8 -> 3: depends_on (strength 0.9, EXTRACTED)
- 2 -> 0: depends_on (strength 0.9, EXTRACTED)
- 1 -> 10: depends_on (strength 0.9, EXTRACTED)
- 2 -> 3: depends_on (strength 0.9, EXTRACTED)
- 12 -> 1: depends_on (strength 0.9, EXTRACTED)
- 10 -> 0: depends_on (strength 0.9, EXTRACTED)

## Navigation Tips

- Obsidian Graph View works: every community page links back here.
- `connections.json` is machine-readable for GraphRAG pipelines.
- `REPORT.md` states what was extracted vs inferred and current limits.
- Regenerate offline: `readmenator . --rebuild` (no network, no tokens).
