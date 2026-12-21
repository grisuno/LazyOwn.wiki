# Subsystem: phishing

## lazyc2/phishing/__init__.py
- Doc: Phishing domain contracts for the C2 server.
- Layer: utility
- Language: py
- Depends on: [`lazyc2/phishing/paths.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/phishing/paths.py), [`lazyc2/phishing/short_urls_store.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/phishing/short_urls_store.py)

## lazyc2/phishing/campaigns.py
- Doc: Campaign REST blueprint for the phishing domain.
- Layer: presentation
- Language: py
- Symbols:
  - `_default_sessions_dir` (function, line 54) `def _default_sessions_dir()`
  - `init_campaigns_bp` (function, line 61) `def init_campaigns_bp(gmail_address, gmail_app_password, sessions_dir_fn)`
  - `_load_yaml` (function, line 80) `def _load_yaml(file_path)`
  - `_clean_json` (function, line 87) `def _clean_json(text)`
  - `list_campaigns` (function, line 96) `def list_campaigns()`
  - `create_campaign` (function, line 110) `def create_campaign()`
  - `track_pixel` (function, line 188) `def track_pixel(campaign_id, email)`
  - `campaign_report` (function, line 210) `def campaign_report(campaign_id)`
  - `orchestrate_campaign` (function, line 295) `def orchestrate_campaign(campaign_id)`
  - `create_multivector_campaign` (function, line 346) `def create_multivector_campaign()`
  - `serve_landing_page` (function, line 502) `def serve_landing_page(campaign_id, short_url)`
  - `_behavioral_risk_prompt` (function, line 532) `def _behavioral_risk_prompt(event)`
  - `analyze_behavioral_data` (function, line 552) `def analyze_behavioral_data(behavioral_events)`
  - `_campaign_adaptation_prompt` (function, line 585) `def _campaign_adaptation_prompt(campaign_id, events)`
  - `analyze_campaign_progress` (function, line 604) `def analyze_campaign_progress(campaign_id, events)`
  - `parse_access_log_for_short_url` (function, line 641) `def parse_access_log_for_short_url(short_url)`
  - `parse_execution_log` (function, line 660) `def parse_execution_log(implante)`
  - `load_implant_config` (function, line 686) `def load_implant_config(implante)`
- Depends on: [`core/hardening.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/hardening.py), [`core/secrets.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/secrets.py), [`lazyc2/extensions/text_utils.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/extensions/text_utils.py), [`lazyc2/extensions/yaml_loader.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/extensions/yaml_loader.py), [`lazyc2/phishing/paths.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/phishing/paths.py), [`lazyc2/phishing/short_urls_store.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/phishing/short_urls_store.py), [`modules/llm_orchestrator.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/llm_orchestrator.py)
- Imported by: [`lazyc2.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2.py), [`scripts/capture_flask_evidence.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/scripts/capture_flask_evidence.py)

## lazyc2/phishing/paths.py
- Doc: Canonical storage layout for the phishing domain.
- Layer: utility
- Language: py
- Symbols:
  - `ensure_storage` (function, line 23) `def ensure_storage()`
- Imported by: [`lazyc2.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2.py), [`lazyc2/blueprints/phishing.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/blueprints/phishing.py), [`lazyc2/extensions/short_urls.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/extensions/short_urls.py), [`lazyc2/phishing/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/phishing/__init__.py), [`lazyc2/phishing/campaigns.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/phishing/campaigns.py), [`lazyc2/phishing/short_urls_store.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/phishing/short_urls_store.py)

## lazyc2/phishing/short_urls_store.py
- Doc: Short-URL registry persistence for the phishing domain.
- Layer: data_access
- Language: py
- Symbols:
  - `load_short_urls` (function, line 19) `def load_short_urls()`
  - `save_short_urls` (function, line 44) `def save_short_urls(data)`
- Depends on: [`lazyc2/phishing/paths.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/phishing/paths.py)
- Imported by: [`lazyc2.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2.py), [`lazyc2/extensions/short_urls.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/extensions/short_urls.py), [`lazyc2/phishing/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/phishing/__init__.py), [`lazyc2/phishing/campaigns.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/phishing/campaigns.py)

## lazyc2/phishing/stage_files.py
- Doc: Implant stage-file catalogue for the unauthenticated delivery route.
- Layer: utility
- Language: py
- Imported by: [`lazyc2.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2.py), [`lazyc2/blueprints/phishing.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyc2/blueprints/phishing.py), [`tests/test_edr_catalog.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_edr_catalog.py)
