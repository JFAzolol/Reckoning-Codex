# Reckoning Codex

An unofficial offline reference and equipment planner for *Warhammer Online — Return of Reckoning*. Created by Azolol and the CYA guild in Return of Reckoning.

**[Download Reckoning Codex 2.2.0 for Windows x64](https://github.com/JFAzolol/Reckoning-Codex/releases/download/v2.2.0/Reckoning-Codex-2.2.0-Windows-x64.zip)** (1.63 GiB)

GitHub’s Latest link stays on 2.0.64 for legacy updaters. Use the direct link above to install 2.2.0.

**Install or upgrade before 28 January 2027 at 14:14 UTC.** The signed installation manifest expires then. Installed copies can still open afterward. The Windows executables do not have an Authenticode signature.

## Get started

Close all copies of Reckoning Codex. Extract the entire ZIP into a writable folder and keep **App** and **feed-…** together. Open **App/Setup220.exe** to install and launch. Windows x64 and Microsoft Edge WebView2 Runtime are required.

**Upgrading from 2.0.71 or later?** Export a backup outside the app folder. Extract into the folder that already contains **App**. Keep the existing files, open **Setup220.exe** inside App and choose **Back up and update**. To roll back, choose **Restore previous** and use your previous launcher.

**Coming from 2.0.69 or earlier?** Extract to a new folder. Keep the old copy separate. The new profile starts empty and cannot import backups from before 2.0.71.

For icons, maps and 3D previews, select interface.myp, art.myp and art2.myp together from your own game folder. Add art3.myp for Ready animation. Text mode works without game files.

[What’s New](WHATS-NEW.md) · [2.2.0 release notes and checksum](https://github.com/JFAzolol/Reckoning-Codex/releases/tag/v2.2.0)

Press **Ctrl + K** to search or **Ctrl + Shift + M** to switch to Mini mode. Select **Pin** to keep the mini window on top.

## What changed

### [2.2.0 · 3D lighting and update notifications](https://github.com/JFAzolol/Reckoning-Codex/releases/tag/v2.2.0)

Equipment and Compare sets now use softer ground shadows, material-specific highlights and smoother Ready loops. All 23 selectable careers and nine body types were tested.

In **Settings → Updates**, choose **Check for updates** or turn on automatic checks at startup and every 24 hours. Checks are off by default. They look at public GitHub releases even when Latest points to an older version. **View release on GitHub** opens the download page. Downloads and installations remain manual.

### [2.1.0 · A modular offline library](https://github.com/JFAzolol/Reckoning-Codex/releases/tag/v2.1.0)

The game tables, interface code and artwork now have separate sources. The build checks these inputs before packaging them into the offline library. Search and guides work without an internet connection.

### [2.0.74 · Sources and software licenses](https://github.com/JFAzolol/Reckoning-Codex/releases/tag/v2.0.74)

**Settings → Credits & Licenses** lists guide images, data sources and software acknowledgments. You can read the complete Microsoft WebView2 license and notices inside the app.

### [2.0.73 · More efficient 3D previews](https://github.com/JFAzolol/Reckoning-Codex/releases/tag/v2.0.73)

Equipment and Compare sets reuse the background and shadows while the camera is still. Graphics data is loaded as needed. Idle animation keeps the existing 15 and 24 FPS settings.

### [2.0.72 · Windows updates and window recovery](https://github.com/JFAzolol/Reckoning-Codex/releases/tag/v2.0.72)

- Install directly or upgrade from 2.0.71. The installer saves a separate copy of the previous profile before switching versions.
- Full and Mini window positions are saved together. If the layout file is damaged, the app tries the previous saved layout on startup.

### [2.0.71 · Personal profiles and guide navigation](https://github.com/JFAzolol/Reckoning-Codex/releases/tag/v2.0.71)

- Save characters, builds, favorites and notes in a new local profile. Export a personal backup, restore a local copy or undo a restore in **Settings → Backup & Recovery**.
- Zoom guide images with the wheel, drag to pan and press **0** to fit. Search equipment by name or ID.
- Find session events in Diagnostics and acknowledgments under Credits & Licenses.

## World map

Open **Maps → World map** in Full layout or choose **Map** in Mini mode. Switching layouts keeps the same destination. Choose a region on the world map, click a city or zone, or jump straight to a destination from the menu. Scroll to zoom and drag to pan. The maps work offline.

## Inside the Codex

- Saved builds with gear, talismans, Renown training, character stats and War Crest costs
- Equipment by career, set and Renown Rank, including weapons, jewelry, cloaks and pocket items
- Dungeons, lair bosses, tactics and loot
- Public Quests, gear sets and collection tracking
- Crafting ingredients, recipes and farming locations on offline maps
- Favorites and personal notes saved on your PC

To move your profile, export a personal backup from 2.0.71 or later and restore it under **Settings → Backup & Recovery** on the other computer.

Created by Azolol and the CYA guild in Return of Reckoning. Thanks to Return of Reckoning, the RoR Wiki and Unreal Guild for permission to use their material. Edited guide images courtesy of Unreal Guild. This is an independent fan project. Third-party material remains subject to its own terms.
