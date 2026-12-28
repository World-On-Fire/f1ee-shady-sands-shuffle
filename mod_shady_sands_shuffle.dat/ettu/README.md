## Shady Sands Shuffle

Replaces Et Tu's world map table, city file, and interface art list. Necropolis moves to 473,622 and the Hub moves to 1123,672, matching `data\worldmap_patch.txt` in the FISSION half of this folder. Tile 10, subtile 3_2 (world position 873,722) is a City encounter tile: `City,No_Fill,Common,Common,Common,0`. No town is added. Tiles 20–23 add the South Coast row under the existing map. Those tiles use art indices 508–511.

### Installation

Copy `mod_shady_sands_shuffle.dat` into Et Tu's `mods\` folder. Add this line to `mods\mods_order.txt` after `fo1_base`:

```
mod_shady_sands_shuffle.dat\ettu
```

If `mods_order.txt` does not exist yet, start the game once so Et Tu creates it, then add the line.

sfall reads `ettu\data\WORLDMAP.TXT`, `ettu\data\CITY.TXT`, and `ettu\art\intrface\INTRFACE.LST` in place of the game's copies. It does not merge a partial tile list, a partial city file, or a partial art list, so those copies are the full files. The new map tiles are `art\intrface\wrldmp20.frm`–`wrldmp23.frm`, with walk masks `data\wrldmp20.msk`–`wrldmp23.msk`. `scripts\gl_shuffle.int` places Necropolis and the Hub at the new coordinates on load. `scripts\gl_car.int` parks the car at those coordinates. No `ddraw.ini` change is required. Encounter rates on tiles 20–23 are `None`.
