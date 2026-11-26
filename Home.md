# Second Brain

*Last synthesized: 2026-11-26 | 1724 files | 31 concept pages | offline, zero tokens*

> Raw sources -> readmenator wiki -> links (Karpathy LLM Wiki Pattern, deterministic).
> Start here, then open one community page. Prefer grep over full reads.

## Vault Overview

The codebase centres on `lazy_loop.py`, `__init__.py`, `_context.py`. Architecturally it is 6 layers, dominant utility (1012 files) across 31 import-based communities. Recorded risk surface: 0 security findings and 241 dependency cycles.

Surprising tissue lives between skills/mcp_tools, modules: lazy_loop, cli/commands: 20 extracted cross-community imports and 0 inferred bridges. Follow `connections.json` sorted by strength before refactoring.

Open work clusters around documentation (92% file coverage), 0 security findings, 20 taint paths, and 5 suggested exploration questions in `queries.md`.

## Stats

| Metric | Value |
|--------|-------|
| Files | 1724 |
| Symbols | 27087 |
| Resolved imports | 6691 |
| Languages | c, cpp, cs, h, js, lua, php, py, sh |
| Communities | 31 |
| Doc coverage | 92% (1584/1724 files) |
| Security findings | 0 |
| Estimated read cost | ~1042609 tokens (chars/4, offline so $0) |
| Large files (>256KB, maybe generated) | 8: `mcp_generated_tools.py`, [`lazyc2.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/lazyc2.py), `lazy_loop.py`, `3d-force-graph-1.73.4.min.js`, `html2pdf.bundle.min.js` (+3 more) |

## Reading Order

1. Skim Stats and God Nodes below for blast radius.
2. Open the largest community page first, then follow Connections.
3. Use `queries.md` for the next question; log the answer there.

```
grep -rn '<keyword>' index.md community_*.md
readmenator query "<question>" --target LazyOwn
```

## Concept Wiki

- [skills/mcp_tools (244 files, cohesion 0.66)](community_0_skills_mcp_tools)
- [modules: lazy_loop (186 files, cohesion 0.53)](community_1_modules_lazy_loop)
- [cli/commands (171 files, cohesion 0.46)](community_2_cli_commands)
- [cli (149 files, cohesion 0.54)](community_3_cli)
- [modules: lazyc2 (141 files, cohesion 0.52)](community_4_modules_lazyc2)
- [modules: atomic_exploit_bridge (97 files, cohesion 0.46)](community_5_modules_atomic_exploit_bridge)
- [modules: lazyown_facts (94 files, cohesion 0.42)](community_6_modules_lazyown_facts)
- [modules: chain_runner (76 files, cohesion 0.51)](community_7_modules_chain_runner)
- [modules: llm_budget (60 files, cohesion 0.49)](community_8_modules_llm_budget)
- [modules: orchestrator_assets_tabs (58 files, cohesion 0.35)](community_9_modules_orchestrator_assets_tabs)
- [lazygui/panels (53 files, cohesion 0.97)](community_10_lazygui_panels)
- [modules/selection (42 files, cohesion 0.61)](community_11_modules_selection)
- [modules: intel_fusion (35 files, cohesion 0.45)](community_12_modules_intel_fusion)
- [skills/claude_md_orchestrator (30 files, cohesion 0.53)](community_13_skills_claude_md_orchestrator)
- [modules: kerberos_core (7 files, cohesion 0.88)](community_14_modules_kerberos_core)
- [modules: saas_attacks (7 files, cohesion 0.86)](community_15_modules_saas_attacks)
- [skills/hermes-lazyown (7 files, cohesion 0.85)](community_16_skills_hermes_lazyown)
- [modules: polymorphic_engine (6 files, cohesion 0.83)](community_17_modules_polymorphic_engine)
- [contrib/legacy (5 files, cohesion 0.80)](community_18_contrib_legacy)
- [modules: memory_store (3 files, cohesion 1.00)](community_19_modules_memory_store)
- [browser_sync_extension (2 files, cohesion 1.00)](community_20_browser_sync_extension)
- [modules/backdoor (2 files, cohesion 1.00)](community_21_modules_backdoor)
- [modules: detection_synthesizer (2 files, cohesion 1.00)](community_22_modules_detection_synthesizer)
- [modules: lazy_netattack (2 files, cohesion 1.00)](community_23_modules_lazy_netattack)
- [modules: lazy_triage (2 files, cohesion 1.00)](community_24_modules_lazy_triage)
- [poc_tui (2 files, cohesion 1.00)](community_25_poc_tui)
- [scripts: check_contract_manifest (2 files, cohesion 1.00)](community_26_scripts_check_contract_manifest)
- [scripts: check_freeze (2 files, cohesion 1.00)](community_27_scripts_check_freeze)
- [scripts: journal (2 files, cohesion 1.00)](community_28_scripts_journal)
- [tools (2 files, cohesion 1.00)](community_29_tools)
- [orphans (233 files, cohesion 0.00)](community_30_orphans)

## God Nodes

| File | Score |
|------|-------|
| [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/lazy_loop.py) | 421.7 (large, maybe generated) |
| [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/__init__.py) | 384.0 |
| [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/skills/mcp_tools/_context.py) | 370.1 |
| [`utils.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/utils.py) | 283.2 |
| [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/cli/commands/_base.py) | 212.7 |

## Strongest Connections

- 3 -> 9: depends_on (strength 0.9, EXTRACTED)
- 7 -> 1: depends_on (strength 0.9, EXTRACTED)
- 7 -> 6: depends_on (strength 0.9, EXTRACTED)
- 7 -> 2: depends_on (strength 0.9, EXTRACTED)
- 7 -> 13: depends_on (strength 0.9, EXTRACTED)
- 7 -> 11: depends_on (strength 0.9, EXTRACTED)
- 2 -> 8: depends_on (strength 0.9, EXTRACTED)
- 2 -> 5: depends_on (strength 0.9, EXTRACTED)
- 2 -> 4: depends_on (strength 0.9, EXTRACTED)
- 3 -> 2: depends_on (strength 0.9, EXTRACTED)

## Navigation Tips

- Obsidian Graph View works: every community page links back here.
- `connections.json` is machine-readable for GraphRAG pipelines.
- `REPORT.md` states what was extracted vs inferred and current limits.
- Regenerate offline: `readmenator . --rebuild` (no network, no tokens).
