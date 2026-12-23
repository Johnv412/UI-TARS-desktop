# REA (reverse-engineering agent) setup

[REA](https://github.com/morluto/rea) (`rea-agents` on npm) is a CLI and MCP server for reverse engineering. `rea setup` registers it with Claude Code and installs its `reverse-engineer-anything` skill. Hopper is an optional disassembler it can drive.

None of this changes the repository. It installs tools and writes to your user-level Claude Code config (`~/.claude.json` and `~/.claude/skills/`), so run it once on each machine.

## On your Mac

```bash
npm install --global rea-agents

# Preview first: shows exactly what setup will change, without changing anything
rea setup --dry-run --client claude_code --install-hopper

# Apply: registers the MCP server and skill for Claude Code, and installs the Hopper demo
rea setup --yes --client claude_code --install-hopper
```

Leave out `--install-hopper` if you already have Hopper or don't want it. Restart Claude Code afterwards so it loads the `rea` MCP server and the skill.

To check it worked:

```bash
rea doctor
```

Other analysis engines are optional, and REA uses one only once you point it at the engine:

| Engine | What to set |
| --- | --- |
| Ghidra 12.1.x | `GHIDRA_INSTALL_DIR` = the extracted release directory |
| IDA | `REA_IDA_MCP_CONFIG` = your IDA MCP registration JSON |
| JADX | `REA_JADX_MCP_JAR` = path to a jadx-headless-mcp 0.7.1 JAR |
| Kuna | `REA_KUNA_COMMAND` = path to a kuna executable |

## In a Claude Code cloud session (Linux)

This is what worked in a cloud container running Ubuntu 24.04:

```bash
apt-get update            # without it, Hopper's Qt6 dependencies can't be found
npm install --global rea-agents
NODE_USE_ENV_PROXY=1 rea setup --yes --client claude_code --install-hopper
```

- The environment's network settings must allow `www.hopperapp.com`, where the Hopper demo is downloaded.
- `NODE_USE_ENV_PROXY=1` makes Node's `fetch` use the session's HTTPS proxy. Without it, the Hopper download fails with `ENOTFOUND`.
- Hopper is installed to `/opt/hopper/bin/Hopper`, and setup adds `HOPPER_LAUNCHER_PATH` to the `rea` MCP server's entry.
- Cloud containers are temporary. To skip reinstalling each session, put these three commands in the environment's setup script.
