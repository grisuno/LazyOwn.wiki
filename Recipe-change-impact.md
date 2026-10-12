# Recipe: Change a File Safely

Riskiest file: [`core/process.py`](https://github.com/grisuno/LazyOwn/blob/85c67d28f10d19b5b7b17ba47ad2ea6c44835507/core/process.py) (126 dependents)

1. Who depends on it: `grep -n -- '-> `<file>`' readmenator-agent/ARCHITECTURE*.md`
2. Its public surface: `grep -n '`<file>:' readmenator-agent/API*.md`
3. Known risks: `grep -n '<file>' readmenator-agent/GOTCHAS.md readmenator-agent/SECURITY.md`
4. Keep signatures stable or update every importer found in step 1
5. Regenerate: `readmenator .`
