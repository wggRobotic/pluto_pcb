# Parts list for the electronic power switch v0.2

LCSC numbers were looked up on 2026-12-31. Check stock before ordering.

## Fitted by JLCPCB
| Ref | Part | LCSC | Quantity |
|---|---|---|---|
| D1 | TVS diode SMCJ30A, SMC | C438108 | 1 |
| C1, C2, C4 | 100 nF, 50 V X7R, 0805 | C49678 | 3 |
| R1 | 0.5 mΩ shunt, 3 W, 2512 | C5375456 | 1 |
| Q1, Q2 | MOSFET IPT007N06N, 60 V, 0.75 mΩ, TOLL | C122552 | 2 |
| D2, D4, D5 | Schottky diode SS510C, 100 V, 5 A, SMC | C123944 | 3 |
| R2, R3 | 10 Ω, 0805, 1 % | C17415 | 2 |
| R4, R5, R6, R7, R8, R20, R22 | 10 kΩ, 0805, 1 % | C17414 | 7 |
| D3 | LED red, 0805 | C2295 | 1 |
| Q3 | MMBT5401, PNP, SOT-23 | C8326 | 1 |
| Q4 | MMBT5551, NPN, SOT-23 | C2145 | 1 |
| C3, C5 | 10 nF, 50 V X7R, 0805 | C1710 | 2 |
| R9, R10, R11, R13, R19, R21 | 100 kΩ, 0805, 1 % | C149504 | 6 |
| R12, R14 | 22 kΩ, 0805, 1 % | C17560 | 2 |
| U1 | LM5069MM-1, VSSOP-10. Do not use version -2, it restarts by itself | C486026 | 1 |
| C6, C7 | 47 nF, 50 V X7R, 0805 | C53134 | 2 |
| R15 | 15 kΩ, 0805, 1 % | C17475 | 1 |
| R16, R17, R18 | 1 kΩ, 0805, 1 % | C17513 | 3 |
| F4 | Fuse 5 A, 2410, Littelfuse 0451005.MRL | C48467 | 1 |

## Soldered by hand
| Ref | Part | Quantity |
|---|---|---|
| C8, C9 | Capacitor 470 µF, 35 V, low ESR, 10 mm wide, 5 mm lead spacing, **at most 17 mm high** | 2 |
| J4, J5, J6 | JST B2B-XH-A | 3 |
| J7 | JST B2P-VH | 1 |
| J8 | JST B3B-XH-A | 1 |
| J1, J2 | 10 AWG silicone cable, directly into the board | |
| J3 | 1.5 mm² cable to battery minus | |

## Around the board
| Ref | Part | Quantity |
|---|---|---|
| F1 | MAXI blade fuse 40 A, 32 V, with covered holder for 10 AWG | 1, plus 3 spare fuses |
| | XT60 connector that mates with the battery | 1, plus 1 spare |
| | TVS diode SMCJ13A, soldered at the 12 V output of the Matek converter | 1, plus 2 spares |
| | USB isolator, **high speed (480 Mbit/s)**, at least 300 mA, between Jetson and NUCLEO, for example Olimex USB-ISO-HS | 1 |
| | Emergency stop button, latching, NC contact, 16 mm hole | 1, plus 1 spare |
| | START push button, NO contact, not latching | 1 |
| | JST XHP-2 housings (3), XHP-3 (1), XH crimp contacts (9) | 1 set, plus spares |
| | JST VHR-2N housing with 2 VH crimp contacts | 1 |
| | Cable 0.25 mm² for buttons and status | 3 m |
| | Cable 0.75 mm² from J7 to the Matek | 0.5 m |
| | Silicone cable 10 AWG, red and black | 1 m each |
| | M2.5 screws, 6 mm, for the board | 4 |
| | M3 screws with slot nuts for the holder | 2 or 3 |
