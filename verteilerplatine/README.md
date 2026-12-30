# Power and CAN Distribution Board v0.8

**Draft, not built or tested yet.** The board distributes battery power and CAN to twelve motors. It also carries the NUCLEO-G431KB, which reads the foot sensors and measures the battery voltage.

![Top view of the board](doku/platine_v0.8.png)

**Parts to buy:** see [PARTS.md](PARTS.md).

## Key data
- 100 × 136 mm, 4 layers, 1.6 mm
- Outer copper 2 oz (1 oz is acceptable), **inner copper 1 oz**, not the usual 0.5 oz
- 6S LiPo, 25.2 V maximum. The 40 A main fuse and the emergency stop are not on the board.
- Twelve motor outputs, each with a 15 A mini blade fuse
- Two CAN buses: A for M7 to M12, B for M1 to M6. Fitting both JP1 and JP2 joins them into one bus.
- JP3 to JP6 connect the 120 Ω termination resistors

## Connectors
| Connector | Pinout starting at pin 1 (square pad) |
|---|---|
| J1 to J12, XT30 | Minus, plus |
| J101 to J112, JST XA | CAN-H, CAN-L |
| J17, J18, screw terminal | CANable for bus A and bus B |
| J19 to J22, JST XH | 3.3 V, signal, GND (foot sensors 1 to 4) |
| J15, JST XH | 5 V, data, GND (LED eyes, do not fit for now) |
| J16, JST XH | 5 V, switched minus (fan) |
| J23, JST XH | 3.3 V, GND, SDA, SCL |
| J24, pin header | 3.3 V, GND, TX, RX, D2 |
| J25, 2 × 4 pin header | D10, D6, D12, D13, A4, A5, 3.3 V, GND |

**Warning:** J15 carries 5 V and uses the same type of connector as the foot sensors. Connect only 3.3 V signals to J23, J24 and J25.

## Fuses
| Fuse | Type |
|---|---|
| F1 to F12, motors | 15 A mini blade fuse in a Keystone 3568 holder. Use 5 A for the first tests. |
| Main fuse, in the battery cable | 40 A, at least 32 V DC, before the emergency stop |
| Jetson branch, in the cable | 5 A, branches off before the emergency stop |
| F13, F14 | SMD, fitted by the manufacturer |

## Ordering from JLCPCB
1. Upload `fertigung/Gerber_v0.8.zip`, then select 4 layers and 1 oz inner copper.
2. Select assembly on the top side, then upload the BOM and CPL files.
3. Check the preview: pin 1 of U1, Q1, D17 and D18 must be at the top left when the two board cutouts are on the left. The CPL file already contains the corrected rotation.

## Before the first order
- [x] ERC in KiCad with v0.8: 0 errors, 25 harmless warnings
- [ ] Print the assembly plan at 100 % and place real parts on it
- [ ] Keystone 3568 fuse holder: 15 A continuous, 20 mm maximum height
- [ ] Motor cable wiring: identify CAN-H and CAN-L

## First power-up
- [ ] With no motors or Jetson connected, check for a short between plus and minus
- [ ] Use a lab power supply at 24 V with a 0.5 A current limit, then measure 5 V at the converter
- [ ] Connect and test one motor, then add the others
- [ ] Measure the temperature at M10, M3 and M9 under load
