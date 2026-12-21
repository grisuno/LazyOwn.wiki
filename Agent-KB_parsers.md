# Subsystem: parsers

## modules/lazy_feeds/parsers/__init__.py
- Doc: Feed parser registry: one module per source, one uniform contract.
- Layer: utility
- Language: py
- Symbols:
  - `Parser` (class, line 34) `class Parser(Protocol)`
  - `get` (function, line 61) `def get(name)`
  - `names` (function, line 73) `def names()`
  - `parse` (method, line 39) `def parse(self, documents, params)`
- Imported by: [`tests/test_lazy_feeds_parsers.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_lazy_feeds_parsers.py)

## modules/lazy_feeds/parsers/_common.py
- Doc: Shared decoding helpers for the feed parsers.
- Layer: utility
- Language: py
- Symbols:
  - `text` (function, line 24) `def text(payload)`
  - `gunzip_if_needed` (function, line 29) `def gunzip_if_needed(payload)`
  - `is_zip` (function, line 40) `def is_zip(payload)`
  - `load_json` (function, line 45) `def load_json(payload)`
  - `iter_jsonl` (function, line 53) `def iter_jsonl(payload)`
  - `zip_members` (function, line 65) `def zip_members(payload)`
  - `clip` (function, line 102) `def clip(value, limit)`
  - `norm_date` (function, line 108) `def norm_date(value)`
  - `as_float` (function, line 118) `def as_float(value, default)`
  - `as_int` (function, line 126) `def as_int(value, default)`
  - `truthy` (function, line 134) `def truthy(value)`
- Imported by: [`modules/lazy_feeds/parsers/attack.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_feeds/parsers/attack.py), [`modules/lazy_feeds/parsers/epss.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_feeds/parsers/epss.py), [`modules/lazy_feeds/parsers/exploitdb.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_feeds/parsers/exploitdb.py), [`modules/lazy_feeds/parsers/kev.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_feeds/parsers/kev.py), [`modules/lazy_feeds/parsers/metasploit.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_feeds/parsers/metasploit.py), [`modules/lazy_feeds/parsers/mitre.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_feeds/parsers/mitre.py), [`modules/lazy_feeds/parsers/nuclei.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_feeds/parsers/nuclei.py), [`modules/lazy_feeds/parsers/nvd.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_feeds/parsers/nvd.py), [`modules/lazy_feeds/parsers/osv.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_feeds/parsers/osv.py), [`modules/lazy_feeds/parsers/pocgithub.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_feeds/parsers/pocgithub.py), [`modules/lazy_feeds/parsers/vulhub.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_feeds/parsers/vulhub.py)

## modules/lazy_feeds/parsers/attack.py
- Doc: MITRE ATT&CK and CTID KEV-mapping parsers.
- Layer: utility
- Language: py
- Symbols:
  - `_domain` (function, line 28) `def _domain(url)`
  - `_external_id` (function, line 37) `def _external_id(obj)`
  - `_parse_stix` (function, line 48) `def _parse_stix(doc, domain)`
  - `_parse_ctid` (function, line 118) `def _parse_ctid(doc)`
  - `parse` (function, line 140) `def parse(documents, params)`
- Depends on: [`core/cve_ids.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/cve_ids.py), [`modules/lazy_feeds/parsers/_common.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_feeds/parsers/_common.py)

## modules/lazy_feeds/parsers/epss.py
- Doc: FIRST EPSS parser: daily exploit-prediction scores CSV (gzipped).
- Layer: utility
- Language: py
- Symbols:
  - `parse` (function, line 21) `def parse(documents, params)`
- Depends on: [`core/cve_ids.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/cve_ids.py), [`modules/lazy_feeds/parsers/_common.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_feeds/parsers/_common.py)

## modules/lazy_feeds/parsers/exploitdb.py
- Doc: Exploit-DB parser: the public exploit archive CSV index.
- Layer: utility
- Language: py
- Symbols:
  - `parse` (function, line 26) `def parse(documents, params)`
- Depends on: [`core/cve_ids.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/cve_ids.py), [`modules/lazy_feeds/parsers/_common.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_feeds/parsers/_common.py)

## modules/lazy_feeds/parsers/kev.py
- Doc: CISA KEV parser: Known Exploited Vulnerabilities JSON.
- Layer: utility
- Language: py
- Symbols:
  - `parse` (function, line 19) `def parse(documents, params)`
- Depends on: [`core/cve_ids.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/cve_ids.py), [`modules/lazy_feeds/parsers/_common.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_feeds/parsers/_common.py)

## modules/lazy_feeds/parsers/metasploit.py
- Doc: Metasploit parser: Rapid7 module metadata JSON.
- Layer: utility
- Language: py
- Symbols:
  - `_rank` (function, line 33) `def _rank(value)`
  - `parse` (function, line 41) `def parse(documents, params)`
- Depends on: [`core/cve_ids.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/cve_ids.py), [`modules/lazy_feeds/parsers/_common.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_feeds/parsers/_common.py)

## modules/lazy_feeds/parsers/mitre.py
- Doc: MITRE CWE and CAPEC parsers: the explanation layer.
- Layer: utility
- Language: py
- Symbols:
  - `records` (function, line 33) `def records(cell, keys)`
  - `to_json` (function, line 74) `def to_json(recs, multi)`
  - `plain_list` (function, line 103) `def plain_list(cell)`
  - `_first_csv` (function, line 108) `def _first_csv(payload)`
  - `_reader` (function, line 115) `def _reader(csv_text)`
  - `_cell` (function, line 123) `def _cell(row, names, column)`
  - `_parse_cwe` (function, line 130) `def _parse_cwe(csv_text)`
  - `_parse_capec` (function, line 195) `def _parse_capec(csv_text)`
  - `parse` (function, line 241) `def parse(documents, params)`
- Depends on: [`modules/lazy_feeds/parsers/_common.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_feeds/parsers/_common.py)

## modules/lazy_feeds/parsers/nuclei.py
- Doc: Nuclei parser: the nuclei-templates CVE index (JSONL).
- Layer: utility
- Language: py
- Symbols:
  - `parse` (function, line 22) `def parse(documents, params)`
- Depends on: [`core/cve_ids.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/cve_ids.py), [`modules/lazy_feeds/parsers/_common.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_feeds/parsers/_common.py)

## modules/lazy_feeds/parsers/nvd.py
- Doc: NVD parser: NIST NVD 2.0 JSON feeds (yearly, modified and recent).
- Layer: utility
- Language: py
- Symbols:
  - `split_cpe` (function, line 31) `def split_cpe(criteria)`
  - `_best_metric` (function, line 58) `def _best_metric(metrics)`
  - `_products` (function, line 77) `def _products(configurations)`
  - `parse` (function, line 114) `def parse(documents, params)`
- Depends on: [`modules/lazy_feeds/parsers/_common.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_feeds/parsers/_common.py)

## modules/lazy_feeds/parsers/osv.py
- Doc: OSV parser: OSV.dev bulk exports per ecosystem (``all.zip``).
- Layer: utility
- Language: py
- Symbols:
  - `parse` (function, line 28) `def parse(documents, params)`
- Depends on: [`core/cve_ids.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/cve_ids.py), [`modules/lazy_feeds/parsers/_common.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_feeds/parsers/_common.py)

## modules/lazy_feeds/parsers/pocgithub.py
- Doc: PoC-in-GitHub parser: the nomi-sec README index.
- Layer: utility
- Language: py
- Symbols:
  - `parse` (function, line 27) `def parse(documents, params)`
- Depends on: [`core/cve_ids.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/cve_ids.py), [`modules/lazy_feeds/parsers/_common.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_feeds/parsers/_common.py)

## modules/lazy_feeds/parsers/vulhub.py
- Doc: Vulhub parser: the repository tree of reproducible docker labs.
- Layer: utility
- Language: py
- Symbols:
  - `parse` (function, line 22) `def parse(documents, params)`
- Depends on: [`core/cve_ids.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/core/cve_ids.py), [`modules/lazy_feeds/parsers/_common.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/lazy_feeds/parsers/_common.py)
