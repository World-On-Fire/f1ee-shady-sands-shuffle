## Shady Sands Shuffle

Replaces Et Tu's world map table and city file. Vault 13 moves to 473,72, Shady Sands to 623,72, the Raiders to 673,172, and Vault 15 to 773,72. Their old squares become encounter tiles, matching `data\worldmap_patch.txt` in the FISSION half of this folder. Tile 10, subtile 3_2 (world position 873,722) is a City encounter tile: `City,No_Fill,Common,Common,Common,0`. No town is added.

### Installation

Copy `mod_shady_sands_shuffle.dat` into Et Tu's `mods\` folder. Add this line to `mods\mods_order.txt` after `fo1_base`:

```
mod_shady_sands_shuffle.dat\ettu
```

If `mods_order.txt` does not exist yet, start the game once so Et Tu creates it, then add the line.

sfall reads `ettu\data\WORLDMAP.TXT` and `ettu\data\CITY.TXT` in place of the game's copies. It does not merge a partial tile list or a partial city file, so both copies are the full files. `scripts\gl_car.int`, `scripts\DUC.int`, and `scripts\LANCE.int` park the car and run the Shady Sands and Raiders escorts at the new coordinates. No `ddraw.ini` change is required.
