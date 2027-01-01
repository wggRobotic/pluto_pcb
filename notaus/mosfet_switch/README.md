# Electronic power switch v0.6

Draft. **Not built or tested yet.** The latch, the precharge and the start were simulated with simplified models. The controller values were calculated from the data sheets.

This board switches the motor power of Pluto. It needs no relay and no contactor. Since v0.2 it also supplies and protects the Jetson branch. New in v0.3: capacitor C10, so that a short bounce of the stop contact does not make the robot collapse. New in v0.4: a separate precharge path, because the MOSFETs could not handle the start pulse of the older versions. New in v0.5: screw connections instead of soldered power cables. New in v0.6: cheaper M4 terminals that JLCPCB has in stock, and no copper below the screw heads of the board.

![Wiring](doku/variant_d_mosfet.svg)

![3D view](doku/board_3d_v0.6.png)

![Board](doku/board_v0.6.png)

| | |
|---|---|
| Size | 62 × 50 mm, two layers, 2 oz copper recommended |
| Battery | 6S LiPo, 18 to 25.2 V |
| Current | designed for 40 A, limited by fuse F1 |
| Calculated heat | about 0.6 W at 20 A and 2.2 W at 40 A |
| Overcurrent trip | about 110 A (97 to 123 A) for about 0.15 ms, then latched off |
| Hard short circuit | trips within microseconds at about 210 A |

## Connections
| Connector | Use |
|---|---|
| J1 BAT+ | M4 terminal, from fuse F1, 10 AWG |
| J2 OUT+ | M4 terminal, to J13 (+) of the distribution board, 10 AWG |
| J3 GND | M4 terminal, battery minus, 1.5 mm² |
| J4 E-STOP | button that **opens** when pressed (NC) |
| J5 EXT STOP | optional second stop, NC. Cut solder jumper JP1 to use it |
| J6 START | push button that closes when pressed (NO) |
| J7 JETSON 25V | pin 1 plus, pin 2 minus, to the input of the Matek converter. Not switched by the emergency stop |
| J8 STATUS | pin 1 stop state, pin 2 battery voltage, pin 3 GND. Pins 1 and 2 go to A4 and A5 on J25 of the distribution board. **Leave pin 3 open**, see [Ground connection](#ground-connection) |

**J7 carries battery voltage. Never connect the Jetson directly to it.**

## Power terminals
J1, J2 and J3 are the same part: M4 PCB terminal XFCN T44008 (C481445), rated 50 A by the manufacturer. The cable is screwed on with a ring lug.

1. Unplug the battery. **J1 always carries battery voltage, also when the emergency stop is pressed.**
2. Crimp ring lugs on the cables with a proper crimping tool: 10 AWG with an M4 lug for 4 to 6 mm², 1.5 mm² with an M4 lug for 1.5 mm². Cover the crimp with heat shrink tubing.
3. Put the lug directly on the terminal. The spring washer goes between lug and screw head, never below the lug.
4. The terminal is 6.2 mm high. **The end of the screw must not touch the board.** With a 1 mm lug, use an M4 × 6 screw, or M4 × 8 with washers that are at least 1.5 mm thick together.
5. Tighten to about 0.8 Nm. This is our estimate, the data sheet gives no torque. Hold the terminal with pliers while you tighten, so that the solder joints are not twisted.
6. The lugs must not touch other parts or the screws of the board. Use screws with a flat head next to J2.
7. Cover J1 and J2 with an insulating cap.
8. Check the screws after the first run and then before every competition. Measure the temperature of J1 and J2 after some minutes under load.

## Wiring rules
- Put F1 as close to the battery as possible. The wire before it is not protected.
- Use 10 AWG for the 40 A path and 0.25 mm² for the buttons and J8.
- Do not switch or fuse battery minus.
- XT60 connectors are rated for about 30 A continuous. The 40 A fuse does not protect them against a long overload. Measure the real current and feel the connector temperature after the first runs.

## Ground connection
Both boards get their ground from one common point directly at the battery minus (star point):

- 10 AWG from the star point to J26 (−) of the distribution board. This cable carries the motor current.
- 1.5 mm² from the star point to J3 of this board. This cable carries the Jetson current and voltage spikes.

Do not connect the two boards with a second ground wire. If the thick cable came loose, the motor current would flow through the thin wire and burn it. This is why pin 3 of J8 stays open. Do not use the aluminium frame as a conductor.

Check with the battery unplugged: less than 0.5 Ω between J3 and J26 (−). Pull on both cables. Then measure the voltage between J3 and J26 (−) while the motors run. It should stay below 0.1 V.

## How it works
1. Connect the battery. The output stays off.
2. Press START briefly. Two transistors (Q3, Q4) form a latch and enable the controller U1.
3. Q5 switches on for about 0.5 s (0.25 to 1.4 s with all tolerances). The motor capacitors charge through R23 to R26 (together 11.75 Ω).
4. Q7 compares the output with the battery. When the difference is below about 7 V, it releases U1, and U1 closes the big MOSFETs Q1 and Q2. This takes about 0.05 to 0.3 s after START, depending on the capacitors.
5. Pressing the emergency stop removes the supply of the latch. The motors lose power and **the robot collapses**. The Jetson stays on.
6. Releasing the button does not restart the motors. Press START again.

A broken cable to the emergency stop also switches off. C10 bridges interruptions of up to about 2 to 5 ms, for example from a hard step. A real stop takes effect about 5 to 15 ms after the contact opens (simulated). The contact must stay open for at least 0.1 s, so use a **latching** button. If the switch trips because of a short circuit, press and release the emergency stop, then press START.

**If the motors do not start:** the output did not charge in time. The board then stays off. Press the emergency stop, wait two seconds, release it and press START again. If it fails again, look for a short circuit or a load that draws too much current. During the start the load must stay below about 6 W (battery nearly empty) to 10 W (battery full). Switch on the fan and other loads later. Do not press START again and again: with a short circuit R23 to R26 get very hot each time.

Do not hold START while you release the emergency stop. The motors would switch on.

## Limits
- **A broken MOSFET usually stays on.** The button does not work any more in that case. Keep the battery plug easy to reach from outside.
- A broken Q5 can also keep a small voltage on the output. R23 to R26 limit the current to about 2 A.
- The red LED shows the motor voltage. It must go out soon after a stop. If it stays on, unplug the battery and replace the board.
- **A short circuit in one motor stops all motors.** The switch is faster than the 15 A fuse of that motor, so this fuse may stay intact. To find the fault, unplug the battery, remove all motor fuses and add them one by one.
- The stop contact carries only about 0.8 mA. Choose a button whose data sheet allows such a small current, for example with gold contacts.
- Fuse F4 can break 300 A at 32 V DC. A direct short circuit at J7 can come close to that or exceed it. Insulate J7 and its cable well.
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

**Before you connect J8: open the solder bridges SB2 and SB3 on the bottom of the NUCLEO-G431KB.** They are closed by default and join A4 to D4 and A5 to D5. The I2C pull-up resistors on the distribution board (R30, R31) would then lift both signals. A pressed stop would read about 2.2 V, the same as "no stop pressed". Check with a multimeter: no connection between A4 and D4, and none between A5 and D5.

Use the stop signal only as information for the software. The stop itself works without the NUCLEO.

The NUCLEO can read these signals with the motors off only if the Jetson powers it over USB. Some USB isolators do not pass enough current. Check this.

## Simulation
| Case | Result |
|---|---|
| Plug in the battery | stays off |
| START for 50 ms | switches on |
| Stop pressed, then released | off and stays off |
| Stop contact open for 2 ms | keeps running |
| Stop contact open for 10 to 80 ms | can switch off for a moment and start again softly |
| Stop contact open for 0.1 s or more | off and stays off |
| Contact bounce on release | stays off |
| START while the stop is pressed | stays off |
| Plug in the battery, Jetson branch | peak current about 12 A for a moment |

### Start (simulated)
| Battery | Motor capacitors | Q1 and Q2 on after | Highest load on one MOSFET |
|---|---|---|---|
| 25.2 V | 2 mF | 0.06 s | 15 W (5.4 V, 2.7 A) |
| 25.2 V | 8 mF | 0.19 s | 69 W (6.2 V, 11 A) |
| 25.2 V | 12 mF | 0.27 s | 105 W (6.4 V, 17 A) |
| 19 V | 12 mF | 0.27 s | 100 W (5.9 V, 17 A) |
| 25.2 V | output shorted | stays off | 0 W, about 4 to 19 J in each precharge resistor |

These pulses last about 5 ms. At 6 V the data sheet of the IPT007N06N allows about 38 A for 10 ms (25 °C, read from the diagram). The capacitance of the motor drivers is not known, 2 to 12 mF is an assumption.

### Short circuit while running (calculated)
U1 limits the power to about 290 W, which is about 12 A at 25 V, and switches off after about 0.15 ms. The worst case with all tolerances is about 700 W (28 A) for 0.25 ms. The data sheet allows about 13 A for 1 ms and 150 A for 0.1 ms at 25 V and 25 °C, which gives about 55 A for 0.25 ms. With a warm MOSFET about two thirds of that are left.

## Check before ordering
1. ERC and DRC in KiCad: done on 2027-01-01 with v0.6, 0 errors, 0 unconnected pads, only harmless warnings. Repeat them after every change. Do not update footprints or symbols from the library, this could change the checked board.
2. Check the rotation of every part in the JLCPCB preview, above all U1, Q1 to Q7 and D1 to D7, and the position of the terminals J1 to J3.
3. JLCPCB options: 1.6 mm, 2 oz copper, lead-free HASL, assembly of 2 boards, top side, "Confirm Parts Placement" yes, remove the edge rails before delivery.

## First power-up
1. Check for short circuits between BAT+, OUT+ and GND.
2. Laboratory supply at 24 V, limited to 3 A, no load. Press START: the red LED lights. Press stop: it goes out.
3. Release the stop. The LED must stay off.
4. Measure J7: battery voltage, also with the stop pressed. Connect the Matek without the Jetson and measure 12 V. Only then connect the Jetson.
5. Add the distribution board without motors. If you have an oscilloscope, record the output voltage while starting. It must rise smoothly and reach the battery voltage in less than 0.4 s.
6. Use the battery with fuse F1, first with one motor, then with all motors and the robot hanging in a frame.
7. Press the stop while the motors run slowly. Repeat this test before every use.
8. Measure the temperature of Q1, Q2, R1 and D4 after some minutes.

## Placement
![Placement](doku/placement.png)

![Detail](doku/placement_detail.png)

The board sits inside the body, behind the Jetson and above the space for the Jetson plugs. A printed holder carries it on the side of the upper centre profile. The files are in `holder/` (STEP and STL). All other parts inside the body are in the [pluto_cad](https://github.com/wggRobotic/pluto_cad) repository, folder `Interior`.

- Holder: two or three M3 screws with slot nuts in the centre profile, four M2.5 screws for the board (2.1 mm holes, self-tapping in plastic, head or washer at most 5 mm wide).
- The CAD check shows no collision with 19 mm of height above the lower side of the board.
- There are about 2 mm between the holder and the space planned for the Jetson plugs (45 mm long, up to 20 mm high). Check this with the real plugs.
- Mount the holder first and the board afterwards. The capacitors cover one of the screws.
- There are 3 mm between the holder and the Jetson.
- To reach the Jetson plugs, loosen the screws and lift the holder out.
- The emergency stop and the START button sit in two existing openings of the rear end plate. Only thin cables run there.
