# Power and CAN Distribution Board v0.10

**Draft, not built or tested yet.**

This board is the electrical centre of the robot dog Pluto. It sits next to the battery in the body tray, below the Jetson. It combines three jobs that would otherwise need a lot of loose wiring:

1. **Power:** it distributes the battery current to twelve motors, each with its own fuse.
2. **Communication:** it connects all motors to the Jetson over one or two CAN buses.
3. **Sensors:** it carries a NUCLEO-G431KB microcontroller that reads the foot sensors and measures the battery voltage.

The Jetson controls the motors directly over CAN. The microcontroller is not involved in motor control, so the motors can be tested without it.

![3D view of the assembled board](doku/board_3d_v0.10.png)

The XT30 and XA connectors, the NUCLEO, the 5 V converter and the fuses are simplified models. J15 is not fitted.

The same view [straight from above](doku/board_3d_top_v0.10.png), and the bare board with all part numbers:

![Top view of the board](doku/platine_v0.10.png)

**Parts to buy:** see [PARTS.md](PARTS.md).

## How it works

![Overview of power, CAN, USB and sensor connections](doku/overview.svg)

### Motor power
The power cables are screwed to two M4 terminals: J13 (+) comes from the power switch, J26 (−) from the battery minus. From there, a full inner copper layer carries the motor voltage to the fuses F1 to F12. Each fuse feeds one XT30 connector. A green LED next to each fuse shows that voltage is present behind it. If the red LED D15 is on but one green LED stays dark, check that motor's fuse first.

Four 470 µF capacitors buffer the current peaks of the motors. Two TVS diodes (D13, D14) limit voltage spikes, for example when the motors brake.

**Precharge:** connecting the battery directly to empty capacitors causes a spark and a high inrush current. The [electronic power switch](../notaus/mosfet_switch/) raises the voltage slowly, in about 0.05 to 0.3 s. Never connect the battery directly to J13.

### Emergency stop
The emergency stop acts on the [power switch](../notaus/mosfet_switch/), outside this board, and cuts its complete battery supply: motors, 5 V converter, fan and LED eyes. The Jetson branch on the power switch is not affected, so the Jetson keeps running. The NUCLEO also keeps running, because it is powered from the Jetson over USB.

A USB isolator sits between the Jetson and the NUCLEO. It must support USB high speed (480 Mbit/s) and pass enough current for the NUCLEO and the foot sensors, see [Jetson protection](../notaus/mosfet_switch/#jetson-protection).

### CAN
Motors M7 to M12 are on bus A, and motors M1 to M6 are on bus B. On the board, each bus runs as a line from connector to connector. Jumpers join the two halves and switch the termination on or off, see [CAN jumper settings](#can-jumper-settings). D17 and D18 protect the bus lines against voltage spikes.

The CANable is electrically isolated. It therefore needs all three wires: CAN-H, CAN-L and GND.

### Foot sensors
Each foot has a DRV5055 Hall sensor that measures the distance to a magnet, and so the contact force. The sensors run on 3.3 V from the NUCLEO. F14 is a resettable fuse that protects this supply if a cable is shorted. Every signal passes a 1 kΩ resistor and a 10 nF capacitor, which filter noise above about 16 kHz. D19 to D22 protect the inputs against static discharge.

### Battery measurement
R22 and R23 divide the motor voltage by 11, so 25.2 V becomes about 2.29 V at pin D3. To get the battery voltage, multiply the measured voltage by 11. The measurement point is behind the emergency stop, so it reads about 0 V when the stop is pressed. It shows the total voltage only, not the individual cells. Use a LiPo alarm on the balance connector as well.

### 5 V, fan and LED eyes
A Pololu D36V6F5 module makes 5 V with up to 600 mA for the fan and LED eyes. Q1 switches the fan and can control its speed with PWM. The fan stays off until the software turns it on. U1 converts the 3.3 V data signal for the LED eyes to 5 V.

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
| J24, 1 × 5 female header | 3.3 V, GND, TX, RX, D2 |
| J25, 2 × 4 female header | D10, D6, D12, D13, A4, A5, 3.3 V, GND |

**Warning:** J15 carries 5 V and uses the same type of connector as the foot sensors. Connect only 3.3 V signals to J23, J24 and J25.

J24 and J25 are female headers, because 3.3 V lies right next to GND there. Bare pins could be shorted easily. The KiCad files still use the pin header footprint, the holes are the same. Female headers do not lock, so secure the cables against vibration.

## NUCLEO pin map
| Function | Arduino name | STM32 pin | Where |
|---|---|---|---|
| Foot sensor 1, front left | A0 | PA0 | J19 |
| Foot sensor 2, front right | A1 | PA1 | J20 |
| Foot sensor 3, rear left | A3 | PA4 | J21 |
| Foot sensor 4, rear right | A6 | PA7 | J22 |
| Battery voltage divided by 11 | D3 | PB0 | R22, R23 |
| Fan PWM | D9 | PA8 | J16 |
| LED eyes data | D11 | PB5 | J15 |
| I2C SDA, SCL | D4, D5 | PB7, PA15 | J23 |
| UART TX, RX | D1, D0 | PA9, PA10 | J24 |
| Free | D2 | PA12 | J24 |
| Free | D10, D6, D12, D13, A4, A5 | PA11, PB6, PB4, PB3, PA5, PA6 | J25 |

**Solder bridges on the NUCLEO:** SB2 and SB3 are closed by default. They join A4 to D4 (SDA) and A5 to D5 (SCL). Open both if you use A4 or A5 on J25, for example for the status signals of the [power switch](../notaus/mosfet_switch/). Otherwise the pull-up resistors R30 and R31 falsify the measurement. I2C on J23 still works with both bridges open.

PA11 and PA12 can also be used as CAN RX and TX. With an external 3.3 V CAN transceiver, the NUCLEO could listen on the motor bus later.

## CAN jumper settings
| Setup | JP1, JP2 | JP3 | JP4 | JP5 | JP6 | CANable |
|---|---|---|---|---|---|---|
| **One adapter**, all 12 motors on one bus | both fitted | open | fitted | open | fitted | J17 or J18 |
| **Two adapters**, 6 motors per bus | both open | fitted | fitted | fitted | fitted | one on J17, one on J18 |

Leave the 120 Ω termination off in the CANable and in all motors. With the power off, you should measure about 60 Ω between CAN-H and CAN-L on each bus. On a single bus, every motor needs its own ID.

## Fuses
| Fuse | Type |
|---|---|
| F1 to F12, motors | 15 A mini blade fuse in an XFCN XF-508P-B-B holder. The Keystone 3568 fits the same holes. Use 5 A for the first tests. |
| Main fuse, in the battery cable | 40 A, at least 32 V DC, before the emergency stop |
| Jetson branch | 5 A, soldered on the [power switch](../notaus/mosfet_switch/) (F4), not switched by the emergency stop |
| F13, F14 | SMD, fitted by the manufacturer |

## Mechanical notes
- Nine M3 mounting holes. The outline and holes match the body tray `interior_tray_v4` in the [pluto_cad](https://github.com/wggRobotic/pluto_cad) repository, folder `Interior`.
- The two cutouts on the left leave room for the pillars that hold the Jetson.
- Parts can be up to 20 mm high. Below the Jetson carriers, the limit is 11 mm. This affects the 5 V module, C5, J16 to J22 and the CAN jumpers JP5 and JP6.
- The USB port of the NUCLEO faces right, away from the cutouts.

## Copper layers
| Layer | Use |
|---|---|
| Top | Signals, motor outputs, components |
| Inner 1 | Ground |
| Inner 2 | Motor voltage |
| Bottom | CAN, motor outputs, ground |

The motor outputs use both outer layers. At their narrowest point they are 3.4 mm wide on each side (M10). The estimated temperature rise at a constant 15 A is about 6 °C with 2 oz copper and 18 °C with 1 oz (IPC-2221). This has not been measured yet.

## Ordering from JLCPCB
1. Upload `fertigung/Gerber_v0.10.zip`, then select 4 layers and 1 oz inner copper.
2. Select assembly on the top side, then upload the BOM and CPL files.
3. Check the preview: pin 1 of U1, Q1, D17 and D18 must be at the top left when the two board cutouts are on the left. The CPL file already contains the corrected rotation.

## Before the first order
- [x] ERC in KiCad with v0.10 (2027-01-01): 0 errors, 25 harmless warnings
- [x] DRC in KiCad with v0.10 (2027-01-01): 0 errors, 0 unconnected pads, 129 harmless warnings about libraries and silkscreen
- [ ] Run the DRC once more: the 48 fuse holder holes were enlarged from 1.78 to 1.9 mm after that check. The copper did not change
- [ ] Power terminals J13 and J26 (XFCN T44008, 50 A): ring lugs M4 for 4 to 6 mm², screw M4 × 6 with spring washer, about 0.8 Nm (our estimate). The screw must not touch the board, see [power switch](../notaus/mosfet_switch/#power-terminals). **Check the polarity before the first power-up.** Cover J13 with an insulating cap. The lugs of J13 and J26 must not touch
- [ ] Print the assembly plan at 100 % and place real parts on it
- [ ] NUCLEO: the USB plug passes over JP3. Check with the real parts that it clears the jumper cap
- [ ] Fuse holder XFCN XF-508P-B-B: the datasheet says 15 to 30 A, LCSC lists 15 A. Check the temperature under load, 20 mm maximum height with the fuse fitted
- [ ] Motor cable wiring: identify CAN-H and CAN-L
- [ ] CAN cables to the motors: estimated from the CAD, 0.15 to 0.2 m to the abduction motors and 0.3 to 0.4 m to the hip and knee motors. The usual limit for a stub at 1 Mbit/s is 0.3 m. In a simulation, stubs up to 0.5 m still settled in time. Keep every cable below 0.5 m, twist CAN-H and CAN-L, and check the error counters. The motors are set to 500 kbit/s by default.

## First power-up
- [ ] With no motors or Jetson connected, check for a short between plus and minus
- [ ] Use a lab power supply at 24 V with a 0.5 A current limit, then measure 5 V at the converter
- [ ] Connect and test one motor, then add the others
- [ ] Measure the temperature at M10, M3 and M9 under load
