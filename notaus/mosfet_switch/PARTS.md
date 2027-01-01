# Parts list for the electronic power switch v0.6

LCSC numbers were looked up on 2026-12-31, the M4 terminals on 2027-01-01 (more than 27,000 in stock, about $0.21 each). Check stock before ordering.

## Fitted by JLCPCB
| Ref | Part | LCSC | Quantity |
|---|---|---|---|
| D1 | TVS diode SMCJ30A, SMC | C438108 | 1 |
| C1, C2, C4 | 100 nF, 50 V X7R, 0805 | C49678 | 3 |
| C10, C11 | 1 µF, 50 V X7R, 0805 | C28323 | 2 |
| R1 | 0.5 mΩ shunt, 3 W, 2512 | C5375456 | 1 |
| Q1, Q2 | MOSFET IPT007N06N, 60 V, 0.75 mΩ, TOLL | C122552 | 2 |
| D2, D4, D5 | Schottky diode SS510C, 100 V, 5 A, SMC | C123944 | 3 |
| R2, R3 | 10 Ω, 0805, 1 % | C17415 | 2 |
| R4, R5, R6, R7, R8, R20, R22 | 10 kΩ, 0805, 1 % | C17414 | 7 |
| D3 | LED red, 0805 | C2295 | 1 |
| Q3, Q7 | MMBT5401, PNP, SOT-23 | C8326 | 2 |
| Q5 | P-MOSFET SI2309CDS, 60 V, SOT-23 | C10493 | 1 |
| Q6 | N-MOSFET 2N7002, 60 V, SOT-23 | C8545 | 1 |
| D6, D7 | Diode 1N4148W, SOD-123 | C81598 | 2 |
| R23, R24, R25, R26 | 47 Ω, 2 W, **pulse proof**, 2512, TE CRGP2512F47R. Do not replace with a normal resistor | C2075144 | 4 |
| R27 | 47 kΩ, 0805, 1 % | C17713 | 1 |
| R29, R30 | 270 kΩ, 0805, 1 % | C17589 | 2 |
| Q4 | MMBT5551, NPN, SOT-23 | C2145 | 1 |
| C3, C5, C7, C12 | 10 nF, 50 V X7R, 0805 | C1710 | 4 |
| R9, R10, R11, R13, R19, R21, R28, R32, R33 | 100 kΩ, 0805, 1 % | C149504 | 9 |
| R12, R14, R31, R34 | 22 kΩ, 0805, 1 % | C17560 | 4 |
| U1 | LM5069MM-1, VSSOP-10. Do not use version -2, it restarts by itself | C486026 | 1 |
| C6 | 3.3 nF, 50 V X7R, 0805 | C107149 | 1 |
| R15 | 15 kΩ, 0805, 1 % | C17475 | 1 |
| R16, R17, R18 | 1 kΩ, 0805, 1 % | C17513 | 3 |
| J1, J2, J3 | M4 PCB terminal, 50 A, XFCN T44008. Through-hole part | C481445 | 3 |
| F4 | Fuse 5 A, 2410, Littelfuse 0451005.MRL | C48467 | 1 |

## Soldered by hand
| Ref | Part | Quantity |
|---|---|---|
| C8, C9 | Capacitor 470 µF, 35 V, low ESR, 10 mm wide, 5 mm lead spacing, **at most 17 mm high** | 2 |
| J4, J5, J6 | JST B2B-XH-A | 3 |
| J7 | JST B2P-VH | 1 |
| J8 | JST B3B-XH-A | 1 |

## Around the board
| Ref | Part | Quantity |
|---|---|---|
| F1 | MAXI blade fuse 40 A, 32 V, with covered holder for 10 AWG | 1, plus 3 spare fuses |
| | XT60 connector that mates with the battery | 1, plus 1 spare |
| | TVS diode SMCJ13A, soldered at the 12 V output of the Matek converter | 1, plus 2 spares |
| | USB isolator, **high speed (480 Mbit/s)**, at least 300 mA, between Jetson and NUCLEO, for example Olimex USB-ISO-HS | 1 |
| | Emergency stop button, latching, NC contact suitable for 1 mA at 24 V DC, 16 mm hole | 1, plus 1 spare |
| | START push button, NO contact, not latching | 1 |
| | JST XHP-2 housings (3), XHP-3 (1), XH crimp contacts (9) | 1 set, plus spares |
| | JST VHR-2N housing with 2 VH crimp contacts | 1 |
| | Cable 0.25 mm² for buttons and status | 3 m |
| | Cable 0.75 mm² from J7 to the Matek | 0.5 m |
| | Silicone cable 10 AWG, red and black | 1 m each |
| | Ring lug M4 for 4 to 6 mm² (J1, J2) | 2, plus spares |
| | Ring lug M4 for 1.5 mm² (J3) | 1, plus spares |
| | Screw M4 × 6 with spring washer (J1, J2, J3). JLCPCB lists the terminal with a screw. Check whether it is delivered and short enough | 3, plus spares |
| | Heat shrink tubing and insulating caps for J1 and J2 | 1 set |
| | M2.5 screws, 6 mm, for the board | 4 |
| | M3 screws with slot nuts for the holder | 2 or 3 |
