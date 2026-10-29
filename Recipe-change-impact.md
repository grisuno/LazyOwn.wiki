# Recipe: Change a File Safely

Riskiest file: [`core/logging.py`](https://github.com/grisuno/LazyOwn/blob/27adabfcf3a409d438f902c6bf85643758299844/core/logging.py) (158 dependents)

1. Who depends on it: `grep -n -- '-> `<file>`' readmenator-agent/ARCHITECTURE*.md`
2. Its public surface: `grep -n '`<file>:' readmenator-agent/API*.md`
3. Known risks: `grep -n '<file>' readmenator-agent/GOTCHAS.md readmenator-agent/SECURITY.md`
4. Keep signatures stable or update every importer found in step 1
5. Regenerate: `readmenator .`
