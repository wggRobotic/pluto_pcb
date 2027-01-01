# Pluto PCBs

Circuit boards for the robot dog Pluto by WGG Robotics, the student robotics team of Willibald-Gluck-Gymnasium in Neumarkt, Germany.

| Board | Version | Status |
|---|---|---|
| [Power and CAN distribution board](verteilerplatine/) | v0.10 | Draft, not built or tested yet |
| [Power switch with emergency stop](notaus/mosfet_switch/) | v0.6 | Draft, not built or tested yet |

## Folders for each board
- `kicad/`: source files, this is where we work
- `fertigung/` (manufacturing): Gerber files, bill of materials and placement data for the manufacturer
- `doku/` (documentation): schematic, 1:1 assembly plan and parts list, German for the distribution board, English for the power switch

## How we work
1. Get the latest version before you start editing (`git pull`).
2. Only one person edits a board at a time. KiCad files are hard to merge.
3. Run ERC in the schematic and DRC in the board editor before every commit.
4. Whenever a board changes, increase the version number and regenerate the files in `fertigung/` and `doku/`.
5. Tag the version that was ordered, for example `verteiler-v0.10`.

## License
Apache License 2.0, see [LICENSE](LICENSE).
