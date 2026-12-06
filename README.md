# Shady Sands Shuffle

Moves Vault 13, Shady Sands, the Raiders, and Vault 15 on the Fallout 1 world map, and turns the squares they leave into ordinary encounter tiles. The same change is shipped for **FISSION** and **Fallout Et Tu**. No town is added.

Tile 10, subtile 3_2 (world position 873,722) is a City encounter tile: `City,No_Fill,Common,Common,Common,0`. That square used to be an empty town square. The squares around it stay Desert North (table 0) at the same Common rate.

Mariposa stays at 173,72. Vault 13 moves six squares east of it, to 473,72. Shady Sands moves three squares east of that, to 623,72. The Raiders move one square east and two south of Shady Sands, to 673,172. Vault 15 moves three squares east of Shady Sands, to 773,72. The squares they land on keep their encounter lines.

The old squares become encounter tiles at the rate of the neighboring square in that zone. Vault 13's old square (823,72) is Mountain Vault. Shady Sands' old square (1073,72) is Desert Shady. Vault 15's old square (1273,72) is Desert North. The Raiders' old square (1123,172) is Desert Raiders.

The rest of the patch is the encounter layout carried over with these files: the desert around 473,622 uses table 9, the old Necropolis patch uses table 8, and the old Hub zone uses table 0. 473,622 is that encounter square, not the moved Vault 13. Comments in `data\worldmap_patch.txt` name each square.

## Install

**FISSION:** copy the `mod_shady_sands_shuffle.dat` folder into the game's `mods\` folder, then start the game twice. FISSION switches new mods on by itself. FISSION merges `data\worldmap_patch.txt` over the game's world map, and `data\city_shady_sands_shuffle.txt` moves the four towns.

Keep the folder name exactly as it is. FISSION only loads folders named `mod_<name>.dat`.

**Et Tu:** copy the same folder into Et Tu's `mods\` folder, then add this line to `mods\mods_order.txt`, after `fo1_base`:

```
mod_shady_sands_shuffle.dat\ettu
```

Et Tu replaces `data\WORLDMAP.TXT` and `data\CITY.TXT` with the copies in this mod. sfall does not merge a partial tile file or a partial city file. The City square above, the four vacated squares, and the four new town positions are edited in those full files. The hidden Shady Sands radscorpion cave moves with Shady Sands, to 592,74. `scripts\gl_car.int`, `scripts\DUC.int`, and `scripts\LANCE.int` use the new coordinates for the car and for escorted travel. No `ddraw.ini` change is required.

## Credits

The encounter layout in these two files comes from the Scrapheap world map work.

- Uncle Phosgene (NMA): Inspired concept
- Golbolco: Lead designer and programmer
- Hoglord: Programming assistance for rebuilding the mod in FISSION
- Nonebit: Playtester
- Pax Venire: Playtester
- Hrudgar: Playtester
