# Loxone and AI

Notes on programming and operating a Loxone installation with AI assistants: what is possible, where to get Loxone Config for macOS, and how to set up Loxone's MCP servers.

Researched on 25 December 2026 from Loxone's public website and public community projects. This is an independent write-up and is not affiliated with Loxone. Versions move quickly, so check the linked pages before relying on a detail.

## Short answers

**Can I program Loxone with AI?** Yes. Since Loxone Config 17.3 (November 2026), an AI assistant such as Claude or ChatGPT can work directly in the project you have open in Loxone Config: it creates rooms and devices, places and wires function blocks, changes settings and tests the result in the simulation. Loxone calls this the Config MCP. There are also community tools that let an AI agent edit project files from the command line. See [Programming Loxone with AI](docs/programming-loxone-with-ai.md).

**Where is Loxone Config for macOS?** On Loxone's [downloads page](https://www.loxone.com/enen/support/downloads/), in the **Alpha** section at the bottom: Loxone Config 17.4.12.21, a universal `.dmg` for Apple Silicon and Intel, macOS 14.4 or later. It is an alpha, not yet a public beta, and the stable release is still Windows-only. See [Loxone Config on macOS](docs/loxone-config-macos.md).

**How do I install the MCP capabilities, and what can they do?** Loxone has three MCP servers under the name AI Connect. Each is set up separately:

| Server | Where it runs | What the AI can do | Available since |
| --- | --- | --- | --- |
| Config MCP | In Loxone Config, on your computer | Read and change the open project, simulate it | Config 17.3 |
| Miniserver MCP | As a plugin on the Miniserver | Find controls, read states and statistics, send commands | Config 17.1 |
| Exosphere MCP | In Exosphere | Answer questions across sites, build workspaces | The new Exosphere |

See [Installing and using Loxone's MCP servers](docs/mcp-setup.md).

## Documents

| Document | Contents |
| --- | --- |
| [Programming Loxone with AI](docs/programming-loxone-with-ai.md) | Every route for AI-assisted programming, what each can and cannot do, and how to choose |
| [Loxone Config on macOS](docs/loxone-config-macos.md) | Where the native macOS build is, what it supports, and what to watch out for |
| [Installing and using Loxone's MCP servers](docs/mcp-setup.md) | Step-by-step setup for the Config MCP and the Miniserver MCP, their capabilities, and security |
| [Community tools](docs/community-tools.md) | Unofficial MCP servers, a Claude skill, a config-as-code CLI and a macOS version manager |

## How reliable is this

Each document says where its statements come from. Three kinds of source are used:

- **Loxone pages read directly**: the AI Connect product page, the Config MCP guide, the release blog posts, the downloads page and the alpha and public beta changelogs.
- **Excerpts of a Loxone page that has since moved**: Loxone's knowledge-base page for the Miniserver's MCP Server plugin now redirects to the Config MCP guide. Statements from it come from search-engine excerpts and are marked as such.
- **Community projects**: READMEs of public GitHub repositories. These describe what their authors observed and can be out of date.

Nothing here was tested on a real installation. The macOS download link was checked to exist, but the build was not installed.
