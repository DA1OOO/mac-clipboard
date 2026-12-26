<h1 align="center"><img src="Resources/AppIcon.png" width="60" alt="" align="absmiddle"> Mac Clipboard</h1>

<p align="center">
  <strong>Reuse text and images from your macOS menu bar.</strong><br>
  Press ⌘⇧V to open your history, then Return to paste. Everything stays on your Mac.
</p>

<p align="center">
  <img src="docs/assets/macos.svg" alt="macOS 13+" height="24">&nbsp;<img src="docs/assets/swift.svg" alt="Swift 6" height="24">
  <a href="LICENSE"><img src="docs/assets/license.svg" alt="Apache 2.0" height="24"></a>&nbsp;<img src="docs/assets/local.svg" alt="Local only" height="24">
</p>

<p align="center"><strong>English</strong> · <a href="README.zh-CN.md">简体中文</a></p>

<p align="center">
  <img src="docs/assets/overview.png" width="100%" alt="Copy with ⌘C, open MacClipboard with ⌘⇧V, and press Return to paste the selected item.">
</p>

## Quick start

You’ll need macOS 13 or later, Apple Command Line Tools, and Swift 6. The scripts work without a full Xcode installation.

Run this command from the repository root.

```bash
./Scripts/run.sh
```

MacClipboard runs in the menu bar and has no Dock icon.

1. Copy text or an image in any app, then place the cursor where you want to paste.
2. Press the global shortcut (default `⌘⇧V`) or click the clipboard icon in the menu bar.
3. To find a text item, click the search field and type a keyword.
4. Use the up and down arrows to select an item. Press Return to copy it and try to paste it into the previous app. Click an item to copy it without pasting, or press `Esc` to close the panel.

### Automatic pasting

Pasting with Return requires Accessibility permission. macOS prompts you the first time you try it. Without permission, Return still copies the item to the clipboard.

You can check or request Accessibility permission in Settings.

## Features

- Save plain text and PNG or TIFF images, including screenshots and images copied from a browser. MacClipboard keeps the first 100,000 characters of each text item and skips images larger than 20 MB in PNG format.
- Browse image thumbnails, select one for a larger preview, and copy it back to the clipboard as an image.
- Opening the panel keeps the focus in your app. The selected item expands to show more text.
- Switch between History and Favorites with the left and right arrows. Right-click an item to add it to or remove it from Favorites.
- To paste any of the first ten results directly, use the modifier chosen in Settings with `1` through `9` or `0`.
- Duplicates move to the top of the list. MacClipboard compares text by content and images by a fingerprint of their data.
- Record a custom global shortcut in Settings or restore the default. Changes take effect immediately.
- Delete individual items. In Settings, you can pause monitoring, clear history, or set the limit to 25, 50, 100, 200, or 500 items.
- Store everything locally, with text in JSON files and PNG images in the adjacent `images/` directory.

## Build the app locally

```bash
./Scripts/build-app.sh
open dist/MacClipboard.app
```

The build script creates `dist/MacClipboard.app`. For everyday use, copy the app to `/Applications` or `~/Applications`, then launch it and grant permissions from that location.

The script builds the Swift package in release mode, assembles a standard macOS app bundle, and applies an ad hoc signature for local use. Git ignores both `dist/` and `.build/`.

If macOS blocks the first launch, you can approve the app in System Settings → Privacy & Security.

With ad hoc signing, a rebuild that changes the executable can invalidate an existing permission. After the final build and installation, open System Settings → Privacy & Security → Accessibility. Remove the old entry and add the copy you run. If you run the build directly, select `dist/MacClipboard.app`. Signing with a stable developer identity usually avoids repeated prompts.

## Local data and privacy

MacClipboard saves history in the following file.

```text
~/Library/Application Support/MacClipboard/history.json
```

Favorites are stored separately in `favorites.json` in the same directory. Clearing history keeps your favorites. MacClipboard saves PNG files in the `images/` subdirectory and removes unreferenced images when you delete items or exceed the history limit.

While monitoring is active, MacClipboard reads copied text and images and records the foreground app’s name and identifier when available. Pause monitoring in Settings before copying passwords, tokens, or other sensitive information. **Copy something harmless before resuming** because MacClipboard reads the current clipboard as soon as monitoring starts. You can clear your history at any time.

MacClipboard has no accounts, cloud sync, telemetry, or network requests. It uploads no data. Deleting the local history file leaves the system clipboard unchanged.

Automatic pasting requires Accessibility permission. MacClipboard remembers which app was active when you opened the panel and sends `⌘V` once when that app is in the foreground. It never reads or records text field contents through the Accessibility API.

## Known limitations

- Only plain text and PNG or TIFF images are supported. Keyword search covers text only. Files, rich text, and HTML are unsupported.
- Automatic pasting can fail if the previous app takes too long to return to the foreground or the focused control cannot accept a paste. The item stays on the clipboard.
- MacClipboard does not start automatically at login. Launch it manually after signing in.
- Local history consists of unencrypted JSON and PNG files. Keep these files out of commits and avoid sharing them.

## Architecture

```text
NSPasteboard
    ↓ poll changeCount every 0.5 seconds
ClipboardStore
    ├── ClipboardHistoryRules → deduplication, ordering, and history limits
    ├── HistoryPersistence    → local JSON and PNG files
    └── SwiftUI Views         → search, copy, delete, and settings

StatusBarController → NSStatusItem and an NSPanel that opens without taking focus
GlobalHotKey        → saves the global shortcut and registers changes at runtime
PanelCommandRouter  → handles arrow keys, Return, Esc, and number shortcuts while the panel is open
FocusedInputPaster  → waits for the previous app to return to the foreground and sends ⌘V once
```

The Swift package has three targets.

| Target | Responsibility |
| --- | --- |
| `MacClipboardCore` | Data models and history rules independent of the UI |
| `MacClipboard` | SwiftUI and AppKit menu bar app |
| `MacClipboardSelfTests` | Core logic checks that run without XCTest |

See [AGENTS.md](AGENTS.md) for the directory layout, maintenance guidelines, and verification checklist.

## Project layout

```text
Resources/                      App bundle configuration and icons
Scripts/                        Run, self-test, and build scripts
Sources/MacClipboardCore/       Pure Swift history rules
Sources/MacClipboard/           macOS app, services, and views
Sources/MacClipboardSelfTests/  Self-test entry point
Package.swift                   SwiftPM manifest
```

## Self-tests and development checks

Run the core logic checks from the repository root.

```bash
./Scripts/self-test.sh
```

The self-tests cover the following behaviors.

- Inserting new items at the top and enforcing the history limit.
- Removing duplicates while preserving stable IDs.
- Ignoring blank clipboard entries.
- Moving the selection up and down, including initial selection and list boundaries.
- Tracking source apps, reading older history files, checking image fingerprints and image metadata round trips, and adding or removing favorites.

Use these commands to check the core logic, app build, property list, signature, and Git diff.

```bash
./Scripts/self-test.sh
./Scripts/build-app.sh
plutil -lint Resources/Info.plist
codesign --verify --deep --strict dist/MacClipboard.app
git diff --check
```
