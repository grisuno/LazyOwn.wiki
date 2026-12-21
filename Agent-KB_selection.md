# Subsystem: selection

## modules/selection/__init__.py
- Doc: Shared action-selection brain for the unified autonomous loop.
- Layer: utility
- Language: py
- Depends on: [`modules/selection/adversary.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/selection/adversary.py), [`modules/selection/atomic.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/selection/atomic.py), [`modules/selection/base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/selection/base.py), [`modules/selection/bloodhound.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/selection/bloodhound.py), [`modules/selection/bridge.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/selection/bridge.py), [`modules/selection/chain.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/selection/chain.py), [`modules/selection/cred_spray.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/selection/cred_spray.py), [`modules/selection/feed.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/selection/feed.py), [`modules/selection/parquet.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/selection/parquet.py), [`modules/selection/playbook.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/selection/playbook.py), [`modules/selection/poc.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/selection/poc.py)
- Imported by: [`tests/test_intel_selector.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_intel_selector.py), [`tests/test_loop_fire_pending.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_fire_pending.py), [`tests/test_poc_registry.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_poc_registry.py)

## modules/selection/_phase_categories.py
- Doc: Shared kill-chain-phase to lookup-category mapping.
- Layer: utility
- Language: py
- Symbols:
  - `categories_for` (function, line 23) `def categories_for(phase)`
- Imported by: [`modules/selection/bridge.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/selection/bridge.py), [`modules/selection/parquet.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/selection/parquet.py)

## modules/selection/adversary.py
- Doc: Adversary selector: run a custom adversary emulation named by the objective.
- Layer: utility
- Language: py
- Symbols:
  - `load_profiles` (function, line 26) `def load_profiles(adversaries_dir)`
  - `_goal_tokens` (function, line 77) `def _goal_tokens(goal)`
  - `resolve_profile` (function, line 82) `def resolve_profile(goal, adversaries_dir)`
  - `AdversarySelector` (class, line 120) `class AdversarySelector`
  - `__init__` (method, line 125) `def __init__(self, adversaries_dir, confirm)`
  - `propose` (method, line 138) `def propose(self, ctx)`
- Depends on: [`modules/selection/base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/selection/base.py)
- Imported by: [`modules/selection/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/selection/__init__.py), [`tests/test_selectors_capabilities.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_selectors_capabilities.py)

## modules/selection/atomic.py
- Doc: Atomic selector: emulate named MITRE ATT&CK techniques with atomic tests.
- Layer: utility
- Language: py
- Symbols:
  - `AtomicSelector` (class, line 20) `class AtomicSelector`
  - `propose` (method, line 25) `def propose(self, ctx)`
- Depends on: [`modules/selection/base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/selection/base.py)
- Imported by: [`modules/selection/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/selection/__init__.py), [`modules/selection/technique.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/selection/technique.py), [`modules/selection/technique_chain.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/selection/technique_chain.py), [`tests/test_selectors_capabilities.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_selectors_capabilities.py)

## modules/selection/base.py
- Doc: The one shared contract for autonomous action selection.
- Layer: utility
- Language: py
- Symbols:
  - `SelectionContext` (class, line 20) `class SelectionContext`
  - `ActionDecision` (class, line 48) `class ActionDecision`
  - `Selector` (class, line 70) `class Selector(Protocol)`
  - `propose` (method, line 80) `def propose(self, ctx)`
- Imported by: [`modules/daemon_selectors.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/daemon_selectors.py), [`modules/loop/action_tools.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/action_tools.py), [`modules/loop/planner_core.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/planner_core.py), [`modules/selection/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/selection/__init__.py), [`modules/selection/adversary.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/selection/adversary.py), [`modules/selection/atomic.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/selection/atomic.py), [`modules/selection/bloodhound.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/selection/bloodhound.py), [`modules/selection/bridge.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/selection/bridge.py), [`modules/selection/chain.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/selection/chain.py), [`modules/selection/command_selector.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/selection/command_selector.py), [`modules/selection/cred_spray.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/selection/cred_spray.py), [`modules/selection/edb.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/selection/edb.py), [`modules/selection/emulation.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/selection/emulation.py), [`modules/selection/feed.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/selection/feed.py), [`modules/selection/horuseye.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/selection/horuseye.py), [`modules/selection/intel.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/selection/intel.py), [`modules/selection/lazyscript.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/selection/lazyscript.py), [`modules/selection/module.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/selection/module.py), [`modules/selection/parquet.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/selection/parquet.py), [`modules/selection/playbook.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/selection/playbook.py), [`modules/selection/poc.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/selection/poc.py), [`modules/selection/skill_pack.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/selection/skill_pack.py), [`modules/selection/technique.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/selection/technique.py), [`modules/selection/technique_chain.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/selection/technique_chain.py), [`tests/test_bloodhound_ingest.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_bloodhound_ingest.py), [`tests/test_chain_match_determinism.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_chain_match_determinism.py), [`tests/test_chain_selector.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_chain_selector.py), [`tests/test_emulation_selector.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_emulation_selector.py), [`tests/test_intel_selector.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_intel_selector.py), [`tests/test_loop_fire_pending.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_fire_pending.py), [`tests/test_loop_skill_registry.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_skill_registry.py), [`tests/test_poc_registry.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_poc_registry.py), [`tests/test_selection_bridge.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_selection_bridge.py), [`tests/test_selection_feed.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_selection_feed.py), [`tests/test_selection_lazyscript.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_selection_lazyscript.py), [`tests/test_selection_module.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_selection_module.py), [`tests/test_selection_parquet.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_selection_parquet.py), [`tests/test_selection_technique.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_selection_technique.py), [`tests/test_selection_technique_chain.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_selection_technique_chain.py), [`tests/test_selection_wiring.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_selection_wiring.py), [`tests/test_selectors_base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_selectors_base.py), [`tests/test_selectors_capabilities.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_selectors_capabilities.py)

## modules/selection/bloodhound.py
- Doc: BloodHound selector for credentialed Windows targets.
- Layer: utility
- Language: py
- Symbols:
  - `BloodhoundSelector` (class, line 16) `class BloodhoundSelector`
  - `propose` (method, line 21) `def propose(self, ctx)`
- Depends on: [`modules/selection/base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/selection/base.py)
- Imported by: [`modules/selection/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/selection/__init__.py), [`tests/test_bloodhound_ingest.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_bloodhound_ingest.py)

## modules/selection/bridge.py
- Doc: Bridge selector: propose a phase/service-appropriate catalogued command.
- Layer: utility
- Language: py
- Symbols:
  - `BridgeSelector` (class, line 21) `class BridgeSelector`
  - `propose` (method, line 26) `def propose(self, ctx)`
- Depends on: [`modules/lazyown_bridge.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazyown_bridge.py), [`modules/selection/_phase_categories.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/selection/_phase_categories.py), [`modules/selection/base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/selection/base.py)
- Imported by: [`modules/selection/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/selection/__init__.py), [`tests/test_selection_bridge.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_selection_bridge.py)

## modules/selection/chain.py
- Doc: Chain selector: propose a vetted ``apt_chain`` when one fits the state.
- Layer: utility
- Language: py
- Symbols:
  - `ChainSelector` (class, line 13) `class ChainSelector`
  - `__init__` (method, line 18) `def __init__(self, allow_lab)`
  - `propose` (method, line 27) `def propose(self, ctx)`
- Depends on: [`modules/chain_match.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/chain_match.py), [`modules/selection/base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/selection/base.py)
- Imported by: [`modules/exp.c`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/exp.c), [`modules/selection/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/selection/__init__.py), [`tests/test_chain_selector.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_chain_selector.py), [`tests/test_selectors_base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_selectors_base.py)

## modules/selection/command_selector.py
- Doc: ICommandSelector: Contract for command selection strategies.
- Layer: utility
- Language: py
- Symbols:
  - `ICommandSelector` (class, line 10) `class ICommandSelector(ABC)`
  - `select` (method, line 14) `def select(self, target, phase, context)`
- Depends on: [`modules/selection/base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/selection/base.py)
- Imported by: [`modules/daemon_selectors.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/daemon_selectors.py), [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/autonomous_daemon.py)

## modules/selection/cred_spray.py
- Doc: Credential-spray selector: reuse known credentials against open services.
- Layer: utility
- Language: py
- Symbols:
  - `CredentialSpraySelector` (class, line 32) `class CredentialSpraySelector`
  - `propose` (method, line 37) `def propose(self, ctx)`
- Depends on: [`modules/selection/base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/selection/base.py)
- Imported by: [`modules/selection/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/selection/__init__.py), [`tests/test_selectors_capabilities.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_selectors_capabilities.py)

## modules/selection/edb.py
- Doc: EDBSelector: Propose ExploitDB (atomic_exploit) when services/cves fit.
- Layer: utility
- Language: py
- Symbols:
  - `EDBSelector` (class, line 6) `class EDBSelector`
  - `propose` (method, line 11) `def propose(self, ctx)`
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py), [`modules/selection/base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/selection/base.py)

## modules/selection/emulation.py
- Doc: Emulation selector: propose an autonomous adversarial-emulation step.
- Layer: utility
- Language: py
- Symbols:
  - `EmulationSelector` (class, line 22) `class EmulationSelector`
  - `propose` (method, line 27) `def propose(self, ctx)`
- Depends on: [`modules/emulation/facade.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/emulation/facade.py), [`modules/selection/base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/selection/base.py)
- Imported by: [`tests/test_emulation_selector.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_emulation_selector.py)

## modules/selection/feed.py
- Doc: Feed selector: turn synced vulnerability intelligence into loop actions.
- Layer: utility
- Language: py
- Symbols:
  - `FeedSelector` (class, line 20) `class FeedSelector`
  - `propose` (method, line 25) `def propose(self, ctx)`
- Depends on: [`modules/lazy_feeds/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_feeds/__init__.py), [`modules/selection/base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/selection/base.py)
- Imported by: [`modules/selection/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/selection/__init__.py), [`tests/test_selection_feed.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_selection_feed.py)

## modules/selection/horuseye.py
- Doc: HorusEye selector for collected AD graphs.
- Layer: utility
- Language: py
- Symbols:
  - `_taken_verbs` (function, line 18) `def _taken_verbs(exclude)`
  - `_has_collected_graph` (function, line 22) `def _has_collected_graph()`
  - `HorusEyeSelector` (class, line 35) `class HorusEyeSelector`
  - `propose` (method, line 40) `def propose(self, ctx)`
- Depends on: [`modules/outcome_bus.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/outcome_bus.py), [`modules/selection/base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/selection/base.py), [`modules/world_model.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/world_model.py)
- Imported by: [`tests/test_selection_wiring.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_selection_wiring.py)

## modules/selection/intel.py
- Doc: Intel selector: feed exploitation intelligence into the autonomous loop.
- Layer: utility
- Language: py
- Symbols:
  - `intel_report_path` (function, line 32) `def intel_report_path(target)`
  - `load_report` (function, line 44) `def load_report(target)`
  - `pending_fires` (function, line 60) `def pending_fires(target)`
  - `_intelligence_sources_ready` (function, line 82) `def _intelligence_sources_ready()`
  - `_covered_cves` (function, line 96) `def _covered_cves(target)`
  - `IntelSelector` (class, line 110) `class IntelSelector`
  - `propose` (method, line 115) `def propose(self, ctx)`
- Depends on: [`modules/selection/base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/selection/base.py)
- Imported by: [`tests/test_intel_selector.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_intel_selector.py), [`tests/test_loop_fire_pending.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_fire_pending.py)

## modules/selection/lazyscript.py
- Doc: Lazyscript selector: propose an operator-authored .ls recipe when it fits.
- Layer: utility
- Language: py
- Symbols:
  - `_tokens` (function, line 27) `def _tokens(text)`
  - `LazyscriptSelector` (class, line 36) `class LazyscriptSelector`
  - `__init__` (method, line 41) `def __init__(self, scripts_dir)`
  - `_catalogue` (method, line 45) `def _catalogue(self)`
  - `propose` (method, line 56) `def propose(self, ctx)`
- Depends on: [`modules/selection/base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/selection/base.py)
- Imported by: [`tests/test_selection_lazyscript.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_selection_lazyscript.py)

## modules/selection/module.py
- Doc: Module selector: map goal/service mentions onto runnable registry modules.
- Layer: utility
- Language: py
- Symbols:
  - `ModuleSelector` (class, line 16) `class ModuleSelector`
  - `propose` (method, line 21) `def propose(self, ctx)`
- Depends on: [`modules/module_registry.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/module_registry.py), [`modules/selection/base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/selection/base.py)
- Imported by: [`static/js/select2-4.1.0.min.js`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/static/js/select2-4.1.0.min.js), [`tests/test_selection_module.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_selection_module.py)

## modules/selection/parquet.py
- Doc: Parquet selector: propose the command that most often succeeded before.
- Layer: utility
- Language: py
- Symbols:
  - `_get_pdb` (function, line 27) `def _get_pdb()`
  - `ParquetSelector` (class, line 46) `class ParquetSelector`
  - `propose` (method, line 51) `def propose(self, ctx)`
  - `_candidate` (method, line 70) `def _candidate(self, pdb, category, ctx, taken_verbs)`
- Depends on: [`modules/campaign_blacklist.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/campaign_blacklist.py), [`modules/selection/_phase_categories.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/selection/_phase_categories.py), [`modules/selection/base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/selection/base.py), [`skills/lazyown_parquet_db.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/lazyown_parquet_db.py)
- Imported by: [`modules/selection/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/selection/__init__.py), [`skills/lazyown_parquet_db.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/lazyown_parquet_db.py), [`tests/test_selection_parquet.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_selection_parquet.py), [`tests/test_selectors_base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_selectors_base.py)

## modules/selection/playbook.py
- Doc: Playbook selector: run an APT actor emulation named by the objective.
- Layer: utility
- Language: py
- Symbols:
  - `_goal_tokens` (function, line 26) `def _goal_tokens(goal)`
  - `_summary_words` (function, line 38) `def _summary_words(summary)`
  - `_name_words` (function, line 53) `def _name_words(summary)`
  - `_matches` (function, line 65) `def _matches(tokens, words)`
  - `PlaybookSelector` (class, line 86) `class PlaybookSelector`
  - `__init__` (method, line 91) `def __init__(self, playbook_dir)`
  - `_summaries_with_binding` (method, line 100) `def _summaries_with_binding(self)`
  - `propose` (method, line 140) `def propose(self, ctx)`
- Depends on: [`modules/apt_playbooks.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/apt_playbooks.py), [`modules/chain_registry.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/chain_registry.py), [`modules/selection/base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/selection/base.py)
- Imported by: [`modules/selection/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/selection/__init__.py), [`tests/test_selectors_capabilities.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_selectors_capabilities.py)

## modules/selection/poc.py
- Doc: PoC selector: propose catalogued PoC verbs when services match.
- Layer: utility
- Language: py
- Symbols:
  - `PoCSelector` (class, line 20) `class PoCSelector`
  - `propose` (method, line 25) `def propose(self, ctx)`
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py), [`modules/selection/base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/selection/base.py)
- Imported by: [`modules/selection/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/selection/__init__.py), [`tests/test_poc_registry.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_poc_registry.py)

## modules/selection/skill_pack.py
- Doc: Skill-pack selector: propose grounded chains from enabled loop skill packs.
- Layer: utility
- Language: py
- Symbols:
  - `_goal_words` (function, line 25) `def _goal_words(goal)`
  - `_goal_match` (function, line 30) `def _goal_match(goal, keywords)`
  - `_service_match` (function, line 47) `def _service_match(services, triggers)`
  - `_taken_chains` (function, line 74) `def _taken_chains(exclude)`
  - `_is_lab_row` (function, line 84) `def _is_lab_row(row)`
  - `SkillPackSelector` (class, line 95) `class SkillPackSelector`
  - `propose` (method, line 100) `def propose(self, ctx)`
  - `_pick_chain` (method, line 152) `def _pick_chain(self, pack, ctx, row_by_name, lab_active, taken)`
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py), [`modules/chain_match.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/chain_match.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py), [`modules/selection/base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/selection/base.py)
- Imported by: [`modules/loop/action_tools.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/action_tools.py), [`tests/test_loop_skill_registry.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_skill_registry.py)

## modules/selection/technique.py
- Doc: Technique selector: propose MITRE technique emulation for the phase.
- Layer: utility
- Language: py
- Symbols:
  - `TechniqueSelector` (class, line 18) `class TechniqueSelector`
  - `propose` (method, line 23) `def propose(self, ctx)`
- Depends on: [`modules/playbook_engine.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/playbook_engine.py), [`modules/selection/atomic.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/selection/atomic.py), [`modules/selection/base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/selection/base.py)
- Imported by: [`tests/test_selection_technique.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_selection_technique.py)

## modules/selection/technique_chain.py
- Doc: Technique-chain selector: compile the phase's techniques into one paced chain.
- Layer: utility
- Language: py
- Symbols:
  - `TechniqueChainSelector` (class, line 24) `class TechniqueChainSelector`
  - `_ordered_techniques` (method, line 29) `def _ordered_techniques(self, ctx)`
  - `propose` (method, line 53) `def propose(self, ctx)`
- Depends on: [`modules/chain_registry.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/chain_registry.py), [`modules/chain_synth.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/chain_synth.py), [`modules/playbook_engine.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/playbook_engine.py), [`modules/selection/atomic.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/selection/atomic.py), [`modules/selection/base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/selection/base.py)
- Imported by: [`tests/test_selection_technique_chain.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_selection_technique_chain.py)
