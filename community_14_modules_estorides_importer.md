# modules: estorides_importer

*Community 14 | 31 files | cohesion 0.42*

## Definition

This community groups 31 file(s) rooted at `modules` with dominant language py (cohesion 0.42). Central symbols: `CVEMapper`, `CollectedFact`, `ComplianceEngine`, `ComplianceFinding`, `CounterIntelFinding`, `CrackResult`, `CredentialMapper`, `DBWriteQueue`. Core file: [`modules/estorides_importer.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/estorides_importer.py) (47 symbols). Documented purpose: OPSEC and cleanup commands — scoring, log tamper, forensic cleaner, timestomp, memory, network.  Provides: opsec_score             — Real-time OPSEC risk assess.

## Files

### `modules` (16 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`modules/compliance.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/compliance.py) | py | utility | 26 | yes |
| [`modules/crack_consumer.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/crack_consumer.py) | py | utility | 3 | yes |
| [`modules/db.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/db.py) | py | utility | 37 | yes |
| [`modules/db_writer.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/db_writer.py) | py | utility | 13 | yes |
| [`modules/estorides_importer.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/estorides_importer.py) | py | utility | 47 | yes |

### `modules/integrations` (5 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`modules/integrations/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/integrations/__init__.py) | py | utility | 0 | yes |
| [`modules/integrations/misp_export.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/integrations/misp_export.py) | py | utility | 39 | yes |
| [`modules/integrations/nuclei_bridge.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/integrations/nuclei_bridge.py) | py | utility | 30 | yes |
| [`modules/integrations/nuclei_parser.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/integrations/nuclei_parser.py) | py | utility | 17 | yes |
| [`modules/integrations/searchsploit.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/integrations/searchsploit.py) | py | utility | 27 | yes |

### `tests` (4 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`tests/test_db.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_db.py) | py | testing | 13 | yes |
| [`tests/test_db_writer.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_db_writer.py) | py | testing | 10 | yes |
| [`tests/test_opsec_scorer.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_opsec_scorer.py) | py | testing | 13 | yes |
| [`tests/test_opsec_scorer_consolidated.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_opsec_scorer_consolidated.py) | py | testing | 22 | yes |

### `cli/commands` (2 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`cli/commands/opsec_cleanup.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/opsec_cleanup.py) | py | utility | 9 | yes |
| [`cli/commands/security.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/security.py) | py | utility | 10 | yes |

### `skills/mcp_tools` (2 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`skills/mcp_tools/db.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/mcp_tools/db.py) | py | utility | 2 | yes |
| [`skills/mcp_tools/lazysearch.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/mcp_tools/lazysearch.py) | py | utility | 1 | yes |

### `lazyc2/blueprints` (1 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`lazyc2/blueprints/compliance.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/lazyc2/blueprints/compliance.py) | py | presentation | 6 | yes |

### `modules/sinks` (1 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`modules/sinks/campaign_db.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/sinks/campaign_db.py) | py | utility | 2 | yes |

*... and 11 more files in this community.*


## Key Symbols

- `OpsecCleanupCommandSet` (class, [`cli/commands/opsec_cleanup.py:19`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/opsec_cleanup.py#L19)) `class OpsecCleanupCommandSet(LazyOwnCommandSet)` - OPSEC scoring, log tampering, forensic cleaning, timestomping, memory/network OPSEC.
- `do_opsec_score` (method, [`cli/commands/opsec_cleanup.py:25`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/opsec_cleanup.py#L25)) `def do_opsec_score(self, line)` - Real-time OPSEC risk assessment with contextual action gating (v2).
- `do_log_tamper` (method, [`cli/commands/opsec_cleanup.py:97`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/opsec_cleanup.py#L97)) `def do_log_tamper(self, line)` - Cross-platform log clearing commands.
- `do_forensic_clean` (method, [`cli/commands/opsec_cleanup.py:162`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/opsec_cleanup.py#L162)) `def do_forensic_clean(self, line)` - Clean forensic artifacts — Prefetch, Shimcache, Amcache, Jump Lists, etc.
- `do_timestomp` (method, [`cli/commands/opsec_cleanup.py:219`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/opsec_cleanup.py#L219)) `def do_timestomp(self, line)` - Manipulate file MACB timestamps to evade forensic timeline analysis.
- `do_memory_clean` (method, [`cli/commands/opsec_cleanup.py:288`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/opsec_cleanup.py#L288)) `def do_memory_clean(self, line)` - Clean memory artifacts — Kerberos tickets, clipboard, env vars, credentials.
- `do_network_opsec` (method, [`cli/commands/opsec_cleanup.py:342`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/opsec_cleanup.py#L342)) `def do_network_opsec(self, line)` - Network OPSEC — proxy chains, DoH, canary detection, traffic analysis.
- `do_auditd_disable` (method, [`cli/commands/opsec_cleanup.py:445`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/opsec_cleanup.py#L445)) `def do_auditd_disable(self, line)` - Generate commands to disable Linux auditd.
- `do_sysmon_disable` (method, [`cli/commands/opsec_cleanup.py:468`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/opsec_cleanup.py#L468)) `def do_sysmon_disable(self, line)` - Generate commands to disable Windows Sysmon.
- `SecurityCommandSet` (class, [`cli/commands/security.py:20`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/security.py#L20)) `class SecurityCommandSet(LazyOwnCommandSet)` - OPSEC scoring, credential vault, and hash cracking commands.
- `do_opsec` (method, [`cli/commands/security.py:26`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/security.py#L26)) `def do_opsec(self, line)` - Score OPSEC risk for a LazyOwn command before execution.
- `do_seal_credentials` (method, [`cli/commands/security.py:106`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/security.py#L106)) `def do_seal_credentials(self, _line)` - Encrypt all sensitive values in payload.json using AES-256-GCM.
- `do_rotate_aes` (method, [`cli/commands/security.py:127`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/security.py#L127)) `def do_rotate_aes(self, _line)` - Generate a new AES key and re-encrypt all sealed credentials.
- `do_unseal_credentials` (method, [`cli/commands/security.py:150`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/security.py#L150)) `def do_unseal_credentials(self, _line)` - Decrypt sealed credential values in payload.json for inspection.
- `do_crack_hashes` (method, [`cli/commands/security.py:170`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/security.py#L170)) `def do_crack_hashes(self, line)` - Crack password hashes from a file using John the Ripper or Hashcat.
- `complete_opsec` (method, [`cli/commands/security.py:267`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/security.py#L267)) `def complete_opsec(self, text, line, begidx, endidx)`
- `complete_crack_hashes` (method, [`cli/commands/security.py:276`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/security.py#L276)) `def complete_crack_hashes(self, text, line, begidx, endidx)`
- `do_crack_facts` (method, [`cli/commands/security.py:281`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/security.py#L281)) `def do_crack_facts(self, line)` - Crack crypt hashes harvested into the FactStore for one host.
- `complete_crack_facts` (method, [`cli/commands/security.py:319`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/security.py#L319)) `def complete_crack_facts(self, text, line, begidx, endidx)`
- `_decoy_or_none` (function, [`lazyc2/blueprints/compliance.py:27`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/lazyc2/blueprints/compliance.py#L27)) `def _decoy_or_none()`
- `compliance_dashboard` (function, [`lazyc2/blueprints/compliance.py:34`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/lazyc2/blueprints/compliance.py#L34)) `def compliance_dashboard()`
- `compliance_report` (function, [`lazyc2/blueprints/compliance.py:56`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/lazyc2/blueprints/compliance.py#L56)) `def compliance_report()`
- `compliance_add_evidence` (function, [`lazyc2/blueprints/compliance.py:88`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/lazyc2/blueprints/compliance.py#L88)) `def compliance_add_evidence()`
- `compliance_verify_evidence` (function, [`lazyc2/blueprints/compliance.py:126`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/lazyc2/blueprints/compliance.py#L126)) `def compliance_verify_evidence()`
- `compliance_export` (function, [`lazyc2/blueprints/compliance.py:140`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/lazyc2/blueprints/compliance.py#L140)) `def compliance_export(format)`
- `EvidenceEntry` (class, [`modules/compliance.py:341`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/compliance.py#L341)) `class EvidenceEntry`
- `EvidenceChain` (class, [`modules/compliance.py:350`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/compliance.py#L350)) `class EvidenceChain` - Merkle-style chain of custody for red-team evidence.
- `__init__` (method, [`modules/compliance.py:358`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/compliance.py#L358)) `def __init__(self, sessions_dir)`
- `_load` (method, [`modules/compliance.py:365`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/compliance.py#L365)) `def _load(self)`
- `_hash_entry` (method, [`modules/compliance.py:380`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/compliance.py#L380)) `def _hash_entry(self, entry)`

## Internal vs External Edges

- Internal resolved imports (EXTRACTED): 47
- Cross-boundary resolved imports (EXTRACTED): 66

## Connections

- [EXTRACTED] depends_on community 0 <-> 14 (strength 0.9): Extracted import edge crosses communities: cli/commands/campaign.py imports modules/db.py.

## Risks

- No scoped security, taint, cycle, or layer risks.

## Open Questions

- What would break if the most connected file in modules: estorides_importer changed?
- Should modules: estorides_importer be split, given cohesion 0.42?

## Sources

- [`cli/commands/opsec_cleanup.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/opsec_cleanup.py)
- [`cli/commands/security.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/security.py)
- [`lazyc2/blueprints/compliance.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/lazyc2/blueprints/compliance.py)
- [`modules/compliance.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/compliance.py)
- [`modules/crack_consumer.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/crack_consumer.py)
- [`modules/db.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/db.py)
- [`modules/db_writer.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/db_writer.py)
- [`modules/estorides_importer.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/estorides_importer.py)
- [`modules/factsio.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/factsio.py)
- [`modules/forensic_cleaner.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/forensic_cleaner.py)
- [`modules/hash_cracker.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/hash_cracker.py)
- [`modules/integrations/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/integrations/__init__.py)
- [`modules/integrations/misp_export.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/integrations/misp_export.py)
- [`modules/integrations/nuclei_bridge.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/integrations/nuclei_bridge.py)
- [`modules/integrations/nuclei_parser.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/integrations/nuclei_parser.py)
- [`modules/integrations/searchsploit.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/integrations/searchsploit.py)
- [`modules/intelligence_engine.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/intelligence_engine.py)
- [`modules/lazy_search.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_search.py)
- [`modules/log_tamper.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/log_tamper.py)
- [`modules/memory_cleaner.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/memory_cleaner.py)
- *... and 11 more*
