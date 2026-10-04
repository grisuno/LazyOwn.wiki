# LazyOwn Wiki

> **748 CLI commands. Multi-operator C2. 153 MCP tools for AI agents. The only OSS C2 with Linux BOF support + built-in YARA/Nuclei marketplaces.**

## Install in one command

```bash
curl -fsSL https://raw.githubusercontent.com/grisuno/LazyOwn/main/bootstrap.sh -o /tmp/bootstrap.sh \
  && bash /tmp/bootstrap.sh
```

The installer clones into `~/LazyOwn`, installs dependencies, then asks whether to start a normal `./run` session or the full `fast_run_as_r00t.sh` stack. See [[Installation]] for options.

## Start here

| Page | Content |
|------|---------|
| [[Installation]] | One-liner, manual install, launch modes |
| [[Quickstart]] | From fresh clone to first engagement (5 minutes) |
| [[Essentials]] | The 18 commands that cover 80% of engagements |
| [[Cheatsheet]] | The next 40 frequent commands by goal |
| [[Architecture]] | How the framework is organized (consumers) |
| [[Collaboration]] | Multi-operator C2: SSE stream, publish, target locks |
| [[Beacons]] | Linux BOF beacon: build, deliver, port from Windows |
| [[C2-and-API]] | Web C2 dashboard and REST API |
| [[Plugins-Marketplace]] | YAML addons, Lua plugins, YARA + Nuclei |

Full 748-command reference: [COMMANDS.md](https://github.com/grisuno/LazyOwn/blob/main/COMMANDS.md).
Main repository: [grisuno/LazyOwn](https://github.com/grisuno/LazyOwn).
