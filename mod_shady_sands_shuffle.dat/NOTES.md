# Shady Sands Shuffle: world map files

One folder, `mod_shady_sands_shuffle.dat`, holds both copies of the encounter-tile override. FISSION reads the files at the top of the folder. Et Tu reads only `ettu\`. Neither game reads the other's files.

This mod does not add a location, move a town marker, or ship scripts, maps, or dialogue.

## What each file does

| Path | Read by | What it is |
| --- | --- | --- |
| `data\mod_shady_sands_shuffle.cfg` | FISSION | Mod name and description. The `name` value matches the folder. |
| `data\worldmap_patch.txt` | FISSION | Partial world map patch. Only the squares listed in it are replaced. |
| `ettu\data\WORLDMAP.TXT` | Et Tu | Full world map file. sfall uses this instead of the game's copy. |

FISSION loads every `data\worldmap_*.txt` in an enabled mod and applies those squares on top of the base map. `worldmap_patch.txt` is that patch.

Et Tu has no partial merge. `WORLDMAP.TXT` is the whole table: frequencies, encounter-table headers, and all 20 tiles. The tile edits match `worldmap_patch.txt`, including the City square. Encounter-table bodies in that file are empty (`enc_00=`), as they were in the file this mod kept.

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
