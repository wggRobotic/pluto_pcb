# Parts list for the power and CAN distribution board v0.10

The 62 SMD parts and the two M4 terminals J13 and J26 (C481445) are fitted by the manufacturer, see `fertigung/BOM_JLCPCB_v0.10.csv`. This list covers everything you buy and solder yourself. "Buy" is enough for one board plus spares.

## On the board
| Ref | Part | Per board | Buy |
|---|---|---|---|
| J1 to J12 | AMASS XT30PW-F, right-angle PCB socket | 12 | 14 |
| F1 to F12 | XFCN XF-508P-B-B, mini blade fuse holder (LCSC C19727305). Keystone 3568 also fits, rated for more current but about five times the price | 12 | 15 |
| F1 to F12 | Mini blade fuse 15 A, at least 32 V | 12 | 20 |
| F1 to F12 | Mini blade fuse 5 A, for first tests | 12 | 12 |
| J101 to J112 | JST B02B-XASK-1, XA 2-pin header | 12 | 14 |
| J19 to J22 | JST B3B-XH-A, XH 3-pin header | 4 | 5 |
| J16 | JST B2B-XH-A, XH 2-pin header | 1 | 2 |
| J23 | JST B4B-XH-A, XH 4-pin header | 1 | 2 |
| J17, J18 | 3-pin screw terminal, 2.54 mm pitch, e.g. Phoenix MPT 0,5/3-2,54 | 2 | 2 |
| C1 to C4 | 470 µF, 50 V, low ESR, 12.5 mm diameter, 5 mm lead spacing, 20 mm maximum height | 4 | 5 |
| C5 | 100 µF, at least 16 V, 6.3 mm diameter, 2.5 mm lead spacing, 11 mm maximum height | 1 | 2 |
| J14 | Pololu D36V6F5, 5 V converter, solder it directly without a socket | 1 | 2 |
| U2, U3 | Female header 1 × 15, 2.54 mm | 2 | 2 |
| U2, U3 | NUCLEO-G431KB | 1 | 1 |
| J24 | Female header 1 × 5, 2.54 mm | 1 | 2 |
| J25 | Female header 2 × 4, 2.54 mm | 1 | 2 |
| JP1 to JP6 | Male pin header 1 × 2, 2.54 mm | 6 | 1 strip 1 × 40 |
| JP1 to JP6 | Jumper caps, 2.54 mm | up to 6 | 10 |

Do not fit J15 (LED eyes, JST B3B-XH-A) for now.

## Cables and mating connectors
| For | Part | Quantity |
|---|---|---|
| J1 to J12 | XT30 plug (male) for cable | 12 |
| J101 to J112 | JST XAP-02V-1 housing | 12, plus spares |
| J101 to J112 | JST XA crimp contacts, matching the wire gauge | 24, plus spares |
| J19 to J22 | JST XHP-3 housing | 4 |
| J16, J23 | JST XHP-2 and XHP-4 housing | 1 each |
| J16, J19 to J23 | JST XH crimp contacts, matching the wire gauge | 18, plus spares |
| J24, J25 | Cables with male 2.54 mm pins | as needed |
| J13, J26 | 10 AWG silicone cable with M4 ring lugs (4 to 6 mm²) and two M4 × 6 screws with spring washers: J13 red to J2 of the power switch, J26 black to battery minus | 1 pair |
| Mounting | M3 screws | 9 |

## Outside the board
| Part | Quantity |
|---|---|
| Main fuse, power switch, emergency stop, USB isolator and TVS diode: see [mosfet_switch/PARTS.md](../notaus/mosfet_switch/PARTS.md) | 1 set |
| Matek BEC12S-PRO, set to 12 V, for the Jetson | 1 |
| CANable V2.0 Pro | 1 |

## Check before buying in quantity
Buy one XF-508P-B-B fuse holder and one XT30PW-F first and place them on the 1:1 assembly plan.
