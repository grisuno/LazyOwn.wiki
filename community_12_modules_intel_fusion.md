# modules: intel_fusion

*Community 12 | 35 files | cohesion 0.45*

## Definition

This community groups 35 file(s) rooted at `modules` with dominant language py (cohesion 0.45). Central symbols: `ExploitSighting`, `FeedEntry`, `FindingRecord`, `MatchStore`, `RetestRecord`, `Sighting`, `SurfaceCommandSet`, `SurfaceEdge`. Core file: [`modules/intel_fusion.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/intel_fusion.py) (35 symbols). Documented purpose: Attack-surface operations: confirmed discovery scans, estorides fusion.  ``scandiscovery`` lists every IP found in the sessions discovery files and only launche.

## Files

### `modules` (16 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`modules/attack_surface3d.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/attack_surface3d.py) | py | utility | 11 | yes |
| [`modules/estorides_fusion.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/estorides_fusion.py) | py | utility | 11 | yes |
| [`modules/finding_lifecycle.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/finding_lifecycle.py) | py | utility | 27 | yes |
| [`modules/intel_fusion.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/intel_fusion.py) | py | utility | 35 | yes |
| [`modules/lazy_bridge.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/lazy_bridge.py) | py | utility | 23 | yes |
| [`modules/lazy_checks.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/lazy_checks.py) | py | utility | 4 | yes |
| [`modules/lazy_cve_feed.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/lazy_cve_feed.py) | py | utility | 30 | yes |

### `tests` (13 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`tests/test_asset_gate.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/tests/test_asset_gate.py) | py | testing | 16 | yes |
| [`tests/test_attack_surface3d.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/tests/test_attack_surface3d.py) | py | testing | 8 | yes |
| [`tests/test_cve_pipeline.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/tests/test_cve_pipeline.py) | py | testing | 11 | yes |
| [`tests/test_estorides_fusion.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/tests/test_estorides_fusion.py) | py | testing | 12 | yes |
| [`tests/test_finding_lifecycle.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/tests/test_finding_lifecycle.py) | py | testing | 10 | yes |
| [`tests/test_intel_fusion.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/tests/test_intel_fusion.py) | py | testing | 22 | yes |
| [`tests/test_lazy_checks.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/tests/test_lazy_checks.py) | py | testing | 6 | yes |

### `skills/mcp_tools` (3 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`skills/mcp_tools/lazy_intel.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/skills/mcp_tools/lazy_intel.py) | py | utility | 1 | yes |
| [`skills/mcp_tools/lazy_status.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/skills/mcp_tools/lazy_status.py) | py | utility | 1 | yes |
| [`skills/mcp_tools/lazy_sync.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/skills/mcp_tools/lazy_sync.py) | py | utility | 1 | yes |

### `cli` (2 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`cli/surface_graph.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/cli/surface_graph.py) | py | utility | 33 | yes |
| [`cli/surface_tui.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/cli/surface_tui.py) | py | utility | 19 | yes |

### `cli/commands` (1 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`cli/commands/surface.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/cli/commands/surface.py) | py | utility | 3 | yes |

*... and 15 more files in this community.*


## Key Symbols

- `SurfaceCommandSet` (class, [`cli/commands/surface.py:36`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/cli/commands/surface.py#L36)) `class SurfaceCommandSet(LazyOwnCommandSet)` - Discovery scans and OSINT fusion for the attack surface.
- `do_scandiscovery` (method, [`cli/commands/surface.py:43`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/cli/commands/surface.py#L43)) `def do_scandiscovery(self, line)` - Scan every discovery IP with operator confirmation.
- `do_estorides_intel` (method, [`cli/commands/surface.py:86`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/cli/commands/surface.py#L86)) `def do_estorides_intel(self, line)` - Fuse estorides OSINT entities into the campaign intel graphs.
- `_slug_host` (function, [`cli/surface_graph.py:75`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/cli/surface_graph.py#L75)) `def _slug_host(ip)` - Return the canonical ``host-<dotted-ip>`` id used by the web graph.
- `_slug_port` (function, [`cli/surface_graph.py:80`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/cli/surface_graph.py#L80)) `def _slug_port(host_id, port, protocol)` - Return a stable port-node id rooted at ``host_id``.
- `SurfaceNode` (class, [`cli/surface_graph.py:87`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/cli/surface_graph.py#L87)) `class SurfaceNode` - A node in the network surface graph.
- `to_dict` (method, [`cli/surface_graph.py:102`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/cli/surface_graph.py#L102)) `def to_dict(self)` - Return a JSON-serialisable view of the node.
- `SurfaceEdge` (class, [`cli/surface_graph.py:113`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/cli/surface_graph.py#L113)) `class SurfaceEdge` - A directed edge between two surface nodes.
- `to_dict` (method, [`cli/surface_graph.py:120`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/cli/surface_graph.py#L120)) `def to_dict(self)` - Return a JSON-serialisable view of the edge.
- `SurfaceGraph` (class, [`cli/surface_graph.py:126`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/cli/surface_graph.py#L126)) `class SurfaceGraph` - Aggregate snapshot of nodes + edges discovered on disk.
- `to_dict` (method, [`cli/surface_graph.py:135`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/cli/surface_graph.py#L135)) `def to_dict(self)` - Return a JSON-serialisable view (mirrors the web UI payload).
- `stats` (method, [`cli/surface_graph.py:146`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/cli/surface_graph.py#L146)) `def stats(self)` - Return per-kind node counts plus edge count.
- `children_of` (method, [`cli/surface_graph.py:153`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/cli/surface_graph.py#L153)) `def children_of(self, node_id)` - Return nodes that ``node_id`` points to via an outgoing edge.
- `get` (method, [`cli/surface_graph.py:165`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/cli/surface_graph.py#L165)) `def get(self, node_id)` - Return the node with ``node_id`` or ``None``.
- `SurfaceGraphConfig` (class, [`cli/surface_graph.py:174`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/cli/surface_graph.py#L174)) `class SurfaceGraphConfig` - Configuration for :class:`SurfaceGraphBuilder`.
- `SurfaceGraphBuilder` (class, [`cli/surface_graph.py:196`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/cli/surface_graph.py#L196)) `class SurfaceGraphBuilder` - Compose a :class:`SurfaceGraph` from on-disk session artefacts.
- `__init__` (method, [`cli/surface_graph.py:199`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/cli/surface_graph.py#L199)) `def __init__(self, config)`
- `build` (method, [`cli/surface_graph.py:202`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/cli/surface_graph.py#L202)) `def build(self)` - Read every session artefact and return the assembled graph.
- `_kind_order` (method, [`cli/surface_graph.py:331`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/cli/surface_graph.py#L331)) `def _kind_order(kind)`
- `_build_c2_node` (method, [`cli/surface_graph.py:341`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/cli/surface_graph.py#L341)) `def _build_c2_node(self, local_ips, payload)`
- `_discover_local_ips` (method, [`cli/surface_graph.py:359`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/cli/surface_graph.py#L359)) `def _discover_local_ips(self)`
- `_fallback_local_ips` (method, [`cli/surface_graph.py:380`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/cli/surface_graph.py#L380)) `def _fallback_local_ips()`
- `_load_payload` (method, [`cli/surface_graph.py:386`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/cli/surface_graph.py#L386)) `def _load_payload(self)`
- `_read_os_hint` (method, [`cli/surface_graph.py:399`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/cli/surface_graph.py#L399)) `def _read_os_hint(self)`
- `_read_hostsdiscovery` (method, [`cli/surface_graph.py:414`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/cli/surface_graph.py#L414)) `def _read_hostsdiscovery(self, local_ips)` - Collect discovery IPs from every hosts discovery file.
- `_read_scan_discovery` (method, [`cli/surface_graph.py:436`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/cli/surface_graph.py#L436)) `def _read_scan_discovery(self, local_ips)` - Collect port records from every scan CSV plus nmap normal output.
- `_read_scan_csv` (method, [`cli/surface_graph.py:442`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/cli/surface_graph.py#L442)) `def _read_scan_csv(self, local_ips)`
- `_read_scan_nmap` (method, [`cli/surface_graph.py:467`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/cli/surface_graph.py#L467)) `def _read_scan_nmap(self, local_ips)` - Parse nmap normal output (``-oN``) for hosts and open ports.
- `_read_implants` (method, [`cli/surface_graph.py:525`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/cli/surface_graph.py#L525)) `def _read_implants(self)`
- `_read_last_implant_row` (method, [`cli/surface_graph.py:542`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/cli/surface_graph.py#L542)) `def _read_last_implant_row(self, path)`

## Internal vs External Edges

- Internal resolved imports (EXTRACTED): 61
- Cross-boundary resolved imports (EXTRACTED): 77

## Connections

- No cross-community bridges recorded. This community is self-contained.

## Risks

- No scoped security, taint, cycle, or layer risks.

## Open Questions

- What would break if the most connected file in modules: intel_fusion changed?
- Should modules: intel_fusion be split, given cohesion 0.45?

## Sources

- [`cli/commands/surface.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/cli/commands/surface.py)
- [`cli/surface_graph.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/cli/surface_graph.py)
- [`cli/surface_tui.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/cli/surface_tui.py)
- [`modules/attack_surface3d.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/attack_surface3d.py)
- [`modules/estorides_fusion.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/estorides_fusion.py)
- [`modules/finding_lifecycle.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/finding_lifecycle.py)
- [`modules/intel_fusion.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/intel_fusion.py)
- [`modules/lazy_bridge.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/lazy_bridge.py)
- [`modules/lazy_checks.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/lazy_checks.py)
- [`modules/lazy_cve_feed.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/lazy_cve_feed.py)
- [`modules/lazy_exposure.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/lazy_exposure.py)
- [`modules/lazy_feedmatch.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/lazy_feedmatch.py)
- [`modules/lazy_heat.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/lazy_heat.py)
- [`modules/lazy_hostscore.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/lazy_hostscore.py)
- [`modules/lazy_inventory.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/lazy_inventory.py)
- [`modules/lazy_match_policy.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/lazy_match_policy.py)
- [`modules/lazy_sentinel.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/lazy_sentinel.py)
- [`modules/osint_enrich.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/osint_enrich.py)
- [`modules/surface_ops.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/modules/surface_ops.py)
- [`skills/mcp_tools/lazy_intel.py`](https://github.com/grisuno/LazyOwn/blob/f4e54de958740c421071ac20c98eff1bd6ab7957/skills/mcp_tools/lazy_intel.py)
- *... and 15 more*
