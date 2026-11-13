# Recipe: Change a File Safely

Riskiest file: [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/f0e3b81c873bdcf22416a0e209c800c723c42e22/skills/mcp_tools/_context.py) (190 dependents)

1. Who depends on it: `grep -n -- '-> `<file>`' readmenator-agent/ARCHITECTURE*.md`
2. Its public surface: `grep -n '`<file>:' readmenator-agent/API*.md`
3. Known risks: `grep -n '<file>' readmenator-agent/GOTCHAS.md readmenator-agent/SECURITY.md`
4. Keep signatures stable or update every importer found in step 1
5. Regenerate: `readmenator .`
