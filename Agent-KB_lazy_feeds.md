# Subsystem: lazy_feeds

## modules/lazy_feeds/__init__.py
- Doc: LazyFeeds: public vulnerability intelligence as YAML-declared feeds.
- Layer: utility
- Language: py
- Depends on: [`modules/lazy_feeds/spec.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_feeds/spec.py), [`modules/lazy_feeds/sync.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_feeds/sync.py)
- Imported by: [`cli/commands/feeds.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/cli/commands/feeds.py), [`modules/lazy_feeds/__main__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_feeds/__main__.py), [`modules/lazy_feeds/http.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_feeds/http.py), [`modules/lazy_feeds/intel.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_feeds/intel.py), [`modules/lazy_feeds/stock.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_feeds/stock.py), [`modules/lazy_feeds/sync.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_feeds/sync.py), [`modules/selection/feed.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/selection/feed.py), [`tests/test_lazy_feeds_intel.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_lazy_feeds_intel.py), [`tests/test_lazy_feeds_parsers.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_lazy_feeds_parsers.py), [`tests/test_lazy_feeds_spec.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_lazy_feeds_spec.py), [`tests/test_lazy_feeds_stock.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_lazy_feeds_stock.py), [`tests/test_lazy_feeds_sync.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_lazy_feeds_sync.py), [`tests/test_selection_feed.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_selection_feed.py)

## modules/lazy_feeds/__main__.py
- Doc: ``python3 -m modules.lazy_feeds``: the shell-free sync entry point.
- Layer: utility
- Language: py
- Symbols:
  - `main` (function, line 17) `def main(argv)`
  - `load_feeds` (function, line 61) `def load_feeds()`
- Depends on: [`modules/lazy_feeds/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_feeds/__init__.py)

## modules/lazy_feeds/http.py
- Doc: Bounded, cached HTTP downloads for the feed engine.
- Layer: presentation
- Language: py
- Symbols:
  - `FetchResult` (class, line 42) `class FetchResult`
  - `network_enabled` (function, line 67) `def network_enabled()`
  - `_default_open` (function, line 72) `def _default_open(request, timeout)`
  - `_read_cached` (function, line 80) `def _read_cached(path)`
  - `_header` (function, line 88) `def _header(response, name)`
  - `_download` (function, line 97) `def _download(url, max_bytes, headers)`
  - `fetch` (function, line 148) `def fetch(url)`
  - `ok` (method, line 62) `def ok(self)`
  - `_run` (function, line 111) `def _run()`
- Depends on: [`core/atomic_store.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/atomic_store.py), [`core/deadline.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/deadline.py), [`core/urls.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/urls.py), [`modules/lazy_feeds/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_feeds/__init__.py)

## modules/lazy_feeds/intel.py
- Doc: CVE intelligence fusion over the synced feeds.
- Layer: utility
- Language: py
- Symbols:
  - `_stamp` (function, line 32) `def _stamp(name)`
  - `_cached` (function, line 41) `def _cached(key, stamp, builder)`
  - `_by_cve` (function, line 53) `def _by_cve(name)`
  - `_scalar` (function, line 67) `def _scalar(name, field)`
  - `_nvd` (function, line 81) `def _nvd()`
  - `_mitre` (function, line 86) `def _mitre()`
  - `_attack` (function, line 104) `def _attack()`
  - `_stock_ids_for` (function, line 127) `def _stock_ids_for(cve)`
  - `_heat` (function, line 137) `def _heat(cve, kev, epss, exploit, cvss)`
  - `cve_intel` (function, line 147) `def cve_intel(cve_id)`
  - `explain` (function, line 210) `def explain(cwe_id)`
  - `technique` (function, line 250) `def technique(technique_id)`
  - `lab` (function, line 281) `def lab(cve_id)`
  - `_cpe_range` (function, line 303) `def _cpe_range(rng)`
  - `_osv_ranges` (function, line 322) `def _osv_ranges(affected)`
  - `_signals` (function, line 340) `def _signals(cve)`
  - `versions` (function, line 366) `def versions(product, version)`
  - `build` (function, line 56) `def build()`
  - `build` (function, line 70) `def build()`
  - `build` (function, line 89) `def build()`
  - `build` (function, line 107) `def build()`
  - `add` (function, line 389) `def add(cve, source)`
- Depends on: [`core/cve_ids.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/cve_ids.py), [`modules/lazy_feeds/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_feeds/__init__.py), [`modules/lazy_feeds/playbook.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_feeds/playbook.py), [`modules/lazy_heat.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_heat.py)

## modules/lazy_feeds/playbook.py
- Doc: Class playbook: map CVE evidence to the next LazyOwn commands.
- Layer: utility
- Language: py
- Symbols:
  - `ClassHint` (class, line 33) `class ClassHint`
  - `_stamp` (function, line 51) `def _stamp(path)`
  - `_parse` (function, line 60) `def _parse(path)`
  - `load` (function, line 91) `def load(path)`
  - `_cwe_number` (function, line 112) `def _cwe_number(value)`
  - `classes_for` (function, line 123) `def classes_for(cwes, text)`
  - `commands_for_cwes` (function, line 145) `def commands_for_cwes(cwes, text)`
  - `commands_for_intel` (function, line 163) `def commands_for_intel(intel)`
- Imported by: [`modules/lazy_feeds/intel.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_feeds/intel.py)

## modules/lazy_feeds/spec.py
- Doc: Feed catalogue schema, validation and endpoint expansion.
- Layer: testing
- Language: py
- Symbols:
  - `FeedSpecError` (class, line 30) `class FeedSpecError(ValueError)`
  - `FeedSpec` (class, line 35) `class FeedSpec`
  - `_param_values` (function, line 103) `def _param_values(value)`
  - `expand_endpoints` (function, line 127) `def expand_endpoints(endpoints, params)`
  - `parse_feed` (function, line 178) `def parse_feed(data)`
  - `endpoint_urls` (method, line 70) `def endpoint_urls(self, overrides)`
  - `to_dict` (method, line 86) `def to_dict(self)`
- Depends on: [`core/urls.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/urls.py)
- Imported by: [`modules/lazy_feeds/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_feeds/__init__.py), [`tests/test_lazy_feeds_spec.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_lazy_feeds_spec.py), [`tests/test_lazy_feeds_sync.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_lazy_feeds_sync.py)

## modules/lazy_feeds/stock.py
- Doc: Exploit stock built from the synced public vulnerability feeds.
- Layer: utility
- Language: py
- Symbols:
  - `_artefact_stamp` (function, line 102) `def _artefact_stamp()`
  - `_intel_stamp` (function, line 115) `def _intel_stamp()`
  - `_stock_rows` (function, line 128) `def _stock_rows()`
  - `_tokens` (function, line 143) `def _tokens(text)`
  - `_service_tokens` (function, line 148) `def _service_tokens(token)`
  - `_product_index` (function, line 161) `def _product_index()`
  - `_hints` (function, line 189) `def _hints(source, row, index)`
  - `_spec_id` (function, line 250) `def _spec_id(source, key)`
  - `_severity` (function, line 268) `def _severity(cvss, label)`
  - `_metasploit_spec` (function, line 282) `def _metasploit_spec(row, spec_id, products, services, port)`
  - `_nuclei_spec` (function, line 317) `def _nuclei_spec(row, spec_id, products, services, port)`
  - `_exploitdb_spec` (function, line 341) `def _exploitdb_spec(row, spec_id, products, services, port)`
  - `_poc_spec` (function, line 380) `def _poc_spec(row, spec_id, products, services, port)`
  - `_vulhub_spec` (function, line 404) `def _vulhub_spec(row, spec_id, products, services, port)`
  - `_row_key` (function, line 439) `def _row_key(source, row)`
  - `_build` (function, line 452) `def _build(source, row, index)`
  - `_observed` (function, line 468) `def _observed(services)`
  - `_row_relevant` (function, line 489) `def _row_relevant(source, row, index, service_tokens, product_text, ports, cves)`
  - `_specs_for` (function, line 544) `def _specs_for(services, limit)`
  - `stock_specs` (function, line 571) `def stock_specs(services, limit)`
  - `merged_specs` (function, line 592) `def merged_specs(base, services, limit)`
  - `resolve_spec` (function, line 616) `def resolve_spec(spec_id)`
  - `stock_ids_for_cve` (function, line 640) `def stock_ids_for_cve(cve)`
  - `stock_rows` (function, line 663) `def stock_rows()`
  - `stage` (function, line 718) `def stage(spec_id)`
  - `add_product` (function, line 209) `def add_product(token)`
  - `add_service` (function, line 214) `def add_service(token)`
- Depends on: [`core/cve_ids.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/cve_ids.py), [`core/safe_exec.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/safe_exec.py), [`modules/atomic_exploit/parser.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/atomic_exploit/parser.py), [`modules/lazy_feeds/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_feeds/__init__.py), [`modules/service_aliases.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/service_aliases.py)
- Imported by: [`modules/atomic_exploit_bridge.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/atomic_exploit_bridge.py), [`modules/exploit_engine/execution.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/exploit_engine/execution.py), [`modules/exploit_engine/matching.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/exploit_engine/matching.py), [`tests/test_selectors_base.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_selectors_base.py)

## modules/lazy_feeds/store.py
- Doc: On-disk state for the feed engine.
- Layer: data_access
- Language: py
- Symbols:
  - `feed_dir` (function, line 35) `def feed_dir()`
  - `slug` (function, line 48) `def slug(text)`
  - `artifact_path` (function, line 61) `def artifact_path(name)`
  - `raw_path` (function, line 73) `def raw_path(url)`
  - `staged_dir` (function, line 90) `def staged_dir(identifier)`
  - `_read_json` (function, line 107) `def _read_json(path, cap)`
  - `load_doc` (function, line 117) `def load_doc(name)`
  - `load_rows` (function, line 130) `def load_rows(name, cap)`
  - `save_rows` (function, line 145) `def save_rows(name, rows, sources)`
  - `meta_all` (function, line 171) `def meta_all()`
  - `meta_for` (function, line 181) `def meta_for(url)`
  - `update_meta` (function, line 194) `def update_meta(url)`
  - `sha256` (function, line 214) `def sha256(payload)`
- Depends on: [`core/atomic_store.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/atomic_store.py)

## modules/lazy_feeds/sync.py
- Doc: Sync orchestration: feed YAML -> downloads -> parser rows -> artefact.
- Layer: utility
- Language: py
- Symbols:
  - `FeedSyncError` (class, line 22) `class FeedSyncError(RuntimeError)`
  - `SyncResult` (class, line 27) `class SyncResult`
  - `_collect` (function, line 64) `def _collect(spec, urls)`
  - `sync` (function, line 104) `def sync(name)`
  - `sync_all` (function, line 166) `def sync_all(names)`
  - `to_dict` (method, line 50) `def to_dict(self)`
- Depends on: [`modules/lazy_feeds/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_feeds/__init__.py)
- Imported by: [`modules/lazy_feeds/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_feeds/__init__.py), [`tests/test_lazy_feeds_sync.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_lazy_feeds_sync.py)
