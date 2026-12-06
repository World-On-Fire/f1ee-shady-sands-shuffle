# Shady Sands Shuffle: world map files

One folder, `mod_shady_sands_shuffle.dat`, holds both copies of the world-map change. FISSION reads the files at the top of the folder. Et Tu reads only `ettu\`. Neither game reads the other's files.

This mod does not add a location. It moves four towns that are already in the game.

## What each file does

| Path | Read by | What it is |
| --- | --- | --- |
| `data\mod_shady_sands_shuffle.cfg` | FISSION | Mod name and description. The `name` value matches the folder. |
| `data\worldmap_patch.txt` | FISSION | Partial world map patch. Only the squares listed in it are replaced. |
| `data\city_shady_sands_shuffle.txt` | FISSION | Moves Vault 13, Shady Sands, the Raiders, and Vault 15. Matched by `area_name`. |
| `ettu\data\WORLDMAP.TXT` | Et Tu | Full world map file. sfall uses this instead of the game's copy. |
| `ettu\data\CITY.TXT` | Et Tu | Full city file. sfall uses this instead of the game's copy. |
| `ettu\scripts\gl_car.int` | Et Tu | Car parking. The four towns use their new coordinates. |
| `ettu\scripts\DUC.int` | Et Tu | Duc's escort to Shady Sands. Travel time uses 623,72. |
| `ettu\scripts\LANCE.int` | Et Tu | Lance's escort to Shady Sands or the Raiders. |

FISSION loads every `data\worldmap_*.txt` in an enabled mod and applies those squares on top of the base map. `worldmap_patch.txt` is that patch.

Et Tu has no partial merge. `WORLDMAP.TXT` is the whole table: frequencies, encounter-table headers, and all 20 tiles. The tile edits match `worldmap_patch.txt`, including the City square and the four vacated town squares. Encounter-table bodies in that file are empty (`enc_00=`), as they were in the file this mod kept. `CITY.TXT` is fo1_base's city file with five `world_pos` values changed.

## The four towns

Squares are 50 pixels. A town coordinate is the upper-left corner of its square plus 23,22. Mariposa stays at square column 3, row 1 (173,72).

| Town | New square | `world_pos` | Old square, now an encounter tile |
| --- | --- | --- | --- |
| Vault 13 | (9, 1) | 473,72 | 823,72. Tile 2, subtile 2_1. Mountain, Rare, table 4 (Mountain Vault). |
| Shady Sands | (12, 1) | 623,72 | 1073,72. Tile 3, subtile 0_1. Desert, Common, table 5 (Desert Shady). |
| Raiders | (13, 3) | 673,172 | 1123,172. Tile 3, subtile 1_3. Desert, Uncommon, table 6 (Desert Raiders). |
| Vault 15 | (15, 1) | 773,72 | 1273,72. Tile 3, subtile 4_1. Desert, Frequent, table 0 (Desert North). |

The squares the towns move onto are not in the patch. FISSION's city file repeats each area's entrances, town-map art, and nameplate row, and changes `world_pos`. Et Tu's city file is the whole list. The Shady Sands radscorpion cave, which starts hidden, moves from 1042,74 to 592,74 so it stays 31 pixels west and 2 south of Shady Sands.

`gl_car.ssl`, `DUC.ssl`, and `LANCE.ssl` are Et Tu's scripts with those coordinates changed, compiled with `-q -l -p -s -O1`. The `.int` files next to them are what the game loads.

## The City square

World position 873,722 is tile 10, subtile 3_2. Squares are 50 pixels, and the map is 4 tiles across.

That square was `Desert,No_Fill,None,None,None,0`: no encounters, the blank left for a town. It is now:

```
3_2=City,No_Fill,Common,Common,Common,0
```

Terrain is City, so an encounter there uses a city map. The rate is Common and the table is 0, the same as the Desert North squares beside it (`3_1`, `3_3`, and the rest of that zone).

## Other squares the patch still sets

These are unchanged from the files that were kept. They describe encounter zones, not town-marker positions.

- **473,622** (tile 9, subtile 2_0): City, no encounters. Desert around it, including tile 5 subtile 2_5, uses table 9.
- **1,123,672** (tile 11, subtile 1_1) and the old Necropolis patch on tile 7: table 8. City terrain north, east, and south of tile 11 subtile 1_1 stays as listed so those squares use table 8.
- **Tile 10**, the old Hub zone: table 0 (Desert North), except subtile 3_2, the City square above. Squares that were already Desert North or Boneyard are left as they were. Tile 10 subtiles 6_0, 6_1, and 6_2 stay on table 8.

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
