# modules: intel_fusion

*Community 11 | 33 files | cohesion 0.45*

## Definition

This community groups 33 file(s) rooted at `modules` with dominant language py (cohesion 0.45). Central symbols: `ACEntry`, `ACLTarget`, `ADCSCertipyWrapper`, `ActiveDirectoryCommandSet`, `CertificateTemplate`, `DACLAbuseEngine`, `DelegationAttackPath`, `DelegationEnumerator`. Core file: [`modules/intel_fusion.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/intel_fusion.py) (39 symbols). Documented purpose: Active Directory attack commands — Kerberos, tickets, delegation, DACL, GPO, kerberoasting.  Provides: kerberos_ticket         — Forge silver/golden/diamond/sap.

## Files

### `modules` (25 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`modules/adcs_attacks.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/adcs_attacks.py) | py | utility | 14 | yes |
| [`modules/attack_surface3d.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/attack_surface3d.py) | py | utility | 11 | yes |
| [`modules/bloodhound_ingest.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/bloodhound_ingest.py) | py | utility | 11 | yes |
| [`modules/dacl_abuse.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/dacl_abuse.py) | py | utility | 15 | yes |
| [`modules/delegation_attacks.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/delegation_attacks.py) | py | utility | 12 | yes |
| [`modules/estorides_fusion.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/estorides_fusion.py) | py | utility | 11 | yes |
| [`modules/finding_lifecycle.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/finding_lifecycle.py) | py | utility | 27 | yes |
| [`modules/gpo_abuse.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/gpo_abuse.py) | py | utility | 16 | yes |
| [`modules/intel_fusion.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/intel_fusion.py) | py | utility | 39 | yes |
| [`modules/kerberoasting.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/kerberoasting.py) | py | utility | 18 | yes |
| [`modules/kerberos_core.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/kerberos_core.py) | py | utility | 38 | yes |
| [`modules/kerberos_tickets.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/kerberos_tickets.py) | py | utility | 34 | yes |

### `modules/sinks` (3 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`modules/sinks/attack_graph.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/sinks/attack_graph.py) | py | utility | 1 | yes |
| [`modules/sinks/lazy_intel.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/sinks/lazy_intel.py) | py | utility | 3 | yes |
| [`modules/sinks/world_diff.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/sinks/world_diff.py) | py | utility | 4 | yes |

### `cli/commands` (2 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`cli/commands/active_directory.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/active_directory.py) | py | utility | 10 | yes |
| [`cli/commands/surface.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/surface.py) | py | utility | 3 | yes |

### `tests` (2 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`tests/test_intel_fusion.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_intel_fusion.py) | py | testing | 22 | yes |
| [`tests/test_lazy_world_diff.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_lazy_world_diff.py) | py | testing | 18 | yes |

### `skills/mcp_tools` (1 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`skills/mcp_tools/lazy_intel.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/mcp_tools/lazy_intel.py) | py | utility | 1 | yes |

*... and 13 more files in this community.*


## Key Symbols

- `ActiveDirectoryCommandSet` (class, [`cli/commands/active_directory.py:22`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/active_directory.py#L22)) `class ActiveDirectoryCommandSet(LazyOwnCommandSet)` - Kerberos, delegation, DACL, GPO, and Kerberoasting attacks.
- `do_kerberos_ticket` (method, [`cli/commands/active_directory.py:28`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/active_directory.py#L28)) `def do_kerberos_ticket(self, line)` - Forge Kerberos tickets for persistence and lateral movement.
- `do_delegation_enum` (method, [`cli/commands/active_directory.py:169`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/active_directory.py#L169)) `def do_delegation_enum(self, line)` - Enumerate Kerberos delegation configurations.
- `do_delegation_attack` (method, [`cli/commands/active_directory.py:205`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/active_directory.py#L205)) `def do_delegation_attack(self, line)` - Display computed delegation attack paths with exploitation commands.
- `do_dacl_abuse` (method, [`cli/commands/active_directory.py:229`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/active_directory.py#L229)) `def do_dacl_abuse(self, line)` - Enumerate and exploit dangerous AD DACL/SACL entries.
- `do_gpo_abuse` (method, [`cli/commands/active_directory.py:263`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/active_directory.py#L263)) `def do_gpo_abuse(self, line)` - Enumerate and exploit Group Policy Objects.
- `do_kerberoast` (method, [`cli/commands/active_directory.py:307`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/active_directory.py#L307)) `def do_kerberoast(self, line)` - Advanced Kerberoasting — AES-only mode, targeted SPN enumeration.
- `do_adcs_esc` (method, [`cli/commands/active_directory.py:354`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/active_directory.py#L354)) `def do_adcs_esc(self, line)` - Check Active Directory Certificate Services for ESC1-ESC13 vulnerabilities.
- `do_adcs_request` (method, [`cli/commands/active_directory.py:374`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/active_directory.py#L374)) `def do_adcs_request(self, line)` - Request a certificate abusing ESC1 or ESC8 template misconfigurations.
- `do_kerberos_build` (method, [`cli/commands/active_directory.py:462`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/active_directory.py#L462)) `def do_kerberos_build(self, line)` - Build raw Kerberos protocol messages and derive encryption keys.
- `SurfaceCommandSet` (class, [`cli/commands/surface.py:36`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/surface.py#L36)) `class SurfaceCommandSet(LazyOwnCommandSet)` - Discovery scans and OSINT fusion for the attack surface.
- `do_scandiscovery` (method, [`cli/commands/surface.py:43`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/surface.py#L43)) `def do_scandiscovery(self, line)` - Scan every discovery IP with operator confirmation.
- `do_estorides_intel` (method, [`cli/commands/surface.py:86`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/surface.py#L86)) `def do_estorides_intel(self, line)` - Fuse estorides OSINT entities into the campaign intel graphs.
- `CertificateTemplate` (class, [`modules/adcs_attacks.py:14`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/adcs_attacks.py#L14)) `class CertificateTemplate` - Represents a vulnerable AD CS certificate template.
- `esc_vulnerabilities` (method, [`modules/adcs_attacks.py:35`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/adcs_attacks.py#L35)) `def esc_vulnerabilities(self)` - Determine which ESC attack paths apply to this template.
- `ADCSCertipyWrapper` (class, [`modules/adcs_attacks.py:69`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/adcs_attacks.py#L69)) `class ADCSCertipyWrapper` - High-level wrapper around Certipy for AD CS attacks.
- `__init__` (method, [`modules/adcs_attacks.py:80`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/adcs_attacks.py#L80)) `def __init__(self, certipy_path, timeout)`
- `_find_certipy` (method, [`modules/adcs_attacks.py:85`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/adcs_attacks.py#L85)) `def _find_certipy()` - Locate the certipy executable or Python module.
- `_run` (method, [`modules/adcs_attacks.py:93`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/adcs_attacks.py#L93)) `def _run(self, args, capture)` - Execute a certipy command and return exit code, stdout, stderr.
- `find_certificate_authorities` (method, [`modules/adcs_attacks.py:113`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/adcs_attacks.py#L113)) `def find_certificate_authorities(self, username, password, domain, dc_ip, hashes` - Enumerate certificate authorities in an Active Directory domain.
- `_parse_ca_output` (method, [`modules/adcs_attacks.py:157`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/adcs_attacks.py#L157)) `def _parse_ca_output(output)` - Parse certipy find output for certificate authorities.
- `enumerate_templates` (method, [`modules/adcs_attacks.py:189`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/adcs_attacks.py#L189)) `def enumerate_templates(self, username, password, domain, dc_ip, hashes)` - Enumerate vulnerable certificate templates.
- `_parse_template_output` (method, [`modules/adcs_attacks.py:232`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/adcs_attacks.py#L232)) `def _parse_template_output(self, output)` - Parse certipy JSON output into CertificateTemplate objects.
- `request_certificate_esc1` (method, [`modules/adcs_attacks.py:268`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/adcs_attacks.py#L268)) `def request_certificate_esc1(self, username, password, domain, dc_ip, ca_name, t` - ESC1: Request a certificate with a user-supplied subject alternative name.
- `request_certificate_esc8` (method, [`modules/adcs_attacks.py:322`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/adcs_attacks.py#L322)) `def request_certificate_esc8(self, username, password, domain, dc_ip, ca_server,` - ESC8: HTTP-based certificate enrollment (NTLM relay to AD CS).
- `authenticate_with_certificate` (method, [`modules/adcs_attacks.py:367`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/adcs_attacks.py#L367)) `def authenticate_with_certificate(self, cert_file, domain, dc_ip, username)` - Authenticate to the domain using a certificate and retrieve NT hash.
- `assess_vulnerability` (method, [`modules/adcs_attacks.py:411`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/adcs_attacks.py#L411)) `def assess_vulnerability(self, username, password, domain, dc_ip, hashes)` - Run a full AD CS vulnerability assessment.
- `_family_color` (function, [`modules/attack_surface3d.py:112`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/attack_surface3d.py#L112)) `def _family_color(name)` - Stable dusty HSL color from a community name (djb2, ReadMenator).
- `_pagerank` (function, [`modules/attack_surface3d.py:123`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/attack_surface3d.py#L123)) `def _pagerank(ids, pairs, alpha, max_iter, tol)` - PageRank over node ids (same contract as ReadMenator rank).
- `_host_of` (function, [`modules/attack_surface3d.py:153`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/attack_surface3d.py#L153)) `def _host_of(node)` - Return the dotted IP a surface node belongs to, or "".

## Internal vs External Edges

- Internal resolved imports (EXTRACTED): 60
- Cross-boundary resolved imports (EXTRACTED): 68

## Connections

- [EXTRACTED] depends_on community 11 <-> 3 (strength 0.9): Extracted import edge crosses communities: cli/commands/active_directory.py imports cli/commands/_base.py.
- [EXTRACTED] depends_on community 11 <-> 4 (strength 0.9): Extracted import edge crosses communities: cli/commands/active_directory.py imports core/validators.py.

## Risks

- No scoped security, taint, cycle, or layer risks.

## Open Questions

- What would break if the most connected file in modules: intel_fusion changed?
- Should modules: intel_fusion be split, given cohesion 0.45?

## Sources

- [`cli/commands/active_directory.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/active_directory.py)
- [`cli/commands/surface.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/commands/surface.py)
- [`modules/adcs_attacks.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/adcs_attacks.py)
- [`modules/attack_surface3d.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/attack_surface3d.py)
- [`modules/bloodhound_ingest.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/bloodhound_ingest.py)
- [`modules/dacl_abuse.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/dacl_abuse.py)
- [`modules/delegation_attacks.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/delegation_attacks.py)
- [`modules/estorides_fusion.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/estorides_fusion.py)
- [`modules/finding_lifecycle.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/finding_lifecycle.py)
- [`modules/gpo_abuse.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/gpo_abuse.py)
- [`modules/intel_fusion.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/intel_fusion.py)
- [`modules/kerberoasting.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/kerberoasting.py)
- [`modules/kerberos_core.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/kerberos_core.py)
- [`modules/kerberos_tickets.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/kerberos_tickets.py)
- [`modules/lazy_checks.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_checks.py)
- [`modules/lazy_cve_feed.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_cve_feed.py)
- [`modules/lazy_exposure.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_exposure.py)
- [`modules/lazy_feedmatch.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_feedmatch.py)
- [`modules/lazy_heat.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_heat.py)
- [`modules/lazy_hostscore.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_hostscore.py)
- *... and 13 more*
