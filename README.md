# Shady Sands Shuffle

Moves Necropolis and the Hub on the Fallout 1 world map, and turns the Hub's old square into a City encounter tile. The same change is shipped for **FISSION** and **Fallout Et Tu**. No town is added.

Necropolis moves southwest of Lost Hills, to 473,622. The Hub takes Necropolis's old square, at 1123,672. Tile 10, subtile 3_2 (world position 873,722) is a City encounter tile: `City,No_Fill,Common,Common,Common,0`. That square used to be the Hub. The squares around it stay Desert North (table 0) at the same Common rate.

The desert around 473,622 uses table 9. The old Necropolis patch uses table 8. The old Hub zone uses table 0. Comments in `data\worldmap_patch.txt` name each square.

## Install

**FISSION:** copy the `mod_shady_sands_shuffle.dat` folder into the game's `mods\` folder, then start the game twice. FISSION switches new mods on by itself. FISSION merges `data\worldmap_patch.txt` over the game's world map, and `data\city_shady_sands_shuffle.txt` moves Necropolis and the Hub. `scripts\gl_shuffle.int` applies those positions again on load, so a save keeps the new squares.

Keep the folder name exactly as it is. FISSION only loads folders named `mod_<name>.dat`.

**Et Tu:** copy the same folder into Et Tu's `mods\` folder, then add this line to `mods\mods_order.txt`, after `fo1_base`:

```
mod_shady_sands_shuffle.dat\ettu
```

Et Tu replaces `data\WORLDMAP.TXT` and `data\CITY.TXT` with the copies in this mod. sfall does not merge a partial tile file or a partial city file. The City square above and the two new town positions are edited in those full files. `scripts\gl_shuffle.int` applies the Necropolis and Hub positions on load. `scripts\gl_car.int` parks the car at those southern coordinates. No `ddraw.ini` change is required.

## Credits

The encounter layout in these two files comes from the Scrapheap world map work.

- Golbolco: Lead designer and programmer
