# Installing and using Loxone's MCP servers

MCP (Model Context Protocol) is the open standard that lets an AI assistant such as Claude, ChatGPT or Gemini use other software. Loxone ships three MCP servers and groups them under the name **AI Connect**. AI Connect is not a product you buy or install as a whole: each server is set up on its own, and you use only the ones you need.

| Server | Gives the AI access to | Meant for | Available since |
| --- | --- | --- | --- |
| [Config MCP](#config-mcp) | The project open in Loxone Config | Partners and anyone who programs | Loxone Config 17.3 (November 2026) |
| [Miniserver MCP](#miniserver-mcp) | The running building | Residents and operators | Loxone Config 17.1 (June 2026) |
| [Exosphere MCP](#exosphere-mcp) | An Exosphere workspace with many sites | Partners with large or many projects | The new Exosphere |

The two are easy to mix up. The **Config MCP** changes how the building is *programmed*. The **Miniserver MCP** *operates* a building that is already programmed.

## Config MCP

Source for this part: Loxone's own guide and changelogs, read directly. This is the best-documented of the three.

### What you need

- Loxone Config 17.3 or newer, with a project open. On macOS this means the 17.4 alpha, see [Loxone Config on macOS](loxone-config-macos.md).
- An AI assistant that supports MCP. Claude and ChatGPT can be connected with one click; others by address.

### Setup

1. **Switch it on.** In the title bar of Loxone Config there is a star icon. Hovering over it shows "Config MCP Disabled". Click it to open the Config MCP window, tick **Enable Config MCP**, and click **Agree** to let Config download and install the MCP tools. Leave the port at its default unless another program already uses it. The star gets a green dot and reads "Running".
2. **Connect your AI.** In the same window, under **Connect a client**, click **Install** next to your AI app. The app opens and asks you to confirm. Check that Loxone Config is switched on in the app's connector list, then start a new chat.
3. **Check that it works.** Under **Testing the connection**, click **Copy** and paste the prompt into your AI. It asks which project is open and which Miniservers it contains, and tells the AI not to change anything.

If your AI app is not in the list, copy the address shown under **Other clients** and add it in that app's MCP settings. For Claude Code, that is one command, using whatever address the window shows:

```sh
claude mcp add --transport http loxone-config <address from the Config MCP window>
```

The first time the AI uses Loxone Config, the AI app asks for your permission, and it may ask again for individual tools such as reading or changing the project. "Allow once" keeps you in control; "Always allow" lets it work without stopping.

### What it can do

- **Read the project**: function blocks, devices, the system schematic, and the documentation of every function block and device type. This is enough to answer "what does this project do?" or "how does the lighting in the living room work?"
- **Create rooms**, including from an attached floor plan, with room type and area.
- **Create and remove devices**: Tree, Air and Extensions, bus devices (RS232, RS485, UART, Modbus, BACnet, KNX, IR, DMX, Belimo, DALI, 1-Wire, Internorm, Schüco), and virtual inputs and outputs with their commands. Devices are created as placeholders; you assign the real hardware later in the pairing dialog.
- **Place and wire function blocks**, change their settings, and tidy pages with Align Blocks.
- **Set things that live in their own dialogs**: Lighting Controller, Status, Schedule, System Schematic.
- **Create users, user groups, calendar entries, constants, memory flags and operating modes**, and configure Central blocks and Linked Controls.
- **Run the simulation** to test logic with no Miniserver connected, and **start the project analysis**.

### What it cannot do

- It works only on the project that is open. When you switch projects, start a new chat.
- It cannot start Auto Configuration. You run that yourself; the AI can check the result afterwards.
- Nothing reaches the Miniserver until you save into it yourself.
- Stored project passwords, keys and access codes are not returned to the AI, although it can set them.

### Good habits

- Save the project before larger changes. Everything the AI changes goes through Config and can be undone step by step with Ctrl+Z.
- Review the result before you save into the Miniserver.
- When the AI asks a question (for example "Tree or Air?"), answer it rather than telling it to decide. Loxone built it to ask instead of guess.

## Miniserver MCP

Sourcing note: Loxone's knowledge-base page for this plugin (`kb/mcp-server`) currently redirects to the Config MCP guide, and no replacement is in the public knowledge base. This part therefore combines three kinds of source, marked on each statement:

- **[official]** Loxone's AI Connect page, release blog and public beta changelog, read directly.
- **[excerpt]** Search-engine excerpts of the knowledge-base page before it moved.
- **[community]** READMEs of community projects that connect to the plugin.

The authoritative reference is the plugin's own documentation inside Loxone Config.

### What you need

- Loxone Config and Miniserver firmware 17.1 or newer. **[official]** Use a current version: Loxone published a critical Miniserver security update in November 2026 (17.3.11.10).
- A Miniserver that supports plugins. **[excerpt]** Community projects say this means a Gen 2 Miniserver; a Gen 1 Miniserver cannot run it. **[community]**
- A Loxone user for the AI to sign in as.
- For a cloud-hosted assistant such as claude.ai: an HTTPS address for the Miniserver that is reachable from the internet on port 443. **[excerpt]**

### Setup

1. **Update** Loxone Config and the Miniserver.
2. **Create a separate Loxone user** for the AI with only the permissions it needs. **[official]** Every request the AI makes runs with the rights of the user who signed in. **[excerpt]**
3. **Add the plugin.** In Loxone Config, add **MCP Server** from Network Periphery. **[official]** Since Config 17.3, a plugin's API User can be set to "Use automatic settings", which creates and manages a dedicated user for the plugin. **[official]**
4. **Save into the Miniserver.**
5. **Find the MCP address.** It always ends in `/mcp`. **[excerpt]** The plugin has a diagnostics page that lists the addresses it advertises. **[excerpt]** Over the internet, a Loxone connect address built from the Miniserver's serial number forwards to the Miniserver's current address. **[excerpt]** Community projects give its form as `https://connect.loxonecloud.com/<serial>/mcp`. **[community]**
6. **Connect your AI**, as described next.

### Connecting an assistant

**The easy way, from Config 17.3:** the MCP Server dialog in Loxone Config can connect Claude Code, Codex and Claude Desktop directly to a Miniserver's MCP Server. Claude Desktop receives a separate, preconfigured extension for each Miniserver. **[official]**

**Claude Code, by hand:** **[excerpt]**

```sh
claude mcp add --transport http loxone https://<miniserver-address>/mcp
```

Then run `/mcp` in Claude Code and complete the Loxone sign-in in the browser.

**claude.ai:** add a custom connector, name it, and paste the internet address ending in `/mcp`. **[excerpt]** Cloud assistants connect over HTTPS on port 443. Remote Connect publishes the Miniserver on a non-standard port, so a Remote Connect address does not work here; put the Miniserver behind a reverse proxy or a custom domain on port 443. **[excerpt]** If you use a reverse proxy, both the `/mcp` paths and the `/.well-known` paths at the root of the host must reach the Miniserver, because sign-in discovery happens at the root. **[excerpt]**

**Claude Desktop, by hand:** add a Local MCP Server under Settings → Developer. It runs a small bridge on your own computer, which can reach the Miniserver on any port, including a Remote Connect address. **[excerpt]** The bridge is `mcp-remote`:

```json
{
  "mcpServers": {
    "loxone": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://<miniserver-address>/mcp"]
    }
  }
}
```

**ChatGPT, Gemini and others:** Loxone names them as supported. **[official]** Add the same `/mcp` address in the assistant's MCP or connector settings.

### How sign-in works

Access is protected by the Loxone login. The assistant signs in against the Miniserver itself, in a browser window, using OAuth. **[excerpt]** User data and credentials stay on the Miniserver and are not stored at Loxone. **[official]** Since plugin version 1.0.10, signed-in assistant sessions are stored encrypted on the Miniserver. **[official]**

### What it can do

From Loxone's own description: **[official]**

- Find the right controls, read their states, and query statistics.
- Trigger commands: lighting, shading, moods and other functions.
- Compare data (consumption, temperatures) and give energy management tips.
- Retrieve the current weather and hourly forecasts.
- Report a status overview: Miniserver firmware version, plugin version, time zone, and system messages, which the assistant can confirm or clear.

The plugin reads the installation's structure (rooms, categories, controls) from the Miniserver and presents it to the assistant, with no cloud service in between. **[excerpt]**

A community project that connects to the plugin listed these eleven tools for plugin version 1.0.0 in July 2026. **[community]** Later versions may differ:

| Tool | Kind | Purpose |
| --- | --- | --- |
| `control_find`, `control_describe` | Read | Discover controls, rooms and categories |
| `control_state`, `system_status` | Read | Current values and installation status |
| `control_history`, `control_statistics` | Read | Historical data and aggregates |
| `weather` | Read | Loxone weather data |
| `control_command`, `control_secured_command` | Write | Operate controls |
| `code_run`, `sdk_describe` | Advanced | Scripted access |

To keep an assistant read-only, restrict the Loxone user's rights, or switch off the write tools in the AI app's connector settings.

### Known problems and where to look

- **The internet address can change.** The connect address forwards to a relay address that changes over time, so a hard-coded relay address stops working. Use the connect address, not the address it forwards to. **[community]**
- **Empty states right after connecting.** A community project reported in mid-2026 that state values only appeared after they changed. **[community]** Loxone's changelog lists a fix for control states coming back empty in plugin version 1.0.5. **[official]**
- **Rate-limit errors.** Loxone's changelog lists a fix for connections that stayed stuck behind a rate-limit error; they now recover automatically. **[official]**
- **The plugin does not start.** Since version 1.0.9 it keeps a log file on the Miniserver for support to read. **[official]**

### If your Miniserver cannot run the plugin

Community MCP servers talk to the Miniserver's ordinary web and websocket interface and work with Gen 1 hardware as well. See [Community tools](community-tools.md).

## Exosphere MCP

Exosphere is Loxone's central view over many installations. The public pages say little about setup beyond "connect your workspace to your AI" in the new Exosphere. What Loxone says it can do:

- Answer questions about all sites in a workspace in plain language, for example "What happened today at this site?"
- Build answers from alarms, tasks and updates together: what happened, who responded and what was done.
- Set up a workspace from a prompt.

## Security checklist

- Give each AI assistant its own Loxone user with the fewest rights that work. Start read-only.
- Keep doors, gates, locks and alarm functions out of that user's rights unless you have a reason to include them.
- Turn on two-factor authentication. Config 17.3 added email codes, authenticator apps (TOTP) and passkeys, per user or user group.
- Keep Config and Miniserver firmware current.
- With the Config MCP, save the project first and review before saving into the Miniserver.
- Prefer "Allow once" in the AI app until you trust what the assistant does with a tool.
- Treat any community tool as unreviewed code before handing it a Loxone password.

## Sources

- AI Connect: <https://www.loxone.com/int/products/miniserver/ai-connect/>
- Config MCP guide: <https://www.loxone.com/enen/kb/loxone-config-mcp/>
- Config MCP video: <https://www.youtube.com/watch?v=urJS-EYK1qo>
- Config & App 17.1: <https://www.loxone.com/int/blog/config-app-minisever-talks-with-ai/>
- Config & App 17.3: <https://www.loxone.com/int/blog/config-app-17-3/>
- Loxone Config public beta changelog: <https://www.loxone.com/enen/support/loxone-config-public-beta/>
- Miniserver security update 17.3.11.10: <https://www.loxone.com/int/blog/security-update-miniserver-17-3-11-10/>
- Former knowledge-base page of the MCP Server plugin, now redirecting: <https://www.loxone.com/enen/kb/mcp-server/>
- loxone-mcp-proxy, source of the tool list and the address behaviour: <https://github.com/ivantichy/loxone-mcp-proxy>
- loxone-mcp, source of the Gen 2 requirement: <https://github.com/rudyberends/loxone-mcp>
