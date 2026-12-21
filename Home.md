# Second Brain

*Last synthesized: 2026-12-21 | 2260 files | 32 concept pages | offline, zero tokens*

> Raw sources -> readmenator wiki -> links (Karpathy LLM Wiki Pattern, deterministic).
> Start here, then open one community page. Prefer grep over full reads.

## Vault Overview

The codebase centres on `__init__.py`, `lazy_loop.py`, [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py). Architecturally it is 6 layers, dominant utility (1266 files) across 32 import-based communities. Recorded risk surface: 0 security findings and 236 dependency cycles.

Surprising tissue lives between modules/loop: stores, skills/mcp_tools, cli: 20 extracted cross-community imports and 0 inferred bridges. Follow `connections.json` sorted by strength before refactoring.

Open work clusters around documentation (92% file coverage), 0 security findings, 20 taint paths, and 5 suggested exploration questions in `queries.md`.

## Stats

| Metric | Value |
|--------|-------|
| Files | 2260 |
| Symbols | 33698 |
| Resolved imports | 9118 |
| Languages | c, cpp, cs, h, js, lua, php, py, sh |
| Communities | 32 |
| Doc coverage | 92% (2086/2260 files) |
| Security findings | 0 |
| Estimated read cost | ~1260401 tokens (chars/4, offline so $0) |
| Large files (>256KB, maybe generated) | 6: `mcp_generated_tools.py`, `3d-force-graph-1.73.4.min.js`, `html2pdf.bundle.min.js`, `vis-network-9.1.2.min.js`, `vis-network.min.js` (+1 more) |

## Reading Order

1. Skim Stats and God Nodes below for blast radius.
2. Open the largest community page first, then follow Connections.
3. Use `queries.md` for the next question; log the answer there.

```
grep -rn '<keyword>' index.md community_*.md
readmenator query "<question>" --target LazyOwn
```

## Concept Wiki

- [modules/loop: stores (321 files, cohesion 0.56)](community_0_modules_loop_stores)
- [skills/mcp_tools (287 files, cohesion 0.66)](community_1_skills_mcp_tools)
- [cli (183 files, cohesion 0.54)](community_2_cli)
- [cli/commands (166 files, cohesion 0.36)](community_3_cli_commands)
- [modules: world_model (166 files, cohesion 0.44)](community_4_modules_world_model)
- [lazyc2/blueprints (128 files, cohesion 0.53)](community_5_lazyc2_blueprints)
- [modules: lazy_handoff (116 files, cohesion 0.39)](community_6_modules_lazy_handoff)
- [modules: chain_runner (102 files, cohesion 0.49)](community_7_modules_chain_runner)
- [modules: html2pdf.bundle.min (101 files, cohesion 0.47)](community_8_modules_html2pdf_bundle_min)
- [modules/lazy_feeds/parsers (91 files, cohesion 0.57)](community_9_modules_lazy_feeds_parsers)
- [modules/selection (67 files, cohesion 0.51)](community_10_modules_selection)
- [modules: orchestrator_config (65 files, cohesion 0.41)](community_11_modules_orchestrator_config)
- [lazygui/panels (61 files, cohesion 0.96)](community_12_lazygui_panels)
- [modules/guardrails (47 files, cohesion 0.46)](community_13_modules_guardrails)
- [modules: ai_model (43 files, cohesion 0.39)](community_14_modules_ai_model)
- [modules: kerberos_core (14 files, cohesion 0.78)](community_15_modules_kerberos_core)
- [modules/_kyber/kyber_py/ml_kem (12 files, cohesion 0.93)](community_16_modules_kyber_kyber_py_ml_kem)
- [scripts: claims (3 files, cohesion 1.00)](community_17_scripts_claims)
- [browser_sync_extension (2 files, cohesion 1.00)](community_18_browser_sync_extension)
- [modules/backdoor (2 files, cohesion 1.00)](community_19_modules_backdoor)
- [modules: detection_synthesizer (2 files, cohesion 1.00)](community_20_modules_detection_synthesizer)
- [modules: external_sync (2 files, cohesion 1.00)](community_21_modules_external_sync)
- [modules: lazy_netattack (2 files, cohesion 1.00)](community_22_modules_lazy_netattack)
- [modules: lazy_triage (2 files, cohesion 1.00)](community_23_modules_lazy_triage)
- [modules/loop: finding_fingerprint (2 files, cohesion 1.00)](community_24_modules_loop_finding_fingerprint)
- [scripts: check_contract_manifest (2 files, cohesion 1.00)](community_25_scripts_check_contract_manifest)
- [scripts: check_freeze (2 files, cohesion 1.00)](community_26_scripts_check_freeze)
- [scripts: journal (2 files, cohesion 1.00)](community_27_scripts_journal)
- [scripts: top_tier_check (2 files, cohesion 1.00)](community_28_scripts_top_tier_check)
- [tests (2 files, cohesion 1.00)](community_29_tests)
- [tools (2 files, cohesion 1.00)](community_30_tools)
- [orphans (261 files, cohesion 0.00)](community_31_orphans)

## God Nodes

| File | Score |
|------|-------|
| [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py) | 684.0 |
| [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py) | 455.9 |
| [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py) | 388.0 |
| [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/mcp_tools/_context.py) | 374.1 |
| [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/config.py) | 302.3 |

## Strongest Connections

- 2 -> 6: depends_on (strength 0.9, EXTRACTED)
- 7 -> 5: depends_on (strength 0.9, EXTRACTED)
- 7 -> 0: depends_on (strength 0.9, EXTRACTED)
- 7 -> 1: depends_on (strength 0.9, EXTRACTED)
- 7 -> 3: depends_on (strength 0.9, EXTRACTED)
- 7 -> 13: depends_on (strength 0.9, EXTRACTED)
- 7 -> 10: depends_on (strength 0.9, EXTRACTED)
- 8 -> 13: depends_on (strength 0.9, EXTRACTED)
- 2 -> 5: depends_on (strength 0.9, EXTRACTED)
- 2 -> 0: depends_on (strength 0.9, EXTRACTED)

## Navigation Tips

- Obsidian Graph View works: every community page links back here.
- `connections.json` is machine-readable for GraphRAG pipelines.
- `REPORT.md` states what was extracted vs inferred and current limits.
- Regenerate offline: `readmenator . --rebuild` (no network, no tokens).
