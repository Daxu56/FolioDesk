![FolioDesk: expandable folders and desktop widgets](FolioDesk-Banner.png)

# FolioDesk for Windows 11

**Platform: Windows 11 only.**

FolioDesk is a free, open-source desktop organizer for Windows. Keep files and shortcuts in expandable folders and personalize your desktop with widgets.

[Download FolioDesk 1.5](https://github.com/Daxu56/FolioDesk/releases/latest) · [Screenshots](docs/screenshots) · [License](LICENSE)

## Highlights

**Expandable folders.** Organize files, folders and shortcuts on the desktop. Choose a shape, size, color and material, and group folders into tabs.

**Widgets.** Add clocks, calendars, weather and music controls. Resize widgets, customize their appearance and stack them to save space.

**Visual search.** Find items by name or extension and open a result directly from the desktop.

**Make it yours.** Choose light or dark surfaces and materials such as Liquid Glass, frosted glass, mica and acrylic.

## What's new in 1.5

The refreshed widget catalog brings four types, 17 designs and 15 new finishes. Widgets adapt their contents as you resize them; Windows 11-style folders add a classic icon and tabbed panel.

[Read the release notes and download the installer, source archive and SHA-256 checksum](https://github.com/Daxu56/FolioDesk/releases/latest).

## See FolioDesk


### Feature demos

These demos show features in an earlier version.

#### Materials

![Changing folder materials](https://github.com/user-attachments/assets/e31265eb-e0a1-4d7b-a0d3-972f498473c7)

#### Visual search

<img width="512" height="288" alt="Searching in a folder" src="https://github.com/user-attachments/assets/66d27e4b-64bd-4c1e-95f2-dee32e33698f" />

## Installation

FolioDesk 1.5 runs on 64-bit Windows 11. Download `FolioDesk-Setup-V1.5.exe` from the release and follow the installer, choosing the suggested content location or another folder. The installer is unsigned.

To update an existing installation, exit FolioDesk from the system tray and run the new installer over it. Keep the proposed file location to preserve your profile, folders and storage locations.

## Getting started

Open the library with `Ctrl + Alt + Space` and drag a folder or widget onto the desktop. Click a folder to expand it; use the tray or right-click menu for options.

Dropping files, folders or shortcuts onto FolioDesk moves them into its storage. Use the return button to move an item back to its original location. Open visual search with `Ctrl + Space` unless you have changed the shortcut.

## Languages

FolioDesk includes English, Spanish, Portuguese, French, German, Japanese, Simplified Chinese and Arabic. Automatic mode follows the Windows language when available; additional language strings can be imported as JSON.

## Source and license

FolioDesk is open source under the [Apache License 2.0](LICENSE). The 1.5 source archive is available with the release. Development requires Node.js LTS on Windows.

From the extracted project folder, run `npm ci` to install dependencies, `npm run dev` for development, `npm test` for tests and `npm run dist` to build the installer.
