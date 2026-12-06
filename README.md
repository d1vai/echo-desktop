<p align="center"><img src="icon.png" width="128" height="128" alt="echo"></p>

<h1 align="center">echo for Mac</h1>

<p align="center">Say it once. Echo it everywhere.</p>

This repository hosts the installers of the **echo desktop app**. The app is built from a private repository; only the signed and notarized installers are published here, under [Releases](https://github.com/d1vai/echo-desktop/releases).

> The first release is on its way: it is published once Apple has notarized it.

## Download

| Your Mac | Installer |
|---|---|
| Apple silicon (M1 and later) | [echo-mac-arm64.dmg](https://github.com/d1vai/echo-desktop/releases/latest/download/echo-mac-arm64.dmg) |
| Intel | [echo-mac-x64.dmg](https://github.com/d1vai/echo-desktop/releases/latest/download/echo-mac-x64.dmg) |

Not sure which one? Apple menu > About This Mac: "Apple M…" is Apple silicon, "Intel" is Intel. macOS 11 or later.

Open the `.dmg` and drag **echo** to **Applications**.

## What the desktop app adds

- Posts to channels that have no API go out from your own computer and browser instead of a server, which keeps those accounts safer.
- You log in to channels inside the app: no browser extension needed. Logins can be brought over from Chrome, Edge, Brave or Chromium (you confirm each import).
- Chrome extensions for the built-in browser.
- AI agents on your computer (Claude Code or any MCP client) can use echo through `echoctl`, installed with the app:

  ```bash
  claude mcp add echo -- ~/.echo/bin/echoctl mcp
  ```

## Verify a download

Every release has a `latest.json` with the SHA-256 of each installer:

```bash
shasum -a 256 echo-mac-arm64.dmg
```
