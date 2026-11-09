# Symbols (page 6 of 50)
Previous: [SYMBOLS_p5.md](Agent-SYMBOLS_p5)

| Symbol | Kind | File:Line | Signature |
|--------|------|-----------|-----------|
| `ReasoningEntry` | class | [`cli/reasoning_stream.py:66`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/reasoning_stream.py#L66) | `class ReasoningEntry` |
| `_extract_reward` | function | [`cli/reasoning_stream.py:175`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/reasoning_stream.py#L175) | `def _extract_reward(payload)` |
| `_format_size` | function | [`cli/reasoning_stream.py:134`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/reasoning_stream.py#L134) | `def _format_size(num_bytes)` |
| `_format_time` | function | [`cli/reasoning_stream.py:127`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/reasoning_stream.py#L127) | `def _format_time(ts)` |
| `_summarize` | function | [`cli/reasoning_stream.py:148`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/reasoning_stream.py#L148) | `def _summarize(kind, payload)` |
| `_truncate` | function | [`cli/reasoning_stream.py:141`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/reasoning_stream.py#L141) | `def _truncate(text, limit)` |
| `event_to_entry` | function | [`cli/reasoning_stream.py:183`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/reasoning_stream.py#L183) | `def event_to_entry(event)` |
| `latest_hint` | function | [`cli/reasoning_stream.py:229`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/reasoning_stream.py#L229) | `def latest_hint(events_path)` |
| `latest_reasoning` | function | [`cli/reasoning_stream.py:216`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/reasoning_stream.py#L216) | `def latest_reasoning(path, limit)` |
| `read_raw_events` | function | [`cli/reasoning_stream.py:91`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/reasoning_stream.py#L91) | `def read_raw_events(path, limit)` |
| `CategoryResolver` | class | [`cli/recommendation.py:192`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/recommendation.py#L192) | `class CategoryResolver` |
| `EngineWeights` | class | [`cli/recommendation.py:67`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/recommendation.py#L67) | `class EngineWeights` |
| `Proposal` | class | [`cli/recommendation.py:123`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/recommendation.py#L123) | `class Proposal` |
| `Recommendation` | class | [`cli/recommendation.py:150`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/recommendation.py#L150) | `class Recommendation` |
| `RecommendationContext` | class | [`cli/recommendation.py:101`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/recommendation.py#L101) | `class RecommendationContext` |
| `RecommendationEngine` | class | [`cli/recommendation.py:232`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/recommendation.py#L232) | `class RecommendationEngine` |
| `RecommendationSignal` | class | [`cli/recommendation.py:177`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/recommendation.py#L177) | `class RecommendationSignal(Protocol)` |
| `_Accumulator` | class | [`cli/recommendation.py:362`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/recommendation.py#L362) | `class _Accumulator` |
| `__init__` | method | [`cli/recommendation.py:201`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/recommendation.py#L201) | `def __init__(self, index_path, loader)` |
| `__init__` | method | [`cli/recommendation.py:240`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/recommendation.py#L240) | `def __init__(self, signals, resolver, weights)` |
| `_build_category_priors` | method | [`cli/recommendation.py:287`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/recommendation.py#L287) | `def _build_category_priors(self, collected)` |
| `_category_recommendations` | method | [`cli/recommendation.py:331`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/recommendation.py#L331) | `def _category_recommendations(self, collected, concrete)` |
| `_clamp01` | function | [`cli/recommendation.py:400`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/recommendation.py#L400) | `def _clamp01(value)` |
| `_fuse_concrete_actions` | method | [`cli/recommendation.py:302`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/recommendation.py#L302) | `def _fuse_concrete_actions(self, collected, priors)` |
| `_load_command_index` | function | [`cli/recommendation.py:422`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/recommendation.py#L422) | `def _load_command_index(path)` |
| `_non_negative` | function | [`cli/recommendation.py:412`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/recommendation.py#L412) | `def _non_negative(value)` |
| `_safe_propose` | method | [`cli/recommendation.py:280`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/recommendation.py#L280) | `def _safe_propose(signal, ctx)` |
| `add` | method | [`cli/recommendation.py:374`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/recommendation.py#L374) | `def add(self, source, contribution, proposal)` |
| `build` | method | [`cli/recommendation.py:386`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/recommendation.py#L386) | `def build(self)` |
| `category_for` | method | [`cli/recommendation.py:227`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/recommendation.py#L227) | `def category_for(self, action)` |
| `propose` | method | [`cli/recommendation.py:187`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/recommendation.py#L187) | `def propose(self, ctx)` |
| `recommend` | method | [`cli/recommendation.py:258`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/recommendation.py#L258) | `def recommend(self, ctx)` |
| `GraphSignal` | class | [`cli/recommendation_signals.py:111`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/recommendation_signals.py#L111) | `class GraphSignal` |
| `GraphTopologySignal` | class | [`cli/recommendation_signals.py:533`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/recommendation_signals.py#L533) | `class GraphTopologySignal` |
| `KillChainSignal` | class | [`cli/recommendation_signals.py:225`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/recommendation_signals.py#L225) | `class KillChainSignal` |
| `KillchainGapSignal` | class | [`cli/recommendation_signals.py:388`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/recommendation_signals.py#L388) | `class KillchainGapSignal` |
| `PlaybookSignal` | class | [`cli/recommendation_signals.py:338`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/recommendation_signals.py#L338) | `class PlaybookSignal` |
| `PolicySignal` | class | [`cli/recommendation_signals.py:149`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/recommendation_signals.py#L149) | `class PolicySignal` |
| `ReconPlanSignal` | class | [`cli/recommendation_signals.py:186`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/recommendation_signals.py#L186) | `class ReconPlanSignal` |
| `__init__` | method | [`cli/recommendation_signals.py:116`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/recommendation_signals.py#L116) | `def __init__(self, advisor)` |
| `__init__` | method | [`cli/recommendation_signals.py:154`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/recommendation_signals.py#L154) | `def __init__(self, policy)` |
| `__init__` | method | [`cli/recommendation_signals.py:191`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/recommendation_signals.py#L191) | `def __init__(self, engine, builder)` |
| `__init__` | method | [`cli/recommendation_signals.py:230`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/recommendation_signals.py#L230) | `def __init__(self, next_table, phase_table)` |
| `__init__` | method | [`cli/recommendation_signals.py:347`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/recommendation_signals.py#L347) | `def __init__(self, playbook_engine)` |
| `__init__` | method | [`cli/recommendation_signals.py:408`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/recommendation_signals.py#L408) | `def __init__(self, sessions_dir)` |
| `__init__` | method | [`cli/recommendation_signals.py:544`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/recommendation_signals.py#L544) | `def __init__(self, sessions_dir)` |
| `_build_killchain_signal` | function | [`cli/recommendation_signals.py:787`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/recommendation_signals.py#L787) | `def _build_killchain_signal()` |
| `_compute_centrality` | method | [`cli/recommendation_signals.py:605`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/recommendation_signals.py#L605) | `def _compute_centrality(graph_data)` |
| `_gap_creds_no_lateral` | method | [`cli/recommendation_signals.py:509`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/recommendation_signals.py#L509) | `def _gap_creds_no_lateral(self, wm_data, hosts)` |
| `_gap_exploited_no_privesc` | method | [`cli/recommendation_signals.py:427`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/recommendation_signals.py#L427) | `def _gap_exploited_no_privesc(self, hosts)` |
| `_gap_owned_no_creds` | method | [`cli/recommendation_signals.py:467`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/recommendation_signals.py#L467) | `def _gap_owned_no_creds(self, hosts, wm_data)` |
| `_gap_scan_no_enum` | method | [`cli/recommendation_signals.py:487`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/recommendation_signals.py#L487) | `def _gap_scan_no_enum(self, hosts, recent)` |
| `_load_world_model` | function | [`cli/recommendation_signals.py:68`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/recommendation_signals.py#L68) | `def _load_world_model(sessions_dir)` |
| `_rank_weight` | function | [`cli/recommendation_signals.py:91`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/recommendation_signals.py#L91) | `def _rank_weight(index, total)` |
| `_try_build_graph_signal` | function | [`cli/recommendation_signals.py:744`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/recommendation_signals.py#L744) | `def _try_build_graph_signal(graph_path)` |
| `_try_build_playbook_signal` | function | [`cli/recommendation_signals.py:640`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/recommendation_signals.py#L640) | `def _try_build_playbook_signal()` |
| `_try_build_policy_signal` | function | [`cli/recommendation_signals.py:758`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/recommendation_signals.py#L758) | `def _try_build_policy_signal()` |
| `_try_build_recon_signal` | function | [`cli/recommendation_signals.py:774`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/recommendation_signals.py#L774) | `def _try_build_recon_signal(payload)` |
| `build_context` | function | [`cli/recommendation_signals.py:309`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/recommendation_signals.py#L309) | `def build_context(payload, sessions_dir, target, limit)` |
| `build_default_engine` | function | [`cli/recommendation_signals.py:651`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/recommendation_signals.py#L651) | `def build_default_engine(payload, sessions_dir, graph_path, command_index_path, weights)` |
| `propose` | method | [`cli/recommendation_signals.py:126`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/recommendation_signals.py#L126) | `def propose(self, ctx)` |
| `propose` | method | [`cli/recommendation_signals.py:163`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/recommendation_signals.py#L163) | `def propose(self, ctx)` |
| `propose` | method | [`cli/recommendation_signals.py:201`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/recommendation_signals.py#L201) | `def propose(self, ctx)` |
| `propose` | method | [`cli/recommendation_signals.py:244`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/recommendation_signals.py#L244) | `def propose(self, ctx)` |
| `propose` | method | [`cli/recommendation_signals.py:356`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/recommendation_signals.py#L356) | `def propose(self, ctx)` |
| `propose` | method | [`cli/recommendation_signals.py:411`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/recommendation_signals.py#L411) | `def propose(self, ctx)` |
| `propose` | method | [`cli/recommendation_signals.py:547`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/recommendation_signals.py#L547) | `def propose(self, ctx)` |
| `read_recent_commands` | function | [`cli/recommendation_signals.py:276`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/recommendation_signals.py#L276) | `def read_recent_commands(sessions_dir, window)` |
| `recommend_with_evidence` | function | [`cli/recommendation_signals.py:707`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/recommendation_signals.py#L707) | `def recommend_with_evidence(payload, sessions_dir, target, phase, limit, engine)` |
| `ReconPlan` | class | [`cli/recon_plan.py:119`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/recon_plan.py#L119) | `class ReconPlan` |
| `ReconPlanConfig` | class | [`cli/recon_plan.py:62`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/recon_plan.py#L62) | `class ReconPlanConfig` |
| `ReconPlanItem` | class | [`cli/recon_plan.py:94`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/recon_plan.py#L94) | `class ReconPlanItem` |
| `_addon_items` | function | [`cli/recon_plan.py:330`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/recon_plan.py#L330) | `def _addon_items(addons, services, payload)` |
| `_command_items` | function | [`cli/recon_plan.py:367`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/recon_plan.py#L367) | `def _command_items(index, phase, history, limit)` |
| `_default_command_index_loader` | function | [`cli/recon_plan.py:494`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/recon_plan.py#L494) | `def _default_command_index_loader(path)` |
| `_payload_target` | function | [`cli/recon_plan.py:466`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/recon_plan.py#L466) | `def _payload_target(payload, config)` |
| `_read_tool_command` | function | [`cli/recon_plan.py:449`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/recon_plan.py#L449) | `def _read_tool_command(source_path)` |
| `_resolve_phase` | function | [`cli/recon_plan.py:474`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/recon_plan.py#L474) | `def _resolve_phase(payload, config)` |
| `_safe_filename_component` | function | [`cli/recon_plan.py:486`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/recon_plan.py#L486) | `def _safe_filename_component(value)` |
| `_service_for_trigger` | function | [`cli/recon_plan.py:414`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/recon_plan.py#L414) | `def _service_for_trigger(trigger, services)` |
| `_tool_command_preview` | function | [`cli/recon_plan.py:428`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/recon_plan.py#L428) | `def _tool_command_preview(tool, payload)` |
| `_tool_items` | function | [`cli/recon_plan.py:347`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/recon_plan.py#L347) | `def _tool_items(tools, services, payload)` |
| `build_recon_plan` | function | [`cli/recon_plan.py:144`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/recon_plan.py#L144) | `def build_recon_plan(target, engine, payload, config, command_index_loader, clock)` |
| `is_empty` | method | [`cli/recon_plan.py:139`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/recon_plan.py#L139) | `def is_empty(self)` |
| `render_markdown` | function | [`cli/recon_plan.py:207`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/recon_plan.py#L207) | `def render_markdown(plan)` |
| `render_rich` | function | [`cli/recon_plan.py:299`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/recon_plan.py#L299) | `def render_rich(plan, console)` |
| `write_plan` | function | [`cli/recon_plan.py:257`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/recon_plan.py#L257) | `def write_plan(plan, sessions_dir, config)` |
| `iter_command_sets` | function | [`cli/registry.py:41`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/registry.py#L41) | `def iter_command_sets(include_pending)` |
| `register_command_sets` | function | [`cli/registry.py:77`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/registry.py#L77) | `def register_command_sets(shell)` |
| `LastTask` | class | [`cli/retry_support.py:62`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/retry_support.py#L62) | `class LastTask` |
| `RetryChainReport` | class | [`cli/retry_support.py:164`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/retry_support.py#L164) | `class RetryChainReport` |
| `_chain_state_when_disabled` | function | [`cli/retry_support.py:268`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/retry_support.py#L268) | `def _chain_state_when_disabled(chain_name)` |
| `consent_to_elevate` | function | [`cli/retry_support.py:129`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/retry_support.py#L129) | `def consent_to_elevate(rest, confirmer)` |
| `known` | method | [`cli/retry_support.py:76`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/retry_support.py#L76) | `def known(self)` |
| `last_loop_task` | function | [`cli/retry_support.py:81`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/retry_support.py#L81) | `def last_loop_task()` |
| `looks_like_run_id` | function | [`cli/retry_support.py:45`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/retry_support.py#L45) | `def looks_like_run_id(token)` |
| `retry_chain` | function | [`cli/retry_support.py:204`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/retry_support.py#L204) | `def retry_chain(chain_or_run, shell, extra_vars, dry_run)` |
| `status_snapshot` | function | [`cli/retry_support.py:104`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/retry_support.py#L104) | `def status_snapshot(limit)` |
| `to_dict` | method | [`cli/retry_support.py:189`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/retry_support.py#L189) | `def to_dict(self)` |
| `ScopeDecision` | class | [`cli/scope_guard.py:125`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/scope_guard.py#L125) | `class ScopeDecision` |
| `ScopeGuard` | class | [`cli/scope_guard.py:271`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/scope_guard.py#L271) | `class ScopeGuard` |
| `ScopeMode` | class | [`cli/scope_guard.py:90`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/scope_guard.py#L90) | `class ScopeMode(StrEnum)` |
| `__init__` | method | [`cli/scope_guard.py:280`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/scope_guard.py#L280) | `def __init__(self, scope_entries, mode, is_offensive, deny_entries)` |
| `_hostname_match` | function | [`cli/scope_guard.py:209`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/scope_guard.py#L209) | `def _hostname_match(target, entry)` |
| `_parse_ip` | function | [`cli/scope_guard.py:195`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/scope_guard.py#L195) | `def _parse_ip(value)` |
| `_parse_network` | function | [`cli/scope_guard.py:202`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/scope_guard.py#L202) | `def _parse_network(value)` |
| `build_offensive_commands` | function | [`cli/scope_guard.py:147`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/scope_guard.py#L147) | `def build_offensive_commands(command_categories)` |
| `evaluate` | method | [`cli/scope_guard.py:304`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/scope_guard.py#L304) | `def evaluate(self, command, target)` |
| `from_value` | method | [`cli/scope_guard.py:105`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/scope_guard.py#L105) | `def from_value(cls, value)` |
| `normalize_scope` | function | [`cli/scope_guard.py:163`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/scope_guard.py#L163) | `def normalize_scope(entries)` |
| `target_in_deny` | function | [`cli/scope_guard.py:254`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/scope_guard.py#L254) | `def target_in_deny(target, entries)` |
| `target_in_scope` | function | [`cli/scope_guard.py:218`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/scope_guard.py#L218) | `def target_in_scope(target, entries)` |
| `SessionBriefConfig` | class | [`cli/session_brief.py:35`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/session_brief.py#L35) | `class SessionBriefConfig` |
| `_redirect_world_model_env` | function | [`cli/session_brief.py:55`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/session_brief.py#L55) | `def _redirect_world_model_env(payload)` |
| `_task_line` | function | [`cli/session_brief.py:94`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/session_brief.py#L94) | `def _task_line(rows)` |
| `_trigger_line` | function | [`cli/session_brief.py:115`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/session_brief.py#L115) | `def _trigger_line()` |
| `_verb_line` | function | [`cli/session_brief.py:104`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/session_brief.py#L104) | `def _verb_line()` |
| `_world_line` | function | [`cli/session_brief.py:68`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/session_brief.py#L68) | `def _world_line(payload)` |
| `brief_enabled` | function | [`cli/session_brief.py:47`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/session_brief.py#L47) | `def brief_enabled(payload)` |
| `build_session_brief` | function | [`cli/session_brief.py:127`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/session_brief.py#L127) | `def build_session_brief(payload, tasks)` |
| `fetch_task_rows` | function | [`cli/session_brief.py:84`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/session_brief.py#L84) | `def fetch_task_rows()` |
| `print_session_brief` | function | [`cli/session_brief.py:163`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/session_brief.py#L163) | `def print_session_brief(console, payload)` |
| `HudConfig` | class | [`cli/session_hud.py:25`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/session_hud.py#L25) | `class HudConfig` |
| `HudSnapshot` | class | [`cli/session_hud.py:50`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/session_hud.py#L50) | `class HudSnapshot` |
| `_engagement_facts` | function | [`cli/session_hud.py:135`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/session_hud.py#L135) | `def _engagement_facts()` |
| `build_snapshot` | function | [`cli/session_hud.py:155`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/session_hud.py#L155) | `def build_snapshot(params, config)` |
| `count_csv_rows` | function | [`cli/session_hud.py:83`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/session_hud.py#L83) | `def count_csv_rows(path)` |
| `count_lines_in_globs` | function | [`cli/session_hud.py:62`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/session_hud.py#L62) | `def count_lines_in_globs(root, patterns)` |
| `format_elapsed` | function | [`cli/session_hud.py:100`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/session_hud.py#L100) | `def format_elapsed(seconds)` |
| `phase_bar` | function | [`cli/session_hud.py:115`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/session_hud.py#L115) | `def phase_bar(phase, width)` |
| `render_snapshot` | function | [`cli/session_hud.py:180`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/session_hud.py#L180) | `def render_snapshot(snapshot, config)` |
| `SessionResumer` | class | [`cli/session_resumer.py:50`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/session_resumer.py#L50) | `class SessionResumer` |
| `SessionResumerConfig` | class | [`cli/session_resumer.py:40`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/session_resumer.py#L40) | `class SessionResumerConfig` |
| `SessionSummary` | class | [`cli/session_resumer.py:28`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/session_resumer.py#L28) | `class SessionSummary` |
| `__init__` | method | [`cli/session_resumer.py:57`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/session_resumer.py#L57) | `def __init__(self, config)` |
| `_discover_targets` | method | [`cli/session_resumer.py:61`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/session_resumer.py#L61) | `def _discover_targets(self)` |
| `render_startup_panel` | method | [`cli/session_resumer.py:130`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/session_resumer.py#L130) | `def render_startup_panel(self)` |
| `CategorySpec` | class | [`cli/sessions_browser.py:33`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/sessions_browser.py#L33) | `class CategorySpec` |
| `SessionEntry` | class | [`cli/sessions_browser.py:76`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/sessions_browser.py#L76) | `class SessionEntry` |
| `SessionPreview` | class | [`cli/sessions_browser.py:185`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/sessions_browser.py#L185) | `class SessionPreview` |
| `SessionsBrowserConfig` | class | [`cli/sessions_browser.py:49`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/sessions_browser.py#L49) | `class SessionsBrowserConfig` |
| `SessionsBrowserState` | class | [`cli/sessions_browser.py:225`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/sessions_browser.py#L225) | `class SessionsBrowserState` |
| `SessionsIndex` | class | [`cli/sessions_browser.py:85`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/sessions_browser.py#L85) | `class SessionsIndex` |
| `_SessionsBrowserApp` | class | [`cli/sessions_browser.py:325`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/sessions_browser.py#L325) | `class _SessionsBrowserApp(App)` |
| `__init__` | method | [`cli/sessions_browser.py:88`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/sessions_browser.py#L88) | `def __init__(self, config, root)` |
| `__init__` | method | [`cli/sessions_browser.py:188`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/sessions_browser.py#L188) | `def __init__(self, config, root)` |
| `__init__` | method | [`cli/sessions_browser.py:340`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/sessions_browser.py#L340) | `def __init__(self)` |
| `_build_app` | function | [`cli/sessions_browser.py:314`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/sessions_browser.py#L314) | `def _build_app(state, theme)` |
| `_build_entry` | method | [`cli/sessions_browser.py:160`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/sessions_browser.py#L160) | `def _build_entry(self, path, relative, category)` |
| `_collect_other` | method | [`cli/sessions_browser.py:142`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/sessions_browser.py#L142) | `def _collect_other(self, claimed)` |
| `_entries_for` | method | [`cli/sessions_browser.py:119`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/sessions_browser.py#L119) | `def _entries_for(self, patterns, spec)` |
| `_label` | method | [`cli/sessions_browser.py:172`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/sessions_browser.py#L172) | `def _label(self, relative)` |
| `_rebuild_tree` | method | [`cli/sessions_browser.py:376`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/sessions_browser.py#L376) | `def _rebuild_tree(self)` |
| `_relative` | method | [`cli/sessions_browser.py:178`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/sessions_browser.py#L178) | `def _relative(self, path)` |
| `_show_preview` | method | [`cli/sessions_browser.py:399`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/sessions_browser.py#L399) | `def _show_preview(self, relative)` |
| `action_close` | method | [`cli/sessions_browser.py:373`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/sessions_browser.py#L373) | `def action_close(self)` |
| `action_refresh` | method | [`cli/sessions_browser.py:370`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/sessions_browser.py#L370) | `def action_refresh(self)` |
| `build_state` | function | [`cli/sessions_browser.py:258`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/sessions_browser.py#L258) | `def build_state(payload, sessions_dir, config)` |
| `categories` | method | [`cli/sessions_browser.py:104`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/sessions_browser.py#L104) | `def categories(self)` |
| `category_label` | method | [`cli/sessions_browser.py:248`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/sessions_browser.py#L248) | `def category_label(self, identifier)` |
| `compose` | method | [`cli/sessions_browser.py:346`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/sessions_browser.py#L346) | `def compose(self)` |
| `grouped_entries` | method | [`cli/sessions_browser.py:233`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/sessions_browser.py#L233) | `def grouped_entries(self)` |
| `launch_browser` | function | [`cli/sessions_browser.py:281`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/sessions_browser.py#L281) | `def launch_browser(payload, state, runner)` |
| `on_input_changed` | method | [`cli/sessions_browser.py:359`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/sessions_browser.py#L359) | `def on_input_changed(self, event)` |
| `on_mount` | method | [`cli/sessions_browser.py:356`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/sessions_browser.py#L356) | `def on_mount(self)` |
| `on_tree_node_selected` | method | [`cli/sessions_browser.py:363`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/sessions_browser.py#L363) | `def on_tree_node_selected(self, event)` |
| `read` | method | [`cli/sessions_browser.py:193`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/sessions_browser.py#L193) | `def read(self, relative)` |
| `root` | method | [`cli/sessions_browser.py:100`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/sessions_browser.py#L100) | `def root(self)` |
| `format_payload` | function | [`cli/show.py:14`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/show.py#L14) | `def format_payload(params)` |
| `InstantEffect` | class | [`cli/splash.py:141`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/splash.py#L141) | `class InstantEffect` |
| `SplashConfig` | class | [`cli/splash.py:37`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/splash.py#L37) | `class SplashConfig` |
| `SplashEffect` | class | [`cli/splash.py:62`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/splash.py#L62) | `class SplashEffect(Protocol)` |
| `TypewriterEffect` | class | [`cli/splash.py:80`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/splash.py#L80) | `class TypewriterEffect` |
| `_redraw` | function | [`cli/splash.py:119`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/splash.py#L119) | `def _redraw(console, accumulated, caret, tokens)` |
| `render` | method | [`cli/splash.py:71`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/splash.py#L71) | `def render(self, console, lines, tokens, config)` |
| `render` | method | [`cli/splash.py:90`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/splash.py#L90) | `def render(self, console, lines, tokens, config)` |
| `render` | method | [`cli/splash.py:150`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/splash.py#L150) | `def render(self, console, lines, tokens, config)` |
| `render_splash` | function | [`cli/splash.py:166`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/splash.py#L166) | `def render_splash(console, lines, payload, config, effect_name)` |
| `CollabPresenceSource` | class | [`cli/status_bar.py:599`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/status_bar.py#L599) | `class CollabPresenceSource` |
| `CommandHintSuggestionSource` | class | [`cli/status_bar.py:425`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/status_bar.py#L425) | `class CommandHintSuggestionSource` |
| `FileSystemReader` | class | [`cli/status_bar.py:151`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/status_bar.py#L151) | `class FileSystemReader` |
| `GraphSuggestionSource` | class | [`cli/status_bar.py:517`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/status_bar.py#L517) | `class GraphSuggestionSource` |
| `IStatusSource` | class | [`cli/status_bar.py:143`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/status_bar.py#L143) | `class IStatusSource(Protocol)` |
| `PayloadTargetSource` | class | [`cli/status_bar.py:268`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/status_bar.py#L268) | `class PayloadTargetSource` |
| `SessionFindingSource` | class | [`cli/status_bar.py:321`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/status_bar.py#L321) | `class SessionFindingSource` |
| `StatusBarConfig` | class | [`cli/status_bar.py:41`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/status_bar.py#L41) | `class StatusBarConfig` |
| `StatusBarManager` | class | [`cli/status_bar.py:753`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/status_bar.py#L753) | `class StatusBarManager` |
| `StatusBarRenderer` | class | [`cli/status_bar.py:665`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/status_bar.py#L665) | `class StatusBarRenderer` |
| `StatusContext` | class | [`cli/status_bar.py:127`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/status_bar.py#L127) | `class StatusContext` |
| `WorldModelPhaseSource` | class | [`cli/status_bar.py:292`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/status_bar.py#L292) | `class WorldModelPhaseSource` |
| `__init__` | method | [`cli/status_bar.py:160`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/status_bar.py#L160) | `def __init__(self, config, root)` |
| `__init__` | method | [`cli/status_bar.py:271`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/status_bar.py#L271) | `def __init__(self, config, payload)` |
| `__init__` | method | [`cli/status_bar.py:295`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/status_bar.py#L295) | `def __init__(self, config, reader, payload)` |
| `__init__` | method | [`cli/status_bar.py:324`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/status_bar.py#L324) | `def __init__(self, config, reader)` |
| `__init__` | method | [`cli/status_bar.py:435`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/status_bar.py#L435) | `def __init__(self, config, reader, phase_provider, hint_provider)` |
| `__init__` | method | [`cli/status_bar.py:520`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/status_bar.py#L520) | `def __init__(self, config, reader, advisor_factory)` |
| `__init__` | method | [`cli/status_bar.py:610`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/status_bar.py#L610) | `def __init__(self, config, reader, clock)` |
| `__init__` | method | [`cli/status_bar.py:668`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/status_bar.py#L668) | `def __init__(self, config)` |
| `__init__` | method | [`cli/status_bar.py:761`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/status_bar.py#L761) | `def __init__(self, config, sources, renderer, payload)` |
| `_build_precmd_hook` | method | [`cli/status_bar.py:904`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/status_bar.py#L904) | `def _build_precmd_hook(self, shell, base_prompt, base_prompt_attribute, prompt_attribute)` |
| `_default_provider` | method | [`cli/status_bar.py:509`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/status_bar.py#L509) | `def _default_provider()` |
| `_extract_entries` | method | [`cli/status_bar.py:645`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/status_bar.py#L645) | `def _extract_entries(payload)` |
| `_extract_vuln_items` | method | [`cli/status_bar.py:405`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/status_bar.py#L405) | `def _extract_vuln_items(self, payload)` |
| `_fallback_for` | method | [`cli/status_bar.py:947`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/status_bar.py#L947) | `def _fallback_for(self, key)` |
| `_has_traversal` | method | [`cli/status_bar.py:261`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/status_bar.py#L261) | `def _has_traversal(value)` |
| `_hook` | function | [`cli/status_bar.py:924`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/status_bar.py#L924) | `def _hook(data)` |
| `_is_active` | method | [`cli/status_bar.py:655`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/status_bar.py#L655) | `def _is_active(entry, threshold)` |
| `_is_within_root` | method | [`cli/status_bar.py:253`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/status_bar.py#L253) | `def _is_within_root(self, candidate)` |
| `_last_line` | method | [`cli/status_bar.py:380`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/status_bar.py#L380) | `def _last_line(self, path)` |
| `_latest_command` | method | [`cli/status_bar.py:485`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/status_bar.py#L485) | `def _latest_command(self)` |
| `_latest_credential` | method | [`cli/status_bar.py:337`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/status_bar.py#L337) | `def _latest_credential(self)` |
| `_latest_note` | method | [`cli/status_bar.py:362`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/status_bar.py#L362) | `def _latest_note(self)` |
| `_latest_vuln` | method | [`cli/status_bar.py:349`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/status_bar.py#L349) | `def _latest_vuln(self)` |
| `_operator_presence_enabled` | function | [`cli/status_bar.py:957`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/status_bar.py#L957) | `def _operator_presence_enabled(payload, config)` |
| `_recent_commands` | method | [`cli/status_bar.py:560`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/status_bar.py#L560) | `def _recent_commands(self)` |
| `_resolve_theme_colors` | method | [`cli/status_bar.py:832`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/status_bar.py#L832) | `def _resolve_theme_colors(self)` |
| `_safe_collect` | method | [`cli/status_bar.py:938`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/status_bar.py#L938) | `def _safe_collect(self, key)` |
| `_safe_path` | method | [`cli/status_bar.py:247`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/status_bar.py#L247) | `def _safe_path(self, relative)` |
| `_sanitise` | method | [`cli/status_bar.py:733`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/status_bar.py#L733) | `def _sanitise(self, value, max_chars)` |
| `_suggestion_label` | method | [`cli/status_bar.py:588`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/status_bar.py#L588) | `def _suggestion_label(entry)` |
| `_summarise_credential` | method | [`cli/status_bar.py:395`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/status_bar.py#L395) | `def _summarise_credential(self, filename, line)` |
| `build_default_manager` | function | [`cli/status_bar.py:978`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/status_bar.py#L978) | `def build_default_manager(payload, sessions_dir, advisor_factory, config)` |
| `collect` | method | [`cli/status_bar.py:146`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/status_bar.py#L146) | `def collect(self)` |
| `collect` | method | [`cli/status_bar.py:283`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/status_bar.py#L283) | `def collect(self)` |
| `collect` | method | [`cli/status_bar.py:306`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/status_bar.py#L306) | `def collect(self)` |
| `collect` | method | [`cli/status_bar.py:329`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/status_bar.py#L329) | `def collect(self)` |
| `collect` | method | [`cli/status_bar.py:460`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/status_bar.py#L460) | `def collect(self)` |
| `collect` | method | [`cli/status_bar.py:539`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/status_bar.py#L539) | `def collect(self)` |
| `collect` | method | [`cli/status_bar.py:631`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/status_bar.py#L631) | `def collect(self)` |
| `collect_context` | method | [`cli/status_bar.py:807`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/status_bar.py#L807) | `def collect_context(self)` |
| `enabled` | method | [`cli/status_bar.py:792`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/status_bar.py#L792) | `def enabled(self)` |
| `from_payload` | method | [`cli/status_bar.py:99`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/status_bar.py#L99) | `def from_payload(cls, payload)` |
| `glob_latest` | method | [`cli/status_bar.py:222`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/status_bar.py#L222) | `def glob_latest(self, pattern)` |
| `install` | method | [`cli/status_bar.py:866`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/status_bar.py#L866) | `def install(self, shell, base_prompt_attribute, prompt_attribute)` |
| `read_json` | method | [`cli/status_bar.py:204`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/status_bar.py#L204) | `def read_json(self, relative)` |
| `read_text` | method | [`cli/status_bar.py:183`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/status_bar.py#L183) | `def read_text(self, relative)` |
| `render_plain` | method | [`cli/status_bar.py:673`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/status_bar.py#L673) | `def render_plain(self, ctx)` |
| `render_plain_line` | method | [`cli/status_bar.py:842`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/status_bar.py#L842) | `def render_plain_line(self, ctx)` |
| `render_prompt` | method | [`cli/status_bar.py:696`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/status_bar.py#L696) | `def render_prompt(self, ctx, base_prompt, color_open, color_close, readline_safe)` |
| `render_prompt` | method | [`cli/status_bar.py:820`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/status_bar.py#L820) | `def render_prompt(self, base_prompt, readline_safe)` |
| `root` | method | [`cli/status_bar.py:179`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/status_bar.py#L179) | `def root(self)` |
| `set_enabled` | method | [`cli/status_bar.py:856`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/status_bar.py#L856) | `def set_enabled(self, enabled)` |
| `active_tokens` | function | [`cli/style.py:68`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/style.py#L68) | `def active_tokens(payload)` |
| `paint` | function | [`cli/style.py:84`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/style.py#L84) | `def paint(text, token, payload)` |
| `render_prompt` | function | [`cli/style.py:98`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/style.py#L98) | `def render_prompt(console, segments, payload)` |
| `style` | function | [`cli/style.py:49`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/style.py#L49) | `def style(token, theme)` |
| `SurfaceEdge` | class | [`cli/surface_graph.py:113`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/surface_graph.py#L113) | `class SurfaceEdge` |
| `SurfaceGraph` | class | [`cli/surface_graph.py:126`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/surface_graph.py#L126) | `class SurfaceGraph` |
| `SurfaceGraphBuilder` | class | [`cli/surface_graph.py:196`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/surface_graph.py#L196) | `class SurfaceGraphBuilder` |
| `SurfaceGraphConfig` | class | [`cli/surface_graph.py:174`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/surface_graph.py#L174) | `class SurfaceGraphConfig` |
| `SurfaceNode` | class | [`cli/surface_graph.py:87`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/surface_graph.py#L87) | `class SurfaceNode` |
| `__init__` | method | [`cli/surface_graph.py:199`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/surface_graph.py#L199) | `def __init__(self, config)` |
| `_build_c2_node` | method | [`cli/surface_graph.py:341`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/surface_graph.py#L341) | `def _build_c2_node(self, local_ips, payload)` |
| `_client_label` | method | [`cli/surface_graph.py:622`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/surface_graph.py#L622) | `def _client_label(client_id, meta)` |
| `_discover_local_ips` | method | [`cli/surface_graph.py:359`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/surface_graph.py#L359) | `def _discover_local_ips(self)` |
| `_fallback_local_ips` | method | [`cli/surface_graph.py:380`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/surface_graph.py#L380) | `def _fallback_local_ips()` |
| `_is_ipv4` | method | [`cli/surface_graph.py:616`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/surface_graph.py#L616) | `def _is_ipv4(value)` |
| `_kind_order` | method | [`cli/surface_graph.py:331`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/surface_graph.py#L331) | `def _kind_order(kind)` |
| `_load_payload` | method | [`cli/surface_graph.py:386`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/surface_graph.py#L386) | `def _load_payload(self)` |
| `_parse_implant_row` | method | [`cli/surface_graph.py:559`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/surface_graph.py#L559) | `def _parse_implant_row(self, row)` |
| `_parse_port_scan` | method | [`cli/surface_graph.py:580`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/surface_graph.py#L580) | `def _parse_port_scan(self, raw)` |
| `_read_hostsdiscovery` | method | [`cli/surface_graph.py:414`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/surface_graph.py#L414) | `def _read_hostsdiscovery(self, local_ips)` |
| `_read_implants` | method | [`cli/surface_graph.py:525`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/surface_graph.py#L525) | `def _read_implants(self)` |
| `_read_last_implant_row` | method | [`cli/surface_graph.py:542`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/surface_graph.py#L542) | `def _read_last_implant_row(self, path)` |
| `_read_os_hint` | method | [`cli/surface_graph.py:399`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/surface_graph.py#L399) | `def _read_os_hint(self)` |
| `_read_scan_csv` | method | [`cli/surface_graph.py:442`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/surface_graph.py#L442) | `def _read_scan_csv(self, local_ips)` |
| `_read_scan_discovery` | method | [`cli/surface_graph.py:436`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/surface_graph.py#L436) | `def _read_scan_discovery(self, local_ips)` |
| `_read_scan_nmap` | method | [`cli/surface_graph.py:467`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/surface_graph.py#L467) | `def _read_scan_nmap(self, local_ips)` |
| `_slug_host` | function | [`cli/surface_graph.py:75`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/surface_graph.py#L75) | `def _slug_host(ip)` |
| `_slug_port` | function | [`cli/surface_graph.py:80`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/surface_graph.py#L80) | `def _slug_port(host_id, port, protocol)` |
| `build` | method | [`cli/surface_graph.py:202`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/surface_graph.py#L202) | `def build(self)` |
| `build_surface_graph` | function | [`cli/surface_graph.py:633`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/surface_graph.py#L633) | `def build_surface_graph(sessions_dir, payload_path)` |
| `children_of` | method | [`cli/surface_graph.py:153`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/surface_graph.py#L153) | `def children_of(self, node_id)` |
| `get` | method | [`cli/surface_graph.py:165`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/surface_graph.py#L165) | `def get(self, node_id)` |
| `iter_descendants` | function | [`cli/surface_graph.py:650`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/surface_graph.py#L650) | `def iter_descendants(graph, root_id)` |
| `stats` | method | [`cli/surface_graph.py:146`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/surface_graph.py#L146) | `def stats(self)` |
| `to_dict` | method | [`cli/surface_graph.py:102`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/surface_graph.py#L102) | `def to_dict(self)` |
| `to_dict` | method | [`cli/surface_graph.py:120`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/surface_graph.py#L120) | `def to_dict(self)` |
| `to_dict` | method | [`cli/surface_graph.py:135`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/surface_graph.py#L135) | `def to_dict(self)` |
| `SurfaceExplorer` | class | [`cli/surface_tui.py:130`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/surface_tui.py#L130) | `class SurfaceExplorer(App)` |
| `TextualNotInstalled` | class | [`cli/surface_tui.py:61`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/surface_tui.py#L61) | `class TextualNotInstalled(RuntimeError)` |
| `__init__` | method | [`cli/surface_tui.py:148`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/surface_tui.py#L148) | `def __init__(self, sessions_dir, payload_path)` |
| `_add_children` | method | [`cli/surface_tui.py:205`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/surface_tui.py#L205) | `def _add_children(self, parent_node, graph, parent_id)` |
| `_attach_children` | function | [`cli/surface_tui.py:223`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/surface_tui.py#L223) | `def _attach_children(parent, graph, parent_id, seen)` |
| `_build_rich_tree` | function | [`cli/surface_tui.py:214`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/surface_tui.py#L214) | `def _build_rich_tree(graph)` |
| `_reload_graph` | method | [`cli/surface_tui.py:185`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/surface_tui.py#L185) | `def _reload_graph(self)` |
| `_render_node_detail` | function | [`cli/surface_tui.py:260`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/surface_tui.py#L260) | `def _render_node_detail(data)` |
| `_stats_table` | function | [`cli/surface_tui.py:241`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/surface_tui.py#L241) | `def _stats_table(graph)` |
| `_styled_label` | function | [`cli/surface_tui.py:232`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/surface_tui.py#L232) | `def _styled_label(node)` |
| `action_collapse_all` | method | [`cli/surface_tui.py:172`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/surface_tui.py#L172) | `def action_collapse_all(self)` |
| `action_expand_all` | method | [`cli/surface_tui.py:168`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/surface_tui.py#L168) | `def action_expand_all(self)` |
| `action_refresh` | method | [`cli/surface_tui.py:164`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/surface_tui.py#L164) | `def action_refresh(self)` |
| `compose` | method | [`cli/surface_tui.py:154`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/surface_tui.py#L154) | `def compose(self)` |
| `launch_tui` | function | [`cli/surface_tui.py:112`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/surface_tui.py#L112) | `def launch_tui(sessions_dir, payload_path)` |
| `on_mount` | method | [`cli/surface_tui.py:161`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/surface_tui.py#L161) | `def on_mount(self)` |
| `on_tree_node_selected` | method | [`cli/surface_tui.py:176`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/surface_tui.py#L176) | `def on_tree_node_selected(self, event)` |
| `render_json` | function | [`cli/surface_tui.py:92`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/surface_tui.py#L92) | `def render_json(graph, sessions_dir, payload_path)` |
| `render_static` | function | [`cli/surface_tui.py:65`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/surface_tui.py#L65) | `def render_static(graph, sessions_dir, payload_path, console)` |
| `Theme` | class | [`cli/themes.py:31`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/themes.py#L31) | `class Theme` |
| `get_theme` | function | [`cli/themes.py:222`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/themes.py#L222) | `def get_theme(name)` |
| `theme_from_payload` | function | [`cli/themes.py:238`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/themes.py#L238) | `def theme_from_payload(payload)` |
| `TimelineColumn` | class | [`cli/timeline_browser.py:33`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/timeline_browser.py#L33) | `class TimelineColumn` |
| `TimelineConfig` | class | [`cli/timeline_browser.py:43`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/timeline_browser.py#L43) | `class TimelineConfig` |
| `TimelineEntry` | class | [`cli/timeline_browser.py:65`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/timeline_browser.py#L65) | `class TimelineEntry` |
| `TimelineReader` | class | [`cli/timeline_browser.py:72`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/timeline_browser.py#L72) | `class TimelineReader` |
| `TimelineState` | class | [`cli/timeline_browser.py:122`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/timeline_browser.py#L122) | `class TimelineState` |
| `_TimelineBrowserApp` | class | [`cli/timeline_browser.py:213`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/timeline_browser.py#L213) | `class _TimelineBrowserApp(App)` |
| `__init__` | method | [`cli/timeline_browser.py:75`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/timeline_browser.py#L75) | `def __init__(self, config, root)` |
| `__init__` | method | [`cli/timeline_browser.py:228`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/timeline_browser.py#L228) | `def __init__(self)` |
| `_build_app` | function | [`cli/timeline_browser.py:202`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/timeline_browser.py#L202) | `def _build_app(state, theme)` |
| `_coerce_row` | method | [`cli/timeline_browser.py:103`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/timeline_browser.py#L103) | `def _coerce_row(self, row)` |
| `_rebuild_rows` | method | [`cli/timeline_browser.py:266`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/timeline_browser.py#L266) | `def _rebuild_rows(self)` |
| `_refresh_detail` | method | [`cli/timeline_browser.py:278`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/timeline_browser.py#L278) | `def _refresh_detail(self, row_index)` |
| `action_close` | method | [`cli/timeline_browser.py:263`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/timeline_browser.py#L263) | `def action_close(self)` |
| `action_refresh` | method | [`cli/timeline_browser.py:259`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/timeline_browser.py#L259) | `def action_refresh(self)` |
| `build_state` | function | [`cli/timeline_browser.py:157`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/timeline_browser.py#L157) | `def build_state(payload, sessions_dir, config)` |
| `column_value` | method | [`cli/timeline_browser.py:148`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/timeline_browser.py#L148) | `def column_value(self, entry, column)` |
| `compose` | method | [`cli/timeline_browser.py:234`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/timeline_browser.py#L234) | `def compose(self)` |
| `entries` | method | [`cli/timeline_browser.py:134`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/timeline_browser.py#L134) | `def entries(self)` |
| `launch_scrubber` | function | [`cli/timeline_browser.py:169`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/timeline_browser.py#L169) | `def launch_scrubber(payload, state, runner)` |
| `on_data_table_row_highlighted` | method | [`cli/timeline_browser.py:253`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/timeline_browser.py#L253) | `def on_data_table_row_highlighted(self, event)` |
| `on_input_changed` | method | [`cli/timeline_browser.py:249`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/timeline_browser.py#L249) | `def on_input_changed(self, event)` |
| `on_mount` | method | [`cli/timeline_browser.py:242`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/timeline_browser.py#L242) | `def on_mount(self)` |
| `read` | method | [`cli/timeline_browser.py:85`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/timeline_browser.py#L85) | `def read(self)` |
| `reload` | method | [`cli/timeline_browser.py:130`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/timeline_browser.py#L130) | `def reload(self)` |
| `root` | method | [`cli/timeline_browser.py:81`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/timeline_browser.py#L81) | `def root(self)` |
| `TipsConfig` | class | [`cli/tips_engine.py:137`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/tips_engine.py#L137) | `class TipsConfig` |
| `TipsEngine` | class | [`cli/tips_engine.py:186`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/tips_engine.py#L186) | `class TipsEngine` |
| `__init__` | method | [`cli/tips_engine.py:194`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/tips_engine.py#L194) | `def __init__(self, config, autosuggest_engine)` |
| `_award_elo` | method | [`cli/tips_engine.py:808`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/tips_engine.py#L808) | `def _award_elo(self, cmd, first_time, new_phase, phase)` |
| `_check_badges` | method | [`cli/tips_engine.py:840`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/tips_engine.py#L840) | `def _check_badges(self, cmd, first_time)` |
| `_check_karma_up` | method | [`cli/tips_engine.py:819`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/tips_engine.py#L819) | `def _check_karma_up(self)` |
| `_collect_killchain_progress` | method | [`cli/tips_engine.py:575`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/tips_engine.py#L575) | `def _collect_killchain_progress(self, current_phase)` |
| `_commands_in_exploration_phase` | method | [`cli/tips_engine.py:707`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/tips_engine.py#L707) | `def _commands_in_exploration_phase(self, phase)` |
| `_compute_command_hints` | method | [`cli/tips_engine.py:616`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/tips_engine.py#L616) | `def _compute_command_hints(self, cmd, phase)` |
| `_compute_evidence_hints` | method | [`cli/tips_engine.py:529`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/tips_engine.py#L529) | `def _compute_evidence_hints(self, cmd, phase)` |
| `_ensure_state_and_index` | method | [`cli/tips_engine.py:928`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/tips_engine.py#L928) | `def _ensure_state_and_index(self)` |
| `_fire_vri_reward` | method | [`cli/tips_engine.py:879`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/tips_engine.py#L879) | `def _fire_vri_reward(self, ctx)` |
| `_flush_suggestions_panel` | method | [`cli/tips_engine.py:311`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/tips_engine.py#L311) | `def _flush_suggestions_panel(self)` |
| `_get_hints_level` | method | [`cli/tips_engine.py:344`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/tips_engine.py#L344) | `def _get_hints_level(self)` |
| `_get_karma_name` | method | [`cli/tips_engine.py:1047`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/tips_engine.py#L1047) | `def _get_karma_name(elo)` |
| `_get_rec_engine` | method | [`cli/tips_engine.py:505`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/tips_engine.py#L505) | `def _get_rec_engine(self)` |
| `_is_recordable_command` | method | [`cli/tips_engine.py:989`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/tips_engine.py#L989) | `def _is_recordable_command(self, cmd)` |
| `_load_command_index` | method | [`cli/tips_engine.py:979`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/tips_engine.py#L979) | `def _load_command_index(self)` |
| `_load_payload` | method | [`cli/tips_engine.py:492`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/tips_engine.py#L492) | `def _load_payload(self)` |
| `_load_state` | method | [`cli/tips_engine.py:934`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/tips_engine.py#L934) | `def _load_state(self)` |
| `_maybe_auto_show_killchain` | method | [`cli/tips_engine.py:272`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/tips_engine.py#L272) | `def _maybe_auto_show_killchain(self, phase)` |
| `_maybe_show_full_killchain` | method | [`cli/tips_engine.py:605`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/tips_engine.py#L605) | `def _maybe_show_full_killchain(self, cmd)` |
| `_next_threshold` | method | [`cli/tips_engine.py:1053`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/tips_engine.py#L1053) | `def _next_threshold(self, current)` |
| `_noop` | function | [`cli/tips_engine.py:132`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/tips_engine.py#L132) | `def _noop()` |
| `_phase_for_cmd` | method | [`cli/tips_engine.py:1030`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/tips_engine.py#L1030) | `def _phase_for_cmd(self, cmd)` |
| `_pick_weighted` | method | [`cli/tips_engine.py:909`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/tips_engine.py#L909) | `def _pick_weighted(rewards, weights)` |
| `_print_badge` | method | [`cli/tips_engine.py:869`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/tips_engine.py#L869) | `def _print_badge(self, name, description)` |
| `_print_separator` | method | [`cli/tips_engine.py:836`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/tips_engine.py#L836) | `def _print_separator(self, width)` |
| `_read_os_id_from_session` | method | [`cli/tips_engine.py:388`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/tips_engine.py#L388) | `def _read_os_id_from_session(self)` |
| `_read_recent_commands_for_autosuggest` | method | [`cli/tips_engine.py:1012`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/tips_engine.py#L1012) | `def _read_recent_commands_for_autosuggest(self, limit)` |
| `_read_run_commands` | method | [`cli/tips_engine.py:1007`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/tips_engine.py#L1007) | `def _read_run_commands(self)` |
| `_read_world_model_phase` | method | [`cli/tips_engine.py:378`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/tips_engine.py#L378) | `def _read_world_model_phase(self)` |
| `_refresh_autosuggest` | method | [`cli/tips_engine.py:726`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/tips_engine.py#L726) | `def _refresh_autosuggest(self, cmd, phase)` |
| `_render_arsenal_tip` | function | [`cli/tips_engine.py:1182`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/tips_engine.py#L1182) | `def _render_arsenal_tip(ctx, state, config)` |
| `_render_autosuggest_hint` | method | [`cli/tips_engine.py:750`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/tips_engine.py#L750) | `def _render_autosuggest_hint(self, engine)` |
| `_render_contextual_tip` | method | [`cli/tips_engine.py:633`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/tips_engine.py#L633) | `def _render_contextual_tip(self, cmd, phase)` |
| `_render_exploration` | function | [`cli/tips_engine.py:1126`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/tips_engine.py#L1126) | `def _render_exploration(ctx, state, config)` |
| `_render_hidden_feature` | function | [`cli/tips_engine.py:1162`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/tips_engine.py#L1162) | `def _render_hidden_feature(ctx, state, config)` |
| `_render_kill_chain_hints` | method | [`cli/tips_engine.py:475`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/tips_engine.py#L475) | `def _render_kill_chain_hints(self, cmd, phase)` |
| `_render_phase_badge` | function | [`cli/tips_engine.py:1144`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/tips_engine.py#L1144) | `def _render_phase_badge(ctx, state, config)` |
| `_render_streak` | function | [`cli/tips_engine.py:1105`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/tips_engine.py#L1105) | `def _render_streak(ctx, state, config)` |
| `_resolve_phase` | method | [`cli/tips_engine.py:355`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/tips_engine.py#L355) | `def _resolve_phase(self, cmd, fallback)` |
| `_resolve_theme` | method | [`cli/tips_engine.py:300`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/tips_engine.py#L300) | `def _resolve_theme(self)` |
| `_run_curiosity_reveal` | method | [`cli/tips_engine.py:683`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/tips_engine.py#L683) | `def _run_curiosity_reveal(self, cmd, phase)` |
| `_safe_tip_trigger` | method | [`cli/tips_engine.py:672`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/tips_engine.py#L672) | `def _safe_tip_trigger(tip, ctx)` |
| `_sanitize_seen` | method | [`cli/tips_engine.py:993`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/tips_engine.py#L993) | `def _sanitize_seen(self, names, known)` |
| `_save_state` | method | [`cli/tips_engine.py:954`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/tips_engine.py#L954) | `def _save_state(self)` |
| `_summary_for_exploration_cmd` | method | [`cli/tips_engine.py:713`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/tips_engine.py#L713) | `def _summary_for_exploration_cmd(self, cmd)` |
| `_sync_user_elo` | method | [`cli/tips_engine.py:1057`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/tips_engine.py#L1057) | `def _sync_user_elo(self, delta)` |
| `_truncate` | method | [`cli/tips_engine.py:1041`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/tips_engine.py#L1041) | `def _truncate(value, max_len)` |
| `_update_engagement_state` | method | [`cli/tips_engine.py:767`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/tips_engine.py#L767) | `def _update_engagement_state(self, cmd, phase)` |
| `build_default_tips_config` | function | [`cli/tips_engine.py:1242`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/tips_engine.py#L1242) | `def build_default_tips_config()` |
| `enabled` | method | [`cli/tips_engine.py:221`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/tips_engine.py#L221) | `def enabled(self)` |
| `get_state_snapshot` | method | [`cli/tips_engine.py:440`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/tips_engine.py#L440) | `def get_state_snapshot(self)` |
| `heal_commands_seen` | method | [`cli/tips_engine.py:460`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/tips_engine.py#L460) | `def heal_commands_seen(self, known)` |
| `render` | method | [`cli/tips_engine.py:229`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/tips_engine.py#L229) | `def render(self, cmd, phase)` |
| `render_session_start` | method | [`cli/tips_engine.py:408`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/tips_engine.py#L408) | `def render_session_start(self, phase, os_id)` |
| `reset_session` | method | [`cli/tips_engine.py:455`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/tips_engine.py#L455) | `def reset_session(self)` |
| `set_enabled` | method | [`cli/tips_engine.py:225`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/tips_engine.py#L225) | `def set_enabled(self, value)` |
| `ToastBus` | class | [`cli/toast_bus.py:750`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/toast_bus.py#L750) | `class ToastBus` |
| `ToastConfig` | class | [`cli/toast_bus.py:44`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/toast_bus.py#L44) | `class ToastConfig` |
| `ToastEvent` | class | [`cli/toast_bus.py:112`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/toast_bus.py#L112) | `class ToastEvent` |
| `ToastFormatter` | class | [`cli/toast_bus.py:563`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/toast_bus.py#L563) | `class ToastFormatter` |
| `ToastReader` | class | [`cli/toast_bus.py:205`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/toast_bus.py#L205) | `class ToastReader` |
| `ToastState` | class | [`cli/toast_bus.py:123`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/toast_bus.py#L123) | `class ToastState` |
| `ToastrConfig` | class | [`cli/toast_bus.py:433`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/toast_bus.py#L433) | `class ToastrConfig` |
| `__init__` | method | [`cli/toast_bus.py:131`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/toast_bus.py#L131) | `def __init__(self, config, root)` |
| `__init__` | method | [`cli/toast_bus.py:208`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/toast_bus.py#L208) | `def __init__(self, config, root)` |
| `__init__` | method | [`cli/toast_bus.py:566`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/toast_bus.py#L566) | `def __init__(self, config, theme)` |
| `__init__` | method | [`cli/toast_bus.py:757`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/toast_bus.py#L757) | `def __init__(self, config, state, reader, formatter, console)` |
| `_budget` | function | [`cli/toast_bus.py:928`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/toast_bus.py#L928) | `def _budget(payload, config)` |
| `_build_event` | method | [`cli/toast_bus.py:298`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/toast_bus.py#L298) | `def _build_event(self, line, source, offset)` |
| `_coerce_str` | method | [`cli/toast_bus.py:325`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/toast_bus.py#L325) | `def _coerce_str(value)` |
| `_console_width` | method | [`cli/toast_bus.py:731`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/toast_bus.py#L731) | `def _console_width(self)` |
| `_ensure_loaded` | method | [`cli/toast_bus.py:184`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/toast_bus.py#L184) | `def _ensure_loaded(self)` |
| `_erase_lines` | method | [`cli/toast_bus.py:871`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/toast_bus.py#L871) | `def _erase_lines(stream, rows)` |
| `_is_dumb_stream` | function | [`cli/toast_bus.py:900`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/toast_bus.py#L900) | `def _is_dumb_stream(stream)` |
| `_is_truthy` | function | [`cli/toast_bus.py:886`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/toast_bus.py#L886) | `def _is_truthy(value, config, default)` |
| `_parse` | method | [`cli/toast_bus.py:283`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/toast_bus.py#L283) | `def _parse(self, text, source, base_offset)` |
| `_role_for` | method | [`cli/toast_bus.py:738`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/toast_bus.py#L738) | `def _role_for(self, severity)` |
| `_schedule_erase` | method | [`cli/toast_bus.py:855`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/toast_bus.py#L855) | `def _schedule_erase(self, delay)` |
| `_summary` | method | [`cli/toast_bus.py:333`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/toast_bus.py#L333) | `def _summary(record)` |
| `_truncate` | method | [`cli/toast_bus.py:744`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/toast_bus.py#L744) | `def _truncate(self, value)` |
| `build_default_bus` | function | [`cli/toast_bus.py:943`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/toast_bus.py#L943) | `def build_default_bus(payload, sessions_dir, console)` |
| `build_toast_renderable` | function | [`cli/toast_bus.py:1131`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/toast_bus.py#L1131) | `def build_toast_renderable(events, payload, width, config)` |
| `collect` | method | [`cli/toast_bus.py:772`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/toast_bus.py#L772) | `def collect(self)` |
| `digest_line` | method | [`cli/toast_bus.py:669`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/toast_bus.py#L669) | `def digest_line(dropped)` |
| `duration_for` | method | [`cli/toast_bus.py:644`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/toast_bus.py#L644) | `def duration_for(self, event)` |
| `emit_toast` | function | [`cli/toast_bus.py:1042`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/toast_bus.py#L1042) | `def emit_toast(message, severity, event_type, sessions_dir, config)` |
| `ephemeral_enabled` | function | [`cli/toast_bus.py:996`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/toast_bus.py#L996) | `def ephemeral_enabled(payload, config)` |
| `flush` | method | [`cli/toast_bus.py:166`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/toast_bus.py#L166) | `def flush(self)` |
| `format` | method | [`cli/toast_bus.py:571`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/toast_bus.py#L571) | `def format(self, event)` |
| `format_ephemeral` | method | [`cli/toast_bus.py:616`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/toast_bus.py#L616) | `def format_ephemeral(self, event)` |
| `format_many` | method | [`cli/toast_bus.py:677`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/toast_bus.py#L677) | `def format_many(self, events, width)` |
| `format_prominent` | method | [`cli/toast_bus.py:594`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/toast_bus.py#L594) | `def format_prominent(self, event)` |
| `get` | method | [`cli/toast_bus.py:150`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/toast_bus.py#L150) | `def get(self, name)` |
| `is_prominent` | method | [`cli/toast_bus.py:584`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/toast_bus.py#L584) | `def is_prominent(self, event)` |
| `mark_all_seen` | method | [`cli/toast_bus.py:814`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/toast_bus.py#L814) | `def mark_all_seen(self)` |
| `path` | method | [`cli/toast_bus.py:146`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/toast_bus.py#L146) | `def path(self)` |
| `read_recent_toasts` | function | [`cli/toast_bus.py:1087`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/toast_bus.py#L1087) | `def read_recent_toasts(sessions_dir, limit, config)` |
| `read_unseen` | method | [`cli/toast_bus.py:223`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/toast_bus.py#L223) | `def read_unseen(self, name, start_offset)` |
| `render` | method | [`cli/toast_bus.py:785`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/toast_bus.py#L785) | `def render(self, enabled)` |
| `render_ephemeral` | method | [`cli/toast_bus.py:822`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/toast_bus.py#L822) | `def render_ephemeral(self, enabled, duration)` |
| `render_ephemeral_toasts` | function | [`cli/toast_bus.py:1012`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/toast_bus.py#L1012) | `def render_ephemeral_toasts(payload, sessions_dir, console, duration, bus_factory)` |
| `render_toasts` | function | [`cli/toast_bus.py:972`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/toast_bus.py#L972) | `def render_toasts(payload, sessions_dir, console, bus_factory)` |
| `reset` | method | [`cli/toast_bus.py:161`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/toast_bus.py#L161) | `def reset(self)` |
| `resolve_sources` | method | [`cli/toast_bus.py:255`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/toast_bus.py#L255) | `def resolve_sources(self, names)` |
| `rich_toastr_panel` | function | [`cli/toast_bus.py:456`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/toast_bus.py#L456) | `def rich_toastr_panel(message, severity, terminal_width, config)` |
| `root` | method | [`cli/toast_bus.py:219`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/toast_bus.py#L219) | `def root(self)` |
| `sentinel_toast_panel` | function | [`cli/toast_bus.py:528`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/toast_bus.py#L528) | `def sentinel_toast_panel(file_name, relevant_info, commands, details, severity)` |
| `set` | method | [`cli/toast_bus.py:155`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/toast_bus.py#L155) | `def set(self, name, offset)` |
| `shell_hint_bypass` | function | [`cli/toast_bus.py:509`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/toast_bus.py#L509) | `def shell_hint_bypass(console, message, severity)` |
| `toastr_severity_style` | function | [`cli/toast_bus.py:449`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/toast_bus.py#L449) | `def toastr_severity_style(severity)` |
| `toasts_enabled` | function | [`cli/toast_bus.py:920`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/toast_bus.py#L920) | `def toasts_enabled(payload, config)` |
| `ConfirmModal` | class | [`cli/tui_forms.py:247`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/tui_forms.py#L247) | `class ConfirmModal` |
| `FormModal` | class | [`cli/tui_forms.py:63`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/tui_forms.py#L63) | `class FormModal` |
| `SearchSelectModal` | class | [`cli/tui_forms.py:112`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/tui_forms.py#L112) | `class SearchSelectModal` |
| `TextEditorModal` | class | [`cli/tui_forms.py:284`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/tui_forms.py#L284) | `class TextEditorModal` |
| `__init__` | method | [`cli/tui_forms.py:68`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/tui_forms.py#L68) | `def __init__(self, title, fields, defaults, save_label)` |
| `__init__` | method | [`cli/tui_forms.py:122`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/tui_forms.py#L122) | `def __init__(self, title, options, placeholder, allow_custom)` |
| `__init__` | method | [`cli/tui_forms.py:256`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/tui_forms.py#L256) | `def __init__(self, title, body)` |
| `__init__` | method | [`cli/tui_forms.py:298`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/tui_forms.py#L298) | `def __init__(self, title, text, validator, language, save_label)` |
| `_accept` | method | [`cli/tui_forms.py:191`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/tui_forms.py#L191) | `def _accept(self)` |
| `_current_text` | method | [`cli/tui_forms.py:323`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/tui_forms.py#L323) | `def _current_text(self)` |
| `_hint` | method | [`cli/tui_forms.py:172`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/tui_forms.py#L172) | `def _hint(self, text)` |
| `_render_options` | method | [`cli/tui_forms.py:155`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/tui_forms.py#L155) | `def _render_options(self, query)` |
| `_save` | method | [`cli/tui_forms.py:327`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/tui_forms.py#L327) | `def _save(self)` |
| `_selected_value` | method | [`cli/tui_forms.py:179`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/tui_forms.py#L179) | `def _selected_value(self)` |
| `_values` | method | [`cli/tui_forms.py:95`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/tui_forms.py#L95) | `def _values(self)` |
| `action_answer` | method | [`cli/tui_forms.py:272`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/tui_forms.py#L272) | `def action_answer(self, answer)` |
| `compose` | method | [`cli/tui_forms.py:82`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/tui_forms.py#L82) | `def compose(self)` |
| `compose` | method | [`cli/tui_forms.py:136`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/tui_forms.py#L136) | `def compose(self)` |
| `compose` | method | [`cli/tui_forms.py:262`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/tui_forms.py#L262) | `def compose(self)` |
| `compose` | method | [`cli/tui_forms.py:314`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/tui_forms.py#L314) | `def compose(self)` |
| `filter_candidates` | function | [`cli/tui_forms.py:27`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/tui_forms.py#L27) | `def filter_candidates(query, options, limit)` |
| `on_button_pressed` | method | [`cli/tui_forms.py:102`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/tui_forms.py#L102) | `def on_button_pressed(self, event)` |
| `on_button_pressed` | method | [`cli/tui_forms.py:239`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/tui_forms.py#L239) | `def on_button_pressed(self, event)` |
| `on_button_pressed` | method | [`cli/tui_forms.py:276`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/tui_forms.py#L276) | `def on_button_pressed(self, event)` |
| `on_button_pressed` | method | [`cli/tui_forms.py:338`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/tui_forms.py#L338) | `def on_button_pressed(self, event)` |
| `on_input_changed` | method | [`cli/tui_forms.py:201`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/tui_forms.py#L201) | `def on_input_changed(self, event)` |
| `on_input_submitted` | method | [`cli/tui_forms.py:107`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/tui_forms.py#L107) | `def on_input_submitted(self, event)` |
| `on_input_submitted` | method | [`cli/tui_forms.py:206`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/tui_forms.py#L206) | `def on_input_submitted(self, event)` |
| `on_key` | method | [`cli/tui_forms.py:220`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/tui_forms.py#L220) | `def on_key(self, event)` |
| `on_mount` | method | [`cli/tui_forms.py:147`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/tui_forms.py#L147) | `def on_mount(self)` |
| `on_option_list_option_selected` | method | [`cli/tui_forms.py:211`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/tui_forms.py#L211) | `def on_option_list_option_selected(self, event)` |
| `_cycle` | function | [`cli/tui_theme.py:65`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/tui_theme.py#L65) | `def _cycle(payload, direction)` |
| `_format_listing` | function | [`cli/tui_theme.py:45`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/tui_theme.py#L45) | `def _format_listing(current)` |
| `_set_theme` | function | [`cli/tui_theme.py:30`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/tui_theme.py#L30) | `def _set_theme(payload, name)` |
| `run` | function | [`cli/tui_theme.py:87`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/tui_theme.py#L87) | `def run(args, payload, save)` |
| `TutorialConfig` | class | [`cli/tutorial.py:76`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/tutorial.py#L76) | `class TutorialConfig` |
| `is_done` | function | [`cli/tutorial.py:83`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/tutorial.py#L83) | `def is_done(config)` |
| `mark_done` | function | [`cli/tutorial.py:89`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/tutorial.py#L89) | `def mark_done(config)` |
| `render_header` | function | [`cli/tutorial.py:96`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/tutorial.py#L96) | `def render_header()` |
| `render_phase_table` | function | [`cli/tutorial.py:113`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/tutorial.py#L113) | `def render_phase_table()` |
| `run` | function | [`cli/tutorial.py:185`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/tutorial.py#L185) | `def run(params, command_runner)` |
| `run_step` | function | [`cli/tutorial.py:128`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/tutorial.py#L128) | `def run_step(index, command, description, why, params, command_runner)` |
| `BinarySpec` | class | [`cli/wizard.py:90`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/wizard.py#L90) | `class BinarySpec` |
| `BinaryStatus` | class | [`cli/wizard.py:141`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/wizard.py#L141) | `class BinaryStatus` |
| `ReadinessItem` | class | [`cli/wizard.py:150`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/wizard.py#L150) | `class ReadinessItem` |
| `WizardResult` | class | [`cli/wizard.py:160`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/wizard.py#L160) | `class WizardResult` |
| `_ask_device` | function | [`cli/wizard.py:537`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/wizard.py#L537) | `def _ask_device(current)` |
| `_ask_domain` | function | [`cli/wizard.py:515`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/wizard.py#L515) | `def _ask_domain(current)` |
| `_ask_lhost` | function | [`cli/wizard.py:484`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/wizard.py#L484) | `def _ask_lhost(current)` |
| `_ask_llm` | function | [`cli/wizard.py:621`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/wizard.py#L621) | `def _ask_llm(params)` |
| `_ask_marketplace_config` | function | [`cli/wizard.py:852`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/wizard.py#L852) | `def _ask_marketplace_config()` |
| `_ask_operator_login` | function | [`cli/wizard.py:724`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/wizard.py#L724) | `def _ask_operator_login(params)` |
| `_ask_os_id` | function | [`cli/wizard.py:563`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/cli/wizard.py#L563) | `def _ask_os_id(current)` |

Next: [SYMBOLS_p7.md](Agent-SYMBOLS_p7)
