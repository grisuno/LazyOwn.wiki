# Second Brain

*Last synthesized: 2026-11-25 | 1703 files | 33 concept pages | offline, zero tokens*

> Raw sources -> readmenator wiki -> links (Karpathy LLM Wiki Pattern, deterministic).
> Start here, then open one community page. Prefer grep over full reads.

## Vault Overview

The codebase centres on `lazy_loop.py`, `__init__.py`, `_context.py`. Architecturally it is 6 layers, dominant utility (1001 files) across 33 import-based communities. Recorded risk surface: 0 security findings and 240 dependency cycles.

Surprising tissue lives between skills/mcp_tools, modules: lazy_loop, cli/commands: 20 extracted cross-community imports and 0 inferred bridges. Follow `connections.json` sorted by strength before refactoring.

Open work clusters around documentation (92% file coverage), 0 security findings, 20 taint paths, and 5 suggested exploration questions in `queries.md`.

## Stats

| Metric | Value |
|--------|-------|
| Files | 1703 |
| Symbols | 26950 |
| Resolved imports | 6564 |
| Languages | c, cpp, cs, h, js, lua, php, py, sh |
| Communities | 33 |
| Doc coverage | 92% (1563/1703 files) |
| Security findings | 0 |
| Estimated read cost | ~1035352 tokens (chars/4, offline so $0) |
| Large files (>256KB, maybe generated) | 8: [`lazyc2.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/lazyc2.py), `lazy_loop.py`, `mcp_generated_tools.py`, `3d-force-graph-1.73.4.min.js`, `html2pdf.bundle.min.js` (+3 more) |

## Reading Order

1. Skim Stats and God Nodes below for blast radius.
2. Open the largest community page first, then follow Connections.
3. Use `queries.md` for the next question; log the answer there.

```
grep -rn '<keyword>' index.md community_*.md
readmenator query "<question>" --target LazyOwn
```

## Concept Wiki

- [skills/mcp_tools (250 files, cohesion 0.68)](community_0_skills_mcp_tools)
- [modules: lazy_loop (201 files, cohesion 0.52)](community_1_modules_lazy_loop)
- [cli/commands (178 files, cohesion 0.47)](community_2_cli_commands)
- [cli (119 files, cohesion 0.53)](community_3_cli)
- [modules: lazyown_facts (98 files, cohesion 0.43)](community_4_modules_lazyown_facts)
- [modules: lazyc2 (95 files, cohesion 0.57)](community_5_modules_lazyc2)
- [modules: exploit (72 files, cohesion 0.50)](community_6_modules_exploit)
- [modules: atomic_exploit_bridge (67 files, cohesion 0.47)](community_7_modules_atomic_exploit_bridge)
- [modules: intel_fusion (65 files, cohesion 0.45)](community_8_modules_intel_fusion)
- [modules: llm_budget (58 files, cohesion 0.47)](community_9_modules_llm_budget)
- [static/js (56 files, cohesion 0.51)](community_10_static_js)
- [lazygui/panels (53 files, cohesion 0.97)](community_11_lazygui_panels)
- [modules/selection (42 files, cohesion 0.61)](community_12_modules_selection)
- [modules: orchestrator_assets_tabs (38 files, cohesion 0.42)](community_13_modules_orchestrator_assets_tabs)
- [skills/hermes-lazyown (14 files, cohesion 0.56)](community_14_skills_hermes_lazyown)
- [skills/claude_md_orchestrator (12 files, cohesion 0.76)](community_15_skills_claude_md_orchestrator)
- [modules: defense_eval (8 files, cohesion 0.69)](community_16_modules_defense_eval)
- [modules: kerberos_core (7 files, cohesion 0.88)](community_17_modules_kerberos_core)
- [modules: saas_attacks (7 files, cohesion 0.86)](community_18_modules_saas_attacks)
- [modules: polymorphic_engine (6 files, cohesion 0.83)](community_19_modules_polymorphic_engine)
- [contrib/legacy (5 files, cohesion 0.80)](community_20_contrib_legacy)
- [modules: memory_store (3 files, cohesion 1.00)](community_21_modules_memory_store)
- [browser_sync_extension (2 files, cohesion 1.00)](community_22_browser_sync_extension)
- [core (2 files, cohesion 1.00)](community_23_core)
- [modules/backdoor (2 files, cohesion 1.00)](community_24_modules_backdoor)
- [modules: detection_synthesizer (2 files, cohesion 1.00)](community_25_modules_detection_synthesizer)
- [modules: lazy_netattack (2 files, cohesion 1.00)](community_26_modules_lazy_netattack)
- [modules: lazy_triage (2 files, cohesion 1.00)](community_27_modules_lazy_triage)
- [poc_tui (2 files, cohesion 1.00)](community_28_poc_tui)
- [scripts: check_contract_manifest (2 files, cohesion 1.00)](community_29_scripts_check_contract_manifest)
- [scripts: journal (2 files, cohesion 1.00)](community_30_scripts_journal)
- [tools (2 files, cohesion 1.00)](community_31_tools)
- [orphans (229 files, cohesion 0.00)](community_32_orphans)

## God Nodes

| File | Score |
|------|-------|
| [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/modules/lazy_loop.py) | 419.0 (large, maybe generated) |
| [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/modules/__init__.py) | 376.0 |
| [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/skills/mcp_tools/_context.py) | 370.1 |
| [`utils.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/utils.py) | 272.7 |
| [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/468fa8a838a7abefa91d6c7473b0293c75a2a237/cli/commands/_base.py) | 210.7 |

## Strongest Connections

- 3 -> 1: depends_on (strength 0.9, EXTRACTED)
- 6 -> 1: depends_on (strength 0.9, EXTRACTED)
- 6 -> 4: depends_on (strength 0.9, EXTRACTED)
- 6 -> 2: depends_on (strength 0.9, EXTRACTED)
- 6 -> 13: depends_on (strength 0.9, EXTRACTED)
- 6 -> 12: depends_on (strength 0.9, EXTRACTED)
- 2 -> 9: depends_on (strength 0.9, EXTRACTED)
- 2 -> 7: depends_on (strength 0.9, EXTRACTED)
- 2 -> 3: depends_on (strength 0.9, EXTRACTED)
- 17 -> 2: depends_on (strength 0.9, EXTRACTED)

## Navigation Tips

- Obsidian Graph View works: every community page links back here.
- `connections.json` is machine-readable for GraphRAG pipelines.
- `REPORT.md` states what was extracted vs inferred and current limits.
- Regenerate offline: `readmenator . --rebuild` (no network, no tokens).
