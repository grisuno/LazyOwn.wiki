# Second Brain

*Last synthesized: 2026-11-11 | 1566 files | 30 concept pages | offline, zero tokens*

> Raw sources -> readmenator wiki -> links (Karpathy LLM Wiki Pattern, deterministic).
> Start here, then open one community page. Prefer grep over full reads.

## Vault Overview

The codebase centres on `_context.py`, `logging.py`, `lazy_loop.py`. Architecturally it is 6 layers, dominant utility (962 files) across 30 import-based communities. Recorded risk surface: 0 security findings and 126 dependency cycles.

Surprising tissue lives between skills/mcp_tools, cli/commands, modules: lazyc2: 20 extracted cross-community imports and 0 inferred bridges. Follow `connections.json` sorted by strength before refactoring.

Open work clusters around documentation (91% file coverage), 0 security findings, 20 taint paths, and 5 suggested exploration questions in `queries.md`.

## Stats

| Metric | Value |
|--------|-------|
| Files | 1566 |
| Symbols | 24930 |
| Resolved imports | 6156 |
| Languages | asm, c, cpp, cs, h, js, lua, php, py, sh |
| Communities | 30 |
| Doc coverage | 91% (1427/1566 files) |
| Security findings | 0 |
| Estimated read cost | ~962325 tokens (chars/4, offline so $0) |
| Large files (>256KB, maybe generated) | 8: [`lazyc2.py`](https://github.com/grisuno/LazyOwn/blob/a6df91cbbdf55a113a4626c4d68310af271b5d29/lazyc2.py), `lazy_loop.py`, `mcp_generated_tools.py`, `3d-force-graph-1.73.4.min.js`, `html2pdf.bundle.min.js` (+3 more) |

## Reading Order

1. Skim Stats and God Nodes below for blast radius.
2. Open the largest community page first, then follow Connections.
3. Use `queries.md` for the next question; log the answer there.

```
grep -rn '<keyword>' index.md community_*.md
readmenator query "<question>" --target LazyOwn
```

## Concept Wiki

- [skills/mcp_tools (220 files, cohesion 0.61)](community_0_skills_mcp_tools)
- [cli/commands (162 files, cohesion 0.47)](community_1_cli_commands)
- [modules: lazyc2 (142 files, cohesion 0.48)](community_2_modules_lazyc2)
- [modules: lazy_loop (118 files, cohesion 0.47)](community_3_modules_lazy_loop)
- [cli (115 files, cohesion 0.56)](community_4_cli)
- [modules: lazyown (103 files, cohesion 0.35)](community_5_modules_lazyown)
- [modules: chain_runner (100 files, cohesion 0.59)](community_6_modules_chain_runner)
- [modules: atomic_exploit_bridge (78 files, cohesion 0.46)](community_7_modules_atomic_exploit_bridge)
- [skills/claude_md_orchestrator (61 files, cohesion 0.55)](community_8_skills_claude_md_orchestrator)
- [lazygui/panels (54 files, cohesion 0.94)](community_9_lazygui_panels)
- [static/js (49 files, cohesion 0.47)](community_10_static_js)
- [modules: llm_budget (39 files, cohesion 0.44)](community_11_modules_llm_budget)
- [modules: dashboard_engine (17 files, cohesion 0.44)](community_12_modules_dashboard_engine)
- [modules: defense_eval (8 files, cohesion 0.64)](community_13_modules_defense_eval)
- [modules: kerberos_core (7 files, cohesion 0.88)](community_14_modules_kerberos_core)
- [modules: saas_attacks (7 files, cohesion 0.86)](community_15_modules_saas_attacks)
- [modules: network_opsec (6 files, cohesion 0.71)](community_16_modules_network_opsec)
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
- [orphans (245 files, cohesion 0.00)](community_29_orphans)

## God Nodes

| File | Score |
|------|-------|
| [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/a6df91cbbdf55a113a4626c4d68310af271b5d29/skills/mcp_tools/_context.py) | 380.1 |
| [`core/logging.py`](https://github.com/grisuno/LazyOwn/blob/a6df91cbbdf55a113a4626c4d68310af271b5d29/core/logging.py) | 325.2 |
| [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/a6df91cbbdf55a113a4626c4d68310af271b5d29/modules/lazy_loop.py) | 321.8 (large, maybe generated) |
| [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/a6df91cbbdf55a113a4626c4d68310af271b5d29/modules/__init__.py) | 266.0 |
| [`utils.py`](https://github.com/grisuno/LazyOwn/blob/a6df91cbbdf55a113a4626c4d68310af271b5d29/utils.py) | 264.6 |

## Strongest Connections

- 4 -> 5: depends_on (strength 0.9, EXTRACTED)
- 6 -> 7: depends_on (strength 0.9, EXTRACTED)
- 6 -> 3: depends_on (strength 0.9, EXTRACTED)
- 6 -> 0: depends_on (strength 0.9, EXTRACTED)
- 6 -> 1: depends_on (strength 0.9, EXTRACTED)
- 6 -> 8: depends_on (strength 0.9, EXTRACTED)
- 5 -> 2: depends_on (strength 0.9, EXTRACTED)
- 5 -> 1: depends_on (strength 0.9, EXTRACTED)
- 1 -> 11: depends_on (strength 0.9, EXTRACTED)
- 4 -> 2: depends_on (strength 0.9, EXTRACTED)

## Navigation Tips

- Obsidian Graph View works: every community page links back here.
- `connections.json` is machine-readable for GraphRAG pipelines.
- `REPORT.md` states what was extracted vs inferred and current limits.
- Regenerate offline: `readmenator . --rebuild` (no network, no tokens).
