# Parts list for battery connection and emergency stop v0.1

Buy the common parts, then the parts for one variant. Check price and stock first, especially for the Hongfa parts.

## Common parts for A, B and C
| Ref | Part | Quantity |
|---|---|---|
| | XT60 connector that mates with the battery | 1, plus 1 spare |
| F1 | MAXI blade fuse 40 A, 32 V | 1, plus 3 spares |
| F1 | MAXI fuse holder with cover, for 10 AWG cable (about 5.3 mm²) | 1 |
| F4 | Mini blade fuse 5 A | 1, plus 2 spares |
| F4 | Mini blade fuse holder with cable | 1 |
| | Silicone cable 10 AWG, red and black | 1 m each |
| | Heat shrink tubing, cable ties, edge protection | 1 set |
| | LiPo alarm for the balance connector | 1 |

## Extra for variant A
| Part | Quantity |
|---|---|
| XT90-S connector pair, anti-spark | 1 pair, plus 1 spare pair |
| Short loop of 10 AWG cable and a pull cord | 1 |

## Extra for variants B and C
| Ref | Part | Quantity |
|---|---|---|
| K1, variant B | Hongfa HFE80V-40 with 24 V coil and quick-connect terminals | 1 |
| K1, variant B | Insulated receptacles: 6.3 mm for the load, 4.8 mm for the coil. The 6.3 mm type must be rated for 10 AWG and 40 A | 2 each, plus spares |
| K1, variant C | Hongfa HFE82V-60B with 24 V coil and M4 load terminals | 1 |
| K1, variant C | Ring terminals M4 for 10 AWG | 2, plus spares |
| F2, F3 | Mini blade fuse 3 A | 2, plus 4 spares |
| F2, F3 | Mini blade fuse holder with cable | 2 |
| | Emergency stop button, latching, with NC contact, at least 5 A at 24 V **DC** | 1 |
| | START push button, NO, not latching, at least 5 A at 24 V **DC** | 1 |
| | Wire 0.5 mm² and 0.25 mm² | 2 m each |
| | Control board, see below | 1 |

Alternative for K1 in variant C: Omron G9EN-1-UVD DC24, 40 × 28 × 50 mm, 140 g. It may be discontinued.

## Control board
| Ref | Part | Quantity |
|---|---|---|
| J1 | JST B3P-VH, to contactor | 1 |
| D1 | 1N5408, 3 A, blocks reversed battery | 1 |
| J2 | JST B2P-VH, emergency stop button NC | 1 |
| J3 | JST B2P-VH, extra stop NC | 1 |
| J4 | JST B2P-VH, start button NO | 1 |
| J5 | JST B2B-XH-A, contactor coil | 1 |
| J6 | JST B3B-XH-A, status 3.3 V | 1 |
| R1 | 3.3 Ω, 5 W, wirewound, flameproof | 1 |
| D2 | 1N5408, 3 A | 1 |
| R12, R13, R14 | 4.7 kΩ, metal film 0.25 W, 1 % | 3 |
| D9 | LED 3 mm, yellow, lights while START is pressed | 1 |
| D7 | LED 3 mm, green, READY: stop released | 1 |
| D8 | LED 3 mm, red, RUN: motor voltage present | 1 |
| R2 | 2.2 kΩ, metal film 0.25 W, 1 % | 1 |
| D3 | Zener 12 V, 1.3 W, BZX85C12 | 1 |
| C1, C4, C5 | 100 nF, 5 mm lead spacing, 50 V X7R | 3 |
| R3, R5 | 100 kΩ, metal film 0.25 W, 1 % | 2 |
| R6 | 22 kΩ, metal film 0.25 W, 1 % | 1 |
| R4 | 33 kΩ, metal film 0.25 W, 1 % | 1 |
| C2 | 10 nF, 5 mm lead spacing, 50 V X7R | 1 |
| U1 | LM393, with DIP-8 socket | 1 |
| R7 | 47 kΩ, metal film 0.25 W, 1 % | 1 |
| R8 | 470 kΩ, metal film 0.25 W, 1 % | 1 |
| C3 | 1 µF, 5 mm lead spacing, 25 V or more, X7R | 1 |
| D4 | 1N4148, empties C3 when START is released | 1 |
| K2 | Relay, Omron G5V-2-DC24 | 1 |
| Q1 | 2N7000, pinout S G D | 1 |
| D5 | 1N4007, K2 coil | 1 |
| D6 | 1N4007, contactor coil | 1 |
| D10 | Zener 24 V, 1.3 W, BZX85C24, fast release of the contactor | 1 |
| R9, R11 | 100 kΩ, metal film 0.25 W, 1 % | 2 |
| R10, R15 | 12 kΩ, metal film 0.25 W, 1 % | 2 |

Mating connectors: 1 × JST VHR-3N, 3 × JST VHR-2N, 9 × JST VH crimp contact, 1 × JST XHP-2, 1 × JST XHP-3, 5 × JST XH crimp contact, plus spares. Four M3 screws with 10 mm spacers.

Board: upload `fertigung/Gerber_v0.1.zip`. Two layers, 1.6 mm, 1 oz copper. No assembly service needed.
