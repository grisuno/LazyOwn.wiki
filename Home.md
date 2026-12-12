# Second Brain

*Last synthesized: 2026-12-12 | 1554 files | 26 concept pages | offline, zero tokens*

> Raw sources -> readmenator wiki -> links (Karpathy LLM Wiki Pattern, deterministic).
> Start here, then open one community page. Prefer grep over full reads.

## Vault Overview

The codebase centres on `__init__.py`, `_context.py`, [`utils.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/utils.py). Architecturally it is 6 layers, dominant utility (1110 files) across 26 import-based communities. Recorded risk surface: 0 security findings and 241 dependency cycles.

Surprising tissue lives between modules: stores, skills/mcp_tools: mcp_generated_tools, cli: 20 extracted cross-community imports and 0 inferred bridges. Follow `connections.json` sorted by strength before refactoring.

Open work clusters around documentation (90% file coverage), 0 security findings, 20 taint paths, and 5 suggested exploration questions in `queries.md`.

## Stats

| Metric | Value |
|--------|-------|
| Files | 1554 |
| Symbols | 22666 |
| Resolved imports | 5962 |
| Languages | c, cpp, cs, h, js, lua, php, py, sh |
| Communities | 26 |
| Doc coverage | 90% (1397/1554 files) |
| Security findings | 0 |
| Estimated read cost | ~1032334 tokens (chars/4, offline so $0) |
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

- [modules: stores (232 files, cohesion 0.56)](community_0_modules_stores)
- [skills/mcp_tools: mcp_generated_tools (218 files, cohesion 0.67)](community_1_skills_mcp_tools_mcp_generated_tools)
- [cli (140 files, cohesion 0.48)](community_2_cli)
- [cli/commands (137 files, cohesion 0.42)](community_3_cli_commands)
- [modules: c2_profile_engine (130 files, cohesion 0.42)](community_4_modules_c2_profile_engine)
- [modules: lazyc2 (85 files, cohesion 0.50)](community_5_modules_lazyc2)
- [modules: chain_runner (57 files, cohesion 0.43)](community_6_modules_chain_runner)
- [lazygui/panels (52 files, cohesion 0.97)](community_7_lazygui_panels)
- [modules: llm_budget (40 files, cohesion 0.47)](community_8_modules_llm_budget)
- [skills/claude_md_orchestrator (39 files, cohesion 0.48)](community_9_skills_claude_md_orchestrator)
- [modules/selection (34 files, cohesion 0.55)](community_10_modules_selection)
- [modules: intel_fusion (33 files, cohesion 0.45)](community_11_modules_intel_fusion)
- [skills/mcp_tools: addon_creator (33 files, cohesion 0.41)](community_12_skills_mcp_tools_addon_creator)
- [modules/exploit_engine (32 files, cohesion 0.52)](community_13_modules_exploit_engine)
- [modules: estorides_importer (31 files, cohesion 0.42)](community_14_modules_estorides_importer)
- [skills/hermes-lazyown (23 files, cohesion 0.47)](community_15_skills_hermes_lazyown)
- [modules: saas_attacks (7 files, cohesion 0.86)](community_16_modules_saas_attacks)
- [modules: polymorphic_engine (6 files, cohesion 0.83)](community_17_modules_polymorphic_engine)
- [contrib/legacy (5 files, cohesion 0.80)](community_18_contrib_legacy)
- [scripts: claims (3 files, cohesion 1.00)](community_19_scripts_claims)
- [browser_sync_extension (2 files, cohesion 1.00)](community_20_browser_sync_extension)
- [modules/backdoor (2 files, cohesion 1.00)](community_21_modules_backdoor)
- [modules: memory_store (2 files, cohesion 1.00)](community_22_modules_memory_store)
- [scripts: check_contract_manifest (2 files, cohesion 1.00)](community_23_scripts_check_contract_manifest)
- [tools (2 files, cohesion 1.00)](community_24_tools)
- [orphans (207 files, cohesion 0.00)](community_25_orphans)

## God Nodes

| File | Score |
|------|-------|
| [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/__init__.py) | 392.0 |
| [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/mcp_tools/_context.py) | 370.1 |
| [`utils.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/utils.py) | 275.1 |
| [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_loop.py) | 263.9 |
| [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/core/config.py) | 222.3 |

## Strongest Connections

- 2 -> 4: depends_on (strength 0.9, EXTRACTED)
- 6 -> 4: depends_on (strength 0.9, EXTRACTED)
- 6 -> 0: depends_on (strength 0.9, EXTRACTED)
- 6 -> 1: depends_on (strength 0.9, EXTRACTED)
- 6 -> 3: depends_on (strength 0.9, EXTRACTED)
- 6 -> 15: depends_on (strength 0.9, EXTRACTED)
- 2 -> 12: depends_on (strength 0.9, EXTRACTED)
- 4 -> 0: depends_on (strength 0.9, EXTRACTED)
- 2 -> 8: depends_on (strength 0.9, EXTRACTED)
- 2 -> 3: depends_on (strength 0.9, EXTRACTED)

## Navigation Tips

- Obsidian Graph View works: every community page links back here.
- `connections.json` is machine-readable for GraphRAG pipelines.
- `REPORT.md` states what was extracted vs inferred and current limits.
- Regenerate offline: `readmenator . --rebuild` (no network, no tokens).
