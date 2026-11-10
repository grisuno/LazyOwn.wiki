# Second Brain

*Last synthesized: 2026-11-10 | 1551 files | 32 concept pages | offline, zero tokens*

> Raw sources -> readmenator wiki -> links (Karpathy LLM Wiki Pattern, deterministic).
> Start here, then open one community page. Prefer grep over full reads.

## Vault Overview

The codebase centres on `_context.py`, `logging.py`, `lazy_loop.py`. Architecturally it is 6 layers, dominant utility (955 files) across 32 import-based communities. Recorded risk surface: 0 security findings and 118 dependency cycles.

Surprising tissue lives between skills/mcp_tools, cli/commands, modules: lazyc2: 20 extracted cross-community imports and 0 inferred bridges. Follow `connections.json` sorted by strength before refactoring.

Open work clusters around documentation (91% file coverage), 0 security findings, 20 taint paths, and 5 suggested exploration questions in `queries.md`.

## Stats

| Metric | Value |
|--------|-------|
| Files | 1551 |
| Symbols | 24692 |
| Resolved imports | 6100 |
| Languages | asm, c, cpp, cs, h, js, lua, php, py, sh |
| Communities | 32 |
| Doc coverage | 91% (1413/1551 files) |
| Security findings | 0 |
| Estimated read cost | ~951267 tokens (chars/4, offline so $0) |
| Large files (>256KB, maybe generated) | 8: [`lazyc2.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/lazyc2.py), `lazy_loop.py`, `mcp_generated_tools.py`, `3d-force-graph-1.73.4.min.js`, `html2pdf.bundle.min.js` (+3 more) |

## Reading Order

1. Skim Stats and God Nodes below for blast radius.
2. Open the largest community page first, then follow Connections.
3. Use `queries.md` for the next question; log the answer there.

```
grep -rn '<keyword>' index.md community_*.md
readmenator query "<question>" --target LazyOwn
```

## Concept Wiki

- [skills/mcp_tools (235 files, cohesion 0.63)](community_0_skills_mcp_tools)
- [cli/commands (162 files, cohesion 0.48)](community_1_cli_commands)
- [modules: lazyc2 (138 files, cohesion 0.47)](community_2_modules_lazyc2)
- [cli (115 files, cohesion 0.56)](community_3_cli)
- [modules: lazy_loop (110 files, cohesion 0.46)](community_4_modules_lazy_loop)
- [modules: lazyown (106 files, cohesion 0.35)](community_5_modules_lazyown)
- [modules: intel_fusion (66 files, cohesion 0.45)](community_6_modules_intel_fusion)
- [modules: chain_runner (64 files, cohesion 0.54)](community_7_modules_chain_runner)
- [lazygui/panels (54 files, cohesion 0.94)](community_8_lazygui_panels)
- [static/js (49 files, cohesion 0.47)](community_9_static_js)
- [modules: llm_budget (41 files, cohesion 0.44)](community_10_modules_llm_budget)
- [modules/selection (40 files, cohesion 0.53)](community_11_modules_selection)
- [modules: bof_registry (32 files, cohesion 0.44)](community_12_modules_bof_registry)
- [modules: dashboard_engine (17 files, cohesion 0.44)](community_13_modules_dashboard_engine)
- [skills/claude_md_orchestrator (14 files, cohesion 0.68)](community_14_skills_claude_md_orchestrator)
- [modules: defense_eval (8 files, cohesion 0.64)](community_15_modules_defense_eval)
- [modules: kerberos_core (7 files, cohesion 0.88)](community_16_modules_kerberos_core)
- [modules: saas_attacks (7 files, cohesion 0.86)](community_17_modules_saas_attacks)
- [modules: network_opsec (6 files, cohesion 0.71)](community_18_modules_network_opsec)
- [modules: polymorphic_engine (6 files, cohesion 0.83)](community_19_modules_polymorphic_engine)
- [contrib/legacy (5 files, cohesion 0.80)](community_20_contrib_legacy)
- [tests (4 files, cohesion 1.00)](community_21_tests)
- [modules: memory_store (3 files, cohesion 1.00)](community_22_modules_memory_store)
- [scripts: journal (3 files, cohesion 1.00)](community_23_scripts_journal)
- [modules/backdoor (2 files, cohesion 1.00)](community_24_modules_backdoor)
- [modules: lazy_netattack (2 files, cohesion 1.00)](community_25_modules_lazy_netattack)
- [modules: lazy_triage (2 files, cohesion 1.00)](community_26_modules_lazy_triage)
- [poc_tui (2 files, cohesion 1.00)](community_27_poc_tui)
- [scripts: check_contract_manifest (2 files, cohesion 1.00)](community_28_scripts_check_contract_manifest)
- [scripts: migrate_lazyown (2 files, cohesion 1.00)](community_29_scripts_migrate_lazyown)
- [tools (2 files, cohesion 1.00)](community_30_tools)
- [orphans (245 files, cohesion 0.00)](community_31_orphans)

## God Nodes

| File | Score |
|------|-------|
| [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/skills/mcp_tools/_context.py) | 380.1 |
| [`core/logging.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/core/logging.py) | 321.2 |
| [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/lazy_loop.py) | 299.8 (large, maybe generated) |
| [`utils.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/utils.py) | 264.6 |
| [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/5d4fe75100b1ce6f2316d2a087af166b0125c305/modules/__init__.py) | 262.0 |

## Strongest Connections

- 3 -> 5: depends_on (strength 0.9, EXTRACTED)
- 7 -> 4: depends_on (strength 0.9, EXTRACTED)
- 7 -> 0: depends_on (strength 0.9, EXTRACTED)
- 7 -> 1: depends_on (strength 0.9, EXTRACTED)
- 7 -> 12: depends_on (strength 0.9, EXTRACTED)
- 7 -> 11: depends_on (strength 0.9, EXTRACTED)
- 5 -> 2: depends_on (strength 0.9, EXTRACTED)
- 5 -> 1: depends_on (strength 0.9, EXTRACTED)
- 1 -> 10: depends_on (strength 0.9, EXTRACTED)
- 3 -> 2: depends_on (strength 0.9, EXTRACTED)

## Navigation Tips

- Obsidian Graph View works: every community page links back here.
- `connections.json` is machine-readable for GraphRAG pipelines.
- `REPORT.md` states what was extracted vs inferred and current limits.
- Regenerate offline: `readmenator . --rebuild` (no network, no tokens).
