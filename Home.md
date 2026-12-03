# Second Brain

*Last synthesized: 2026-12-03 | 1789 files | 29 concept pages | offline, zero tokens*

> Raw sources -> readmenator wiki -> links (Karpathy LLM Wiki Pattern, deterministic).
> Start here, then open one community page. Prefer grep over full reads.

## Vault Overview

The codebase centres on `__init__.py`, `lazy_loop.py`, `_context.py`. Architecturally it is 6 layers, dominant utility (1045 files) across 29 import-based communities. Recorded risk surface: 0 security findings and 144 dependency cycles.

Surprising tissue lives between skills/mcp_tools, modules: lazy_loop, cli/commands: 20 extracted cross-community imports and 0 inferred bridges. Follow `connections.json` sorted by strength before refactoring.

Open work clusters around documentation (92% file coverage), 0 security findings, 20 taint paths, and 5 suggested exploration questions in `queries.md`.

## Stats

| Metric | Value |
|--------|-------|
| Files | 1789 |
| Symbols | 28116 |
| Resolved imports | 7130 |
| Languages | c, cpp, cs, h, js, lua, php, py, sh |
| Communities | 29 |
| Doc coverage | 92% (1649/1789 files) |
| Security findings | 0 |
| Estimated read cost | ~1081183 tokens (chars/4, offline so $0) |
| Large files (>256KB, maybe generated) | 8: `mcp_generated_tools.py`, [`lazyc2.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/lazyc2.py), `lazy_loop.py`, `3d-force-graph-1.73.4.min.js`, `html2pdf.bundle.min.js` (+3 more) |

## Reading Order

1. Skim Stats and God Nodes below for blast radius.
2. Open the largest community page first, then follow Connections.
3. Use `queries.md` for the next question; log the answer there.

```
grep -rn '<keyword>' index.md community_*.md
readmenator query "<question>" --target LazyOwn
```

## Concept Wiki

- [skills/mcp_tools (261 files, cohesion 0.68)](community_0_skills_mcp_tools)
- [modules: lazy_loop (210 files, cohesion 0.58)](community_1_modules_lazy_loop)
- [cli/commands (179 files, cohesion 0.46)](community_2_cli_commands)
- [modules: orchestrator_assets_tabs (152 files, cohesion 0.45)](community_3_modules_orchestrator_assets_tabs)
- [cli (139 files, cohesion 0.49)](community_4_cli)
- [modules: world_model (121 files, cohesion 0.44)](community_5_modules_world_model)
- [modules: lazyc2 (106 files, cohesion 0.53)](community_6_modules_lazyc2)
- [modules: chain_runner (76 files, cohesion 0.50)](community_7_modules_chain_runner)
- [lazygui/panels (57 files, cohesion 0.97)](community_8_lazygui_panels)
- [static/js (56 files, cohesion 0.48)](community_9_static_js)
- [modules/selection (39 files, cohesion 0.59)](community_10_modules_selection)
- [skills/claude_md_orchestrator (33 files, cohesion 0.40)](community_11_skills_claude_md_orchestrator)
- [modules: opsec_scorer (27 files, cohesion 0.43)](community_12_modules_opsec_scorer)
- [contrib/legacy: loop_audit (27 files, cohesion 0.58)](community_13_contrib_legacy_loop_audit)
- [modules: kerberos_core (16 files, cohesion 0.69)](community_14_modules_kerberos_core)
- [skills/hermes-lazyown (16 files, cohesion 0.51)](community_15_skills_hermes_lazyown)
- [modules: defense_eval (8 files, cohesion 0.69)](community_16_modules_defense_eval)
- [modules: saas_attacks (7 files, cohesion 0.86)](community_17_modules_saas_attacks)
- [contrib/legacy: lazyencoder_decoder (5 files, cohesion 0.80)](community_18_contrib_legacy_lazyencoder_decoder)
- [browser_sync_extension (2 files, cohesion 1.00)](community_19_browser_sync_extension)
- [modules/backdoor (2 files, cohesion 1.00)](community_20_modules_backdoor)
- [modules: detection_synthesizer (2 files, cohesion 1.00)](community_21_modules_detection_synthesizer)
- [modules: lazy_netattack (2 files, cohesion 1.00)](community_22_modules_lazy_netattack)
- [modules: lazy_triage (2 files, cohesion 1.00)](community_23_modules_lazy_triage)
- [scripts: check_contract_manifest (2 files, cohesion 1.00)](community_24_scripts_check_contract_manifest)
- [scripts: check_freeze (2 files, cohesion 1.00)](community_25_scripts_check_freeze)
- [scripts: journal (2 files, cohesion 1.00)](community_26_scripts_journal)
- [tools (2 files, cohesion 1.00)](community_27_tools)
- [orphans (236 files, cohesion 0.00)](community_28_orphans)

## God Nodes

| File | Score |
|------|-------|
| [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/__init__.py) | 422.0 |
| [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_loop.py) | 395.9 (large, maybe generated) |
| [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py) | 370.1 |
| [`utils.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/utils.py) | 287.1 |
| [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/_base.py) | 220.8 |

## Strongest Connections

- 4 -> 3: depends_on (strength 0.9, EXTRACTED)
- 7 -> 1: depends_on (strength 0.9, EXTRACTED)
- 7 -> 0: depends_on (strength 0.9, EXTRACTED)
- 7 -> 2: depends_on (strength 0.9, EXTRACTED)
- 7 -> 12: depends_on (strength 0.9, EXTRACTED)
- 7 -> 10: depends_on (strength 0.9, EXTRACTED)
- 6 -> 1: depends_on (strength 0.9, EXTRACTED)
- 2 -> 13: depends_on (strength 0.9, EXTRACTED)
- 2 -> 3: depends_on (strength 0.9, EXTRACTED)
- 2 -> 6: depends_on (strength 0.9, EXTRACTED)

## Navigation Tips

- Obsidian Graph View works: every community page links back here.
- `connections.json` is machine-readable for GraphRAG pipelines.
- `REPORT.md` states what was extracted vs inferred and current limits.
- Regenerate offline: `readmenator . --rebuild` (no network, no tokens).
