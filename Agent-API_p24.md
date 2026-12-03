# API (page 24 of 29)
Previous: [API_p23.md](Agent-API_p23)

## skills/lazyown_policy.py
Depends on: [`cli/commands/enum.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/commands/enum.py), [`modules/detection_oracle.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/detection_oracle.py), [`modules/logging_config.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/logging_config.py)
Imported by: [`modules/lazy_loop.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_loop.py), [`modules/unified_dashboard.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/unified_dashboard.py), [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/autonomous_daemon.py), [`skills/lazyown_mcp.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_mcp.py), [`skills/lazyown_parquet_db.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_parquet_db.py), [`skills/swan_agent.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/swan_agent.py), [`tests/test_engage_orchestrator.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_engage_orchestrator.py), [`tests/test_moe_rl_swan.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_moe_rl_swan.py), [`tests/test_scope_bound_auto_gate.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_scope_bound_auto_gate.py)
- `Config.default` (method) [`skills/lazyown_policy.py:82`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_policy.py#L82) `def default(cls)` -- Construct configuration anchored to this file's repository root.
- `Config.ollama_url` (method) [`skills/lazyown_policy.py:123`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_policy.py#L123) `def ollama_url(self)` -- Full URL for the Ollama generate endpoint.
- `infer_category` (function) [`skills/lazyown_policy.py:267`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_policy.py#L267) `def infer_category(command, args)` -- Return the ActionCategory best matching the command and its arguments.
- `ClassificationResult.unknown` (method) [`skills/lazyown_policy.py:317`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_policy.py#L317) `def unknown(cls, tier)` -- Produce a result indicating the tier could not classify.
- `EpisodeRecord.to_dict` (method) [`skills/lazyown_policy.py:357`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_policy.py#L357) `def to_dict(self)` -- Serialise to a plain dict suitable for JSON encoding.
- `EpisodeRecord.from_dict` (method) [`skills/lazyown_policy.py:362`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_policy.py#L362) `def from_dict(cls, d)` -- Deserialise from a dict produced by to_dict.
- `IOutputClassifier.classify` (method) [`skills/lazyown_policy.py:376`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_policy.py#L376) `def classify(self, command, args, output, exit_code)` -- Classify the outcome of one command execution.
- `ExitCodeClassifier.classify` (method) [`skills/lazyown_policy.py:401`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_policy.py#L401) `def classify(self, command, args, output, exit_code)` -- Return a low-confidence result based solely on the exit code.
- `HeuristicClassifier.classify` (method) [`skills/lazyown_policy.py:444`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_policy.py#L444) `def classify(self, command, args, output, exit_code)` -- Scan output for known success or failure signatures.
- `_OllamaClassifierBase.__init__` (method) [`skills/lazyown_policy.py:496`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_policy.py#L496) `def __init__(self, cfg, model, tier_name)`
- `_OllamaClassifierBase.classify` (method) [`skills/lazyown_policy.py:570`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_policy.py#L570) `def classify(self, command, args, output, exit_code)` -- Send the command context to Ollama and parse the JSON reply.
- `OllamaSmallClassifier.__init__` (method) [`skills/lazyown_policy.py:591`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_policy.py#L591) `def __init__(self, cfg)`
- `OllamaLargeClassifier.__init__` (method) [`skills/lazyown_policy.py:601`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_policy.py#L601) `def __init__(self, cfg)`
- `UserInteractiveClassifier.classify` (method) [`skills/lazyown_policy.py:616`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_policy.py#L616) `def classify(self, command, args, output, exit_code)` -- Prompt the operator and return their authoritative verdict.
- `CascadeClassifier.__init__` (method) [`skills/lazyown_policy.py:666`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_policy.py#L666) `def __init__(self, cfg, interactive)`
- `CascadeClassifier.classify` (method) [`skills/lazyown_policy.py:677`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_policy.py#L677) `def classify(self, command, args, output, exit_code)` -- Return the first sufficiently confident result, or the best available.
- `DetectionRiskAssessor.__init__` (method) [`skills/lazyown_policy.py:715`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_policy.py#L715) `def __init__(self)`
- `DetectionRiskAssessor.assess_probability` (method) [`skills/lazyown_policy.py:733`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_policy.py#L733) `def assess_probability(self, command, args, category)` -- Return detection probability in [0.0, 1.0].
- `DetectionRiskAssessor.is_high_risk` (method) [`skills/lazyown_policy.py:746`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_policy.py#L746) `def is_high_risk(self, command, args, category)` -- Return True when detection probability meets or exceeds the threshold.
- `RewardCalculator.__init__` (method) [`skills/lazyown_policy.py:773`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_policy.py#L773) `def __init__(self, cfg, risk_assessor)`
- `RewardCalculator.calculate` (method) [`skills/lazyown_policy.py:783`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_policy.py#L783) `def calculate(self, category, outcome)` -- Return the reward integer for the given (category, outcome) pair.
- `RewardCalculator.calculate_with_detection` (method) [`skills/lazyown_policy.py:798`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_policy.py#L798) `def calculate_with_detection(self, category, outcome, command, args)` -- Return (reward, detection_probability) for the given execution.
- `CSVSessionReader.__init__` (method) [`skills/lazyown_policy.py:850`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_policy.py#L850) `def __init__(self, cfg)`
- `CSVSessionReader.read` (method) [`skills/lazyown_policy.py:855`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_policy.py#L855) `def read(self)` -- Parse the CSV and return all classifiable rows as StepRecord instances.
- `IEpisodeStore.append_step` (method) [`skills/lazyown_policy.py:903`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_policy.py#L903) `def append_step(self, step)` -- Add a step to the episode for its target, creating the episode if needed.
- `IEpisodeStore.load_all` (method) [`skills/lazyown_policy.py:907`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_policy.py#L907) `def load_all(self)` -- Load every stored episode.
- `IEpisodeStore.get_episode` (method) [`skills/lazyown_policy.py:911`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_policy.py#L911) `def get_episode(self, target)` -- Return the episode for the given target, or None.
- `JSONLEpisodeStore.__init__` (method) [`skills/lazyown_policy.py:923`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_policy.py#L923) `def __init__(self, cfg)`
- `JSONLEpisodeStore.append_step` (method) [`skills/lazyown_policy.py:927`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_policy.py#L927) `def append_step(self, step)` -- Upsert the step into its target's episode and persist.
- `JSONLEpisodeStore.load_all` (method) [`skills/lazyown_policy.py:947`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_policy.py#L947) `def load_all(self)` -- Deserialise all episodes from the .jsonl file.
- `JSONLEpisodeStore.get_episode` (method) [`skills/lazyown_policy.py:963`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_policy.py#L963) `def get_episode(self, target)` -- Return the episode for target, or None if not found.
- `TransitionTable.__init__` (method) [`skills/lazyown_policy.py:987`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_policy.py#L987) `def __init__(self, cfg)`
- `TransitionTable.record` (method) [`skills/lazyown_policy.py:993`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_policy.py#L993) `def record(self, from_state, to_category, outcome)` -- Increment the counter for the given transition and persist.
- `TransitionTable.query` (method) [`skills/lazyown_policy.py:1003`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_policy.py#L1003) `def query(self, from_state)` -- Return (next_category, success_rate, total_count) tuples for the given from_state, filtered by min_transition_count...
- `PolicyEngine.__init__` (method) [`skills/lazyown_policy.py:1107`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_policy.py#L1107) `def __init__(self, cfg, transitions)`
- `PolicyEngine.recommend` (method) [`skills/lazyown_policy.py:1111`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_policy.py#L1111) `def recommend(self, recent_steps)` -- Return up to top_k dicts with keys: category, reason, confidence, source.
- `SessionClassificationPipeline.__init__` (method) [`skills/lazyown_policy.py:1202`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_policy.py#L1202) `def __init__(self, cfg, interactive)`
- `SessionClassificationPipeline.process` (method) [`skills/lazyown_policy.py:1210`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_policy.py#L1210) `def process(self, target, command, args, output, exit_code, timestamp)` -- Classify, reward, store, and return a StepRecord for the given execution.
- `PolicyAdvisor.__init__` (method) [`skills/lazyown_policy.py:1267`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_policy.py#L1267) `def __init__(self, cfg)`
- `PolicyAdvisor.advise` (method) [`skills/lazyown_policy.py:1272`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_policy.py#L1272) `def advise(self, target)` -- Return the policy engine's recommendations for the given target.
- `PolicyAdvisor.episode_summary` (method) [`skills/lazyown_policy.py:1277`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_policy.py#L1277) `def episode_summary(self, target)` -- Return a high-level summary dict for the target's episode.
- `LazyOwnPolicyIntegration.__init__` (method) [`skills/lazyown_policy.py:1302`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_policy.py#L1302) `def __init__(self, cfg)`
- `LazyOwnPolicyIntegration.on_command_complete` (method) [`skills/lazyown_policy.py:1307`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_policy.py#L1307) `def on_command_complete(self, target, command, args, output, exit_code)` -- Classify a completed command and record it in the episode store.
- `LazyOwnPolicyIntegration.get_recommendations` (method) [`skills/lazyown_policy.py:1318`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_policy.py#L1318) `def get_recommendations(self, target)` -- Return ranked next-action recommendations for the target.
- `ApprovalOutcome.is_approved` (method) [`skills/lazyown_policy.py:1365`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_policy.py#L1365) `def is_approved(self)` -- True when the gate authorised execution.
- `ApprovalOutcome.is_denied` (method) [`skills/lazyown_policy.py:1370`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_policy.py#L1370) `def is_denied(self)` -- True when the gate denied execution.
- `IApprovalSink.announce` (method) [`skills/lazyown_policy.py:1384`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_policy.py#L1384) `def announce(self, request)` -- Publish the request so operators can see and resolve it.
- `IApprovalSink.resolution_for` (method) [`skills/lazyown_policy.py:1388`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_policy.py#L1388) `def resolution_for(self, approval_id)` -- Return the latest resolution for the request or None if pending.
- `FileApprovalSink.__init__` (method) [`skills/lazyown_policy.py:1400`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_policy.py#L1400) `def __init__(self, sessions_dir)`
- `FileApprovalSink.path` (method) [`skills/lazyown_policy.py:1405`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_policy.py#L1405) `def path(self)` -- Absolute path of the underlying JSONL file.
- `FileApprovalSink.announce` (method) [`skills/lazyown_policy.py:1409`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_policy.py#L1409) `def announce(self, request)`
- `FileApprovalSink.resolution_for` (method) [`skills/lazyown_policy.py:1426`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_policy.py#L1426) `def resolution_for(self, approval_id)`
- `BroadcastApprovalSink.__init__` (method) [`skills/lazyown_policy.py:1463`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_policy.py#L1463) `def __init__(self, narrator, file_sink)`
- `BroadcastApprovalSink.announce` (method) [`skills/lazyown_policy.py:1471`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_policy.py#L1471) `def announce(self, request)`
- `BroadcastApprovalSink.resolution_for` (method) [`skills/lazyown_policy.py:1499`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_policy.py#L1499) `def resolution_for(self, approval_id)`
- `StdinApprovalSink.__init__` (method) [`skills/lazyown_policy.py:1513`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_policy.py#L1513) `def __init__(self, stream)`
- `StdinApprovalSink.announce` (method) [`skills/lazyown_policy.py:1523`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_policy.py#L1523) `def announce(self, request)`
- `StdinApprovalSink.resolution_for` (method) [`skills/lazyown_policy.py:1552`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_policy.py#L1552) `def resolution_for(self, approval_id)`
- `CompositeApprovalSink.__init__` (method) [`skills/lazyown_policy.py:1564`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_policy.py#L1564) `def __init__(self, sinks)`
- `CompositeApprovalSink.announce` (method) [`skills/lazyown_policy.py:1569`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_policy.py#L1569) `def announce(self, request)`
- `CompositeApprovalSink.resolution_for` (method) [`skills/lazyown_policy.py:1576`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_policy.py#L1576) `def resolution_for(self, approval_id)`
- `ApprovalGate.__init__` (method) [`skills/lazyown_policy.py:1634`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_policy.py#L1634) `def __init__(self, sink, payload_path, poll_interval_s, poll_timeout_s, sleep_fn)`
- `ApprovalGate.request` (method) [`skills/lazyown_policy.py:1667`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_policy.py#L1667) `def request(self, target, phase, command, reason)` -- Return an ApprovalOutcome for the proposed execution.
- `ScopeBoundAutoGate.__init__` (method) [`skills/lazyown_policy.py:1850`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_policy.py#L1850) `def __init__(self, payload_path, in_scope_fn)`
- `ScopeBoundAutoGate.request` (method) [`skills/lazyown_policy.py:1866`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_policy.py#L1866) `def request(self, target, phase, command, reason)` -- Return an ApprovalOutcome without ever prompting a human.
- `HistoryBootstrapper.__init__` (method) [`skills/lazyown_policy.py:1928`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_policy.py#L1928) `def __init__(self, cfg)`
- `HistoryBootstrapper.run` (method) [`skills/lazyown_policy.py:1934`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_policy.py#L1934) `def run(self)` -- Process all CSV rows and return the total number of steps indexed.
- `main` (function) [`skills/lazyown_policy.py:2036`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_policy.py#L2036) `def main()` -- Parse CLI arguments and dispatch to the appropriate command handler.

## skills/lazyown_session.py
Depends on: [`skills/lazyown_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_context.py)
Imported by: [`skills/lazyown_mcp.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_mcp.py), [`skills/mcp_tools/session_resume.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/session_resume.py), [`skills/mcp_tools/subagent_run.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/subagent_run.py), [`skills/tests/test_harness_e2e.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/tests/test_harness_e2e.py)
- `SessionTranscript.__init__` (method) [`skills/lazyown_session.py:82`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_session.py#L82) `def __init__(self, sessions_dir, session_id)`
- `SessionTranscript.append` (method) [`skills/lazyown_session.py:106`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_session.py#L106) `def append(self, event_type, data)` -- Append a single event.
- `SessionTranscript.get_recent` (method) [`skills/lazyown_session.py:143`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_session.py#L143) `def get_recent(self, n)` -- Return the last n events.
- `SessionTranscript.get_all` (method) [`skills/lazyown_session.py:161`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_session.py#L161) `def get_all(self)`
- `SessionTranscript.count` (method) [`skills/lazyown_session.py:164`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_session.py#L164) `def count(self)`
- `SessionTranscript.maybe_auto_compact` (method) [`skills/lazyown_session.py:174`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_session.py#L174) `def maybe_auto_compact(self, threshold)` -- If event count since the last compact_boundary exceeds threshold, generate a template summary of those events and...
- `SessionTranscript.add_compact_boundary` (method) [`skills/lazyown_session.py:209`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_session.py#L209) `def add_compact_boundary(self, summary, preserved_uuids)` -- Mark a compaction point.
- `SessionTranscript.fork` (method) [`skills/lazyown_session.py:227`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_session.py#L227) `def fork(self, new_id)` -- Create a new transcript forked from this one.
- `SessionTranscript.status_text` (method) [`skills/lazyown_session.py:257`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_session.py#L257) `def status_text(self)`
- `get_transcript` (function) [`skills/lazyown_session.py:281`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_session.py#L281) `def get_transcript(sessions_dir, session_id)` -- Return the active transcript singleton.
- `reset_transcript` (function) [`skills/lazyown_session.py:294`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_session.py#L294) `def reset_transcript(sessions_dir, session_id)` -- Force a new transcript (e.g., after fork or session reset).

## skills/mcp_lazy.py
Imported by: [`skills/lazyown_mcp.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_mcp.py), [`tests/test_mcp_lazy.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_mcp_lazy.py)
- `ensure_optional` (function) [`skills/mcp_lazy.py:19`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_lazy.py#L19) `def ensure_optional(namespace, flag, loader)` -- Return the cached flag or run ``loader`` once to compute it.

## skills/mcp_tool_generator.py
- `load_command_index` (function) [`skills/mcp_tool_generator.py:29`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tool_generator.py#L29) `def load_command_index()`
- `extract_commands` (function) [`skills/mcp_tool_generator.py:34`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tool_generator.py#L34) `def extract_commands(index)` -- Return {command_name: summary} for all unique non-duplicate commands.
- `extract_existing_handlers` (function) [`skills/mcp_tool_generator.py:55`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tool_generator.py#L55) `def extract_existing_handlers()` -- Parse lazyown_mcp.py for all defined MCP tool names.
- `sanitize_description` (function) [`skills/mcp_tool_generator.py:72`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tool_generator.py#L72) `def sanitize_description(summary, max_len)` -- Truncate and clean a command summary for use as a tool description.
- `sanitize_docstring` (function) [`skills/mcp_tool_generator.py:85`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tool_generator.py#L85) `def sanitize_docstring(text)` -- Escape backslashes and quotes for triple-quoted docstrings.
- `generate_module` (function) [`skills/mcp_tool_generator.py:106`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tool_generator.py#L106) `def generate_module(commands, existing_handlers, limit)` -- Build the complete Python source for mcp_generated_tools.py.
- `verify_coverage` (function) [`skills/mcp_tool_generator.py:203`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tool_generator.py#L203) `def verify_coverage(commands, existing_handlers)` -- Compare indexed commands against existing MCP tool coverage.
- `main` (function) [`skills/mcp_tool_generator.py:220`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tool_generator.py#L220) `def main()`

## skills/mcp_tools/__init__.py
Depends on: [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
Imported by: [`skills/lazyown_mcp.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_mcp.py)
- `iter_tool_modules` (function) [`skills/mcp_tools/__init__.py:38`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/__init__.py#L38) `def iter_tool_modules()` -- Yield every discovered tool module exposing ``TOOL`` and ``handle``.
- `iter_schemas` (function) [`skills/mcp_tools/__init__.py:65`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/__init__.py#L65) `def iter_schemas()` -- Yield the ``types.Tool`` schema of every discovered tool module.
- `register_handlers` (function) [`skills/mcp_tools/__init__.py:71`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/__init__.py#L71) `def register_handlers(handlers, ctx)` -- Bind each discovered tool's handler into the shared dispatch table.

## skills/mcp_tools/aci_plan.py
Depends on: [`skills/aci_planner.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/aci_planner.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/aci_plan.py:63`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/aci_plan.py#L63) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_aci_plan MCP tool.

## skills/mcp_tools/aci_replan.py
Depends on: [`skills/aci_planner.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/aci_planner.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/aci_replan.py:33`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/aci_replan.py#L33) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_aci_replan MCP tool.

## skills/mcp_tools/aci_status.py
Depends on: [`skills/aci_planner.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/aci_planner.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/aci_status.py:26`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/aci_status.py#L26) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_aci_status MCP tool.

## skills/mcp_tools/ack_event.py
Depends on: [`modules/event_engine.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/event_engine.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/ack_event.py:28`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/ack_event.py#L28) `def handle(arguments, tool_name, ctx)` -- Acknowledge one event by id, reporting whether it was found.

## skills/mcp_tools/add_rule.py
Depends on: [`modules/event_engine.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/event_engine.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/add_rule.py:41`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/add_rule.py#L41) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_add_rule MCP tool.

## skills/mcp_tools/add_target.py
Depends on: [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/add_target.py:48`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/add_target.py#L48) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_add_target MCP tool.

## skills/mcp_tools/agent_result.py
Depends on: [`modules/mcp_agent_bridge.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/mcp_agent_bridge.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/agent_result.py:31`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/agent_result.py#L31) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_agent_result MCP tool.

## skills/mcp_tools/agent_status.py
Depends on: [`modules/mcp_agent_bridge.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/mcp_agent_bridge.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/agent_status.py:32`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/agent_status.py#L32) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_agent_status MCP tool.

## skills/mcp_tools/apt_chain.py
Depends on: [`modules/chain_registry.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/chain_registry.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/apt_chain.py:93`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/apt_chain.py#L93) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_apt_chain MCP tool.

## skills/mcp_tools/atomic_clean.py
Depends on: [`modules/atomic_exploit_bridge.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/atomic_exploit_bridge.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/atomic_clean.py:45`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/atomic_clean.py#L45) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_atomic_clean MCP tool.

## skills/mcp_tools/atomic_resolve.py
Depends on: [`modules/atomic_enricher.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/atomic_enricher.py), [`modules/atomic_resolver.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/atomic_resolver.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/atomic_resolve.py:49`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/atomic_resolve.py#L49) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_atomic_resolve MCP tool.

## skills/mcp_tools/atomic_search.py
Depends on: [`modules/atomic_enricher.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/atomic_enricher.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/atomic_search.py:74`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/atomic_search.py#L74) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_atomic_search MCP tool.

## skills/mcp_tools/atomic_shell.py
Depends on: [`modules/atomic_exploit_bridge.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/atomic_exploit_bridge.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/atomic_shell.py:34`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/atomic_shell.py#L34) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_atomic_shell MCP tool.

## skills/mcp_tools/auto_loop.py
Depends on: [`modules/lazy_runner.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazy_runner.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
Imported by: [`tests/test_mcp_auto_loop_wrapper.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/tests/test_mcp_auto_loop_wrapper.py)
- `handle` (function) [`skills/mcp_tools/auto_loop.py:128`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/auto_loop.py#L128) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_auto_loop MCP tool through the shared runner.

## skills/mcp_tools/auto_populate.py
Depends on: [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/auto_populate.py:39`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/auto_populate.py#L39) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_auto_populate MCP tool.

## skills/mcp_tools/auto_pwn.py
Depends on: [`modules/autonomous_exploit_engine.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/autonomous_exploit_engine.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/auto_pwn.py:47`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/auto_pwn.py#L47) `def handle(arguments, tool_name, ctx)` -- Run the full auto-pwn chain and return results with a summary.

## skills/mcp_tools/autonomous_events.py
Depends on: [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/autonomous_daemon.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/autonomous_events.py:28`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/autonomous_events.py#L28) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_autonomous_events MCP tool.

## skills/mcp_tools/autonomous_inject.py
Depends on: [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/autonomous_daemon.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/autonomous_inject.py:34`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/autonomous_inject.py#L34) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_autonomous_inject MCP tool.

## skills/mcp_tools/autonomous_replay.py
Depends on: [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/autonomous_replay.py:53`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/autonomous_replay.py#L53) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_autonomous_replay MCP tool.

## skills/mcp_tools/autonomous_start.py
Depends on: [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/autonomous_daemon.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/autonomous_start.py:40`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/autonomous_start.py#L40) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_autonomous_start MCP tool.

## skills/mcp_tools/autonomous_status.py
Depends on: [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/autonomous_daemon.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/autonomous_status.py:21`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/autonomous_status.py#L21) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_autonomous_status MCP tool.

## skills/mcp_tools/autonomous_stop.py
Depends on: [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/autonomous_daemon.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/autonomous_stop.py:18`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/autonomous_stop.py#L18) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_autonomous_stop MCP tool.

## skills/mcp_tools/bridge_suggest.py
Depends on: [`modules/lazyown_bridge.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazyown_bridge.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/bridge_suggest.py:104`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/bridge_suggest.py#L104) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_bridge_suggest MCP tool.

## skills/mcp_tools/c2_adversary.py
Depends on: [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/c2_adversary.py:32`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/c2_adversary.py#L32) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_c2_adversary MCP tool.

## skills/mcp_tools/c2_command.py
Depends on: [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/c2_command.py:37`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/c2_command.py#L37) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_c2_command MCP tool.

## skills/mcp_tools/c2_notes.py
Depends on: [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/c2_notes.py:38`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/c2_notes.py#L38) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_c2_notes MCP tool.

## skills/mcp_tools/c2_profile.py
Depends on: [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/c2_profile.py:39`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/c2_profile.py#L39) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_c2_profile MCP tool.

## skills/mcp_tools/c2_redop.py
Depends on: [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/c2_redop.py:32`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/c2_redop.py#L32) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_c2_redop MCP tool.

## skills/mcp_tools/c2_script.py
Depends on: [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/c2_script.py:32`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/c2_script.py#L32) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_c2_script MCP tool.

## skills/mcp_tools/c2_search_agent.py
Depends on: [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/c2_search_agent.py:32`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/c2_search_agent.py#L32) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_c2_search_agent MCP tool.

## skills/mcp_tools/c2_status.py
Depends on: [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/c2_status.py:20`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/c2_status.py#L20) `def handle(arguments, tool_name, ctx)` -- Query the C2 dashboard endpoint and return its JSON.

## skills/mcp_tools/c2_vuln_analysis.py
Depends on: [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/c2_vuln_analysis.py:32`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/c2_vuln_analysis.py#L32) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_c2_vuln_analysis MCP tool.

## skills/mcp_tools/campaign.py
Depends on: [`skills/lazyown_campaign.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_campaign.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/campaign.py:46`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/campaign.py#L46) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_campaign MCP tool.

## skills/mcp_tools/campaign_lessons.py
Depends on: [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/campaign_lessons.py:39`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/campaign_lessons.py#L39) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_campaign_lessons MCP tool.

## skills/mcp_tools/campaign_sitrep.py
Depends on: [`modules/killchain.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/killchain.py), [`skills/lazyown_mcp_helpers.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_mcp_helpers.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/campaign_sitrep.py:46`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/campaign_sitrep.py#L46) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_campaign_sitrep MCP tool.

## skills/mcp_tools/campaign_tasks.py
Depends on: [`modules/session_reader.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/session_reader.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/campaign_tasks.py:66`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/campaign_tasks.py#L66) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_campaign_tasks MCP tool.

## skills/mcp_tools/claudemd.py
Depends on: [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/claudemd.py:43`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/claudemd.py#L43) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_claudemd MCP tool.

## skills/mcp_tools/collab_publish.py
Depends on: [`modules/collab_bp.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/collab_bp.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/collab_publish.py:41`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/collab_publish.py#L41) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_collab_publish MCP tool.

## skills/mcp_tools/command_help.py
Depends on: [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/command_help.py:31`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/command_help.py#L31) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_command_help MCP tool.

## skills/mcp_tools/command_next.py
Depends on: [`cli/command_chain.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/command_chain.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/command_next.py:45`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/command_next.py#L45) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_command_next MCP tool.

## skills/mcp_tools/command_prev.py
Depends on: [`cli/command_chain.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/command_chain.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/command_prev.py:31`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/command_prev.py#L31) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_command_prev MCP tool.

## skills/mcp_tools/crack_facts.py
Depends on: [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/crack_facts.py:42`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/crack_facts.py#L42) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_crack_facts MCP tool.

## skills/mcp_tools/create_addon.py
Depends on: [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/create_addon.py:115`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/create_addon.py#L115) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_create_addon MCP tool.

## skills/mcp_tools/create_param.py
Depends on: [`core/param_registry.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/param_registry.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/create_param.py:47`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/create_param.py#L47) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_create_param MCP tool.

## skills/mcp_tools/create_tool.py
Depends on: [`skills/lazyown_facts.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_facts.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/create_tool.py:55`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/create_tool.py#L55) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_create_tool MCP tool.

## skills/mcp_tools/credentials.py
Depends on: [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/credentials.py:32`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/credentials.py#L32) `def handle(arguments, tool_name, ctx)` -- Collect, dedupe and format credentials from all session sources.

## skills/mcp_tools/cron_schedule.py
Depends on: [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/cron_schedule.py:55`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/cron_schedule.py#L55) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_cron_schedule MCP tool.

## skills/mcp_tools/cve_search.py
Depends on: [`modules/cve_matcher.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/cve_matcher.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/cve_search.py:42`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/cve_search.py#L42) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_cve_search MCP tool.

## skills/mcp_tools/daemon.py
Depends on: [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/daemon.py:34`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/daemon.py#L34) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_daemon MCP tool.

## skills/mcp_tools/daemon_approve.py
Depends on: [`skills/daemon_control.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/daemon_control.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/daemon_approve.py:37`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/daemon_approve.py#L37) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_daemon_approve MCP tool.

## skills/mcp_tools/daemon_focus.py
Depends on: [`skills/daemon_control.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/daemon_control.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/daemon_focus.py:33`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/daemon_focus.py#L33) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_daemon_focus MCP tool.

## skills/mcp_tools/daemon_mode.py
Depends on: [`skills/daemon_control.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/daemon_control.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/daemon_mode.py:33`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/daemon_mode.py#L33) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_daemon_mode MCP tool.

## skills/mcp_tools/daemon_pause.py
Depends on: [`skills/daemon_control.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/daemon_control.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/daemon_pause.py:21`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/daemon_pause.py#L21) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_daemon_pause MCP tool.

## skills/mcp_tools/daemon_resume.py
Depends on: [`skills/daemon_control.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/daemon_control.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/daemon_resume.py:20`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/daemon_resume.py#L20) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_daemon_resume MCP tool.

## skills/mcp_tools/daemon_status.py
Depends on: [`skills/daemon_control.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/daemon_control.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/daemon_status.py:22`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/daemon_status.py#L22) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_daemon_status MCP tool.

## skills/mcp_tools/daemon_veto.py
Depends on: [`skills/daemon_control.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/daemon_control.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/daemon_veto.py:37`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/daemon_veto.py#L37) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_daemon_veto MCP tool.

## skills/mcp_tools/dashboard_snapshot.py
Depends on: [`modules/dashboard_engine.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/dashboard_engine.py), [`modules/exploit_recommender.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/exploit_recommender.py), [`modules/world_model.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/world_model.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/dashboard_snapshot.py:28`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/dashboard_snapshot.py#L28) `def handle(arguments, tool_name, ctx)` -- Build and persist a dashboard snapshot, returning map and topology.

## skills/mcp_tools/db.py
Depends on: [`modules/db.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/db.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/db.py:62`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/db.py#L62) `def handle(arguments, tool_name, ctx)` -- Dispatch one SQLite campaign-database operation and return its result.

## skills/mcp_tools/delete_param.py
Depends on: [`core/param_registry.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/param_registry.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/delete_param.py:26`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/delete_param.py#L26) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_delete_param MCP tool.

## skills/mcp_tools/deploy_beacon.py
Depends on: [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/deploy_beacon.py:40`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/deploy_beacon.py#L40) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_deploy_beacon MCP tool.

## skills/mcp_tools/discover_capabilities.py
Depends on: [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/discover_capabilities.py:42`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/discover_capabilities.py#L42) `def handle(arguments, tool_name, ctx)` -- Handle the discover request.

## skills/mcp_tools/discover_commands.py
Depends on: [`modules/lazyown_bridge.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/lazyown_bridge.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/discover_commands.py:52`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/discover_commands.py#L52) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_discover_commands MCP tool.

## skills/mcp_tools/engage_approve.py
Depends on: [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/autonomous_daemon.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/engage_approve.py:40`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/engage_approve.py#L40) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_engage_approve MCP tool.

## skills/mcp_tools/engage_list_pending.py
Depends on: [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/autonomous_daemon.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/engage_list_pending.py:21`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/engage_list_pending.py#L21) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_engage_list_pending MCP tool.

## skills/mcp_tools/engage_status.py
Depends on: [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/autonomous_daemon.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/engage_status.py:31`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/engage_status.py#L31) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_engage_status MCP tool.

## skills/mcp_tools/engage_target.py
Depends on: [`skills/autonomous_daemon.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/autonomous_daemon.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/engage_target.py:57`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/engage_target.py#L57) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_engage_target MCP tool.

## skills/mcp_tools/eval_quality.py
Depends on: [`modules/llm_evaluator.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/llm_evaluator.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/eval_quality.py:38`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/eval_quality.py#L38) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_eval_quality MCP tool.

## skills/mcp_tools/evasion_generate.py
Depends on: [`modules/evasion_engine.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/evasion_engine.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/evasion_generate.py:36`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/evasion_generate.py#L36) `def handle(arguments, tool_name, ctx)` -- Generate an evasion profile for the requested OS family as JSON.

## skills/mcp_tools/evasion_rotate.py
Depends on: [`modules/evasion_engine.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/evasion_engine.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/evasion_rotate.py:27`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/evasion_rotate.py#L27) `def handle(arguments, tool_name, ctx)` -- Rotate the active evasion profile and return it as JSON.

## skills/mcp_tools/evidence_grep.py
Depends on: [`skills/lazyown_mcp_helpers.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_mcp_helpers.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/evidence_grep.py:47`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/evidence_grep.py#L47) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_evidence_grep MCP tool.

## skills/mcp_tools/execute_verb.py
Depends on: [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/execute_verb.py:41`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/execute_verb.py#L41) `def handle(arguments, tool_name, ctx)` -- Handle the execute request by delegating to the runtime dispatcher.

## skills/mcp_tools/exploit_chain.py
Depends on: [`modules/ai_exploit_chain.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/ai_exploit_chain.py), [`modules/autonomous_exploit_engine.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/autonomous_exploit_engine.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/exploit_chain.py:41`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/exploit_chain.py#L41) `def handle(arguments, tool_name, ctx)` -- Build and run an adaptive exploit chain, returning plan and results.

## skills/mcp_tools/exploit_recommend.py
Depends on: [`modules/exploit_recommender.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/exploit_recommender.py), [`modules/world_model.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/world_model.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/exploit_recommend.py:44`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/exploit_recommend.py#L44) `def handle(arguments, tool_name, ctx)` -- Rank exploit matches for discovered services and return them as JSON.

## skills/mcp_tools/exploitgym_list.py
Depends on: [`modules/exploitgym_gym.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/exploitgym_gym.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/exploitgym_list.py:39`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/exploitgym_list.py#L39) `def handle(arguments, tool_name, ctx)` -- List ExploitGym tasks, optionally filtered by domain.

## skills/mcp_tools/exploitgym_run.py
Depends on: [`modules/exploitgym_gym.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/exploitgym_gym.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/exploitgym_run.py:48`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/exploitgym_run.py#L48) `def handle(arguments, tool_name, ctx)` -- Run the agent against an ExploitGym task (containerised only).

## skills/mcp_tools/exploitgym_score.py
Depends on: [`modules/exploitgym_gym.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/exploitgym_gym.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/exploitgym_score.py:41`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/exploitgym_score.py#L41) `def handle(arguments, tool_name, ctx)` -- Award Red Team Gym ELO for an ExploitGym task outcome.

## skills/mcp_tools/exploitgym_status.py
Depends on: [`modules/exploitgym_gym.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/exploitgym_gym.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/exploitgym_status.py:26`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/exploitgym_status.py#L26) `def handle(arguments, tool_name, ctx)` -- Report ExploitGym harness readiness without installing anything.

## skills/mcp_tools/facts_show.py
Depends on: [`skills/lazyown_facts.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_facts.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/facts_show.py:39`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/facts_show.py#L39) `def handle(arguments, tool_name, ctx)` -- Return the fact-store summary for a target, optionally re-parsing first.

## skills/mcp_tools/fast_run.py
Depends on: [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/fast_run.py:49`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/fast_run.py#L49) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_fast_run MCP tool.

## skills/mcp_tools/generate_report.py
Depends on: [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/generate_report.py:32`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/generate_report.py#L32) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_generate_report MCP tool.

## skills/mcp_tools/get_beacons.py
Depends on: [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/get_beacons.py:20`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/get_beacons.py#L20) `def handle(arguments, tool_name, ctx)` -- Query the C2 for connected clients and return the JSON list.

## skills/mcp_tools/get_config.py
Depends on: [`sdk/__init__.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/sdk/__init__.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/get_config.py:27`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/get_config.py#L27) `def handle(arguments, tool_name, ctx)` -- Return the full `[`payload.json`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/payload.json)` as pretty-printed JSON text.

## skills/mcp_tools/get_llm_budget.py
Depends on: [`core/llm_budget.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/core/llm_budget.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/get_llm_budget.py:26`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/get_llm_budget.py#L26) `def handle(arguments, tool_name, ctx)` -- Return the LLM budget status, or an unavailable marker on failure.

## skills/mcp_tools/graph_neighbors.py
Depends on: [`cli/graph_advisor.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/graph_advisor.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/graph_neighbors.py:33`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/graph_neighbors.py#L33) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_graph_neighbors MCP tool.

## skills/mcp_tools/graph_search.py
Depends on: [`cli/graph_advisor.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/graph_advisor.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/graph_search.py:36`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/graph_search.py#L36) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_graph_search MCP tool.

## skills/mcp_tools/graph_suggest_next.py
Depends on: [`cli/graph_advisor.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/graph_advisor.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/graph_suggest_next.py:35`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/graph_suggest_next.py#L35) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_graph_suggest_next MCP tool.

## skills/mcp_tools/graph_summary.py
Depends on: [`cli/graph_advisor.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/cli/graph_advisor.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/graph_summary.py:25`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/graph_summary.py#L25) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_graph_summary MCP tool.

## skills/mcp_tools/groq_agent.py
Depends on: [`skills/lazyown_groq_agents.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/lazyown_groq_agents.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/groq_agent.py:70`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/groq_agent.py#L70) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_groq_agent MCP tool.

## skills/mcp_tools/harness_status.py
Depends on: [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/harness_status.py:23`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/harness_status.py#L23) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_harness_status MCP tool.

## skills/mcp_tools/heartbeat_status.py
Depends on: [`modules/event_engine.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/modules/event_engine.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/heartbeat_status.py:20`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/heartbeat_status.py#L20) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_heartbeat_status MCP tool.

## skills/mcp_tools/hive_collect.py
Depends on: [`skills/hive_mind.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/hive_mind.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/hive_collect.py:28`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/hive_collect.py#L28) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_hive_collect MCP tool.

## skills/mcp_tools/hive_forget.py
Depends on: [`skills/hive_mind.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/hive_mind.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/hive_forget.py:25`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/hive_forget.py#L25) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_hive_forget MCP tool.

## skills/mcp_tools/hive_plan.py
Depends on: [`skills/hive_mind.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/hive_mind.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/hive_plan.py:28`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/hive_plan.py#L28) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_hive_plan MCP tool.

## skills/mcp_tools/hive_recall.py
Depends on: [`skills/hive_mind.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/hive_mind.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/hive_recall.py:29`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/hive_recall.py#L29) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_hive_recall MCP tool.

## skills/mcp_tools/hive_recover.py
Depends on: [`skills/hive_mind.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/hive_mind.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/hive_recover.py:31`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/hive_recover.py#L31) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_hive_recover MCP tool.

## skills/mcp_tools/hive_result.py
Depends on: [`skills/hive_mind.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/hive_mind.py), [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/_context.py)
- `handle` (function) [`skills/mcp_tools/hive_result.py:22`](https://github.com/grisuno/LazyOwn/blob/7ce3e55ad293a430a9762812df0a94a3e38ace04/skills/mcp_tools/hive_result.py#L22) `def handle(arguments, tool_name, ctx)` -- Handle the lazyown_hive_result MCP tool.


Next: [API_p25.md](Agent-API_p25)
