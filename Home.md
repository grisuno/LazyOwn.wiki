# Second Brain

*Last synthesized: 2026-10-10 | 918 files | 23 concept pages | offline, zero tokens*

> Raw sources -> readmenator wiki -> links (Karpathy LLM Wiki Pattern, deterministic).
> Start here, then open one community page. Prefer grep over full reads.

## Vault Overview

The codebase centres on `logging.py`, [`utils.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/utils.py), `_base.py`. Architecturally it is 6 layers, dominant utility (577 files) across 23 import-based communities. Recorded risk surface: 0 security findings and 21 dependency cycles.

Surprising tissue lives between cli/commands, modules: lazyown_policy, cli: 20 extracted cross-community imports and 0 inferred bridges. Follow `connections.json` sorted by strength before refactoring.

Open work clusters around documentation (86% file coverage), 0 security findings, 20 taint paths, and 5 suggested exploration questions in `queries.md`.

## Stats

| Metric | Value |
|--------|-------|
| Files | 918 |
| Symbols | 17444 |
| Resolved imports | 3313 |
| Languages | asm, c, cpp, cs, h, js, lua, php, py, sh |
| Communities | 23 |
| Doc coverage | 86% (788/918 files) |
| Security findings | 0 |
| Estimated read cost | ~539931 tokens (chars/4, offline so $0) |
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

- [cli/commands (137 files, cohesion 0.59)](community_0_cli_commands)
- [modules: lazyown_policy (123 files, cohesion 0.57)](community_1_modules_lazyown_policy)
- [cli (89 files, cohesion 0.56)](community_2_cli)
- [modules: autonomous_daemon (71 files, cohesion 0.47)](community_3_modules_autonomous_daemon)
- [lazyc2/security (63 files, cohesion 0.56)](community_4_lazyc2_security)
- [modules: wizard (55 files, cohesion 0.46)](community_5_modules_wizard)
- [lazygui/panels (54 files, cohesion 0.94)](community_6_lazygui_panels)
- [skills/claude_md_orchestrator (28 files, cohesion 0.75)](community_7_skills_claude_md_orchestrator)
- [static/js (23 files, cohesion 0.53)](community_8_static_js)
- [modules: engagement_hooks (16 files, cohesion 0.36)](community_9_modules_engagement_hooks)
- [modules: opsec_scorer (9 files, cohesion 0.53)](community_10_modules_opsec_scorer)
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
| [`utils.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/utils.py) | 194.1 |
| [`cli/commands/_base.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/cli/commands/_base.py) | 172.7 |
| [`skills/lazyown_mcp.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/skills/lazyown_mcp.py) | 150.5 (large, maybe generated) |
| [`lazyc2.py`](https://github.com/grisuno/LazyOwn/blob/1447b977a3977cc62b955136c6f4a022cda855cb/lazyc2.py) | 112.3 (large, maybe generated) |

## Strongest Connections

- 2 -> 0: depends_on (strength 0.9, EXTRACTED)
- 0 -> 5: depends_on (strength 0.9, EXTRACTED)
- 4 -> 1: depends_on (strength 0.9, EXTRACTED)
- 4 -> 9: depends_on (strength 0.9, EXTRACTED)
- 0 -> 9: depends_on (strength 0.9, EXTRACTED)
- 2 -> 1: depends_on (strength 0.9, EXTRACTED)
- 5 -> 2: depends_on (strength 0.9, EXTRACTED)
- 11 -> 0: depends_on (strength 0.9, EXTRACTED)
- 5 -> 3: depends_on (strength 0.9, EXTRACTED)
- 1 -> 0: depends_on (strength 0.9, EXTRACTED)

## Navigation Tips

- Obsidian Graph View works: every community page links back here.
- `connections.json` is machine-readable for GraphRAG pipelines.
- `REPORT.md` states what was extracted vs inferred and current limits.
- Regenerate offline: `readmenator . --rebuild` (no network, no tokens).
