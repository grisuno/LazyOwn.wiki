# modules: kerberos_core

*Community 14 | 16 files | cohesion 0.69*

## Definition

This community groups 16 file(s) rooted at `modules` with dominant language py (cohesion 0.69). Central symbols: `ACEntry`, `ACLTarget`, `ADCSCertipyWrapper`, `ActiveDirectoryCommandSet`, `CertificateTemplate`, `DACLAbuseEngine`, `DelegationAttackPath`, `DelegationEnumerator`. Core file: [`modules/kerberos_core.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/kerberos_core.py) (38 symbols). Documented purpose: Active Directory attack commands — Kerberos, tickets, delegation, DACL, GPO, kerberoasting.  Provides: kerberos_ticket         — Forge silver/golden/diamond/sap.

## Files

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`cli/commands/active_directory.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/active_directory.py) | py | utility | 10 | yes |
| [`cli/commands/payload_arsenal.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/payload_arsenal.py) | py | utility | 8 | yes |
| [`modules/adcs_attacks.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/adcs_attacks.py) | py | utility | 14 | yes |
| [`modules/bloodhound_ingest.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/bloodhound_ingest.py) | py | utility | 11 | yes |
| [`modules/dacl_abuse.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/dacl_abuse.py) | py | utility | 15 | yes |
| [`modules/delegation_attacks.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/delegation_attacks.py) | py | utility | 12 | yes |
| [`modules/dotnet_payload.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/dotnet_payload.py) | py | utility | 12 | yes |
| [`modules/gpo_abuse.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/gpo_abuse.py) | py | utility | 16 | yes |
| [`modules/kerberoasting.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/kerberoasting.py) | py | utility | 18 | yes |
| [`modules/kerberos_core.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/kerberos_core.py) | py | utility | 38 | yes |
| [`modules/kerberos_tickets.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/kerberos_tickets.py) | py | utility | 34 | yes |
| [`modules/linux_advanced_payloads.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/linux_advanced_payloads.py) | py | utility | 17 | yes |
| [`modules/macos_payloads.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/macos_payloads.py) | py | utility | 16 | yes |
| [`modules/polymorphic_engine.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/polymorphic_engine.py) | py | utility | 19 | yes |
| [`modules/staged_delivery.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/staged_delivery.py) | py | utility | 18 | yes |
| [`tests/test_wired_orphans.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_wired_orphans.py) | py | testing | 12 | yes |

## Key Symbols

- `ActiveDirectoryCommandSet` (class, [`cli/commands/active_directory.py:22`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/active_directory.py#L22)) `class ActiveDirectoryCommandSet(LazyOwnCommandSet)` - Kerberos, delegation, DACL, GPO, and Kerberoasting attacks.
- `do_kerberos_ticket` (method, [`cli/commands/active_directory.py:28`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/active_directory.py#L28)) `def do_kerberos_ticket(self, line)` - Forge Kerberos tickets for persistence and lateral movement.
- `do_delegation_enum` (method, [`cli/commands/active_directory.py:169`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/active_directory.py#L169)) `def do_delegation_enum(self, line)` - Enumerate Kerberos delegation configurations.
- `do_delegation_attack` (method, [`cli/commands/active_directory.py:205`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/active_directory.py#L205)) `def do_delegation_attack(self, line)` - Display computed delegation attack paths with exploitation commands.
- `do_dacl_abuse` (method, [`cli/commands/active_directory.py:229`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/active_directory.py#L229)) `def do_dacl_abuse(self, line)` - Enumerate and exploit dangerous AD DACL/SACL entries.
- `do_gpo_abuse` (method, [`cli/commands/active_directory.py:263`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/active_directory.py#L263)) `def do_gpo_abuse(self, line)` - Enumerate and exploit Group Policy Objects.
- `do_kerberoast` (method, [`cli/commands/active_directory.py:307`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/active_directory.py#L307)) `def do_kerberoast(self, line)` - Advanced Kerberoasting — AES-only mode, targeted SPN enumeration.
- `do_adcs_esc` (method, [`cli/commands/active_directory.py:354`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/active_directory.py#L354)) `def do_adcs_esc(self, line)` - Check Active Directory Certificate Services for ESC1-ESC13 vulnerabilities.
- `do_adcs_request` (method, [`cli/commands/active_directory.py:374`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/active_directory.py#L374)) `def do_adcs_request(self, line)` - Request a certificate abusing ESC1 or ESC8 template misconfigurations.
- `do_kerberos_build` (method, [`cli/commands/active_directory.py:462`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/active_directory.py#L462)) `def do_kerberos_build(self, line)` - Build raw Kerberos protocol messages and derive encryption keys.
- `PayloadArsenalCommandSet` (class, [`cli/commands/payload_arsenal.py:23`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/payload_arsenal.py#L23)) `class PayloadArsenalCommandSet(LazyOwnCommandSet)` - Dotnet, reflective DLL, staged delivery, polymorphic, macOS/Linux advanced payloads.
- `do_dotnet_payload` (method, [`cli/commands/payload_arsenal.py:29`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/payload_arsenal.py#L29)) `def do_dotnet_payload(self, line)` - Generate a .NET/C# payload.
- `do_reflective_dll` (method, [`cli/commands/payload_arsenal.py:114`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/payload_arsenal.py#L114)) `def do_reflective_dll(self, line)` - Analyze a PE/DLL for reflective loading and generate loader stubs.
- `do_arsenal_show` (method, [`cli/commands/payload_arsenal.py:183`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/payload_arsenal.py#L183)) `def do_arsenal_show(self, line)` - Show payload arsenal items.
- `do_staged_delivery` (method, [`cli/commands/payload_arsenal.py:241`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/payload_arsenal.py#L241)) `def do_staged_delivery(self, line)` - Generate staged delivery artifacts (HTA, VBA, LNK, ISO, VHD).
- `do_polymorphic` (method, [`cli/commands/payload_arsenal.py:330`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/payload_arsenal.py#L330)) `def do_polymorphic(self, line)` - Apply polymorphic mutation to shellcode.
- `do_macos_payload` (method, [`cli/commands/payload_arsenal.py:397`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/payload_arsenal.py#L397)) `def do_macos_payload(self, line)` - Generate macOS payloads (.app bundles, persistence, TCC bypass).
- `do_linux_advanced_payload` (method, [`cli/commands/payload_arsenal.py:470`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/payload_arsenal.py#L470)) `def do_linux_advanced_payload(self, line)` - Generate advanced Linux payloads (LD_PRELOAD, eBPF, PAM, kernel module).
- `CertificateTemplate` (class, [`modules/adcs_attacks.py:14`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/adcs_attacks.py#L14)) `class CertificateTemplate` - Represents a vulnerable AD CS certificate template.
- `esc_vulnerabilities` (method, [`modules/adcs_attacks.py:35`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/adcs_attacks.py#L35)) `def esc_vulnerabilities(self)` - Determine which ESC attack paths apply to this template.
- `ADCSCertipyWrapper` (class, [`modules/adcs_attacks.py:69`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/adcs_attacks.py#L69)) `class ADCSCertipyWrapper` - High-level wrapper around Certipy for AD CS attacks.
- `__init__` (method, [`modules/adcs_attacks.py:80`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/adcs_attacks.py#L80)) `def __init__(self, certipy_path, timeout)`
- `_find_certipy` (method, [`modules/adcs_attacks.py:85`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/adcs_attacks.py#L85)) `def _find_certipy()` - Locate the certipy executable or Python module.
- `_run` (method, [`modules/adcs_attacks.py:93`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/adcs_attacks.py#L93)) `def _run(self, args, capture)` - Execute a certipy command and return exit code, stdout, stderr.
- `find_certificate_authorities` (method, [`modules/adcs_attacks.py:113`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/adcs_attacks.py#L113)) `def find_certificate_authorities(self, username, password, domain, dc_ip, hashes` - Enumerate certificate authorities in an Active Directory domain.
- `_parse_ca_output` (method, [`modules/adcs_attacks.py:157`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/adcs_attacks.py#L157)) `def _parse_ca_output(output)` - Parse certipy find output for certificate authorities.
- `enumerate_templates` (method, [`modules/adcs_attacks.py:189`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/adcs_attacks.py#L189)) `def enumerate_templates(self, username, password, domain, dc_ip, hashes)` - Enumerate vulnerable certificate templates.
- `_parse_template_output` (method, [`modules/adcs_attacks.py:232`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/adcs_attacks.py#L232)) `def _parse_template_output(self, output)` - Parse certipy JSON output into CertificateTemplate objects.
- `request_certificate_esc1` (method, [`modules/adcs_attacks.py:268`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/adcs_attacks.py#L268)) `def request_certificate_esc1(self, username, password, domain, dc_ip, ca_name, t` - ESC1: Request a certificate with a user-supplied subject alternative name.
- `request_certificate_esc8` (method, [`modules/adcs_attacks.py:322`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/adcs_attacks.py#L322)) `def request_certificate_esc8(self, username, password, domain, dc_ip, ca_server,` - ESC8: HTTP-based certificate enrollment (NTLM relay to AD CS).

## Internal vs External Edges

- Internal resolved imports (EXTRACTED): 32
- Cross-boundary resolved imports (EXTRACTED): 16

## Connections

- [EXTRACTED] depends_on community 14 <-> 2 (strength 0.9): Extracted import edge crosses communities: cli/commands/active_directory.py imports cli/commands/_base.py.
- [EXTRACTED] depends_on community 14 <-> 4 (strength 0.9): Extracted import edge crosses communities: cli/commands/active_directory.py imports core/validators.py.

## Risks

- No scoped security, taint, cycle, or layer risks.

## Open Questions

- What would break if the most connected file in modules: kerberos_core changed?
- Should modules: kerberos_core be split, given cohesion 0.69?

## Sources

- [`cli/commands/active_directory.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/active_directory.py)
- [`cli/commands/payload_arsenal.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/payload_arsenal.py)
- [`modules/adcs_attacks.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/adcs_attacks.py)
- [`modules/bloodhound_ingest.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/bloodhound_ingest.py)
- [`modules/dacl_abuse.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/dacl_abuse.py)
- [`modules/delegation_attacks.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/delegation_attacks.py)
- [`modules/dotnet_payload.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/dotnet_payload.py)
- [`modules/gpo_abuse.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/gpo_abuse.py)
- [`modules/kerberoasting.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/kerberoasting.py)
- [`modules/kerberos_core.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/kerberos_core.py)
- [`modules/kerberos_tickets.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/kerberos_tickets.py)
- [`modules/linux_advanced_payloads.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/linux_advanced_payloads.py)
- [`modules/macos_payloads.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/macos_payloads.py)
- [`modules/polymorphic_engine.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/polymorphic_engine.py)
- [`modules/staged_delivery.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/staged_delivery.py)
- [`tests/test_wired_orphans.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_wired_orphans.py)
