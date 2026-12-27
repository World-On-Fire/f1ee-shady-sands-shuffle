## Shady Sands Shuffle

Replaces Et Tu's world map table and city file. Necropolis moves to 473,622 and the Hub moves to 1123,672, matching `data\worldmap_patch.txt` in the FISSION half of this folder. Tile 10, subtile 3_2 (world position 873,722) is a City encounter tile: `City,No_Fill,Common,Common,Common,0`. No town is added.

### Installation

Copy `mod_shady_sands_shuffle.dat` into Et Tu's `mods\` folder. Add this line to `mods\mods_order.txt` after `fo1_base`:

```
mod_shady_sands_shuffle.dat\ettu
```

If `mods_order.txt` does not exist yet, start the game once so Et Tu creates it, then add the line.

sfall reads `ettu\data\WORLDMAP.TXT` and `ettu\data\CITY.TXT` in place of the game's copies. It does not merge a partial tile list or a partial city file, so both copies are the full files. `scripts\gl_shuffle.int` places Necropolis and the Hub at the new coordinates on load. `scripts\gl_car.int` parks the car at those coordinates. No `ddraw.ini` change is required.
