# Electronic power switch v0.2

Draft. **Not built or tested yet.** The start and stop latch was simulated. The controller values were calculated from the data sheets.

This board switches the motor power of Pluto. It replaces the contactor and the control board of variants B and C. Since v0.2 it also supplies and protects the Jetson branch.

![Wiring](doku/variant_d_mosfet.svg)

![3D view](doku/board_3d_v0.2.png)

![Board](doku/board_v0.2.png)

| | |
|---|---|
| Size | 62 × 50 mm, two layers, 2 oz copper recommended |
| Battery | 6S LiPo, 18 to 25.2 V |
| Current | designed for 40 A, limited by fuse F1 |
| Calculated heat | about 0.6 W at 20 A and 2.2 W at 40 A |
| Overcurrent trip | about 110 A (97 to 123 A) for about 2 ms, then latched off |
| Hard short circuit | trips within microseconds at about 210 A |

## Connections
| Connector | Use |
|---|---|
| J1 BAT+ | from fuse F1, 10 AWG |
| J2 OUT+ | to J13 plus of the distribution board, 10 AWG |
| J3 GND | battery minus, 1.5 mm² |
| J4 E-STOP | button that **opens** when pressed (NC) |
| J5 EXT STOP | optional second stop, NC. Cut solder jumper JP1 to use it |
| J6 START | push button that closes when pressed (NO) |
| J7 JETSON 25V | pin 1 plus, pin 2 minus, to the input of the Matek converter. Not switched by the emergency stop |
| J8 STATUS | pin 1 stop state, pin 2 battery voltage, pin 3 GND. Pins 1 and 2 go to A4 and A5 on J25 of the distribution board. **Leave pin 3 open**, see [Ground connection](#ground-connection) |

**J7 carries battery voltage. Never connect the Jetson directly to it.**

## Ground connection
Both boards get their ground from one common point directly at the battery minus (star point):

- 10 AWG from the star point to J13 minus of the distribution board. This cable carries the motor current.
- 1.5 mm² from the star point to J3 of this board. This cable carries the Jetson current and voltage spikes.

Do not connect the two boards with a second ground wire. If the thick cable came loose, the motor current would flow through the thin wire and burn it. This is why pin 3 of J8 stays open. Do not use the aluminium frame as a conductor.

Check with the battery unplugged: less than 0.5 Ω between J3 and J13 minus. Pull on both cables. Then measure the voltage between J3 and J13 minus while the motors run. It should stay below 0.1 V.

## How it works
1. Connect the battery. The output stays off.
2. Press START briefly. Two transistors (Q3, Q4) form a latch and enable the controller U1.
3. U1 raises the output voltage in about 75 ms, so the motor capacitors charge gently.
4. Pressing the emergency stop removes the supply of the latch. The motors lose power and **the robot collapses**. The Jetson stays on.
5. Releasing the button does not restart the motors. Press START again.

A broken cable to the emergency stop also switches off. If the switch trips because of a short circuit, press and release the emergency stop, then press START.

Do not hold START while you release the emergency stop. The motors would switch on.

## Limits
- **A broken MOSFET usually stays on.** The button does not work any more in that case. Keep the battery plug easy to reach from outside.
- The red LED shows the motor voltage. It must go out soon after a stop. If it stays on, unplug the battery and replace the board.
- There is no low battery protection. The board switches off only at about 14 to 16 V, which is far too low for the battery. Use a LiPo alarm.
- A reversed battery destroys the motor switch. The diode D4 protects the Jetson branch.
- The board draws a small current all the time. Unplug the battery after use.
- This is a student design, not a certified safety circuit.

## Jetson protection
| Fault | Protection |
|---|---|
| Short circuit in the Jetson branch | fuse F4, 5 A, soldered |
| Reversed battery | diode D4 |
| Short drop of the battery voltage | C8 and C9 keep the Matek input above 14 V for about 2.5 to 5 ms (simulated, 25 W load) |
| Matek converter fails and passes 25 V | TVS diode at the 12 V output limits the voltage until F4 blows |

The Jetson accepts 9 to 20 V. With a failed converter the calculation gives 17 to 19.7 V at the Jetson for 2 to 15 ms until F4 blows. This is close to the limit and not tested. Keep the cable from J7 to the Matek at 0.75 mm² and not thicker. Replace the TVS diode after such a fault.

Solder the TVS diode directly at the Matek: cathode (line) to +12 V, the other side to minus. Set the Matek to 12 V **before** you connect the Jetson.

Also needed for the Jetson:
- Use an isolated CAN adapter (CANable 2.0 **Pro**) and a USB isolator for the NUCLEO. The isolator must support USB **high speed** (480 Mbit/s). The ST-LINK V3 on the NUCLEO does not work through isolators with ADuM3160 or ADuM4160. If the thick minus cable of the distribution board comes loose, the motor current could otherwise return through the USB ground and destroy the Jetson.
- Shut the Jetson down by software when the battery is low.

## Status signals on J8
Both are analog voltages, divided by 11 (100 kΩ and 10 kΩ, 1 %).

| Signal | Meaning |
|---|---|
| Pin 1, stop state | near 0 V: a stop button is pressed or its cable is broken. About 1.3 to 2.3 V: no stop is pressed |
| Pin 2, battery voltage | 2.29 V at 25.2 V, also when the motors are off |

The NUCLEO can read these signals with the motors off only if the Jetson powers it over USB. Some USB isolators do not pass enough current. Check this.

## Simulation
| Case | Result |
|---|---|
| Plug in the battery | stays off |
| START for 50 ms | switches on |
| Stop pressed, then released | off and stays off |
| Stop contact open for only 2 ms | off and stays off |
| Contact bounce on release | stays off |
| START while the stop is pressed | stays off |
| Plug in the battery, Jetson branch | peak current about 12 A for a moment |

Start with 2 mF and 30 W load: about 4.4 A and 76 W for a short time in the MOSFETs. The power limit of U1 is about 290 W.

## Check before ordering
1. Run ERC and DRC in KiCad.
2. Compare the start pulse (76 W for up to 75 ms) and the short circuit pulse (about 290 W for 2 ms, up to about 700 W for 4 ms in the worst case) with the diagram "Safe operating area" in the IPT007N06N data sheet. The diagram could not be read automatically.
3. Check the rotation of every part in the JLCPCB preview, above all U1, Q1 to Q4 and D1 to D5.

## First power-up
1. Check for short circuits between BAT+, OUT+ and GND.
2. Laboratory supply at 24 V, limited to 0.5 A, no load. Press START: the red LED lights. Press stop: it goes out.
3. Release the stop. The LED must stay off.
4. Measure J7: battery voltage, also with the stop pressed. Connect the Matek without the Jetson and measure 12 V. Only then connect the Jetson.
5. Add the distribution board without motors.
6. Use the battery with fuse F1, first with one motor, then with all motors and the robot hanging in a frame.
7. Press the stop while the motors run slowly. Repeat this test before every use.
8. Measure the temperature of Q1, Q2, R1 and D4 after some minutes.

## Placement
![Placement](doku/placement.png)

![Detail](doku/placement_detail.png)

The board sits inside the body, behind the Jetson and above the space for the Jetson plugs. A printed holder carries it on the side of the upper centre profile. The files are in `holder/` (STEP and STL). All other parts inside the body are in the [pluto_cad](https://github.com/wggRobotic/pluto_cad) repository, folder `Interior`.

- Holder: two or three M3 screws with slot nuts in the centre profile, four M2.5 screws for the board (2.1 mm holes, self-tapping in plastic).
- The CAD check shows no collision with 19 mm of height above the lower side of the board.
- There are about 2 mm between the holder and the space planned for the Jetson plugs (45 mm long, up to 20 mm high). Check this with the real plugs.
- Mount the holder first and the board afterwards. The capacitors cover one of the screws.
- There are 3 mm between the holder and the Jetson.
- To reach the Jetson plugs, loosen the screws and lift the holder out.
- The emergency stop and the START button sit in two existing openings of the rear end plate. Only thin cables run there.
