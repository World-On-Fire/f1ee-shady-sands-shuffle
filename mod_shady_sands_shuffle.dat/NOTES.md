# Shady Sands Shuffle: world map files

One folder, `mod_shady_sands_shuffle.dat`, holds both copies of the world-map change. FISSION reads the files at the top of the folder. Et Tu reads only `ettu\`. Neither game reads the other's files.

This mod does not add a location. It moves Necropolis and the Hub. The Et Tu copy also adds the South Coast row: tiles 20–23 under the existing 20-tile map.

## What each file does

| Path | Read by | What it is |
| --- | --- | --- |
| `data\mod_shady_sands_shuffle.cfg` | FISSION | Mod name and description. The `name` value matches the folder. |
| `data\worldmap_patch.txt` | FISSION | Partial world map patch. Only the squares listed in it are replaced. |
| `data\city_shady_sands_shuffle.txt` | FISSION | Moves Necropolis and the Hub. Matched by `area_name`. |
| `scripts\gl_shuffle.int` | FISSION | Moves Necropolis and the Hub again on load, so a save keeps the new squares. |
| `scripts_src\gl_shuffle.ssl` | nobody | Source for the FISSION global script. |
| `ettu\data\WORLDMAP.TXT` | Et Tu | Full world map file. sfall uses this instead of the game's copy. Includes tiles 20–23. |
| `ettu\data\CITY.TXT` | Et Tu | Full city file. sfall uses this instead of the game's copy. |
| `ettu\data\wrldmp20.msk`–`wrldmp23.msk` | Et Tu | Walk masks for the South Coast tiles. |
| `ettu\art\intrface\INTRFACE.LST` | Et Tu | Full interface art list. fo1_base's list plus `wrldmp20.frm`–`wrldmp23.frm` at indices 508–511. |
| `ettu\art\intrface\wrldmp20.frm`–`wrldmp23.frm` | Et Tu | South Coast world-map tiles, 350×300. |
| `ettu\scripts\gl_shuffle.int` | Et Tu | Moves Necropolis and the Hub on load. Marks the Hub visited after a Hub map. |
| `ettu\scripts\gl_car.int` | Et Tu | Car parking. Necropolis and the Hub use their new coordinates. |

FISSION loads every `data\worldmap_*.txt` in an enabled mod and applies those squares on top of the base map. `worldmap_patch.txt` is that patch.

Et Tu has no partial merge. `WORLDMAP.TXT` is the whole table: frequencies, encounter-table headers, and tiles 0–23. Tiles 0–19 keep the shuffle edits from `worldmap_patch.txt`, including the City square. Tiles 20–23 are the South Coast row. `num_horizontal_tiles` stays 4, so that row sits under tiles 16–19 and existing town coordinates stay valid. Encounter-table bodies in that file are empty (`enc_00=`), as they were in the file this mod kept. `CITY.TXT` is fo1_base's city file with two `world_pos` values changed. `INTRFACE.LST` is fo1_base's list with four lines added. FISSION does not load tiles 20–23.

## The two towns

Squares are 50 pixels. A town coordinate is the upper-left corner of its square plus 23,22.

| Town | New square | `world_pos` | Old square |
| --- | --- | --- | --- |
| Necropolis | (9, 12) | 473,622 | 1123,672. Tile 11, subtile 1_1. Now the Hub. |
| Hub | (22, 13) | 1123,672 | 873,722. Tile 10, subtile 3_2. Now a City encounter tile. |

FISSION's city file repeats each area's entrances, town-map art, and nameplate row, and changes `world_pos`. Et Tu's city file is the whole list. Vault 13 stays at 823,72, Vault 15 at 1273,72, Shady Sands at 1073,72, and the Raiders at 1123,172. The Shady Sands radscorpion cave stays at 1042,74.

`gl_shuffle.ssl` and `gl_car.ssl` are compiled with `-q -l -p -s -O1`. Et Tu scripts also need `-I` pointed at Et Tu's `Mapper\source\scripts\headers`. The FISSION `gl_shuffle.ssl` compiles with no extra headers. The `.int` files are what the game loads.

## The City square

World position 873,722 is tile 10, subtile 3_2. Squares are 50 pixels, and the map is 4 tiles across.

That square was `Desert,No_Fill,None,None,None,8` in the base game: no encounters, the blank left for the Hub. After the Hub moves it is:

```
3_2=City,No_Fill,Common,Common,Common,0
```

Terrain is City, so an encounter there uses a city map. The rate is Common and the table is 0, the same as the Desert North squares beside it (`3_1`, `3_3`, and the rest of that zone). Scrapheap's world map leaves this square as `Desert,No_Fill,None,None,None,0` because that mod puts a town there. This mod adds no town, so the square is urban instead.

## Other squares the patch sets

These describe encounter zones, not town-marker positions.

- **473,622** (tile 9, subtile 2_0): City, no encounters. Desert around it, including tile 5 subtile 2_5, uses table 9.
- **1123,672** (tile 11, subtile 1_1) and the old Necropolis patch on tile 7: table 8. City terrain north, east, and south of tile 11 subtile 1_1 stays as listed so those squares use table 8.
- **Tile 10**, the old Hub zone: table 0 (Desert North), except subtile 3_2, the City square above. Squares that were already Desert North or Boneyard are left as they were. Tile 10 subtiles 6_0, 6_1, and 6_2 stay on table 8.

## South Coast row

Et Tu only. Tiles 20–23 are one row of four tiles, 1400×300 pixels, under the old southern edge. Tile 20 is `art_idx=508` and `walk_mask_name=wrldmp20`; tiles 21–23 follow as 509–511 and `wrldmp21`–`wrldmp23`. Tiles 20–22 are ocean. Tile 23 is ocean and mountain. Every new subtile uses encounter rate `None`. The FISSION patch does not include this row.

## Install

**FISSION (Fallout 1)**

1. Copy `mod_shady_sands_shuffle.dat` into the game's `mods\` folder.
2. Start the game, quit, and start it again. The second start loads a mod FISSION has just switched on.

**Et Tu**

1. Copy the same folder into Et Tu's `mods\` folder.
2. Add this line to `mods\mods_order.txt` after `fo1_base`:

```
mod_shady_sands_shuffle.dat\ettu
```
