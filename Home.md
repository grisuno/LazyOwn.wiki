# Second Brain

*Last synthesized: 2026-10-08 | 897 files | 22 concept pages | offline, zero tokens*

> Raw sources -> readmenator wiki -> links (Karpathy LLM Wiki Pattern, deterministic).
> Start here, then open one community page. Prefer grep over full reads.

## Vault Overview

The codebase centres on `logging.py`, [`utils.py`](https://github.com/grisuno/LazyOwn/blob/5529c6a6037af08f2b91d185f66bcfc520473ddb/utils.py), `_base.py`. Architecturally it is 6 layers, dominant utility (563 files) across 22 import-based communities. Recorded risk surface: 0 security findings and 21 dependency cycles.

Surprising tissue lives between modules: autonomous_daemon, cli/commands, cli: 20 extracted cross-community imports and 0 inferred bridges. Follow `connections.json` sorted by strength before refactoring.

Open work clusters around documentation (86% file coverage), 0 security findings, 20 taint paths, and 5 suggested exploration questions in `queries.md`.

## Stats

| Metric | Value |
|--------|-------|
| Files | 897 |
| Symbols | 17103 |
| Resolved imports | 3204 |
| Languages | asm, c, cpp, cs, h, js, lua, php, py, sh |
| Communities | 22 |
| Doc coverage | 86% (767/897 files) |
| Security findings | 0 |
| Estimated read cost | ~530672 tokens (chars/4, offline so $0) |
| Large files (>256KB, maybe generated) | 7: [`lazyc2.py`](https://github.com/grisuno/LazyOwn/blob/5529c6a6037af08f2b91d185f66bcfc520473ddb/lazyc2.py), `lazyown_mcp.py`, `mcp_generated_tools.py`, `html2pdf.bundle.min.js`, `vis-network-9.1.2.min.js` (+2 more) |

## Reading Order

1. Skim Stats and God Nodes below for blast radius.
2. Open the largest community page first, then follow Connections.
3. Use `queries.md` for the next question; log the answer there.

```
grep -rn '<keyword>' index.md community_*.md
readmenator query "<question>" --target LazyOwn
```

## Concept Wiki

- [modules: autonomous_daemon (142 files, cohesion 0.65)](community_0_modules_autonomous_daemon)
- [cli/commands (136 files, cohesion 0.59)](community_1_cli_commands)
- [cli (89 files, cohesion 0.56)](community_2_cli)
- [lazyc2/security (63 files, cohesion 0.52)](community_3_lazyc2_security)
- [modules: wizard (54 files, cohesion 0.47)](community_4_modules_wizard)
- [lazygui/panels (54 files, cohesion 0.94)](community_5_lazygui_panels)
- [modules: world_model (37 files, cohesion 0.44)](community_6_modules_world_model)
- [skills/claude_md_orchestrator (30 files, cohesion 0.77)](community_7_skills_claude_md_orchestrator)
- [modules: lazy_rbac (23 files, cohesion 0.41)](community_8_modules_lazy_rbac)
- [static/js (22 files, cohesion 0.54)](community_9_static_js)
- [modules: kerberos_core (7 files, cohesion 0.88)](community_10_modules_kerberos_core)
- [modules: saas_attacks (7 files, cohesion 0.86)](community_11_modules_saas_attacks)
- [modules: polymorphic_engine (6 files, cohesion 0.83)](community_12_modules_polymorphic_engine)
- [contrib/legacy (5 files, cohesion 0.80)](community_13_contrib_legacy)
- [scripts: journal (3 files, cohesion 1.00)](community_14_scripts_journal)
- [modules/backdoor (2 files, cohesion 1.00)](community_15_modules_backdoor)
- [poc_tui (2 files, cohesion 1.00)](community_16_poc_tui)
- [scripts: check_contract_manifest (2 files, cohesion 1.00)](community_17_scripts_check_contract_manifest)
- [scripts: migrate_lazyown (2 files, cohesion 1.00)](community_18_scripts_migrate_lazyown)
- [test (2 files, cohesion 1.00)](community_19_test)
- [tools (2 files, cohesion 1.00)](community_20_tools)
- [orphans (207 files, cohesion 0.00)](community_21_orphans)

## God Nodes

| File | Score |
|------|-------|
| [`core/logging.py`](https://github.com/grisuno/LazyOwn/blob/5529c6a6037af08f2b91d185f66bcfc520473ddb/core/logging.py) | 247.2 |
| [`utils.py`](https://github.com/grisuno/LazyOwn/blob/5529c6a6037af08f2b91d185f66bcfc520473ddb/utils.py) | 194.1 |
| [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/5529c6a6037af08f2b91d185f66bcfc520473ddb/cli/commands/_base.py) | 172.7 |
| [`skills/lazyown_mcp.py`](https://github.com/grisuno/LazyOwn/blob/5529c6a6037af08f2b91d185f66bcfc520473ddb/skills/lazyown_mcp.py) | 150.5 (large, maybe generated) |
| [`lazyc2.py`](https://github.com/grisuno/LazyOwn/blob/5529c6a6037af08f2b91d185f66bcfc520473ddb/lazyc2.py) | 112.3 (large, maybe generated) |

## Strongest Connections

- 2 -> 1: depends_on (strength 0.9, EXTRACTED)
- 1 -> 4: depends_on (strength 0.9, EXTRACTED)
- 3 -> 0: depends_on (strength 0.9, EXTRACTED)
- 3 -> 8: depends_on (strength 0.9, EXTRACTED)
- 1 -> 8: depends_on (strength 0.9, EXTRACTED)
- 2 -> 0: depends_on (strength 0.9, EXTRACTED)
- 4 -> 2: depends_on (strength 0.9, EXTRACTED)
- 10 -> 1: depends_on (strength 0.9, EXTRACTED)
- 4 -> 6: depends_on (strength 0.9, EXTRACTED)
- 0 -> 1: depends_on (strength 0.9, EXTRACTED)

## Navigation Tips

- Obsidian Graph View works: every community page links back here.
- `connections.json` is machine-readable for GraphRAG pipelines.
- `REPORT.md` states what was extracted vs inferred and current limits.
- Regenerate offline: `readmenator . --rebuild` (no network, no tokens).
