# Shady Sands Shuffle

Moves Necropolis and the Hub on the Fallout 1 world map, and turns the Hub's old square into a City encounter tile. The same change is shipped for **FISSION** and **Fallout Et Tu**. No town is added. The Et Tu copy also adds the South Coast row under the existing map.

Necropolis moves southwest of Lost Hills, to 473,622. The Hub takes Necropolis's old square, at 1123,672. Tile 10, subtile 3_2 (world position 873,722) is a City encounter tile: `City,No_Fill,Common,Common,Common,0`. That square used to be the Hub. The squares around it stay Desert North (table 0) at the same Common rate.

The desert around 473,622 uses table 9. The old Necropolis patch uses table 8. The old Hub zone uses table 0. Comments in `data\worldmap_patch.txt` name each square.

On Et Tu, tiles 20–23 sit under tiles 16–19. `num_horizontal_tiles` stays 4, so existing town coordinates do not move. Those four tiles use `wrldmp20.frm`–`wrldmp23.frm`, masks `wrldmp20.msk`–`wrldmp23.msk`, and interface art indices 508–511. Encounter rates on the new row are `None`, as in the South Coast data. FISSION still uses the original 20-tile map.

## Install

**FISSION:** copy the `mod_shady_sands_shuffle.dat` folder into the game's `mods\` folder, then start the game twice. FISSION switches new mods on by itself. FISSION merges `data\worldmap_patch.txt` over the game's world map, and `data\city_shady_sands_shuffle.txt` moves Necropolis and the Hub. `scripts\gl_shuffle.int` applies those positions again on load, so a save keeps the new squares.

Keep the folder name exactly as it is. FISSION only loads folders named `mod_<name>.dat`.

**Et Tu:** copy the same folder into Et Tu's `mods\` folder, then add this line to `mods\mods_order.txt`, after `fo1_base`:

```
mod_shady_sands_shuffle.dat\ettu
```

Et Tu replaces `data\WORLDMAP.TXT`, `data\CITY.TXT`, and `art\intrface\INTRFACE.LST` with the copies in this mod. sfall does not merge a partial tile file, a partial city file, or a partial art list. The City square above, the two new town positions, and the South Coast row are edited in those full files. `scripts\gl_shuffle.int` applies the Necropolis and Hub positions on load. `scripts\gl_car.int` parks the car at those southern coordinates. No `ddraw.ini` change is required.

If another Et Tu mod also replaces `INTRFACE.LST`, load order decides which list wins. Scrapheap, for example, already uses art index 508.

## Credits

The encounter layout in these two files comes from the Scrapheap world map work.

- Golbolco: Lead designer and programmer
