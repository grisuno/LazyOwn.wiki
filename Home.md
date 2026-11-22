# Second Brain

*Last synthesized: 2026-11-22 | 1654 files | 27 concept pages | offline, zero tokens*

> Raw sources -> readmenator wiki -> links (Karpathy LLM Wiki Pattern, deterministic).
> Start here, then open one community page. Prefer grep over full reads.

## Vault Overview

The codebase centres on `lazy_loop.py`, `_context.py`, [`__init__.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/__init__.py). Architecturally it is 6 layers, dominant utility (978 files) across 27 import-based communities. Recorded risk surface: 0 security findings and 237 dependency cycles.

Surprising tissue lives between skills/mcp_tools, cli/commands, modules: lazy_loop: 20 extracted cross-community imports and 0 inferred bridges. Follow `connections.json` sorted by strength before refactoring.

Open work clusters around documentation (91% file coverage), 0 security findings, 20 taint paths, and 5 suggested exploration questions in `queries.md`.

## Stats

| Metric | Value |
|--------|-------|
| Files | 1654 |
| Symbols | 26328 |
| Resolved imports | 6610 |
| Languages | c, cpp, cs, h, js, lua, php, py, sh |
| Communities | 27 |
| Doc coverage | 91% (1513/1654 files) |
| Security findings | 0 |
| Estimated read cost | ~1014778 tokens (chars/4, offline so $0) |
| Large files (>256KB, maybe generated) | 8: [`lazyc2.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/lazyc2.py), `lazy_loop.py`, `mcp_generated_tools.py`, `3d-force-graph-1.73.4.min.js`, `html2pdf.bundle.min.js` (+3 more) |

## Reading Order

1. Skim Stats and God Nodes below for blast radius.
2. Open the largest community page first, then follow Connections.
3. Use `queries.md` for the next question; log the answer there.

```
grep -rn '<keyword>' index.md community_*.md
readmenator query "<question>" --target LazyOwn
```

## Concept Wiki

- [skills/mcp_tools (222 files, cohesion 0.63)](community_0_skills_mcp_tools)
- [cli/commands (182 files, cohesion 0.48)](community_1_cli_commands)
- [modules: lazy_loop (180 files, cohesion 0.53)](community_2_modules_lazy_loop)
- [modules: lazyc2 (176 files, cohesion 0.49)](community_3_modules_lazyc2)
- [cli (122 files, cohesion 0.53)](community_4_cli)
- [modules: world_model (122 files, cohesion 0.43)](community_5_modules_world_model)
- [static/js (97 files, cohesion 0.42)](community_6_static_js)
- [modules: chain_runner (90 files, cohesion 0.58)](community_7_modules_chain_runner)
- [lazygui/panels (53 files, cohesion 0.93)](community_8_lazygui_panels)
- [modules: command_executor (47 files, cohesion 0.51)](community_9_modules_command_executor)
- [modules: llm_budget (45 files, cohesion 0.43)](community_10_modules_llm_budget)
- [skills/claude_md_orchestrator (29 files, cohesion 0.64)](community_11_skills_claude_md_orchestrator)
- [modules/guardrails (18 files, cohesion 0.37)](community_12_modules_guardrails)
- [modules: defense_eval (8 files, cohesion 0.64)](community_13_modules_defense_eval)
- [modules: kerberos_core (7 files, cohesion 0.88)](community_14_modules_kerberos_core)
- [modules: saas_attacks (7 files, cohesion 0.86)](community_15_modules_saas_attacks)
- [modules: polymorphic_engine (6 files, cohesion 0.83)](community_16_modules_polymorphic_engine)
- [contrib/legacy (5 files, cohesion 0.80)](community_17_contrib_legacy)
- [modules: memory_store (3 files, cohesion 1.00)](community_18_modules_memory_store)
- [modules/backdoor (2 files, cohesion 1.00)](community_19_modules_backdoor)
- [modules: lazy_netattack (2 files, cohesion 1.00)](community_20_modules_lazy_netattack)
- [modules: lazy_triage (2 files, cohesion 1.00)](community_21_modules_lazy_triage)
- [poc_tui (2 files, cohesion 1.00)](community_22_poc_tui)
- [scripts: check_contract_manifest (2 files, cohesion 1.00)](community_23_scripts_check_contract_manifest)
- [scripts: journal (2 files, cohesion 1.00)](community_24_scripts_journal)
- [tools (2 files, cohesion 1.00)](community_25_tools)
- [orphans (221 files, cohesion 0.00)](community_26_orphans)

## God Nodes

| File | Score |
|------|-------|
| [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/lazy_loop.py) | 408.8 (large, maybe generated) |
| [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/skills/mcp_tools/_context.py) | 364.1 |
| [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/modules/__init__.py) | 348.0 |
| [`core/logging.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/core/logging.py) | 345.2 |
| [`utils.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/utils.py) | 264.7 |

## Strongest Connections

- 4 -> 6: depends_on (strength 0.9, EXTRACTED)
- 7 -> 2: depends_on (strength 0.9, EXTRACTED)
- 7 -> 3: depends_on (strength 0.9, EXTRACTED)
- 7 -> 1: depends_on (strength 0.9, EXTRACTED)
- 7 -> 12: depends_on (strength 0.9, EXTRACTED)
- 4 -> 3: depends_on (strength 0.9, EXTRACTED)
- 1 -> 10: depends_on (strength 0.9, EXTRACTED)
- 1 -> 9: depends_on (strength 0.9, EXTRACTED)
- 1 -> 4: depends_on (strength 0.9, EXTRACTED)
- 4 -> 2: depends_on (strength 0.9, EXTRACTED)

## Navigation Tips

- Obsidian Graph View works: every community page links back here.
- `connections.json` is machine-readable for GraphRAG pipelines.
- `REPORT.md` states what was extracted vs inferred and current limits.
- Regenerate offline: `readmenator . --rebuild` (no network, no tokens).
