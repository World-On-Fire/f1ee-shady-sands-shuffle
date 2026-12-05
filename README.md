# Shady Sands Shuffle

Overrides Fallout 1 world map encounter tiles. The same change is shipped for **FISSION** and **Fallout Et Tu**. Town markers are left where the game put them. No town is added.

Tile 10, subtile 3_2 (world position 873,722) is a City encounter tile: `City,No_Fill,Common,Common,Common,0`. That square used to be an empty town square. The squares around it stay Desert North (table 0) at the same Common rate.

The rest of the patch is the encounter layout carried over with these files: the desert around 473,622 uses table 9, the old Necropolis patch uses table 8, and the old Hub zone uses table 0. Comments in `data\worldmap_patch.txt` name each square.

## Install

**FISSION:** copy the `mod_shady_sands_shuffle.dat` folder into the game's `mods\` folder, then start the game twice. FISSION switches new mods on by itself. FISSION merges `data\worldmap_patch.txt` over the game's world map.

Keep the folder name exactly as it is. FISSION only loads folders named `mod_<name>.dat`.

**Et Tu:** copy the same folder into Et Tu's `mods\` folder, then add this line to `mods\mods_order.txt`, after `fo1_base`:

```
mod_shady_sands_shuffle.dat\ettu
```

Et Tu replaces `data\WORLDMAP.TXT` with the copy in this mod. sfall does not merge a partial tile file. The City square above is edited in that full file. No `ddraw.ini` change is required.

## Credits

The encounter layout in these two files comes from the Scrapheap world map work.

- Uncle Phosgene (NMA): Inspired concept
- Golbolco: Lead designer and programmer
- Hoglord: Programming assistance for rebuilding the mod in FISSION
- Nonebit: Playtester
- Pax Venire: Playtester
- Hrudgar: Playtester
