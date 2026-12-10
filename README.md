# Camelas WoW Companion

**Dungeon maps, fishing, and auction prices for World of Warcraft Forever.**

[**Download Camelas WoW Companion for Windows**](https://github.com/caioklein/Camelas-WoW-Companion/releases/latest)

## Get started

1. Download the standalone **Camelas-WoW-Companion-windows-x64.exe**. To install the dungeon addon too, download the bundle and extract it somewhere you can find again.
2. Copy **DungeonMapPositionTracker** from the bundle's **AddOns** folder to your WoW Forever `Interface\AddOns` folder. Restart WoW and enable the addon. Install and enable **Auctionator** for Money Maker.
3. Open the companion. If you have an older build, keep its `data` folder beside the new EXE to carry over your settings and price history.

The companion checks for releases at startup. Use **Check for updates** to check on demand. New versions install in place and restart the app. An active Fishing Mode session can finish first.

## In the companion

### Dungeon Maps

Press **M** in a dungeon to see its parchment map. Use **Route** for the suggested path, click a boss skull to see the route to that boss, or use a stair marker to change floors. Keep the companion running and the minimap visible for live player tracking. The camel minimap button lets you browse supported maps from anywhere.

The latest bundle includes Dungeon Map Position Tracker 1.1.6. The companion recognizes Scholomance's entrance on floor 1 and checks walkable surfaces in Lower Blackrock Spire when the minimap shows overlapping terrain. With Questie and QuestieDB enabled, choose **Quests** on a 2D map to see active objectives. Verified locations appear as map pins.

![Dungeon Maps tab displaying the Deadmines parchment map and live tracking controls](docs/screenshots/dungeon-maps.png)

### Money Maker

Open Money Maker and click **Select AddOns folder** to point it at your WoW Forever `Interface\AddOns` folder. Run a full scan in Auctionator, then type `/reload` in WoW to save it. Money Maker picks up the saved prices automatically. **Refresh Auctionator** checks again on demand.

Click a table heading to sort prices or trends, favorite items you watch, and click a buyout to see its price history. Right-click a crafted item and choose **Crafting cost** to compare its materials with the estimated sale value.

Money Maker saves its own copy of each imported scan. Let WoW save each scan you want to keep.

![Money Maker tab showing ore prices, price changes, and a favorite item](docs/screenshots/money-maker.png)

### Fishing

Open Fishing, select the playback device WoW uses, and make your first cast. Press **F9** to start or stop Fishing Mode. Keep WoW in the foreground while fishing. **Preview only** lets you check whether bite detection is working.

![Fishing tab showing the start button, playback settings, and session log](docs/screenshots/fishing.png)

## Credits

Game artwork and data are from Blizzard Entertainment. The hand-painted maps are by [Santiago Reyes](https://asguevara433.wixsite.com/srmaps). The dungeon addon includes map and route data from OpenMap and [Forever Dungeon Routes](https://github.com/Checkov23/ForeverDungeonRoutes), with their MIT notices in the addon folder.
