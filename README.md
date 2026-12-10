# EarthMC Map Addon 简体中文版

> 本仓库是 [JR1258/EarthMC-Map-Addon](https://github.com/JR1258/EarthMC-Map-Addon) 的**简体中文汉化衍生版本**（[agsd56/EarthMC-Map-Addon-Chinese](https://github.com/agsd56/EarthMC-Map-Addon-Chinese)），遵循原项目的 **Apache License 2.0** 开源协议（详见 [LICENSE](LICENSE)）。
>
> **相对于上游原版的修改说明：**
> - 将界面相关 Java 源码文件中的硬编码界面文本替换为简体中文（每个修改文件顶部均带有修改声明，未改动功能逻辑）；
> - 新增 `src/main/resources/assets/townymapaddon/lang/zh_cn.json`（按键绑定中文语言文件）；
> - 修改 `src/main/resources/fabric.mod.json`（更新模组名称与中文衍生版简介，并关闭 `update_checker`）；
> - 修改 `build.gradle`（添加 `options.encoding = 'UTF-8'` 以支持中文字面量编译）。

---

EarthMC Map Addon is a client-side EarthMC map extension for Xaero’s World Map and Xaero’s Minimap. It overlays EarthMC Towny data directly onto your in-game maps, making it much easier to read towns, nations, players, borders, claims, and useful Towny status information without leaving Minecraft.

## Features

- Displays EarthMC town claims on Xaero’s World Map.
- Optional Squaremap background layer for a fuller EarthMC map view.
- Right-click town info popup with mayor, nation, residents (with inactive-resident count), gold, claimed chunk count, open/public status, and founded date.
- Info panel under the minimap: your current town & nation, nearby players with live distance (a player who leaves view stays listed in red at their last-known spot briefly), and the nearest town when you're in the wilderness — each line individually toggleable. It anchors below Xaero's own info so it never overlaps.
- Search for towns, nations, and players from the map UI.
- Nation search includes capital, king, residents, nation bonus, chunk count, balance, outlaws, and enemies.
- Player search can show online, offline, hidden, last-known, town, nation, and role information when available.
- Favorite towns and quickly jump back to them from the map toolbar.
- Create Xaero waypoint routes to towns and selected map targets.
- Online player dots on the world map and minimap, colored by relation:
  - Town members
  - Nation members
  - Other players
- Configurable player name and town/nation label visibility ranges.
- Nation capital stars.
- Real-world country and state border overlays for EarthMC.
- Configurable border thickness and town fill opacity.
- Town status map modes: public towns, open towns, towns for sale, and towns without nations.
- Optional RGB/custom-color status highlighting.
- Persistent multi-group chunk counter for planning claims or regions.
- Right-click drag selection for chunk counting.
- Minimap town overlays, town names, player dots, chunk grid options, and Squaremap support.
- Wilderness player alert for nearby outsiders on the minimap.
- Optional hiding of the minimap in the Nether.
- Searchable, sectioned Mod Menu settings screen (General / Minimap / World Map / Players / Info Display / Advanced) with a per-row Reset button and right-click to cycle a setting backward.
- EarthMC-only mode so the addon only activates on servers containing `earthmc.net`.
- `/townymap refresh` command to manually refresh town claims.
- Client commands for quickly toggling towns, players, and Squaremap background.

## Commands

- `/townymap refresh`  
  Refreshes town claims from EarthMC/Squaremap.

- `/townymap towns true|false`  
  Enables or disables town borders.

- `/townymap players true|false`  
  Enables or disables online player rendering.

- `/townymap squaremap-background true|false`  
  Enables or disables the Squaremap background layer.

## Notes

This mod is made specifically for EarthMC and is designed to work with Xaero’s World Map and Xaero’s Minimap. Most data is pulled from EarthMC’s public map/API data and cached or refreshed automatically while playing.

The town "X / max claims" display and the Overclaim map mode are temporarily disabled: EarthMC's API currently counts inactive residents toward a town's claim limit, so the calculated maximum is wrong. They will return once the API exposes active-resident counts (expected in ~2 weeks). The town info popup shows the actual claimed chunk count in the meantime.
