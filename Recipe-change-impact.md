# Recipe: Change a File Safely

Riskiest file: [`cli/engagement_hooks.py`](https://github.com/grisuno/LazyOwn/blob/c3388686e509f0cae45c0d0ca61cc2cdb2eaf599/cli/engagement_hooks.py) (123 dependents)

1. Who depends on it: `grep -n -- '-> `<file>`' readmenator-agent/ARCHITECTURE*.md`
2. Its public surface: `grep -n '`<file>:' readmenator-agent/API*.md`
3. Known risks: `grep -n '<file>' readmenator-agent/GOTCHAS.md readmenator-agent/SECURITY.md`
4. Keep signatures stable or update every importer found in step 1
5. Regenerate: `readmenator .`
