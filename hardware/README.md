# Hardware

| | Schematic | KiCad project |
|---|---|---|
| Mainboard, Y45 | [PDF, 52 pages](mainboard/schematic.pdf) | `mainboard/rpi-mainboard.kicad_pro` |
| CM5 bridge, Y47 | [PDF, 4 pages](bridge/schematic.pdf) | `bridge/cm5-carrier.kicad_pro` |

Start with pages 1 and 2 of the mainboard PDF: the index and the block diagram.

These are the boards we built, faults included. After the build the schematics were redrawn to be readable. A netlist comparison shows every connection is the same as on the built boards, and the copper wasn't touched. Reworks are in [bringup.md](../docs/bringup.md), not in these files.

## Opening the files

- Use a KiCad 10.99 nightly. KiCad 10 and older can't read them.
- Press B in the bridge layout to fill its copper zones. They are saved empty.
- The symbols and footprints are inside the design files, so KiCad will warn about missing libraries. Some 3D models will be missing too.
- The bridge layout shows 87 unrouted connections after filling. Those are CM5 signals the mainboard doesn't use.
- KiCad's design rule check lists several hundred items on the mainboard. All were there in the file that was built.

There are no gerbers or assembly files here yet.
