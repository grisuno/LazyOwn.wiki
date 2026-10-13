# Recipe: Change a File Safely

Riskiest file: [`core/logging.py`](https://github.com/grisuno/LazyOwn/blob/a7f47dc892e9f303efef93307052a4c8a5539f5f/core/logging.py) (121 dependents)

1. Who depends on it: `grep -n -- '-> `<file>`' readmenator-agent/ARCHITECTURE*.md`
2. Its public surface: `grep -n '`<file>:' readmenator-agent/API*.md`
3. Known risks: `grep -n '<file>' readmenator-agent/GOTCHAS.md readmenator-agent/SECURITY.md`
4. Keep signatures stable or update every importer found in step 1
5. Regenerate: `readmenator .`
