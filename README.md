# kanbots-releases

Public release artifacts for the [KanBots](https://kanbots.dev) desktop app, CLI, and MCP server.

The source repository is private; this repo exists only to host installer binaries and auto-updater manifests so the marketing site can link to durable `releases/latest/download/<file>` URLs and the in-app updater can fetch updates without authentication.

## Downloads

See the [latest release](https://github.com/leodavinci1/kanbots-releases/releases/latest) for installers:

- **Linux**: `.AppImage` (universal) or `.tar.xz`
- **macOS**: `.dmg` for Apple Silicon (`arm64`) or Intel (`x64`)
- **Windows**: `.exe` (NSIS installer, x64)

Or grab the canonical URLs that always resolve to the latest version:

```
https://github.com/leodavinci1/kanbots-releases/releases/latest/download/kanbots-<version>-linux-x64.AppImage
https://github.com/leodavinci1/kanbots-releases/releases/latest/download/kanbots-<version>-mac-arm64.dmg
https://github.com/leodavinci1/kanbots-releases/releases/latest/download/kanbots-<version>-win-x64.exe
```

## First launch

The desktop app requires a [Kanbots Cloud](https://kanbots.dev/pricing) sign-in on first launch. Downloads are open; usage is gated.

## How releases are produced

Builds are produced by the `Release desktop` workflow in the private source repo. CI builds for `linux/mac/win` in parallel and publishes a draft release here via a cross-repo token. A human reviews the draft and clicks Publish.

Builds are currently unsigned — macOS users right-click → **Open** the first time; Windows users hit **More info → Run anyway** on SmartScreen.
