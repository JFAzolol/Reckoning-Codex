# What's New in Reckoning Codex

**[Download Reckoning Codex 2.2.0 for Windows x64](https://github.com/JFAzolol/Reckoning-Codex/releases/download/v2.2.0/Reckoning-Codex-2.2.0-Windows-x64.zip)** (1.63 GiB)

GitHub’s Latest link stays on 2.0.64 for legacy updaters. Use the direct link above to install 2.2.0.

**Install or upgrade before 28 January 2027 at 14:14 UTC.** The signed installation manifest expires then. Installed copies can still open afterward. The Windows executables do not have an Authenticode signature.

## Get started

Close all copies of Reckoning Codex. Extract the entire ZIP into a writable folder and keep **App** and **feed-…** together. Open **App/Setup220.exe** to install and launch. Windows x64 and Microsoft Edge WebView2 Runtime are required.

**Upgrading from 2.0.71 or later?** Export a backup outside the app folder. Extract into the folder that already contains **App**. Keep the existing files, open **Setup220.exe** inside App and choose **Back up and update**. To roll back, choose **Restore previous** and use your previous launcher.

**Coming from 2.0.69 or earlier?** Extract to a new folder. Keep the old copy separate. The new profile starts empty and cannot import backups from before 2.0.71.

For icons, maps and 3D previews, select interface.myp, art.myp and art2.myp together from your own game folder. Add art3.myp for Ready animation. Text mode works without game files.

## Version history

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

### 2.0.70 · Internal installation tests

This build was used to test installation, upgrades and rollback. It was never distributed. You can go directly to 2.0.72.

### [2.0.69 · Guide images and equipment previews](https://github.com/JFAzolol/Reckoning-Codex/releases/tag/v2.0.69)

Created by Azolol and the CYA guild in Return of Reckoning.

- Browse 651 edited guide images across 148 guides. Click outside an enlarged picture to return to the same image.
- Find dungeon encounters by category icons. Read revised tactics, crafting notes, Ward requirements and set bonuses. Combined item effects now show separate values.
- Compare equipment with improved weapon placement and Ready previews. Some poses and gameplay values are approximate.
- Export personal changes in a smaller JSON backup. Older backups can still be imported. Share Copy has been removed.
- The original book colors now carry through to small Windows icons. The home background is restored.

**Windows ZIP SHA-256** `eccfa4d387f0d3f22c2b2accf101a0b777f255447da0961f93e206f4c39bfcf3`

### Highlights through 2.0.64

- **Home** puts search and My Favorites together. Open **Maps** for World map and Zone maps, or **Guides** for Set guides and Public Quests.
- **Weapon previews** use local game textures for 2,386 of the 2,389 selectable items, including all 375 shields. Some previews use a shared or substitute model.
- **RoR Builder** lists 23 careers, including Bright Wizard and Sorcerer. Older Archmage builds remain stored locally and are hidden from the list.
- **Compare sets** lets you mix armor, jewelry, weapons and shields on both sides. Compare stats and active set bonuses. Use **Idle** to pause either character.
- **Equipment** lists 41 armor set families across Tiers 1–8.
- **Crafting** groups 350 entries under four tabs. Use the stat filter to narrow down fragments.

### [2.0.64 · A new look for Home, Library and RoR Builder](https://github.com/JFAzolol/Reckoning-Codex/releases/tag/v2.0.64)

The new red shield and open book identify Reckoning Codex on Windows, in the app and on the browser tab.

- **Home** keeps search and My Favorites together. Press **Ctrl + K** to start a search. Select **Mini mode** in the top bar or use **Ctrl + Shift + M** to switch layouts.
- **Library** has a collapsible **Sidebar** and a **Filters** button for zone, level and sort order. The button shows how many options have changed.
- **Maps** opens World map or Zone maps. **Guides** contains Set guides and Public Quests. Open **More (•••)** for Item index, New entry and Share copy.
- **RoR Builder** adds zoom buttons and a softer background. Hover over a 3D model to see which textures loaded. In **Compare sets**, each character has its own camera controls.
- **What’s New** opens at the latest changes. Scroll through earlier notes while keeping the close button in view.

Windows checks local RoR folders automatically. To link game files manually, use the game files button in RoR Builder and select **art.myp** and **art2.myp** together. Your files stay on your device.

### [2.0.63 · Armor textures and weapon comparisons](https://github.com/JFAzolol/Reckoning-Codex/releases/tag/v2.0.63)

In **RoR Builder → Compare sets**, try a weapon and shield on one side and a two-handed weapon on the other. The table shows block rating, DPS and speed by slot alongside equipment stats and active set bonuses. Ranged weapons are available to eligible careers.

Choosing a two-handed weapon clears that side’s off-hand slot. Changing careers clears both weapon selections. Comparisons leave your saved build unchanged.

**Equipment** and **Compare sets** now read higher-resolution armor textures and masks from a compatible **art2.myp**. Windows checks local RoR folders automatically. If **Link game files** appears, select **art.myp** and **art2.myp** together in your game folder. The files stay on your device. Some belts use shared details or a waist overlay. Dyes, lighting and fit may differ from the game.

### [2.0.62 · In-game weapon and shield textures](https://github.com/JFAzolol/Reckoning-Codex/releases/tag/v2.0.62)

In **RoR Builder → Equipment**, weapons and shields can now show colors and patterns from your local game files. Shields face outward so you can see the design. For example, equip **Shieldbearer’s Aspis of Anathema** on a Black Guard to see its red and gold pattern.

Windows checks the RoR folder on local drives. If **Link game files** appears, select **art.myp** and **art2.myp** together in your Return of Reckoning folder. The files stay on your device. You can still use the Codex without a game installation.

The preview supports base textures for all 375 shields. Some items share models, and the three Gifts still use illustrations. Dyes, lighting and layered effects may differ from the game.

### [2.0.61 · Shield alignment and offline previews](https://github.com/JFAzolol/Reckoning-Codex/releases/tag/v2.0.61)

Equipment corrects sideways shields, displaced weapons and a miniature bow. If the matching model is unavailable, the preview shows a substitute labeled **Approximate model**. These visual changes leave your equipment and stats unchanged.

### [2.0.60 · Local weapon models](https://github.com/JFAzolol/Reckoning-Codex/releases/tag/v2.0.60)

RoR Builder can load models for 834 additional weapons from a compatible **art2.myp**. Windows checks the RoR folder on local drives. If needed, use **Link art2.myp** in Equipment. Game files stay on your device.

### [2.0.59 · Weapon finishes](https://github.com/JFAzolol/Reckoning-Codex/releases/tag/v2.0.59)

RoR Builder now highlights the edges of blades and other weapons using the shape of the model. This removes the repeating stripes on metal surfaces. Four more weapons have 3D previews.

### [2.0.58 · Career choices in RoR Builder](https://github.com/JFAzolol/Reckoning-Codex/releases/tag/v2.0.58)

Career menus now offer 23 choices. **Bright Wizard** and **Sorcerer** appear without realm labels. Archmage is hidden from the menus, including **New build** and **Compare sets**. Existing Archmage builds stay in local storage with their equipment intact and are hidden from the saved builds list.

### [2.0.57 · Animated equipment previews](https://github.com/JFAzolol/Reckoning-Codex/releases/tag/v2.0.57)

In **RoR Builder**, select **Idle** to play or pause the offline animation. Weapons and shields follow the hands as the character moves. In **Compare sets**, each preview has its own control. The animation respects reduced motion preferences. Poses and grips are approximate.

### [2.0.56 · Crafting and character previews](https://github.com/JFAzolol/Reckoning-Codex/releases/tag/v2.0.56)

Open **Library → Crafting** to browse 350 entries across Apothecary, Liniments, Talismans and Fragments. Filter fragments by stat or skill level. Archmage now appears as **Sorcerer (Order)** and the Dark Elf career as **Sorcerer (Destruction)**. Their gear and saved builds remain separate. The static 3D preview also uses different resting angles for each hand.

### [2.0.55 · Weapon grips and armor models](https://github.com/JFAzolol/Reckoning-Codex/releases/tag/v2.0.55)

More armor pieces now have models in RoR Builder. Weapons and shields use separate hand positions, and ranged weapons can appear on the back of a melee loadout. Some models are unavailable. Materials, dyes and weapon grips remain approximate.

### [2.0.54 · 3D character previews](https://github.com/JFAzolol/Reckoning-Codex/releases/tag/v2.0.54)

The 3D preview has new lighting, shadows and a stone floor. Hide the helm or cloak to inspect the rest of the outfit without changing stats. You can still switch to portraits in Equipment and Compare sets.

### [2.0.53 · Mix and match set pieces](https://github.com/JFAzolol/Reckoning-Codex/releases/tag/v2.0.53)

Build two combinations side by side using the equipment slots around each character. Change armor or jewelry on either side to see which set bonuses activate and how the totals change. Comparisons are temporary and leave your saved build unchanged.

### [2.0.52 · Compare armor sets](https://github.com/JFAzolol/Reckoning-Codex/releases/tag/v2.0.52)

Open **RoR Builder → Compare sets** to compare two complete sets for the same career. The difference column shows B minus A. Toggle set bonuses to see their contribution. The comparison excludes base stats, Renown, talismans and conditional effects.

### [2.0.51 · Armor from Tier 1 to Tier 8](https://github.com/JFAzolol/Reckoning-Codex/releases/tag/v2.0.51)

Equipment now lists 41 armor set families across all eight tiers for each of the 24 careers. The 22 added families include Devastator and Annihilator. Check individual pieces, rank requirements and available bonuses, or equip a set in RoR Builder.

### [2.0.50 · Gold Bag difficulty filters](https://github.com/JFAzolol/Reckoning-Codex/releases/tag/v2.0.50)

In Set Guides, choose **Hard**, **Normal** or **Hard + Normal** for Carnage, Havoc, Mayhem and Ruin. Hard remains the default. The other options include 133 Normal PQs with a lower Gold Bag chance, based on their recorded reward grade. The set map follows your selection. Reset returns to Hard.

### [2.0.49 · Gold Bag farming maps](https://github.com/JFAzolol/Reckoning-Codex/releases/tag/v2.0.49)

Set Guides and set maps now focus on 146 Hard Public Quests across seven sets. The full Public Quests library still lists all 406 encounters. Beastlord hunts remain separate. Individual Gold Bags are not guaranteed.

### [2.0.48 · RoR Builder and library navigation](https://github.com/JFAzolol/Reckoning-Codex/releases/tag/v2.0.48)

Builds is now RoR Builder. Browse All entries by category, compare dungeon entrances, ranks and realms, and filter grouped lists. Updated spacing and translucent backgrounds make the library easier to scan.

Hover over a set in Set Guides to preview career bonuses. Open Bonuses & gear to inspect individual pieces.

### [2.0.47 · 3D equipment preview (beta)](https://github.com/JFAzolol/Reckoning-Codex/releases/tag/v2.0.47)

Open **Builds** and select a career. Drag the model to rotate it, scroll to zoom and use **Reset** to return to the starting view. Choose **Portrait** to switch back.

All 24 careers have offline 3D previews. The preview has model matches for 4,321 of 7,506 equipment entries checked. Unsupported slots appear under **Not shown**. Starter gear fills empty slots. Weapon placement, materials and dyes are approximate.

### [2.0.46 · Combat stats and career portraits](https://github.com/JFAzolol/Reckoning-Codex/releases/tag/v2.0.46)

Choose equipment around your career portrait. **Combat**, **Offense**, **Resists** and **Stats** show defenses, critical chances, damage bonuses, mitigation and attribute breakdowns. These are estimates before opponent modifiers, temporary buffs, tactics and procs.

### [2.0.45 · Character sheet and equipment costs](https://github.com/JFAzolol/Reckoning-Codex/releases/tag/v2.0.45)

Select an attribute to see its base value and contributions from gear, talismans, sets and Renown. Expand **Equipment cost** to check War Crests by slot and any additional currencies. Prices use [Unreal Guild’s per-piece list](https://www.unrealguild.com/armour-cheatsheet) and catalog vendors.

### [2.0.44 · Build planner](https://github.com/JFAzolol/Reckoning-Codex/releases/tag/v2.0.44)

Open **Builds** to plan rank 40 equipment for all 24 careers. Equip a set, swap pieces, add talismans and spend up to 80 Renown points. Duplicate a build to try a different setup. Builds save locally and are included in personal backups.

### [2.0.43 · Pocket items at every rank](https://github.com/JFAzolol/Reckoning-Codex/releases/tag/v2.0.43)

The catalog now includes 420 pocket item entries across all ranks. Filter by career and use, compare Explorer’s Kit bonuses and open 38 linked picture guides. Some entries have no confirmed source.

### [2.0.42 · Cloaks and pocket items](https://github.com/JFAzolol/Reckoning-Codex/releases/tag/v2.0.42)

Browse rank 40 cloaks by set and RR. Pocket items are grouped by rank and use, with the existing walkthroughs under **Guides**.

### [2.0.41 · Jewelry by set and Renown Rank](https://github.com/JFAzolol/Reckoning-Codex/releases/tag/v2.0.41)

Find matching jewelry by set or RR and preview bonuses on hover. Seasonal rings, standalone pieces and older items have separate groups.

### [2.0.40 · Weapons by Renown Rank](https://github.com/JFAzolol/Reckoning-Codex/releases/tag/v2.0.40)

Browse weapons by Renown Rank and source, filter by an exact RR requirement or search for a particular weapon.

### [2.0.39 · Weapons and set bonuses](https://github.com/JFAzolol/Reckoning-Codex/releases/tag/v2.0.39)

Filter rank 40 weapons by career, slot and source. Hover over a set in **Gear** to preview bonuses for your selected career.

### [2.0.38 · Rank 40 armor and jewelry](https://github.com/JFAzolol/Reckoning-Codex/releases/tag/v2.0.38)

Find armor sets by tier and career in **Equipment**. The new **Jewelry** tab lists rings and accessories with their stats, set bonuses and known sources.

### [2.0.37 · More potion durations](https://github.com/JFAzolol/Reckoning-Codex/releases/tag/v2.0.37)

Duration labels distinguish values matched to client abilities from estimates based on related items. Legacy tiers show historical values.

### [2.0.36 · Potions, liniments and talismans](https://github.com/JFAzolol/Reckoning-Codex/releases/tag/v2.0.36)

Check effects and durations on hover. Recipes show examples, while the item index lets you inspect individual variants.

### [2.0.35 · Equipment tooltips](https://github.com/JFAzolol/Reckoning-Codex/releases/tag/v2.0.35)

Hover over equipment in boss loot, set guides and Public Quest rewards to see item stats, requirements and talisman sockets offline.

### [2.0.34 · World map in Full layout](https://github.com/JFAzolol/Reckoning-Codex/releases/tag/v2.0.34)

Full and Mini layouts share your selected map destination. You can switch layouts without having to find the zone again.
