# Recipe: Change a File Safely

Riskiest file: [`skills/mcp_tools/_context.py`](https://github.com/grisuno/LazyOwn/blob/f4f18d885baee22e93df4d09da1316a0dc068ba9/skills/mcp_tools/_context.py) (182 dependents)

1. Who depends on it: `grep -n -- '-> `<file>`' readmenator-agent/ARCHITECTURE*.md`
2. Its public surface: `grep -n '`<file>:' readmenator-agent/API*.md`
3. Known risks: `grep -n '<file>' readmenator-agent/GOTCHAS.md readmenator-agent/SECURITY.md`
4. Keep signatures stable or update every importer found in step 1
5. Regenerate: `readmenator .`
