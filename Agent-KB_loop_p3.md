# Subsystem: loop (page 3 of 6)
Previous: [KB_loop_p2.md](Agent-KB_loop_p2)

## modules/loop/guard.py
- Doc: Guard contract extracted from ``modules.lazy_loop``.
- Layer: utility
- Language: py
- Symbols:
  - `_host` (function, line 18) `def _host()`
  - `Guard` (class, line 25) `class Guard`
  - `__init__` (method, line 28) `def __init__(self, task_id)`
  - `_persist` (method, line 47) `def _persist(self)`
  - `add_rule` (method, line 54) `def add_rule(self, pattern, action, reason, priority, kind)`
  - `remove_rule` (method, line 94) `def remove_rule(self, pattern)`
  - `set_judge` (method, line 103) `def set_judge(self, enabled, fail_action)`
  - `check` (method, line 126) `def check(self, tool, command, tool_use_id, source, intent_id)`
  - `audit` (method, line 227) `def audit(self, limit, action, source, query)`
  - `lookup` (method, line 246) `def lookup(self, tool_use_id)`
  - `stats` (method, line 292) `def stats(self)`
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py), [`modules/loop/intercept_rules.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/intercept_rules.py)
- Imported by: [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py)

## modules/loop/gym_context.py
- Doc: Active gym context resolution for autonomous loop launches.
- Layer: utility
- Language: py
- Symbols:
  - `apply_active_gym_context` (function, line 14) `def apply_active_gym_context(config, params)`
- Depends on: [`core/console.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/console.py), [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py)
- Imported by: [`modules/lazy_runner.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_runner.py), [`tests/test_gym_registry.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_gym_registry.py)

## modules/loop/harness_prompts.py
- Doc: Prompt catalogue for the LazyOwn loop harness.
- Layer: utility
- Language: py
- Symbols:
  - `template_variables` (function, line 156) `def template_variables(body)`
  - `unknown_variables` (function, line 161) `def unknown_variables(agent, body, values)`
  - `_render` (function, line 176) `def _render(body, values)`
  - `render_default` (function, line 185) `def render_default(agent, values)`
  - `resolve` (function, line 208) `def resolve(agent, override, values)`
  - `effective` (function, line 228) `def effective(agent, values)`
  - `artifact_tail` (function, line 252) `def artifact_tail(work_dir)`
  - `wrapup_prompt` (function, line 264) `def wrapup_prompt(agent, family)`
  - `effective_wrapup` (function, line 280) `def effective_wrapup(agent, family)`
- Depends on: [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py)
- Imported by: [`modules/loop/planner_core.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/planner_core.py), [`modules/loop/wrapup.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/wrapup.py)

## modules/loop/hypotheses.py
- Doc: Planner hypothesis ledger with explicit close and reopen evidence.
- Layer: utility
- Language: py
- Symbols:
  - `_scrub` (function, line 21) `def _scrub(value, limit)`
  - `_meta` (function, line 32) `def _meta(node)`
  - `node_payload` (function, line 37) `def node_payload(node)`
  - `overview` (function, line 65) `def overview(graph)`
  - `_match` (function, line 82) `def _match(graph, text, node_id)`
  - `upsert` (function, line 98) `def upsert(graph, text, status)`
  - `guard_intent` (function, line 191) `def guard_intent(graph, summary)`
  - `render_block` (function, line 236) `def render_block(graph, limit)`
  - `as_json` (function, line 263) `def as_json(rows)`
- Depends on: [`modules/loop/graph.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/graph.py), [`modules/loop/intent_text.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/intent_text.py)

## modules/loop/identity_diff.py
- Doc: Identity-diff contract for two recorded HTTP exchanges.
- Layer: utility
- Language: py
- Symbols:
  - `_header_map` (function, line 28) `def _header_map(headers)`
  - `_request_head` (function, line 35) `def _request_head(payload)`
  - `_decode_body` (function, line 42) `def _decode_body(raw, headers, part, limitations)`
  - `_load_json` (function, line 93) `def _load_json(text)`
  - `_equal_bodies` (function, line 101) `def _equal_bodies(left, right)`
  - `_changed_fields` (function, line 110) `def _changed_fields(left, right)`
  - `_credential_state` (function, line 131) `def _credential_state(baseline_headers, comparison_headers)`
  - `_non_credential_headers` (function, line 140) `def _non_credential_headers(headers)`
  - `diff_payloads` (function, line 145) `def diff_payloads(baseline, comparison)`
  - `_recorder` (function, line 211) `def _recorder()`
  - `diff_recorded` (function, line 218) `def diff_recorded(recorder, baseline_exchange, comparison_exchange)`
  - `diff_task_identity` (function, line 243) `def diff_task_identity(task_id, baseline_digest, comparison_digest)`
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py)
- Imported by: [`tests/test_loop_identity_diff.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_identity_diff.py)

## modules/loop/intent_context.py
- Doc: Intent context: the evidence explicitly linked to one intent.
- Layer: utility
- Language: py
- Symbols:
  - `references` (function, line 25) `def references(graph, intent_id, before, limit)`
  - `render` (function, line 84) `def render(graph, intent_id, limit)`

## modules/loop/intent_text.py
- Doc: Canonical intent text forms shared by dedupe and hypothesis matching.
- Layer: utility
- Language: py
- Symbols:
  - `normalize_intent` (function, line 18) `def normalize_intent(text)`
  - `direction_fingerprint` (function, line 30) `def direction_fingerprint(text)`
- Imported by: [`modules/loop/duplicate_intent.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/duplicate_intent.py), [`modules/loop/hypotheses.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/hypotheses.py), [`modules/loop/planner_agent.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/planner_agent.py), [`modules/loop/planner_core.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/planner_core.py), [`modules/loop/planning_continuations.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/planning_continuations.py), [`tests/test_loop_coordination.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_coordination.py)

## modules/loop/intercept_rules.py
- Doc: Intercept rules: first-match priority, strict judge verdicts, fail closed.
- Layer: business_logic
- Language: py
- Symbols:
  - `Rule` (class, line 42) `class Rule`
  - `argv_prefix` (function, line 96) `def argv_prefix(pattern)`
  - `program_name` (function, line 117) `def program_name(token)`
  - `argv_allow_denied` (function, line 143) `def argv_allow_denied(program)`
  - `check_argv_allow` (function, line 156) `def check_argv_allow(tokens)`
  - `simple_argv` (function, line 173) `def simple_argv(command)`
  - `argv_prefix_matches` (function, line 195) `def argv_prefix_matches(command, pattern)`
  - `argv_prefix_may_match` (function, line 218) `def argv_prefix_may_match(command, pattern)`
  - `human_only` (function, line 250) `def human_only(rules, command)`
  - `first_match` (function, line 281) `def first_match(rules, command)`
  - `parse_verdict` (function, line 298) `def parse_verdict(raw)`
  - `decide` (function, line 339) `def decide(rules, command, judge_verdict, fail_action)`
  - `compile_error` (method, line 59) `def compile_error(self)`
  - `matches` (method, line 78) `def matches(self, command)`
- Imported by: [`modules/loop/command_surface.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/command_surface.py), [`modules/loop/guard.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/guard.py)

## modules/loop/knowledge_pack.py
- Doc: Offline security taxonomy lookup for loop agents.
- Layer: utility
- Language: py
- Symbols:
  - `_entries` (function, line 31) `def _entries(source)`
  - `_tokens` (function, line 60) `def _tokens(query)`
  - `_score` (function, line 65) `def _score(entry, query, tokens)`
  - `lookup` (function, line 92) `def lookup(source, query, limit)`
  - `render` (function, line 137) `def render(source, query, limit)`
  - `source_titles` (function, line 142) `def source_titles()`

## modules/loop/lateral_planner.py
- Doc: Credential- and service-aware lateral movement proposals for the loop.
- Layer: utility
- Language: py
- Symbols:
  - `LateralHost` (class, line 38) `class LateralHost`
  - `LateralCredential` (class, line 55) `class LateralCredential`
  - `LateralProposal` (class, line 74) `class LateralProposal`
  - `plan_lateral` (function, line 92) `def plan_lateral(hosts, credentials)`
  - `_parse_hosts` (function, line 131) `def _parse_hosts(hosts)`
  - `_parse_services` (function, line 160) `def _parse_services(raw)`
  - `_parse_credentials` (function, line 190) `def _parse_credentials(credentials)`
  - `_rank_hosts` (function, line 220) `def _rank_hosts(hosts, credentials)`
  - `_host_proposals` (function, line 231) `def _host_proposals(host, credentials, pivot_prefix)`
  - `_host_has` (function, line 276) `def _host_has(host, ports, names)`
  - `_docker_ports` (function, line 281) `def _docker_ports(host)`
  - `_credential_for` (function, line 291) `def _credential_for(host, credentials, service)`
  - `_credential_command` (function, line 310) `def _credential_command(host, credential, protocol, prefix)`
  - `_is_ipv4` (function, line 322) `def _is_ipv4(value)`
  - `_score` (function, line 223) `def _score(host)`
- Imported by: [`modules/loop/planner_core.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/planner_core.py), [`tests/test_crack_consumer.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_crack_consumer.py), [`tests/test_loop_lateral_planner.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_lateral_planner.py)

## modules/loop/launch.py
- Doc: Unified launch schema for the autonomous loop.
- Layer: utility
- Language: py
- Symbols:
  - `OptionSpec` (class, line 39) `class OptionSpec`
  - `ParsedLaunch` (class, line 194) `class ParsedLaunch`
  - `default_options` (function, line 201) `def default_options()`
  - `_parse_budget` (function, line 211) `def _parse_budget(raw)`
  - `_parse_csv` (function, line 229) `def _parse_csv(raw)`
  - `_coerce_value` (function, line 239) `def _coerce_value(spec, raw, flag)`
  - `parse_launch_args` (function, line 272) `def parse_launch_args(line)`
  - `render_option_tokens` (function, line 339) `def render_option_tokens(options)`
  - `normalize_web_options` (function, line 366) `def normalize_web_options(raw)`
  - `_truthy` (function, line 411) `def _truthy(raw)`
  - `options_catalog` (function, line 420) `def options_catalog()`
  - `as_dict` (method, line 56) `def as_dict(self)`
- Depends on: [`core/console.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/console.py), [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py), [`modules/loop_limits.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop_limits.py)
- Imported by: [`modules/lazy_runner.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_runner.py), [`modules/loop_manager.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop_manager.py), [`tests/test_loop_launch_schema.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_launch_schema.py)

## modules/loop/leases.py
- Doc: Claim leases with heartbeat for the lazy loop frontier.
- Layer: utility
- Language: py
- Symbols:
  - `LeaseStoreError` (class, line 41) `class LeaseStoreError(RuntimeError)`
  - `Lease` (class, line 52) `class Lease`
  - `LeaseStore` (class, line 62) `class LeaseStore`
  - `__init__` (method, line 70) `def __init__(self, db_path)`
  - `_seed_tokens` (method, line 82) `def _seed_tokens(self, conn)`
  - `_next_token` (method, line 101) `def _next_token(self, conn, task_id, node_id, observed)`
  - `_conn` (method, line 121) `def _conn(self)`
  - `_now` (method, line 125) `def _now(self)`
  - `try_claim` (method, line 129) `def try_claim(self, task_id, node_id, worker, ttl_sec)`
  - `heartbeat` (method, line 185) `def heartbeat(self, task_id, node_id, ttl_sec)`
  - `settle` (method, line 210) `def settle(self, task_id, node_id)`
  - `release` (method, line 226) `def release(self, task_id, node_id)`
  - `list_active` (method, line 241) `def list_active(self, task_id)`
  - `active` (method, line 276) `def active(self, task_id, node_id)`
  - `wait_free` (method, line 290) `def wait_free(self, task_id, node_id, worker, max_wait_s, ttl_sec)`
  - `sweep` (method, line 339) `def sweep(self, now)`
  - `counts` (method, line 375) `def counts(self)`
- Depends on: [`modules/loop/state_db.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/state_db.py)
- Imported by: [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py), [`modules/loop/planner_agent.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/planner_agent.py), [`modules/loop/task_brief.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/task_brief.py), [`modules/loop/worker_agentic.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/worker_agentic.py), [`tests/test_loop_lease_fencing.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_lease_fencing.py), [`tests/test_loop_leases.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_leases.py)

## modules/loop/lessons.py
- Doc: Terminal-task lessons with explicit off, shadow and inject modes.
- Layer: utility
- Language: py
- Symbols:
  - `config` (function, line 27) `def config()`
  - `mode` (function, line 37) `def mode()`
  - `extract` (function, line 46) `def extract(task_id)`
  - `persist` (function, line 53) `def persist(lessons)`
  - `record_task` (function, line 65) `def record_task(task_id)`
  - `task_rows` (function, line 82) `def task_rows(task_id, limit)`
  - `payload` (function, line 95) `def payload(task_id, limit)`
  - `render` (function, line 101) `def render(task_id, limit)`
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py)

## modules/loop/llm_metrics.py
- Doc: Per-call local-LLM runtime metrics in the shared loop SQLite database.
- Layer: utility
- Language: py
- Symbols:
  - `_conn` (function, line 35) `def _conn()`
  - `enabled` (function, line 44) `def enabled()`
  - `record` (function, line 54) `def record()`
  - `summary` (function, line 104) `def summary(days, task_id, top)`
  - `reset` (function, line 201) `def reset(task_id)`
- Depends on: [`modules/local_llm_profile.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/local_llm_profile.py), [`modules/loop/state_db.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/state_db.py)

## modules/loop/llm_pool.py
- Doc: LLM pool contract extracted from ``modules.lazy_loop``.
- Layer: utility
- Language: py
- Symbols:
  - `_ctx` (function, line 20) `def _ctx()`
  - `LlmPool` (class, line 27) `class LlmPool`
  - `__init__` (method, line 44) `def __init__(self)`
  - `_seed_defaults` (method, line 55) `def _seed_defaults(self)`
  - `members` (method, line 79) `def members(self)`
  - `_is_local_member` (method, line 90) `def _is_local_member(cls, member)`
  - `_local_only` (method, line 96) `def _local_only()`
  - `_prompt_limit` (method, line 106) `def _prompt_limit()`
  - `_profile` (method, line 125) `def _profile()`
  - `_record_metric` (method, line 134) `def _record_metric(self)`
  - `add_member` (method, line 170) `def add_member(self, name, model, priority)`
  - `remove_member` (method, line 179) `def remove_member(self, name)`
  - `set_priority` (method, line 189) `def set_priority(self, name, priority)`
  - `usage` (method, line 202) `def usage(self)`
  - `_record` (method, line 206) `def _record(self, member, ok, text)`
  - `record_call` (method, line 212) `def record_call(self, member, ok, text)`
  - `_breaker_active` (method, line 226) `def _breaker_active(self)`
  - `_rotated_chain` (method, line 235) `def _rotated_chain(self, chain)`
  - `_reorder_with_ai` (method, line 264) `def _reorder_with_ai(self, chain, live_log)`
  - `_record_ai_outcome` (method, line 303) `def _record_ai_outcome(self, member, ok, live_log)`
  - `complete` (method, line 317) `def complete(self, prompt, max_tokens, empty_retries, members, task_id, on_delta, temperature, honor_routing...`
  - `health` (method, line 642) `def health(self)`
  - `reset_health` (method, line 653) `def reset_health(self, member)`
  - `context_budget` (method, line 669) `def context_budget(self)`
  - `record_raw` (method, line 674) `def record_raw(self)`
  - `set_record_raw` (method, line 679) `def set_record_raw(self, enabled)`
  - `raw_entries` (method, line 686) `def raw_entries(self, limit)`
  - `raw_entries_for_task` (method, line 690) `def raw_entries_for_task(self, task_id, limit)`
  - `_record_raw` (method, line 715) `def _record_raw(self, member, prompt, reply, ok, task_id, model_spec)`
  - `set_context_budget` (method, line 741) `def set_context_budget(self, chars)`
  - `_forward_delta` (function, line 413) `def _forward_delta(fragment)`
  - `_flush_delta` (function, line 420) `def _flush_delta()`
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py), [`modules/llm_factory.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/llm_factory.py), [`modules/llm_pool.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/llm_pool.py), [`modules/local_llm_profile.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/local_llm_profile.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py), [`modules/loop/context.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/context.py), [`modules/loop/llm_router.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/llm_router.py), [`modules/loop/llm_scheduler.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/llm_scheduler.py), [`modules/loop/tokens.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/tokens.py), [`modules/loop/vocabulary.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/vocabulary.py), [`modules/loop_ai_bridge.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop_ai_bridge.py), [`modules/orchestrator_config.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/orchestrator_config.py), [`modules/session_affinity.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/session_affinity.py)
- Imported by: [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py), [`modules/loop/worker_core.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/worker_core.py)

## modules/loop/llm_router.py
- Doc: LLM router policy: error classes, breaker ladder, and stream failover gate.
- Layer: presentation
- Language: py
- Symbols:
  - `StreamGuard` (class, line 24) `class StreamGuard`
  - `classify_error` (function, line 49) `def classify_error(text)`
  - `should_failover` (function, line 75) `def should_failover(kind)`
  - `breaker_tier` (function, line 89) `def breaker_tier(failures)`
  - `advance_chain` (function, line 103) `def advance_chain(active, size, kind)`
  - `sanitize_error` (function, line 119) `def sanitize_error(text, limit)`
  - `estimate_tokens` (function, line 133) `def estimate_tokens(text)`
  - `__init__` (method, line 31) `def __init__(self)`
  - `on_delta` (method, line 35) `def on_delta(self, text)`
  - `can_failover` (method, line 44) `def can_failover(self)`
- Imported by: [`modules/loop/llm_pool.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/llm_pool.py)

## modules/loop/llm_scheduler.py
- Doc: In-process priority scheduler for local llama.cpp slots.
- Layer: infrastructure
- Language: py
- Symbols:
  - `resolve_priority` (function, line 26) `def resolve_priority(value)`
  - `PriorityScheduler` (class, line 36) `class PriorityScheduler`
  - `shared_scheduler` (function, line 122) `def shared_scheduler()`
  - `reset_scheduler` (function, line 139) `def reset_scheduler(scheduler)`
  - `summary` (function, line 146) `def summary()`
  - `__init__` (method, line 39) `def __init__(self, slots)`
  - `slots` (method, line 48) `def slots(self)`
  - `set_slots` (method, line 52) `def set_slots(self, slots)`
  - `stats` (method, line 58) `def stats(self)`
  - `reset_stats` (method, line 68) `def reset_stats(self)`
  - `acquire` (method, line 74) `def acquire(self, priority, timeout, label)`
- Depends on: [`modules/local_llm_profile.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/local_llm_profile.py)
- Imported by: [`modules/loop/llm_pool.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/llm_pool.py)

## modules/loop/model_stream.py
- Doc: Throttled model-delta sink shared by the planner and worker lanes.
- Layer: business_logic
- Language: py
- Symbols:
  - `ModelDeltaSink` (class, line 20) `class ModelDeltaSink`
  - `AgentEventRouter` (class, line 77) `class AgentEventRouter`
  - `__init__` (method, line 32) `def __init__(self, emit_text, interval_sec, max_chars, clock)`
  - `pending` (method, line 47) `def pending(self)`
  - `__call__` (method, line 51) `def __call__(self, text)`
  - `flush` (method, line 65) `def flush(self)`
  - `__init__` (method, line 92) `def __init__(self, emit_text, emit_event)`
  - `__call__` (method, line 97) `def __call__(self, kind, name, text)`
  - `flush` (method, line 116) `def flush(self)`
- Imported by: [`modules/loop/planner_core.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/planner_core.py), [`modules/loop/side_questions.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/side_questions.py), [`modules/loop/task_records.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/task_records.py), [`modules/loop/worker_agentic.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/worker_agentic.py), [`modules/loop/worker_core.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/worker_core.py), [`tests/test_model_stream.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_model_stream.py)

## modules/loop/noise_governor.py
- Doc: Per-host request pacing for target-directed loop traffic.
- Layer: utility
- Language: py
- Symbols:
  - `_HostState` (class, line 27) `class _HostState`
  - `NoiseGovernor` (class, line 40) `class NoiseGovernor`
  - `shared_governor` (function, line 235) `def shared_governor()`
  - `reset_shared` (function, line 244) `def reset_shared()`
  - `render_profile` (function, line 251) `def render_profile(rps, max_in_flight)`
  - `prompt_block` (function, line 296) `def prompt_block()`
  - `__init__` (method, line 32) `def __init__(self, burst, now)`
  - `__init__` (method, line 43) `def __init__(self, rps, burst, max_in_flight, cache_ttl_sec, enabled)`
  - `from_config` (method, line 70) `def from_config(cls)`
  - `_state` (method, line 86) `def _state(self, host, now)`
  - `wait` (method, line 94) `def wait(self, host, max_wait)`
  - `release` (method, line 128) `def release(self, host, status)`
  - `_header_digest` (method, line 149) `def _header_digest(headers)`
  - `_cache_key` (method, line 158) `def _cache_key(cls, method, url, headers)`
  - `_cache_allowed` (method, line 163) `def _cache_allowed(headers)`
  - `cached` (method, line 170) `def cached(self, method, url, headers)`
  - `store` (method, line 194) `def store(self, method, url, status, reason, headers, body, request_headers)`
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py)
- Imported by: [`modules/lazy_proxy.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_proxy.py), [`modules/loop/worker_agentic.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/worker_agentic.py), [`tests/test_loop_noise_governor.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_noise_governor.py)

## modules/loop/objective_bootstrap.py
- Doc: Pre-loop bootstrap for an autonomous objective.
- Layer: infrastructure
- Language: py
- Symbols:
  - `ObjectiveBootstrap` (class, line 26) `class ObjectiveBootstrap`
  - `bootstrap_objective` (function, line 46) `def bootstrap_objective(objective_id, objective_text, target, world_model, obs_parser, planner, emit, load_payload)`
- Depends on: [`modules/enrich.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/enrich.py), [`modules/goals.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/goals.py), [`modules/intercept.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/intercept.py), [`modules/planner.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/planner.py)
- Imported by: [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/skills/autonomous_daemon.py), [`tests/test_objective_bootstrap.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_objective_bootstrap.py)

## modules/loop/observation_blindspots.py
- Doc: Scoped observation blind spots from fact metadata.
- Layer: utility
- Language: py
- Symbols:
  - `Blindspot` (class, line 58) `class Blindspot`
  - `_clean` (function, line 81) `def _clean(value, limit)`
  - `_scope_key` (function, line 85) `def _scope_key(scope)`
  - `_dims` (function, line 95) `def _dims(raw)`
  - `_context_from_text` (function, line 109) `def _context_from_text(text, transcripts)`
  - `derive_scope` (function, line 136) `def derive_scope(text, transcripts, explicit)`
  - `collect` (function, line 175) `def collect(facts, limit)`
  - `render` (function, line 222) `def render(rows)`
  - `planner_block` (function, line 234) `def planner_block(task_id, graph, limit)`
  - `line` (method, line 67) `def line(self)`
- Depends on: [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py)
- Imported by: [`modules/loop/worker_agentic.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/worker_agentic.py), [`modules/loop/worker_core.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/worker_core.py)

## modules/loop/operator_questions.py
- Doc: Operator questions asked by a worker, and the answer flow that resumes it.
- Layer: utility
- Language: py
- Symbols:
  - `_host` (function, line 29) `def _host(url)`
  - `OperatorQuestionStore` (class, line 37) `class OperatorQuestionStore`
  - `browser_status` (function, line 208) `def browser_status(url)`
  - `answer_question` (function, line 228) `def answer_question(question_id, text, actor, require_browser_sync, resume_task)`
  - `__init__` (method, line 40) `def __init__(self, path)`
  - `_read` (method, line 44) `def _read(self)`
  - `create` (method, line 48) `def create(self, task_id, intent_id, question, url, image_path)`
  - `get` (method, line 93) `def get(self, question_id)`
  - `list` (method, line 98) `def list(self, task_id, status)`
  - `pending` (method, line 107) `def pending(self, task_id, timeout_sec)`
  - `answer` (method, line 113) `def answer(self, question_id, text, actor)`
  - `expire` (method, line 152) `def expire(self, timeout_sec)`
  - `cancel` (method, line 179) `def cancel(self, question_id, actor)`
  - `_mutate` (function, line 69) `def _mutate(payload)`
  - `_mutate` (function, line 133) `def _mutate(payload)`
  - `_mutate` (function, line 166) `def _mutate(payload)`
  - `_mutate` (function, line 195) `def _mutate(payload)`
- Depends on: [`core/atomic_store.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/atomic_store.py), [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py), [`modules/loop/paths.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/paths.py), [`modules/loop/vocabulary.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/vocabulary.py)
- Imported by: [`modules/loop/worker_agentic.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/worker_agentic.py)

## modules/loop/passive_signals.py
- Doc: Deterministic zero-LLM vulnerability leads from recorded traffic.
- Layer: utility
- Language: py
- Symbols:
  - `PassiveSignal` (class, line 71) `class PassiveSignal`
  - `TrafficExchange` (class, line 95) `class TrafficExchange`
  - `clean_line` (function, line 111) `def clean_line(value, max_len)`
  - `redact_text` (function, line 117) `def redact_text(value)`
  - `_headers` (function, line 125) `def _headers(raw)`
  - `_template_for` (function, line 140) `def _template_for(url)`
  - `_query_pairs` (function, line 148) `def _query_pairs(url)`
  - `_signal` (function, line 152) `def _signal()`
  - `signals_from_exchange` (function, line 186) `def signals_from_exchange(exchange)`
  - `_cookie_headers` (function, line 386) `def _cookie_headers(raw_headers, normalized)`
  - `_merge` (function, line 404) `def _merge(signals)`
  - `_exchange_from_record` (function, line 443) `def _exchange_from_record(record)`
  - `_exchanges_from_recorder` (function, line 469) `def _exchanges_from_recorder(task_id, host, limit)`
  - `collect` (function, line 522) `def collect(task_id, host, limit)`
  - `render_lines` (function, line 541) `def render_lines(signals, limit)`
  - `render_block` (function, line 568) `def render_block(signals, limit)`
  - `_state_path` (function, line 588) `def _state_path(task_id)`
  - `_load_seen` (function, line 593) `def _load_seen(task_id)`
  - `fresh_signals` (function, line 602) `def fresh_signals(task_id, signals)`
  - `mark_seen` (function, line 617) `def mark_seen(task_id, signals)`
  - `planner_block` (function, line 637) `def planner_block(task_id, signals, mark)`
  - `query_task` (function, line 649) `def query_task(task_id, host, limit)`
  - `as_dict` (method, line 86) `def as_dict(self)`
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py), [`modules/loop/boundary.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/boundary.py)

## modules/loop/paths.py
- Doc: Loop store paths and persistence primitives (leaf, no framework deps).
- Layer: utility
- Language: py
- Symbols:
  - `now_epoch` (function, line 25) `def now_epoch()`
  - `restrict_file` (function, line 30) `def restrict_file(path)`
  - `store_path` (function, line 38) `def store_path(name)`
  - `load_json` (function, line 69) `def load_json(path, default)`
  - `save_json` (function, line 85) `def save_json(path, payload)`
  - `store_dir_override` (function, line 102) `def store_dir_override(path)`
  - `traffic_template` (function, line 141) `def traffic_template(command)`
- Depends on: [`core/atomic_store.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/atomic_store.py), [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py)
- Imported by: [`lazyc2/blueprints/loop_console.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/blueprints/loop_console.py), [`modules/apt_distil/fingerprint.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/apt_distil/fingerprint.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py), [`modules/lazy_mentions.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_mentions.py), [`modules/loop/engine_tasks.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/engine_tasks.py), [`modules/loop/engine_verdict.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/engine_verdict.py), [`modules/loop/evidence_store.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/evidence_store.py), [`modules/loop/graph.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/graph.py), [`modules/loop/operator_questions.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/operator_questions.py), [`modules/loop/prompt_store.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/prompt_store.py), [`modules/loop/state.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/state.py), [`modules/loop/stores.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/stores.py), [`modules/loop/task_outcome.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/task_outcome.py), [`modules/loop/task_records.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/task_records.py), [`modules/loop/traffic.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/traffic.py), [`tests/test_c2_loop_console.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_c2_loop_console.py), [`tests/test_loop_destructive.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_destructive.py), [`tests/test_model_stream.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_model_stream.py)

## modules/loop/planner_agent.py
- Doc: Planner contract helpers: intent normalisation, dedupe, and proof checks.
- Layer: utility
- Language: py
- Symbols:
  - `normalize_intent` (function, line 16) `def normalize_intent(text)`
  - `intent_signature` (function, line 30) `def intent_signature(text, asset_ids, parent_ids)`
  - `render_todos` (function, line 58) `def render_todos(items, limit)`
  - `is_duplicate` (function, line 77) `def is_duplicate(existing, text, asset_ids, parent_ids)`
  - `valid_asset_ids` (function, line 104) `def valid_asset_ids(assets, raw)`
  - `valid_parent_ids` (function, line 130) `def valid_parent_ids(graph, raw)`
  - `quantitative_shortfall` (function, line 154) `def quantitative_shortfall(goal_text, findings, coverage_pct)`
  - `build_toolset` (function, line 174) `def build_toolset(planner, created, existing)`
  - `one_shot_plan` (function, line 825) `def one_shot_plan(planner, pool, members, tools, coverage_block, todo_block)`
  - `agentic_plan` (function, line 877) `def agentic_plan(planner, goals, existing, triggers)`
  - `graph_overview` (function, line 193) `def graph_overview()`
  - `list_facts` (function, line 199) `def list_facts(query, limit)`
  - `list_findings` (function, line 205) `def list_findings(limit)`
  - `list_assets` (function, line 213) `def list_assets(kind, limit)`
  - `list_goals` (function, line 222) `def list_goals()`
  - `node_detail` (function, line 229) `def node_detail(node_id)`
  - `_valid_assets` (function, line 235) `def _valid_assets(raw)`
  - `_valid_parents` (function, line 238) `def _valid_parents(raw)`
  - `_intent_signature` (function, line 241) `def _intent_signature(text, asset_ids, parent_ids)`
  - `_queue_intent` (function, line 244) `def _queue_intent(summary, priority, asset_ids, parent_ids, hypothesis_id, new_evidence, reopen_reason)`
  - `add_intent` (function, line 332) `def add_intent(summary, priority, asset_ids, intents, parent_ids, hypothesis_id, new_evidence, reopen_reason)`
  - `todo_read` (function, line 381) `def todo_read()`
  - `todo_write` (function, line 387) `def todo_write(items)`
  - `report_planning_wait` (function, line 395) `def report_planning_wait(reason, prerequisite, prerequisite_ids, revisit_condition)`
  - `list_worker_traces` (function, line 422) `def list_worker_traces(q, limit)`
  - `get_worker_trace` (function, line 430) `def get_worker_trace(intent_id, q, step_ids, limit)`
  - `search_all_worker_traces` (function, line 442) `def search_all_worker_traces(query, limit)`
  - `list_untested_assets` (function, line 452) `def list_untested_assets(kind, limit)`
  - `add_task_scope` (function, line 467) `def add_task_scope(kind, value, reason)`
  - `coverage` (function, line 483) `def coverage()`
  - `steer_work` (function, line 490) `def steer_work(intent_id, message)`
  - `kill_work` (function, line 502) `def kill_work(intent_id, reason)`
  - `upsert_hypothesis` (function, line 514) `def upsert_hypothesis(text, status, id, direction, close_reason, new_evidence, reopen_reason)`
  - `list_hypotheses` (function, line 542) `def list_hypotheses()`
  - `record_capability` (function, line 549) `def record_capability(status, holder, verb, object, evidence, confidence, proving_ids, asset_ids, traffic_refs...`
  - `list_capabilities` (function, line 585) `def list_capabilities()`
  - `task_brief` (function, line 591) `def task_brief()`
  - `lease_status` (function, line 597) `def lease_status(intent_id)`
  - `list_planning_continuations` (function, line 608) `def list_planning_continuations(before, limit, q)`
  - `knowledge_lookup` (function, line 619) `def knowledge_lookup(source, query, limit)`
  - `record_discovery_coverage` (function, line 628) `def record_discovery_coverage(host, wordlist, entries_tested, nested_paths, parameters_tested, method_matrix...`
  - `discovery_coverage` (function, line 657) `def discovery_coverage(host)`
  - `report_finding` (function, line 663) `def report_finding(name, evidence, severity, poe_level, evidence_quotes)`
  - `get_worker_output` (function, line 690) `def get_worker_output(intent_id)`
  - `add_hint` (function, line 699) `def add_hint(text)`
  - `prove_goal` (function, line 707) `def prove_goal(goal_id, evidence_id, evidence)`
  - `finish_plan` (function, line 743) `def finish_plan(summary)`
- Depends on: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/__init__.py), [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_loop.py), [`modules/loop/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/__init__.py), [`modules/loop/boundary.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/boundary.py), [`modules/loop/duplicate_intent.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/duplicate_intent.py), [`modules/loop/intent_text.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/intent_text.py), [`modules/loop/leases.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/leases.py), [`modules/loop/tool_protocol.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/tool_protocol.py), [`modules/loop/tool_registry.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/tool_registry.py), [`modules/loop/vocabulary.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/vocabulary.py)
- Imported by: [`modules/loop/planner_core.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/loop/planner_core.py), [`tests/test_loop_harness.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_loop_harness.py)


Next: [KB_loop_p4.md](Agent-KB_loop_p4)
