# Recipe: Change a File Safely

Riskiest file: [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/b597c3dbb844024086c85ea2189e8698f91eb5bd/skills/mcp_tools/_context.py) (176 dependents)

1. Who depends on it: `grep -n -- '-> `<file>`' readmenator-agent/ARCHITECTURE*.md`
2. Its public surface: `grep -n '`<file>:' readmenator-agent/API*.md`
3. Known risks: `grep -n '<file>' readmenator-agent/GOTCHAS.md readmenator-agent/SECURITY.md`
4. Keep signatures stable or update every importer found in step 1
5. Regenerate: `readmenator .`
