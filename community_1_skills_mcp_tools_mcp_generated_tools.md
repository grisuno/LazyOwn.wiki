# skills/mcp_tools: mcp_generated_tools

*Community 1 | 218 files | cohesion 0.67*

## Definition

This community groups 218 file(s) rooted at `skills/mcp_tools` with dominant language py (cohesion 0.67). Central symbols: `ACIEngine`, `ACIGoal`, `ACIPlan`, `ACIPlanner`, `ACIReflector`, `AbstractReader`, `AbstractSelector`, `AccessFact`. Core file: [`generated/mcp_generated_tools.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/generated/mcp_generated_tools.py) (645 symbols). Documented purpose: Graph-aware advisor backed by the graphify knowledge graph.  This module turns the JSON file produced by ``/graphify`` over the LazyOwn codebase (``graphify-out.

## Files

### `skills/mcp_tools` (142 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`skills/mcp_tools/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/mcp_tools/__init__.py) | py | utility | 5 | yes |
| [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/mcp_tools/_context.py) | py | utility | 1 | yes |
| [`skills/mcp_tools/aci_plan.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/mcp_tools/aci_plan.py) | py | utility | 1 | yes |

### `modules` (35 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`modules/asset_graph.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/asset_graph.py) | py | utility | 1 | yes |
| [`modules/atomic_enricher.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/atomic_enricher.py) | py | utility | 9 | yes |
| [`modules/cve_matcher.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/cve_matcher.py) | py | utility | 12 | yes |

### `skills` (25 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`skills/aci_planner.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/aci_planner.py) | py | utility | 42 | yes |
| [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/autonomous_daemon.py) | py | utility | 115 | yes |
| [`skills/autonomous_replay.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/autonomous_replay.py) | py | utility | 19 | yes |

### `skills/tests` (6 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`skills/tests/test_autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/tests/test_autonomous_daemon.py) | py | testing | 91 | yes |
| [`skills/tests/test_facts.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/tests/test_facts.py) | py | testing | 37 | yes |
| [`skills/tests/test_hive_mind.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/tests/test_hive_mind.py) | py | testing | 86 | yes |

### `modules/loop` (4 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`modules/loop/control_plane.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/control_plane.py) | py | utility | 1 | yes |
| [`modules/loop/daemon_reward.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/daemon_reward.py) | py | utility | 8 | yes |
| [`modules/loop/objective_bootstrap.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/objective_bootstrap.py) | py | infrastructure | 2 | yes |

### `tests` (3 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`tests/integration_autonomous_flow.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/integration_autonomous_flow.py) | py | testing | 1 | no |
| [`tests/test_engage_gates.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/tests/test_engage_gates.py) | py | testing | 28 | yes |

### `cli` (1 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`cli/graph_advisor.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/graph_advisor.py) | py | utility | 52 | yes |

### `generated` (1 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`generated/mcp_generated_tools.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/generated/mcp_generated_tools.py) | py | utility | 645 | yes |

### `scripts` (1 files)

| File | Language | Layer | Symbols | Doc |
|------|----------|-------|---------|-----|
| [`scripts/lazy_opencode_config.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/scripts/lazy_opencode_config.py) | py | infrastructure | 6 | yes |

*... and 198 more files in this community.*


## Key Symbols

- `GraphAdvisorConfig` (class, [`cli/graph_advisor.py:50`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/graph_advisor.py#L50)) `class GraphAdvisorConfig` - Centralised constants for the graph advisor.
- `GraphNode` (class, [`cli/graph_advisor.py:98`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/graph_advisor.py#L98)) `class GraphNode` - Immutable view onto a node loaded from the graphify JSON.
- `to_summary` (method, [`cli/graph_advisor.py:109`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/graph_advisor.py#L109)) `def to_summary(self)` - Return a small, JSON-safe summary suitable for MCP responses.
- `GraphEdge` (class, [`cli/graph_advisor.py:122`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/graph_advisor.py#L122)) `class GraphEdge` - Immutable view onto an edge loaded from the graphify JSON.
- `to_summary` (method, [`cli/graph_advisor.py:132`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/graph_advisor.py#L132)) `def to_summary(self)`
- `ScoredNode` (class, [`cli/graph_advisor.py:143`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/graph_advisor.py#L143)) `class ScoredNode` - Node plus its score and match position metadata.
- `GraphLoader` (class, [`cli/graph_advisor.py:151`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/graph_advisor.py#L151)) `class GraphLoader` - Load a graphify JSON file with per-process ``(path, mtime)`` cache.
- `__init__` (method, [`cli/graph_advisor.py:156`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/graph_advisor.py#L156)) `def __init__(self, config)`
- `resolve_path` (method, [`cli/graph_advisor.py:160`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/graph_advisor.py#L160)) `def resolve_path(self, override)` - Resolve which graphify JSON file to load.
- `load` (method, [`cli/graph_advisor.py:184`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/graph_advisor.py#L184)) `def load(self, override)`
- `clear_cache` (method, [`cli/graph_advisor.py:207`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/graph_advisor.py#L207)) `def clear_cache(cls)`
- `GraphIndex` (class, [`cli/graph_advisor.py:211`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/graph_advisor.py#L211)) `class GraphIndex` - In-memory index over a graphify graph for O(1) lookups.
- `__init__` (method, [`cli/graph_advisor.py:214`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/graph_advisor.py#L214)) `def __init__(self, data)`
- `_build` (method, [`cli/graph_advisor.py:223`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/graph_advisor.py#L223)) `def _build(self)`
- `nodes` (method, [`cli/graph_advisor.py:277`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/graph_advisor.py#L277)) `def nodes(self)`
- `get` (method, [`cli/graph_advisor.py:280`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/graph_advisor.py#L280)) `def get(self, node_id)`
- `neighbors` (method, [`cli/graph_advisor.py:283`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/graph_advisor.py#L283)) `def neighbors(self, node_id)`
- `edges_between` (method, [`cli/graph_advisor.py:286`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/graph_advisor.py#L286)) `def edges_between(self, source, target)`
- `community_members` (method, [`cli/graph_advisor.py:289`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/graph_advisor.py#L289)) `def community_members(self, community_id)`
- `degree` (method, [`cli/graph_advisor.py:292`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/graph_advisor.py#L292)) `def degree(self, node_id)`
- `degree_ranked` (method, [`cli/graph_advisor.py:295`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/graph_advisor.py#L295)) `def degree_ranked(self)`
- `GraphScorer` (class, [`cli/graph_advisor.py:299`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/graph_advisor.py#L299)) `class GraphScorer` - Pure ranking primitive shared by search and suggest-next.
- `__init__` (method, [`cli/graph_advisor.py:304`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/graph_advisor.py#L304)) `def __init__(self, config)`
- `rank` (method, [`cli/graph_advisor.py:307`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/graph_advisor.py#L307)) `def rank(self, nodes, query)`
- `_best_score` (method, [`cli/graph_advisor.py:319`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/graph_advisor.py#L319)) `def _best_score(self, node, terms, raw_query)`
- `_score` (method, [`cli/graph_advisor.py:335`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/graph_advisor.py#L335)) `def _score(self, value, terms, query)`
- `_tokens` (method, [`cli/graph_advisor.py:350`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/graph_advisor.py#L350)) `def _tokens(self, query)`
- `GraphAdvisor` (class, [`cli/graph_advisor.py:354`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/graph_advisor.py#L354)) `class GraphAdvisor` - High-level facade over the graphify knowledge graph.
- `__init__` (method, [`cli/graph_advisor.py:362`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/graph_advisor.py#L362)) `def __init__(self, config, loader, index, scorer)`
- `from_path` (method, [`cli/graph_advisor.py:375`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/graph_advisor.py#L375)) `def from_path(cls, path, config)`

## Internal vs External Edges

- Internal resolved imports (EXTRACTED): 498
- Cross-boundary resolved imports (EXTRACTED): 223

## Connections

- [EXTRACTED] depends_on community 6 <-> 1 (strength 0.9): Extracted import edge crosses communities: cli/apt_chain_support.py imports skills/lazyown_facts.py.

## Risks

- [cycle] [`modules/orchestrator_config.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/orchestrator_config.py) -> [`modules/honeytokens.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/honeytokens.py) -> [`modules/deception_alerts.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/deception_alerts.py) -> [`modules/loop/event_store.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/event_store.py) -> [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/__init__.py) -> [`modules/loop/engine_goals.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/engine_goals.py) -> [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_loop.py) -> [`modules/loop/planner_core.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/planner_core.py) -> [`modules/loop_ai_bridge.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop_ai_bridge.py) -> [`skills/hive_mind.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/hive_mind.py) -> [`skills/lazyown_groq_agents.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/lazyown_groq_agents.py) -> [`skills/lazyown_mcp.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/lazyown_mcp.py) -> [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/autonomous_daemon.py) -> [`modules/sinks/findings.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/sinks/findings.py) -> [`modules/orchestrator_config.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/orchestrator_config.py)
- [cycle] [`modules/orchestrator_config.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/orchestrator_config.py) -> [`modules/honeytokens.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/honeytokens.py) -> [`modules/deception_alerts.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/deception_alerts.py) -> [`modules/loop/event_store.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/event_store.py) -> [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/__init__.py) -> [`modules/loop/engine_goals.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/engine_goals.py) -> [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_loop.py) -> [`modules/loop/planner_core.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/planner_core.py) -> [`modules/loop_ai_bridge.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop_ai_bridge.py) -> [`skills/hive_mind.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/hive_mind.py) -> [`skills/lazyown_groq_agents.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/lazyown_groq_agents.py) -> [`skills/lazyown_mcp.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/lazyown_mcp.py) -> [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/autonomous_daemon.py) -> [`modules/orchestrator_config.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/orchestrator_config.py)
- [cycle] [`modules/orchestrator_config.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/orchestrator_config.py) -> [`modules/honeytokens.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/honeytokens.py) -> [`modules/deception_alerts.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/deception_alerts.py) -> [`modules/loop/event_store.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/event_store.py) -> [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/__init__.py) -> [`modules/loop/engine_goals.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/engine_goals.py) -> [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_loop.py) -> [`modules/loop/planner_core.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/planner_core.py) -> [`modules/loop_ai_bridge.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop_ai_bridge.py) -> [`skills/hive_mind.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/hive_mind.py) -> [`modules/lazy_hebb.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_hebb.py) -> [`modules/orchestrator_config.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/orchestrator_config.py)
- [cycle] [`skills/hive_mind.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/hive_mind.py) -> [`skills/lazyown_groq_agents.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/lazyown_groq_agents.py) -> [`skills/lazyown_mcp.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/lazyown_mcp.py) -> [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/autonomous_daemon.py) -> [`modules/daemon_selectors.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/daemon_selectors.py) -> [`skills/swan_agent.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/swan_agent.py) -> [`skills/hive_mind.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/hive_mind.py)
- [cycle] [`skills/lazyown_groq_agents.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/lazyown_groq_agents.py) -> [`skills/lazyown_mcp.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/lazyown_mcp.py) -> [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/autonomous_daemon.py) -> [`modules/daemon_selectors.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/daemon_selectors.py) -> [`skills/swan_agent.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/swan_agent.py) -> [`skills/lazyown_groq_agents.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/lazyown_groq_agents.py)
- [cycle] [`skills/hive_mind.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/hive_mind.py) -> [`skills/lazyown_groq_agents.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/lazyown_groq_agents.py) -> [`skills/lazyown_mcp.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/lazyown_mcp.py) -> [`skills/hive_mind.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/hive_mind.py)
- [cycle] [`skills/hive_mind.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/hive_mind.py) -> [`skills/lazyown_groq_agents.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/lazyown_groq_agents.py) -> [`skills/lazyown_mcp.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/lazyown_mcp.py) -> [`skills/hive_mind.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/hive_mind.py)
- [cycle] [`skills/hive_mind.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/hive_mind.py) -> [`skills/lazyown_groq_agents.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/lazyown_groq_agents.py) -> [`skills/lazyown_mcp.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/lazyown_mcp.py) -> [`skills/hive_mind.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/hive_mind.py)
- [cycle] [`skills/hive_mind.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/hive_mind.py) -> [`skills/lazyown_groq_agents.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/lazyown_groq_agents.py) -> [`skills/lazyown_mcp.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/lazyown_mcp.py) -> [`skills/hive_mind.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/hive_mind.py)
- [cycle] [`skills/hive_mind.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/hive_mind.py) -> [`skills/lazyown_groq_agents.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/lazyown_groq_agents.py) -> [`skills/lazyown_mcp.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/lazyown_mcp.py) -> [`skills/hive_mind.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/hive_mind.py)
- [cycle] [`skills/hive_mind.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/hive_mind.py) -> [`skills/lazyown_groq_agents.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/lazyown_groq_agents.py) -> [`skills/lazyown_mcp.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/lazyown_mcp.py) -> [`skills/hive_mind.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/hive_mind.py)
- [cycle] [`skills/hive_mind.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/hive_mind.py) -> [`skills/lazyown_groq_agents.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/lazyown_groq_agents.py) -> [`skills/lazyown_mcp.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/lazyown_mcp.py) -> [`skills/hive_mind.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/hive_mind.py)
- [cycle] [`skills/hive_mind.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/hive_mind.py) -> [`skills/lazyown_groq_agents.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/lazyown_groq_agents.py) -> [`skills/lazyown_mcp.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/lazyown_mcp.py) -> [`skills/hive_mind.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/hive_mind.py)
- [cycle] [`skills/hive_mind.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/hive_mind.py) -> [`skills/lazyown_groq_agents.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/lazyown_groq_agents.py) -> [`skills/lazyown_mcp.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/lazyown_mcp.py) -> [`skills/hive_mind.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/hive_mind.py)
- [cycle] [`skills/lazyown_parquet_db.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/lazyown_parquet_db.py) -> [`modules/selection/parquet.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/selection/parquet.py) -> [`skills/lazyown_parquet_db.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/lazyown_parquet_db.py)

## Open Questions

- Why do 3 file(s) lack file-level docs (e.g. [`modules/ia_code_analysis.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/ia_code_analysis.py))? What purpose do they serve?
- Can the cycle [`modules/orchestrator_config.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/orchestrator_config.py) -> [`modules/honeytokens.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/honeytokens.py) -> [`modules/deception_alerts.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/deception_alerts.py) -> [`modules/loop/event_store.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/event_store.py) -> [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/__init__.py) -> [`modules/loop/engine_goals.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/engine_goals.py) -> [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazy_loop.py) -> [`modules/loop/planner_core.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop/planner_core.py) -> [`modules/loop_ai_bridge.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/loop_ai_bridge.py) -> [`skills/hive_mind.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/hive_mind.py) -> [`skills/lazyown_groq_agents.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/lazyown_groq_agents.py) -> [`skills/lazyown_mcp.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/lazyown_mcp.py) -> [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/skills/autonomous_daemon.py) -> [`modules/sinks/findings.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/sinks/findings.py) be broken with an interface?
- What would break if the most connected file in skills/mcp_tools: mcp_generated_tools changed?
- Should skills/mcp_tools: mcp_generated_tools be split, given cohesion 0.67?

## Sources

- [`cli/graph_advisor.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/cli/graph_advisor.py)
- [`generated/mcp_generated_tools.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/generated/mcp_generated_tools.py)
- [`modules/asset_graph.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/asset_graph.py)
- [`modules/atomic_enricher.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/atomic_enricher.py)
- [`modules/cve_matcher.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/cve_matcher.py)
- [`modules/engage_summary.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/engage_summary.py)
- [`modules/enrich.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/enrich.py)
- [`modules/evasion_engine.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/evasion_engine.py)
- [`modules/event_engine.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/event_engine.py)
- [`modules/evidence.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/evidence.py)
- [`modules/exploitgym_gym.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/exploitgym_gym.py)
- [`modules/goals.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/goals.py)
- [`modules/golden_path.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/golden_path.py)
- [`modules/hive_invoke.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/hive_invoke.py)
- [`modules/ia_code_analysis.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/ia_code_analysis.py)
- [`modules/ia_logs_analysis.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/ia_logs_analysis.py)
- [`modules/ia_network_analysis.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/ia_network_analysis.py)
- [`modules/intercept.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/intercept.py)
- [`modules/lazyown_bridge.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazyown_bridge.py)
- [`modules/lazyownerweb.py`](https://github.com/grisuno/LazyOwn/blob/6aa4841f37c726f1c1b91ba57a23788548530bcc/modules/lazyownerweb.py)
- *... and 198 more*
