# Second Brain

*Last synthesized: 2026-10-10 | 914 files | 23 concept pages | offline, zero tokens*

> Raw sources -> readmenator wiki -> links (Karpathy LLM Wiki Pattern, deterministic).
> Start here, then open one community page. Prefer grep over full reads.

## Vault Overview

The codebase centres on `logging.py`, [`utils.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/utils.py), `_base.py`. Architecturally it is 6 layers, dominant utility (576 files) across 23 import-based communities. Recorded risk surface: 0 security findings and 21 dependency cycles.

Surprising tissue lives between modules: autonomous_daemon, cli/commands, cli: 20 extracted cross-community imports and 0 inferred bridges. Follow `connections.json` sorted by strength before refactoring.

Open work clusters around documentation (86% file coverage), 0 security findings, 20 taint paths, and 5 suggested exploration questions in `queries.md`.

## Stats

| Metric | Value |
|--------|-------|
| Files | 914 |
| Symbols | 17291 |
| Resolved imports | 3235 |
| Languages | asm, c, cpp, cs, h, js, lua, php, py, sh |
| Communities | 23 |
| Doc coverage | 86% (784/914 files) |
| Security findings | 0 |
| Estimated read cost | ~535489 tokens (chars/4, offline so $0) |
| Large files (>256KB, maybe generated) | 7: [`lazyc2.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/lazyc2.py), `lazyown_mcp.py`, `mcp_generated_tools.py`, `html2pdf.bundle.min.js`, `vis-network-9.1.2.min.js` (+2 more) |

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
- [modules: mcp_server (30 files, cohesion 0.70)](community_7_modules_mcp_server)
- [modules: lazy_rbac (23 files, cohesion 0.41)](community_8_modules_lazy_rbac)
- [static/js (23 files, cohesion 0.54)](community_9_static_js)
- [skills/claude_md_orchestrator (13 files, cohesion 0.85)](community_10_skills_claude_md_orchestrator)
- [modules: kerberos_core (7 files, cohesion 0.88)](community_11_modules_kerberos_core)
- [modules: saas_attacks (7 files, cohesion 0.86)](community_12_modules_saas_attacks)
- [modules: polymorphic_engine (6 files, cohesion 0.83)](community_13_modules_polymorphic_engine)
- [contrib/legacy (5 files, cohesion 0.80)](community_14_contrib_legacy)
- [scripts: journal (3 files, cohesion 1.00)](community_15_scripts_journal)
- [modules/backdoor (2 files, cohesion 1.00)](community_16_modules_backdoor)
- [poc_tui (2 files, cohesion 1.00)](community_17_poc_tui)
- [scripts: check_contract_manifest (2 files, cohesion 1.00)](community_18_scripts_check_contract_manifest)
- [scripts: migrate_lazyown (2 files, cohesion 1.00)](community_19_scripts_migrate_lazyown)
- [test (2 files, cohesion 1.00)](community_20_test)
- [tools (2 files, cohesion 1.00)](community_21_tools)
- [orphans (210 files, cohesion 0.00)](community_22_orphans)

## God Nodes

| File | Score |
|------|-------|
| [`core/logging.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/core/logging.py) | 247.2 |
| [`utils.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/utils.py) | 196.1 |
| [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/cli/commands/_base.py) | 174.7 |
| [`skills/lazyown_mcp.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/skills/lazyown_mcp.py) | 150.5 (large, maybe generated) |
| [`lazyc2.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/lazyc2.py) | 112.3 (large, maybe generated) |

## Strongest Connections

- 2 -> 1: depends_on (strength 0.9, EXTRACTED)
- 1 -> 4: depends_on (strength 0.9, EXTRACTED)
- 3 -> 0: depends_on (strength 0.9, EXTRACTED)
- 3 -> 8: depends_on (strength 0.9, EXTRACTED)
- 1 -> 8: depends_on (strength 0.9, EXTRACTED)
- 2 -> 0: depends_on (strength 0.9, EXTRACTED)
- 4 -> 2: depends_on (strength 0.9, EXTRACTED)
- 11 -> 1: depends_on (strength 0.9, EXTRACTED)
- 4 -> 6: depends_on (strength 0.9, EXTRACTED)
- 7 -> 1: depends_on (strength 0.9, EXTRACTED)

## Navigation Tips

- Obsidian Graph View works: every community page links back here.
- `connections.json` is machine-readable for GraphRAG pipelines.
- `REPORT.md` states what was extracted vs inferred and current limits.
- Regenerate offline: `readmenator . --rebuild` (no network, no tokens).
