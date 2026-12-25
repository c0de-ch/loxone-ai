# Community tools

Public projects that connect AI assistants to Loxone or help with Loxone Config. None is affiliated with Loxone. The descriptions come from each project's README, and the figures (stars, last push, licence) are as of 25 December 2026.

None of this code was reviewed or run for this write-up. Read what a tool does before giving it a Loxone password, and give it a dedicated Loxone user with limited rights.

## Programming aids

| Project | What it is | Language | Licence | Stars | Last push |
| --- | --- | --- | --- | --- | --- |
| [eisber/lox-cli](https://github.com/eisber/lox-cli) | Command-line tool that lets an AI agent download a project, add and wire blocks, test it in an offline simulator and push it back | Rust | AGPL-3.0 | 61 | 2026-11-21 |
| [smartmacherei/loxone-skill](https://github.com/smartmacherei/loxone-skill) | Skill for Claude with source-labelled reference knowledge on Loxone Config, in German | Python scripts and Markdown | "Free to use and modify", no standard licence file | 5 | 2026-11-23 |

**lox-cli** needs a Miniserver Gen 1 or Gen 2 with firmware 12.0 or newer and local network access. It installs through Homebrew, prebuilt binaries for Linux, macOS and Windows, or `cargo install lox-cli`. It works with any agent that can run shell commands, such as Claude Code or GitHub Copilot CLI. It edits the project file directly, so keep backups and try changes on a test system first.

**The Loxone skill** is installed by copying its folder into Claude's skills directory (`~/.claude/skills/loxone-config/` on macOS and Linux). It was verified against Loxone Config 17.2.8.28, and its Config MCP material against 17.3.11.12. Besides the reference documents it includes scripts, among them one that talks to the Config MCP without registering it and one that reaches the Miniserver MCP from behind a home router.

## MCP servers for the Miniserver

These talk to the Miniserver's ordinary web and websocket interface instead of Loxone's own MCP Server plugin. They are the option for Gen 1 Miniservers, and some offer finer-grained safety controls than a Loxone user's rights.

| Project | Notable for | Language | Licence | Stars | Last push |
| --- | --- | --- | --- | --- | --- |
| [avrabe/mcp-loxone](https://github.com/avrabe/mcp-loxone) | 17 tools and more than 25 read-only resources; stdio, HTTP/SSE and streamable HTTP; Docker and Nix | Rust | MIT or Apache-2.0 | 38 | 2026-12-21 |
| [rudyberends/loxone-mcp](https://github.com/rudyberends/loxone-mcp) | Gen 1 and Gen 2; read-only by default; per-room policy, confirmation for doors, locks and alarms, audit log; each person signs in with their own Loxone user | TypeScript | Apache-2.0 | 0 | 2026-12-05 |
| [vsem-azamat/loxone-mcp](https://github.com/vsem-azamat/loxone-mcp) | Single Go binary; nothing is writable until a local overlay file allows it; agents see names, never Loxone UUIDs | Go | Apache-2.0 | 0 | 2026-12-20 |
| [syntropicsignal-ai/loxone-mcp](https://github.com/syntropicsignal-ai/loxone-mcp) | Small server with five tools: list rooms, list controls, find a control, get status, control a device | TypeScript | MIT | 5 | 2026-12-02 |
| [reijosirila/loxone-mcp-server](https://github.com/reijosirila/loxone-mcp-server) | Bridge that exposes devices, states and control functions | TypeScript | AGPL-3.0 | 3 | 2026-10-26 |
| [ondrejlevy/loxone-mcp](https://github.com/ondrejlevy/loxone-mcp) | MCP server for the Miniserver | Python | MIT | 0 | 2026-07-21 |

A Python package named [loxone-mcp-server](https://pypi.org/project/loxone-mcp-server/) is also on PyPI. It appeared in search results and was not examined.

## Helpers for Loxone's own MCP Server plugin

| Project | What it is | Language | Licence | Stars | Last push |
| --- | --- | --- | --- | --- | --- |
| [ivantichy/loxone-mcp-proxy](https://github.com/ivantichy/loxone-mcp-proxy) | Local proxy that gives Claude Desktop a stable connection to the Miniserver's own MCP Server: it follows the changing internet address and signs in without a browser | JavaScript | MIT | 3 | 2026-07-11 |

Loxone Config 17.3 added its own way to connect Claude Code, Codex and Claude Desktop to a Miniserver's MCP Server, which may make this proxy unnecessary. Its README is still the most detailed public description of how the plugin's address and sign-in behave. Note that it stores a Loxone password in a local file to sign in unattended.

## Loxone Config on macOS

| Project | What it is | Language | Licence | Stars | Last push |
| --- | --- | --- | --- | --- | --- |
| [lucienkerl/LoxVersions](https://github.com/lucienkerl/LoxVersions) | Menu-bar app that installs and runs several Loxone Config versions side by side, for macOS and Windows | C# and Swift | MIT | 0 | 2026-12-22 |

See [Loxone Config on macOS](loxone-config-macos.md).

## Choosing a Miniserver MCP server

- **Gen 2 Miniserver on 17.1 or newer:** start with Loxone's own plugin, see [Installing and using Loxone's MCP servers](mcp-setup.md). It needs no extra software and is maintained by Loxone.
- **Gen 1 Miniserver:** a community server is the only option.
- **You want confirmation prompts, per-room limits or an audit log** beyond what Loxone user rights give: look at rudyberends/loxone-mcp or vsem-azamat/loxone-mcp.
- **You want the largest tool set and a project with some adoption:** avrabe/mcp-loxone.
