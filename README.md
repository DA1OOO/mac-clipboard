# Mac Clipboard

<p align="center"><strong>English</strong> · <a href="README.zh-CN.md">简体中文</a></p>

<p align="center">
  <img src="Resources/AppIcon.png" alt="MacClipboard app icon" width="180">
</p>

MacClipboard is a lightweight clipboard history manager that runs locally in the macOS menu bar.

Search and reuse text and images you’ve copied from any app. Open your history from the menu bar or with a global shortcut. MacClipboard has no accounts, cloud sync, telemetry, or network requests.

<p align="center">
  <img src="image.png" alt="MacClipboard history panel" width="560">
</p>

## Features

- Save plain text and PNG or TIFF images, including screenshots and images copied from a browser. MacClipboard keeps the first 100,000 characters of each text item and skips images larger than 20 MB in PNG format.
- Open your history with the clipboard icon in the menu bar or press `⌘⇧V`.
- Record a custom global shortcut in Settings. Changes take effect immediately.
- Open the panel without taking focus away from your app. Click the search field to filter items, use the up and down arrows to expand the selected preview, or click an item to copy it.
- Switch between History and Favorites with the left and right arrows. Right-click an item to add it to or remove it from Favorites.
- Browse image thumbnails, select one for a larger preview, and copy it back to the clipboard as an image.
- Press Return to copy the selected item and try to paste it into the previous app. To paste any of the first ten results directly, use the modifier chosen in Settings with `1` through `9` or `0`.
- Duplicates move to the top of the list. MacClipboard compares text by content and images by a fingerprint of their data.
- Delete individual items, clear your history, or pause monitoring.
- Keep up to 25, 50, 100, 200, or 500 items.
- Store everything locally, with text in JSON files and PNG images in the adjacent `images/` directory.

MacClipboard does not preserve files, rich text, or HTML.

## Requirements

- macOS 13 or later
- Apple Command Line Tools
- Swift 6

The build scripts work without a full Xcode installation.

## Quick start

Run the app from source at the repository root.

```bash
./Scripts/run.sh
```

MacClipboard appears in the menu bar and stays out of the Dock. Copy some text, then click the clipboard icon or press `⌘⇧V` to see your history.

## Build the app locally

```bash
./Scripts/build-app.sh
open dist/MacClipboard.app
```

The script creates the app at the path below. For everyday use, copy it to `/Applications` or `~/Applications`, then launch it and grant permissions from that location.

```text
dist/MacClipboard.app
```

The script builds the Swift package in release mode, assembles a standard macOS app bundle, and applies an ad hoc signature for local use. Git ignores both `dist/` and `.build/`.

If macOS blocks the first launch, you can approve the app in System Settings → Privacy & Security.

Pasting with Return requires Accessibility permission. macOS prompts you the first time you try it. Without permission, Return still copies the item to the clipboard.

With ad hoc signing, a rebuild that changes the executable can invalidate an existing permission. After the final build and installation, open System Settings → Privacy & Security → Accessibility. Remove the old entry and add the copy you run. If you run the build directly, select `dist/MacClipboard.app`. Signing with a stable developer identity usually avoids repeated prompts.

## Usage

1. Launch MacClipboard.
2. Copy text or an image in any app, then place the cursor where you want to paste.
3. Press the global shortcut (default `⌘⇧V`) or click the clipboard icon in the menu bar.
4. To filter your history, click the search field and type a keyword.
5. Use the up and down arrows to select an item. Press Return to copy it and try to paste it into the previous app. Click an item to copy it without pasting, or press `Esc` to close the panel.

In the panel’s Settings, you can check or request Accessibility permission, record a new global shortcut, restore the default shortcut, adjust the history limit, pause monitoring, or clear your history.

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

## Local data and privacy

MacClipboard saves history in the following file.

```text
~/Library/Application Support/MacClipboard/history.json
```

Favorites are stored separately in `favorites.json` in the same directory. Clearing history keeps your favorites. MacClipboard saves PNG files in the `images/` subdirectory and removes unreferenced images when you delete items or exceed the history limit.

While monitoring is active, MacClipboard reads copied text and images and records the foreground app’s name and identifier when available. Pause monitoring in Settings before copying passwords, tokens, or other sensitive information. **Copy something harmless before resuming** because MacClipboard reads the current clipboard as soon as monitoring starts. You can clear your history at any time.

MacClipboard makes no network connections and uploads no data. Deleting the local history file leaves the system clipboard unchanged.

Automatic pasting requires Accessibility permission. MacClipboard remembers which app was active when you opened the panel and sends `⌘V` once when that app is in the foreground. It never reads or records text field contents through the Accessibility API.

## Project layout

```text
Resources/                      App bundle configuration and icons
Scripts/                        Run, self-test, and build scripts
Sources/MacClipboardCore/       Pure Swift history rules
Sources/MacClipboard/           macOS app, services, and views
Sources/MacClipboardSelfTests/  Self-test entry point
Package.swift                   SwiftPM manifest
```

## Known limitations

- Only plain text and PNG or TIFF images are supported. Files, rich text, and HTML are unsupported.
- Automatic pasting can fail if the previous app takes too long to return to the foreground or the focused control cannot accept a paste. The item stays on the clipboard.
- MacClipboard does not start automatically at login. Launch it manually after signing in.
- Local history consists of unencrypted JSON and PNG files. Keep these files out of commits and avoid sharing them.
