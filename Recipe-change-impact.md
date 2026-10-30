# Recipe: Change a File Safely

Riskiest file: [`core/logging.py`](https://github.com/grisuno/LazyOwn/blob/230476b2426943131a687f43b7fbe8fae092f17e/core/logging.py) (159 dependents)

1. Who depends on it: `grep -n -- '-> `<file>`' readmenator-agent/ARCHITECTURE*.md`
2. Its public surface: `grep -n '`<file>:' readmenator-agent/API*.md`
3. Known risks: `grep -n '<file>' readmenator-agent/GOTCHAS.md readmenator-agent/SECURITY.md`
4. Keep signatures stable or update every importer found in step 1
5. Regenerate: `readmenator .`
