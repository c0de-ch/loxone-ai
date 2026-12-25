# Loxone Config on macOS

As of 25 December 2026, Loxone Config runs natively on macOS, but only as an **alpha** build. The stable release is Windows-only, and the Public Beta section of the downloads page currently lists only the Loxone App, not Loxone Config.

## Where to get it

1. Open Loxone's downloads page: <https://www.loxone.com/enen/support/downloads/>
2. Scroll past the release and Public Beta sections to **Alpha**.
3. Under **LOXONE Config 17.4.12.21 – Alpha**, pick **macOS** and download.

The direct link behind that button is:

```
https://updatefiles.loxone.com/LoxConfig/macos/LoxoneConfig_17041221.dmg
```

The file is about 736 MB and was last changed on 21 December 2026. Newer alphas will have a different file name, so the downloads page is the better bookmark.

| | |
| --- | --- |
| Version | 17.4.12.21 (Alpha) |
| System requirement | macOS 14.4 or later |
| Processors | Apple Silicon and Intel, in one universal `.dmg` |
| Changelog | <https://www.loxone.com/enen/support/changelog-config-alpha/> |

## Which channel has what

| Channel | Loxone Config | macOS build of Config |
| --- | --- | --- |
| Release | 17.3.12.11 | No, Windows only |
| Public Beta | Not listed at the moment (only the Loxone App 17.3.5) | No |
| Alpha | 17.4.12.21 | Yes |

Loxone has not said on these pages when the macOS build will move to public beta or to a release.

## What works on macOS

According to the alpha changelog, the macOS build covers:

- Projects, pages, the canvas, quick search, simulation, Live View and printing, as on Windows.
- Miniserver search and connection, two-step login, My Miniservers and My Projects. Saved Miniserver passwords go into the macOS Keychain.
- Loading from and saving to the Miniserver, backups and restore, System Update and Intercom Update, firmware packages and the SD card tools.
- The Monitor, device learning, network device configuration (Intercom, Music Server, Audio Devices, Wall Display) and diagnostics reports.
- Add-ons and their documentation.
- **The Config MCP plugin with its agent host**, so AI-assisted programming works on a Mac too. See [Installing and using Loxone's MCP servers](mcp-setup.md).
- Opening projects from Finder, and dark mode that follows the system appearance.
- Checking for and installing its own updates.

Two things differ from earlier Windows versions: printing opens the system print dialog directly (the print preview and page setup are gone), and settings are stored in a `Config.settings` file instead of the Windows registry.

## What to watch out for

**It is an alpha.** Loxone labels it "Not suitable for customer installations." Treat it as a way to try the Mac version and to work on projects offline, not as the tool for a production building.

**Be careful about saving into a live Miniserver.** Loxone Config and the Miniserver firmware are released together, and Config normally needs the Miniserver on a matching version before it can save a program into it. Expect an alpha Config to ask for an alpha firmware update. This point is general Loxone behaviour and was not re-checked in this research, so confirm it before connecting to an installation you depend on. A test Miniserver, or the built-in simulation with no Miniserver at all, avoids the question.

**Keep a backup of the project file** before opening it in a newer version. Projects saved by a newer Config may not open in an older one.

## If you need the stable release on a Mac

Loxone's installation guide still describes the older route: run Windows on the Mac with Parallels, VMware Fusion or Boot Camp, and install the Windows version of Loxone Config there. The guide says Wine does not work. Until the macOS build leaves alpha, this remains the way to run the stable release on a Mac.

## Several versions side by side

[LoxVersions](https://github.com/lucienkerl/LoxVersions) is an unofficial, MIT-licensed menu-bar app that reads Loxone's update feed, shows which Config version is currently Release, Beta or Test, downloads and verifies the official files, and starts each version as its own instance. On macOS it needs macOS 14 or later and Apple Silicon. Its README notes one limit: all Config versions on a Mac share the same settings folder (`~/Library/Application Support/Loxone Config`).

It is a third-party tool, not something Loxone supports. Its README describes Loxone's update feed as carrying Release, Beta and Test levels, so it may show a macOS build changing channel before the downloads page does. That was not checked here.

## Sources

- Loxone downloads page: <https://www.loxone.com/enen/support/downloads/>
- Loxone Config alpha changelog: <https://www.loxone.com/enen/support/changelog-config-alpha/>
- Loxone Config public beta changelog: <https://www.loxone.com/enen/support/loxone-config-public-beta/>
- Loxone Config installation instructions: <https://www.loxone.com/enen/kb/loxone-config-installation-instructions/>
- LoxVersions: <https://github.com/lucienkerl/LoxVersions>
