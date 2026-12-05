## Shady Sands Shuffle

Replaces Et Tu's world map table. Tile 10, subtile 3_2 (world position 873,722) is a City encounter tile: `City,No_Fill,Common,Common,Common,0`. The other tile edits match `data\worldmap_patch.txt` in the FISSION half of this folder. No town is added, and town markers are not moved.

### Installation

Copy `mod_shady_sands_shuffle.dat` into Et Tu's `mods\` folder. Add this line to `mods\mods_order.txt` after `fo1_base`:

```
mod_shady_sands_shuffle.dat\ettu
```

If `mods_order.txt` does not exist yet, start the game once so Et Tu creates it, then add the line.

sfall reads `ettu\data\WORLDMAP.TXT` in place of the game's world map. It does not merge a partial tile list, so this copy is the full file. No `ddraw.ini` change is required.
