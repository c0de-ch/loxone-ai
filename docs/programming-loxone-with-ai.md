# Programming Loxone with AI

Loxone is programmed graphically in Loxone Config: you place function blocks on pages, wire them, and save the result into the Miniserver. Until 2026 an AI assistant could only advise from the outside. As of December 2026 there are several ways for an AI to do the work itself, one of them official.

## The options at a glance

| Route | What the AI does | What you need | From |
| --- | --- | --- | --- |
| **Config MCP** | Works in the project open in Loxone Config: rooms, devices, function blocks, settings, simulation | Loxone Config 17.3 or newer and an MCP-capable AI app | Loxone |
| **Miniserver MCP** | Queries and controls the running building. It does not change the program | Config and firmware 17.1 or newer, a plugin-capable Miniserver | Loxone |
| **Exosphere MCP** | Answers questions across many sites and builds workspaces | An Exosphere workspace | Loxone |
| **Loxone skill for Claude** | Gives Claude verified reference knowledge about blocks, connectors and the project file format, plus helper scripts | Claude Code | Community |
| **lox-cli** | Edits a downloaded project file through shell commands and tests it in an offline simulator | A Miniserver Gen 1 or Gen 2 with firmware 12.0 or newer, any agent that can run shell commands | Community |
| **Community MCP servers** | Query and control the building through the Miniserver's web interface | Any Miniserver, including Gen 1 | Community |
| **AI as a writing aid** | Writes pieces you paste in yourself: Pico C for the Program block, formulas, command strings for virtual inputs and outputs | Nothing beyond a chat | — |

Setup steps for the three Loxone servers are in [Installing and using Loxone's MCP servers](mcp-setup.md). The community projects are described in [Community tools](community-tools.md).

## The official route: Config MCP

This is the answer to "can AI program my Loxone?" for most people. You switch on the Config MCP in Loxone Config, connect Claude or ChatGPT, and describe what you want. The AI acts inside Config, and you watch the project change.

Loxone's own examples show the range:

- *"Create all rooms from this floor plan with the correct room names, types and areas."* The AI reads the attached plan and creates every room.
- *"Add a Touch Pure, a presence sensor and a Spot Pure RGBW to the kid's bedroom."* It asks whether you want Tree or Air, adds the devices, and offers to connect them to a Lighting Controller.
- *"I'm installing a PV system and an 11 kW Wallbox Tree. Prepare all the necessary logic, including the Energy Manager."* It creates and connects PV production, Energy Manager, Load Manager and Wallbox on one page.
- *"The light in the bathroom should switch off five minutes after someone leaves."* It finds the presence setting, changes 15 minutes to 5, and tests the change in the simulation.
- *"The heating is always running even though there's no heating demand any more. Find the error."* In Loxone's example it found a minimum runtime set to 900 minutes where 900 seconds was probably intended.

Three properties make this safer than it sounds:

1. **Placeholders first.** Devices the AI creates are placeholders with the logic already wired. You assign the real hardware in the pairing dialog on site, so a whole room can be prepared in the office.
2. **Simulation.** The AI can test logic in Config's simulation with no Miniserver connected.
3. **Nothing goes live on its own.** The project reaches the Miniserver only when you save into it, and every AI change can be undone in Config.

Its limits: it works only on the open project, it cannot start Auto Configuration, and it does not get stored passwords, keys or access codes back.

The Config MCP also exists in the macOS alpha of Loxone Config, see [Loxone Config on macOS](loxone-config-macos.md).

## The operating route: Miniserver MCP

The Miniserver MCP is not a programming tool, but it belongs in the picture because it closes the loop. Once a program is running, an assistant connected to the Miniserver can read states and statistics, compare data, and send commands. That is useful for checking whether what you programmed behaves as intended ("what did the bathroom light do last night?") and for everyday questions and control.

A community project lists two advanced tools on this server, `code_run` and `sdk_describe`, for scripted access. What they allow is not described on Loxone's public pages.

## Community routes

**The Loxone skill for Claude** ([smartmacherei/loxone-skill](https://github.com/smartmacherei/loxone-skill)) addresses the main weakness of a general AI model on a niche product: it invents block types, picks the wrong connector, or describes a parameter that does not exist. The skill is a body of reference documents in German covering the block catalogue, the `.Loxone` project file format and its traps, third-party device templates, and the Config MCP. Every statement is labelled with its source: documented by Loxone, derived, measured on a real system, or unknown. It is worth installing alongside the Config MCP, because the two do different jobs. The Config MCP gives the AI hands; the skill gives it knowledge.

**lox-cli** ([eisber/lox-cli](https://github.com/eisber/lox-cli)) takes a different approach: configuration as code. It downloads the project from the Miniserver, lets an agent add and wire blocks through shell commands, runs an offline simulator against test scenarios, and can push the result back. It does not need Loxone Config to be open, which suits Linux and automation. The trade-off is that it edits the project file directly, outside Loxone's own tooling, so a mistake in the file format is possible in a way it is not with the Config MCP. Its README is explicit about which operations are verified and which are not.

**Community MCP servers** existed before Loxone's own and still have a place: they support Gen 1 Miniservers, and some add safety features such as per-room policies, confirmation for risky controls and audit logs.

## AI as a writing aid

Without any of the above, an AI can still write the text-based parts of a Loxone project for you to paste in: Pico C for the Program block, formulas, and command definitions for virtual inputs and outputs. Check the output against Loxone's documentation before using it. General models make confident mistakes about Loxone details, which is the problem the skill above was written to fix.

## Which one to choose

- **You program in Loxone Config and want help with the work**: Config MCP. Add the Loxone skill if you use Claude Code.
- **You want to ask your building questions or control it by chat**: Miniserver MCP, or a community server if your Miniserver is Gen 1.
- **You want scripted, repeatable changes without the Config window, or you work on Linux**: lox-cli, with a test Miniserver or careful backups.
- **You manage many sites**: Exosphere MCP.

## Risks

- **A wrong program in a building has physical effects.** Heating, shading in a storm, door locks and alarms are all programmable. Review what the AI built, simulate it, and keep safety-relevant functions under your own control.
- **Give the AI its own user** with the fewest rights that work, on the Miniserver and in any community tool.
- **Back up the project** before letting an AI change it, whichever route you use.
- **Community tools are unreviewed code** from the point of view of this write-up. Read what a tool does before giving it a Loxone password.

## Sources

- AI Connect: <https://www.loxone.com/int/products/miniserver/ai-connect/>
- Config MCP guide: <https://www.loxone.com/enen/kb/loxone-config-mcp/>
- Config & App 17.1: <https://www.loxone.com/int/blog/config-app-minisever-talks-with-ai/>
- Config & App 17.3: <https://www.loxone.com/int/blog/config-app-17-3/>
- Loxone Config public beta changelog: <https://www.loxone.com/enen/support/loxone-config-public-beta/>
- Loxone skill for Claude: <https://github.com/smartmacherei/loxone-skill>
- lox-cli: <https://github.com/eisber/lox-cli>
- loxone-mcp-proxy, source of the Miniserver tool names: <https://github.com/ivantichy/loxone-mcp-proxy>
