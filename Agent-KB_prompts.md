# Subsystem: prompts

## modules/llm/prompts/__init__.py
- Doc: LLM prompt builders.
- Layer: utility
- Language: py
- Depends on: [`modules/llm/prompts/strict_yaml.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/llm/prompts/strict_yaml.py)
- Imported by: [`lazyown.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/lazyown.py), [`tests/test_reporting_csv.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/tests/test_reporting_csv.py)

## modules/llm/prompts/strict_yaml.py
- Doc: Strict YAML attack-playbook prompt builder extracted from the shell.
- Layer: utility
- Language: py
- Symbols:
  - `build_strict_yaml_prompt` (function, line 31) `def build_strict_yaml_prompt(base_prompt, nmap_services, knowledge_base)`
- Imported by: [`modules/llm/prompts/__init__.py`](https://github.com/grisuno/LazyOwn/blob/81b98acd7bfb6b6c658630f9ba6a787abc55af43/modules/llm/prompts/__init__.py)
