# Subsystem: sinks

## modules/sinks/__init__.py
- Doc: Outcome sink adapters.
- Layer: utility
- Language: py
- Imported by: [`tests/test_lazy_ledger.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_lazy_ledger.py), [`tests/test_outcome_bus.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_outcome_bus.py), [`tests/test_sink_lazy_intel.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_sink_lazy_intel.py), [`tests/test_ss_cve_context.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_ss_cve_context.py)

## modules/sinks/attack_graph.py
- Doc: Attack-graph sink: rebuild the attack surface after meaningful outcomes.
- Layer: utility
- Language: py
- Symbols:
  - `apply` (function, line 13) `def apply(event)`
- Depends on: [`modules/attack_surface3d.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/attack_surface3d.py), [`modules/outcome_bus.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/outcome_bus.py)
- Imported by: [`tests/test_outcome_bus.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_outcome_bus.py)

## modules/sinks/beacon_dispatch.py
- Doc: Beacon dispatch sink: on a foothold, stage the catch-back command.
- Layer: utility
- Language: py
- Symbols:
  - `_load_payload` (function, line 23) `def _load_payload()`
  - `_copy_clipboard` (function, line 34) `def _copy_clipboard(text)`
  - `apply` (function, line 46) `def apply(event)`
- Depends on: [`core/config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/config.py), [`core/hardening.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/hardening.py), [`modules/lazy_handoff.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_handoff.py), [`modules/outcome_bus.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/outcome_bus.py), [`modules/payload_factory.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/payload_factory.py)
- Imported by: [`tests/test_outcome_bus.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_outcome_bus.py)

## modules/sinks/c2_surfaces.py
- Doc: C2 dashboard sink: banners, CVEs and operator notes.
- Layer: utility
- Language: py
- Symbols:
  - `apply` (function, line 11) `def apply(event)`
- Depends on: [`modules/c2_surfaces.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/c2_surfaces.py), [`modules/outcome_bus.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/outcome_bus.py)
- Imported by: [`tests/test_outcome_bus.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_outcome_bus.py)

## modules/sinks/campaign_db.py
- Doc: Campaign database sink: non-blocking host and vulnerability mirror.
- Layer: utility
- Language: py
- Symbols:
  - `apply` (function, line 16) `def apply(event)`
  - `_write` (function, line 42) `def _write(database)`
- Depends on: [`modules/db.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/db.py), [`modules/db_writer.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/db_writer.py), [`modules/outcome_bus.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/outcome_bus.py)

## modules/sinks/chain_feed.py
- Doc: Chain-feed sink: stream chain steps into the autonomous loop.
- Layer: utility
- Language: py
- Symbols:
  - `apply` (function, line 22) `def apply(event)`
- Depends on: [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py), [`modules/outcome_bus.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/outcome_bus.py)
- Imported by: [`tests/test_lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_lazy_loop.py), [`tests/test_sink_chain_feed.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_sink_chain_feed.py)

## modules/sinks/event_bus.py
- Doc: Unified event-bus sink: publish every outcome once.
- Layer: infrastructure
- Language: py
- Symbols:
  - `apply` (function, line 9) `def apply(event)`
- Depends on: [`modules/event_bus.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/event_bus.py), [`modules/outcome_bus.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/outcome_bus.py)

## modules/sinks/findings.py
- Doc: Findings sink: append engagement finding transitions to the ledger.
- Layer: utility
- Language: py
- Symbols:
  - `limits_for` (function, line 20) `def limits_for()`
  - `apply` (function, line 40) `def apply(event)`
  - `ledger_for` (function, line 70) `def ledger_for(engagement_id)`
  - `handoff` (function, line 86) `def handoff(engagement_id, status, rounds)`
  - `ingest_discarded` (function, line 105) `def ingest_discarded(engagement_id, entries)`
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py), [`modules/orchestrator_config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/orchestrator_config.py), [`modules/outcome_bus.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/outcome_bus.py)
- Imported by: [`cli/commands/lazyloop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/lazyloop.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py), [`modules/loop/engine_core.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/engine_core.py), [`modules/loop/engine_tasks.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/engine_tasks.py), [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/autonomous_daemon.py), [`tests/conftest.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/conftest.py), [`tests/test_campaign_prior_invariant.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_campaign_prior_invariant.py)

## modules/sinks/intel_graph.py
- Doc: Intel-graph sink: rebuild the fused graph after meaningful outcomes.
- Layer: utility
- Language: py
- Symbols:
  - `apply` (function, line 13) `def apply(event)`
- Depends on: [`modules/intel_fusion.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/intel_fusion.py), [`modules/outcome_bus.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/outcome_bus.py)
- Imported by: [`tests/test_outcome_bus.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_outcome_bus.py)

## modules/sinks/killchain.py
- Doc: Kill-chain sink: advance the unified phase from proven outcomes.
- Layer: utility
- Language: py
- Symbols:
  - `apply` (function, line 11) `def apply(event)`
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py), [`modules/outcome_bus.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/outcome_bus.py)
- Imported by: [`tests/test_outcome_bus.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_outcome_bus.py)

## modules/sinks/lazy_intel.py
- Doc: Lazy intel sink: mirror exploit-intelligence matches into the stores.
- Layer: utility
- Language: py
- Symbols:
  - `apply` (function, line 28) `def apply(event)`
  - `_world_mirror` (function, line 58) `def _world_mirror(host, row, temperature, severity)`
  - `_db_mirror` (function, line 88) `def _db_mirror(host, row)`
- Depends on: [`modules/db.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/db.py), [`modules/lazy_heat.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_heat.py), [`modules/outcome_bus.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/outcome_bus.py), [`modules/world_model.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/world_model.py)

## modules/sinks/loop_state.py
- Doc: Loop state sink: durable SQLite mirror of every outcome event.
- Layer: utility
- Language: py
- Symbols:
  - `apply` (function, line 17) `def apply(event)`
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py), [`modules/lazy_hebb.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_hebb.py), [`modules/loop/event_store.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/event_store.py), [`modules/outcome_bus.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/outcome_bus.py)

## modules/sinks/objectives.py
- Doc: Objectives sink: turn proven outcomes into follow-up work.
- Layer: utility
- Language: py
- Symbols:
  - `apply` (function, line 16) `def apply(event)`
- Depends on: [`modules/outcome_bus.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/outcome_bus.py)
- Imported by: [`tests/test_outcome_bus.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_outcome_bus.py)

## modules/sinks/world_diff.py
- Doc: World-diff sink: snapshot hosts and record what changed per outcome.
- Layer: utility
- Language: py
- Symbols:
  - `apply` (function, line 14) `def apply(event)`
  - `_stored_host` (function, line 52) `def _stored_host(root, host)`
  - `_current_host` (function, line 58) `def _current_host(root, host)`
  - `_store_host` (function, line 65) `def _store_host(root, host, snapshot)`
- Depends on: [`modules/lazy_world_diff.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_world_diff.py), [`modules/outcome_bus.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/outcome_bus.py), [`modules/world_model.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/world_model.py)
- Imported by: [`tests/test_outcome_bus.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_outcome_bus.py), [`tests/test_world_diff_retest.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_world_diff_retest.py)

## modules/sinks/world_model.py
- Doc: World-model sink: hosts, services, vulnerabilities and credentials.
- Layer: business_logic
- Language: py
- Symbols:
  - `apply` (function, line 12) `def apply(event)`
- Depends on: [`modules/obs_parser.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/obs_parser.py), [`modules/outcome_bus.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/outcome_bus.py), [`modules/world_model.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/world_model.py)
