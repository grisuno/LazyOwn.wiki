# Second Brain

*Last synthesized: 2026-11-15 | 1634 files | 30 concept pages | offline, zero tokens*

> Raw sources -> readmenator wiki -> links (Karpathy LLM Wiki Pattern, deterministic).
> Start here, then open one community page. Prefer grep over full reads.

## Vault Overview

The codebase centres on `_context.py`, `lazy_loop.py`, `logging.py`. Architecturally it is 6 layers, dominant utility (983 files) across 30 import-based communities. Recorded risk surface: 0 security findings and 159 dependency cycles.

Surprising tissue lives between skills/mcp_tools, modules: lazy_loop, cli/commands: 20 extracted cross-community imports and 0 inferred bridges. Follow `connections.json` sorted by strength before refactoring.

Open work clusters around documentation (91% file coverage), 0 security findings, 20 taint paths, and 5 suggested exploration questions in `queries.md`.

## Stats

| Metric | Value |
|--------|-------|
| Files | 1634 |
| Symbols | 25720 |
| Resolved imports | 6449 |
| Languages | asm, c, cpp, cs, h, js, lua, php, py, sh |
| Communities | 30 |
| Doc coverage | 91% (1493/1634 files) |
| Security findings | 0 |
| Estimated read cost | ~1000378 tokens (chars/4, offline so $0) |
| Large files (>256KB, maybe generated) | 8: [`lazyc2.py`](https://github.com/grisuno/LazyOwn/blob/07f6203c25354ff8db5342fb5619a37e2dd43196/lazyc2.py), `lazy_loop.py`, `mcp_generated_tools.py`, `3d-force-graph-1.73.4.min.js`, `html2pdf.bundle.min.js` (+3 more) |

## Reading Order

1. Skim Stats and God Nodes below for blast radius.
2. Open the largest community page first, then follow Connections.
3. Use `queries.md` for the next question; log the answer there.

```
grep -rn '<keyword>' index.md community_*.md
readmenator query "<question>" --target LazyOwn
```

## Concept Wiki

- [skills/mcp_tools (214 files, cohesion 0.63)](community_0_skills_mcp_tools)
- [modules: lazy_loop (167 files, cohesion 0.54)](community_1_modules_lazy_loop)
- [cli/commands (148 files, cohesion 0.46)](community_2_cli_commands)
- [modules: lazyc2 (136 files, cohesion 0.47)](community_3_modules_lazyc2)
- [cli (112 files, cohesion 0.56)](community_4_cli)
- [modules: lazyown_facts (103 files, cohesion 0.52)](community_5_modules_lazyown_facts)
- [modules: world_model (99 files, cohesion 0.43)](community_6_modules_world_model)
- [modules: lazyown (95 files, cohesion 0.34)](community_7_modules_lazyown)
- [lazygui/panels (54 files, cohesion 0.94)](community_8_lazygui_panels)
- [modules: llm_budget (46 files, cohesion 0.43)](community_9_modules_llm_budget)
- [static/js (43 files, cohesion 0.48)](community_10_static_js)
- [modules: bof_registry (43 files, cohesion 0.46)](community_11_modules_bof_registry)
- [modules/selection (37 files, cohesion 0.66)](community_12_modules_selection)
- [skills/claude_md_orchestrator (30 files, cohesion 0.68)](community_13_skills_claude_md_orchestrator)
- [modules: defense_eval (8 files, cohesion 0.64)](community_14_modules_defense_eval)
- [modules: kerberos_core (7 files, cohesion 0.88)](community_15_modules_kerberos_core)
- [modules: saas_attacks (7 files, cohesion 0.86)](community_16_modules_saas_attacks)
- [modules: polymorphic_engine (6 files, cohesion 0.83)](community_17_modules_polymorphic_engine)
- [contrib/legacy (5 files, cohesion 0.80)](community_18_contrib_legacy)
- [tests (4 files, cohesion 1.00)](community_19_tests)
- [modules: memory_store (3 files, cohesion 1.00)](community_20_modules_memory_store)
- [scripts: journal (3 files, cohesion 1.00)](community_21_scripts_journal)
- [modules/backdoor (2 files, cohesion 1.00)](community_22_modules_backdoor)
- [modules: lazy_netattack (2 files, cohesion 1.00)](community_23_modules_lazy_netattack)
- [modules: lazy_triage (2 files, cohesion 1.00)](community_24_modules_lazy_triage)
- [poc_tui (2 files, cohesion 1.00)](community_25_poc_tui)
- [scripts: check_contract_manifest (2 files, cohesion 1.00)](community_26_scripts_check_contract_manifest)
- [scripts: migrate_lazyown (2 files, cohesion 1.00)](community_27_scripts_migrate_lazyown)
- [tools (2 files, cohesion 1.00)](community_28_tools)
- [orphans (250 files, cohesion 0.00)](community_29_orphans)

## God Nodes

| File | Score |
|------|-------|
| [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/07f6203c25354ff8db5342fb5619a37e2dd43196/skills/mcp_tools/_context.py) | 380.1 |
| [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/07f6203c25354ff8db5342fb5619a37e2dd43196/modules/lazy_loop.py) | 354.4 (large, maybe generated) |
| [`core/logging.py`](https://github.com/grisuno/LazyOwn/blob/07f6203c25354ff8db5342fb5619a37e2dd43196/core/logging.py) | 335.2 |
| [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/07f6203c25354ff8db5342fb5619a37e2dd43196/modules/__init__.py) | 306.0 |
| [`utils.py`](https://github.com/grisuno/LazyOwn/blob/07f6203c25354ff8db5342fb5619a37e2dd43196/utils.py) | 270.7 |

## Strongest Connections

- 4 -> 7: depends_on (strength 0.9, EXTRACTED)
- 5 -> 1: depends_on (strength 0.9, EXTRACTED)
- 5 -> 0: depends_on (strength 0.9, EXTRACTED)
- 5 -> 2: depends_on (strength 0.9, EXTRACTED)
- 5 -> 11: depends_on (strength 0.9, EXTRACTED)
- 7 -> 3: depends_on (strength 0.9, EXTRACTED)
- 2 -> 9: depends_on (strength 0.9, EXTRACTED)
- 2 -> 7: depends_on (strength 0.9, EXTRACTED)
- 4 -> 3: depends_on (strength 0.9, EXTRACTED)
- 6 -> 4: depends_on (strength 0.9, EXTRACTED)

## Navigation Tips

- Obsidian Graph View works: every community page links back here.
- `connections.json` is machine-readable for GraphRAG pipelines.
- `REPORT.md` states what was extracted vs inferred and current limits.
- Regenerate offline: `readmenator . --rebuild` (no network, no tokens).
