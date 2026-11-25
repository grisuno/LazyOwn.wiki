# Recipe: Change a File Safely

Riskiest file: [`modules/__init__.py`](https://github.com/grisuno/LazyOwn/blob/b4939f5fc500f86622bac9109294d0edafd68330/modules/__init__.py) (191 dependents)

1. Who depends on it: `grep -n -- '-> `<file>`' readmenator-agent/ARCHITECTURE*.md`
2. Its public surface: `grep -n '`<file>:' readmenator-agent/API*.md`
3. Known risks: `grep -n '<file>' readmenator-agent/GOTCHAS.md readmenator-agent/SECURITY.md`
4. Keep signatures stable or update every importer found in step 1
5. Regenerate: `readmenator .`
