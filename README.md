# SC Loot Tracker (desktop app)

Fan-made Star Citizen loot, blueprint and materials tracker. Not affiliated with CIG.
Your data is saved to a file on your PC, with a dated backup once a day (last 14 kept).

## Run it
1. Unzip this folder somewhere, open a terminal inside it.
2. `npm install`   (downloads Electron, a few hundred MB, once)
3. `npm start`     (opens the app, use this to try it)

## Build an installer to share
`npm run dist`  ->  installer and portable .exe appear in `dist/`.
Send your friend the installer. It is unsigned, so Windows SmartScreen will warn:
click "More info" then "Run anyway".

## Where your data lives
`%APPDATA%\sc-loot-tracker\` : `tracker-data.json`, `item-database.json`, `backups\`
(the Data & backup tab has an "Open data folder" button). It survives reinstalling.

## Move your list from the browser version
Browser version: Data & backup -> Create backup text -> Copy.
Desktop app: same tab -> paste into the box -> Replace my list.

## First launch
Press Update once (about a minute, ~60 MB) to fill autocomplete and blueprints.

## Features (v1.2 to v1.5)
- Tags (Keep / Sell / Scrap / Trade) and notes on each stack, with a tag filter
- Bulk select: move, tag or delete several stacks at once
- Craft list: pick blueprints, see total materials against what you own
- Armor sets: pieces owned per set and what is missing (needs one Update press)
- History: log of adds, removals and moves with a session summary
- CSV export of the inventory
- UEX price estimates behind a manual "Refresh UEX prices" button
- Finder tab (v1.3): UEX shops and prices, wiki blueprint missions with drop chances, links to Cstone and SC Craft Tools
- Loot log (v1.4, v1.5): optional system and place when adding an item (also in quick-add), a "Loot by location" panel and per-item history in the Finder, CSV export
- Planner tab (v1.6): ranks missions by how many blueprints you have not marked as known, using Star Citizen Wiki mission rewards (about 330 mission lookups once, then cached; estimates treat each reward pool as one blueprint from its list)
- Redesign (v1.8): MGS Dynamics logo and icon, five sections (Home, Stuff, Find, Track, Data) with sticky navigation and sub-pages, a Home screen (quick add, session timer, what to farm next, recent loot), remembered add defaults, toast messages, compact rows, shortcuts (Alt+1 to 5, / for search)
- Inventory as a grouped table (size and grade chips, tag pills, value column, Find/Note/Move actions); Blueprints checklist with category and material chips, plus a Cards view; Craft list and Armor sets in the same table style (v1.9.1)
- Materials tab (v1.10): one row per material, quality and location, with quality bands and a minimum-quality setting for craftable checks; ship components show their class (Military, Stealth, Industrial, Civilian, Competition)
- Sessions tab (v1.7): start/stop timer or manual entry, aUEC per hour by activity, CSV export. Planner standing (v1.7): set your rank per giver, filter to missions you can accept, see which rank-ups unlock the most new blueprints
- Quick-add window on `Ctrl+Shift+L` (always on top, works over borderless windowed games)
- Scan decoder window on `Ctrl+Shift+S` (always on top, type a scanner number and see what it is)

## Repo layout
- `main.js`, `preload.js`, `store.js`: Electron shell and disk storage
- `app/index.html`: the tracker UI used by the desktop app
- `app/quick.html`: the small quick-add window
- `web/loot-tracker.html`: the same tracker as a single file for a browser
- `docs/README-for-friend.txt`: end-user install guide to send with the installer
- `.github/workflows/release.yml`: pushing a tag like `v1.0.1` builds the Windows installer and attaches it to a GitHub Release

## Releasing an update
1. Bump `"version"` in `package.json` (for example 1.1.0 to 1.1.1) and push.
2. `git tag v1.1.1` then `git push --tags`.
3. The workflow builds the installer and publishes it, with `latest.yml`, to Releases.
4. Installed copies (installer build only) check on launch, download it, and offer to restart. The portable .exe never auto-updates. The repo must be public for this to work.

## v1.11.0
- Data tab: labelled backups (import, restore, manual) with a Restore button. Restoring takes a snapshot of your current data first.
- Quality field on Home quick-add for materials; Undo now covers materials.
- Planner and Sessions restyled as tables to match the rest of the app.

## v1.12.0
- Inventory rows with a known blueprint show "Scraps into about ..." with the materials you get back. It's an estimate: half of the crafting recipe. Verify in game.

## v1.13.0
- Inventory: select items and press "Scrap total" to see the materials you'd get back. "Add to Materials and remove these items" moves them into the Materials tab (quality unknown) and Undo reverses it.
- Fixed: the Delete button in the selection bar did nothing. It now deletes the selected stacks after a second click, and Undo restores them.

## v1.14.0
- New top-level Missions tab: mission cards grouped by faction, filter and sort by activity (Hauling, Combat, Mining, Salvage and so on), with requirements shown up front (cargo and SCU, enemies, system, where offered). The wiki data has no pickup or drop-off locations, so those show as chosen in game.
- New My Standing tab: set your rank per faction once; the Missions board and Planner use it.
- Home, Finder, Loot by location, History, Data and "Added this patch" restyled to match Inventory and Blueprints, with proper empty states and header status chip.
- Header: database status is now chips under the tabs (version, items, blueprints, missions). Compact mode drops the logo and the button reads "Normal size" while on.
- Find buttons now open a popup with three tabs (Where to get it, Blueprint missions, Scraps into). "Open in Finder" jumps to the full tab; Esc closes it.
- Fixed: horizontal scrolling on phone-width screens.

## v1.14.1
- Fixed: switching between List and Cards on the Blueprints tab did not redraw the list, so the layout broke the next time you ticked a blueprint as known (it only cleared after updating the item database). The view now redraws as soon as you switch.

## v1.14.2
- Blueprints: List now uses the bar layout (one blueprint per row) and Cards shows the same layout in two columns. The old table rows are gone.

## v1.15.0
- Report a bug: new panel on the Data tab and a link in the footer. It opens a prefilled issue on GitHub (needs a free GitHub account) with an optional block of app details: version, database version and counts. No item names or personal data.

## v1.16.0
- New Mining / Salvaging tab with four pages. One download (Star Citizen Wiki and UEX) feeds all of them and is saved on your computer.
- Scan decoder: type a scanner number and it works out what it is and how many rocks (the scanner shows the base number times the rock count). Shows what it sells for, where it spawns, whether your Craft list is short on it, and near misses. Keeps recent numbers and a small scan log.
- Find ore: what your Craft list needs, pick a material, or search by signature. Shows the best places, and the best places that cover several materials at once.
- Salvage: where ship salvage sites are, what is there, the signature numbers, and how likely it is.
- Refinery: enter your ore and SCU and pick Most output, Most profit, Fastest or Balanced. Shows the best station and method per ore, with a one-stop option and a method chart. Base yields per method are community estimates you can edit. Check the in-game quote before you commit.
- Scan decoder window (desktop app): `Ctrl+Shift+S` shows or hides a small always-on-top decoder. It works over the game in borderless windowed mode, not exclusive fullscreen.
- Alt+1 to Alt+7 now switch sections (Mining / Salvaging is Alt+5).

## v1.16.1
- How to use: new button in the header and footer. A short guide for each section, plus a Credits page.
- Home shows a Start here note until the item database is downloaded.
- Clear history is now a red outline button, like the other destructive buttons. Fixed "1 missions" wording, clearer Quick add location text, and "Export sessions CSV".
- Renamed Stuff to My Stuff and Board to Mission board. Find links on Loot by location and the Load a file button are easier to see. On phones the item buttons are larger and always visible.

## Data sources and credits
- Items, blueprints, missions and mining locations: [Star Citizen Wiki API](https://api.star-citizen.wiki), made by the community. Their guidance is to credit them in public projects and not use the data commercially.
- Shop prices, refinery bonuses and methods: [UEX](https://uexcorp.space). Crowdsourced, so it can be wrong or behind the live game.
- Fan-made and free. Not affiliated with or endorsed by Cloud Imperium Games or Roberts Space Industries. Star Citizen and Squadron 42 are their trademarks.

## v1.17.0

- **Import from Game.log (experimental).** Shows a warning the first time, with a "do not show again" box. Reads Star Citizen's log file and lists items you looted, bought, stored, took out or dropped. You tick what to add and pick a location. Looted and bought items start ticked, the rest start unticked. Nothing is added on its own.
- Desktop app: **Import latest session** finds your Game.log (it remembers the folder, or asks once). A session you already imported only shows newer events.
- Item names come from the item database. Run Update item database once to get real names. Until then items show as game codes.
- The log is read on your computer and never uploaded. Handles and account numbers in it are not kept or shown.
- Loot is a best guess from container moves. Stack sizes are not in the log, so quantities start at the number of moves and you can edit them.
- Scan decoder: remove a recent number with its x, or press Clear recent. The pop-out scan window has a Clear button too.

## v1.17.1

- Recent scan numbers are now single pills with the x inside.
- The "N new" badges in list rows are centered instead of stretched.

## v1.18.0

- **In-game overlay (desktop app).** A small always-on-top box with **Scan** and **Add item** tabs. Add item has the item search, location and amount, plus Undo for the last add.
- Turn it on from the Overlay button in the header, the Data page, the Tools menu, or **Ctrl+Shift+O**.
- Hold **F** in game to get the mouse, then click the box. Clicking a text box takes keyboard focus; click the game to give it back.
- **Adjust** lets you move the box (drag the top bar) and resize it (drag the corner). The position is remembered, and it is pulled back on screen if a monitor goes away.
- Works with Star Citizen in Borderless or Windowed mode. Exclusive Fullscreen hides it.

## v1.19.0

- **Session timer fixed.** It now counts up live in hours:minutes:seconds, on the Session page and on Home. It only updated every 15 seconds in whole minutes before, so it looked stuck.
- **Missions this session.** While a session runs, add missions with a count, tick them off when finished, or step the done count up and down. A progress summary shows missions done and units done. Saved sessions keep it, and the sessions CSV has two new columns.

## v1.19.1

- **My standing now uses each faction's own ranks.** It used the Contractor ladder for everyone. Bounty Hunters Guild, Civilian Defense Force, the security companies, the hauling companies, Recco Battaglia and Wikelo now show their own rank names, and the mission data's own standing names override them when it has them. Factions whose ranks are not published yet keep the generic ladder with a note saying so.
- **Add to session** button on Mission Board cards and Planner rows. It starts a Missions session if none is running, and adding the same mission again raises its count.

- **No automatic downloads.** The app never downloads anything until you press the green **Update item database** button. That button now does everything: items and blueprints, UEX prices, mining data and mission data. Each also keeps its own Refresh button.

## v1.21.2
- Find > Finder, "Loot locations" card: it now has a "Where to look: Open in Loot Verse" link for any item with a game class name, with a short note on what the site shows. Your own log still appears above it.
- The old line saying no public source lists drop locations only shows for items Loot Verse can't be linked.

## v1.21.1
- Item Finder and the Find window: an "Open in Loot Verse" button opens that item on loot-verse.com, which shows where it spawns in the game world (loose items, racks, crates, NPC and mission drops, with chances) and the UEX shop list.
- The button appears for items that have a game class name in the database, so run Update Database if you don't see it. It is only a link. Nothing from Loot Verse is copied into the app, because the site has no public data feed and its terms don't say copying is allowed.
- Loot Verse is credited in the footer.

## v1.21.0
- My Stuff > Inventory: under each location, items are grouped into collapsible sections by category, then by item type (Armor > Undersuit, Weapon > Primary). A category with only one type skips the type level.
- Each header shows its stack count, sell value and how many items in it are selected.
- Collapse all / Expand all folds every category. Collapse types / Open types folds the type level only.
- Group by category switches grouping off for the old flat list, which is also the way to sort across a whole location.
- Which sections you folded is remembered between sessions. Typing in the search box opens every match, so nothing is hidden from a search.
- Select all shown still selects every matching stack, including ones inside folded sections.

## v1.20.3

- **Mining and Salvage data updates again.** The Star Citizen Wiki fills in mining data a few days after a new game version appears, so for the newest version (4.10.3) it returned no locations and the download failed with a connection-style error. The app now uses the newest game version that has mining data, and the Mining bar says which version that is, for example "game version 4.10.2: the wiki has not published 4.10.3 mining data yet, so Refresh again later". When the wiki catches up, Refresh switches to the new version by itself. Your saved data is never replaced by an empty download. If no recent version has data, the message says so instead of blaming your connection.

## v1.20.2

- **Quick add overlay:** the search results (and the Location list) now scroll instead of stopping at a few rows. Up to 80 matches are listed, the arrow keys keep the highlighted row in view, and the mouse wheel or the thin scrollbar works while you hold F.

## v1.20.1

- **Rank names fixed:** the mission data uses its own generic rank names (for example "Jr. Runner" for Covalex, or Contractor names for Eckhart), and these were overwriting the names from the game. Every faction whose ladder has been checked in game now keeps those names. The data's names are only used for factions that are not checked yet.

## v1.20.0

- The green button is now called **Update Database**, and every place that mentions it uses the new name.
- **My standing:** the "N missions · N open to you" line on each faction card is now a link. It opens the Mission board filtered to that faction, and to what you can accept when you have set your rank. A "Showing only <faction>" chip on the board removes the filter.
- **Rank names:** factions whose mission data names only some ranks now borrow the matching known ladder to fill the gaps (for example ArcCorp's missing top rank), instead of showing "Rank 6". Rank labels are no longer abbreviated to "Contr." and "Jr.", and placeholder entries such as "<= PLACEHOLDER =>" are hidden.
- **Rank ladders checked against the game:** all 15 factions that are live in the in-game Rep screen now use the names shown there. Adagio, Citizens for Prosperity, Foxwell, Headhunters, Intersec, Shubin and United Wayfarers use the Neutral to Elite Contractor ladder (Foxwell was wrongly on the security ladder), Northrock uses the Tracker ladder, and Eckhart, Covalex, Red Wind, Bounty Hunters Guild, CDF, Recco and Wikelo keep their own. Guessed ladders for factions that are not live yet were removed; those show the generic ladder, or the names from the mission data.
- **Set your rep part-way through a rank:** each card has a bar slider for how full your current rank is, plus a "Rep to fill" box. With both set, the card estimates how many missions you need to reach the next rank, using the rep paid by missions you can already accept. "Calibrate from one mission" works out the rep to fill a bar from one mission's rep and how far the bar moved. Both values are saved and included in backups.
