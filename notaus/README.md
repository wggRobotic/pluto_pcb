# Battery connection, fuses and emergency stop v0.1

Draft. Nothing here has been built or tested yet. The control circuit was only checked in a simulation.

This folder describes three ways to connect the battery to the [distribution board](../verteilerplatine/). All three use the same battery cable, the same 40 A main fuse and the same Jetson branch.

| | A: loop plug | B: compact relay | C: sealed contactor |
|---|---|---|---|
| Switches the motors off by | pulling a plug | button | button |
| Switching part | XT90-S | Hongfa HFE80V-40 | Hongfa HFE82V-60B |
| Continuous current of that part | 90 A connector class, check data sheet | 40 A | 60 A |
| Can break | not specified, may arc | 50 A | 600 A, once |
| Size | about a matchbox | 30 × 30 × 29 mm | 64 × 33 × 53 mm |
| Weight of that part | light | 51 g | 170 g |
| Control board needed | no | yes | yes |
| Use for | bench tests | only with a current limit in software | normal operation |

**Chosen solution: variant D**, the small [electronic power switch](mosfet_switch/). It needs no contactor. The variants A to C below stay here as alternatives.

The current and size values come from the Hongfa data sheets. Those breaking currents are for 450 V DC, far above our 25.2 V.

## Variant A
![Variant A](doku/variant_a_loop_plug.svg)

## Variant B
![Variant B](doku/variant_b_relay.svg)

## Variant C
![Variant C](doku/variant_c_contactor.svg)

## What happens when the emergency stop is pressed
- Motors, 5 V converter, fan and LED eyes lose power. **The robot collapses.** Keep hands out of the legs.
- The Jetson stays on, because it branches off before the contactor.
- Releasing the button does not restart the motors. Somebody has to press START.

This is a student design, not a certified safety circuit.

## Control board
![Board](doku/board_v0.1.png)

80 × 58 mm, two layers, four M3 holes, 39 through-hole parts. You can solder all of it by hand.

| Connector | Type | Pin 1 | Pin 2 | Pin 3 |
|---|---|---|---|---|
| J1 | JST VH, 3 pins | battery side of the contactor, via F2 | battery minus | motor side of the contactor, via F3 |
| J2 | JST VH, 2 pins | emergency stop, NC | emergency stop, NC | |
| J3 | JST VH, 2 pins | second stop, NC | second stop, NC | |
| J4 | JST VH, 2 pins | START, NO | START, NO | |
| J5 | JST XH, 2 pins | contactor coil + | contactor coil − | |
| J6 | JST XH, 3 pins | READY | RUN | GND |

NC means the contact opens when pressed. NO means it closes when pressed. If there is no second stop, plug a wire bridge into J3.

J6 gives about 2.7 V at 25.2 V battery voltage. It can go to free NUCLEO pins on J25 of the distribution board, for example READY to D10 and RUN to D6.

### How it works
1. The green READY LED lights when the battery is connected and no stop is pressed.
2. Hold START. R1 (3.3 Ω) charges the capacitors on the motor side. The yellow LED lights.
3. When the motor side reaches about 73 % of the battery voltage, relay K2 switches the contactor on and holds itself.
4. Release START as soon as the contactor clicks.

**Never hold START for longer than 2 seconds.** If there is no click, there is a short circuit or too much load. R1 gets very hot in that case. Find the fault before you try again.

D1 blocks a reversed battery, so the contactor does not close. It does **not** protect the Jetson branch.

### Simulation results
- Peak precharge current 7.2 A. Remaining voltage step when the contactor closes: 2 to 7 V.
- Starting works with up to 31 W load on the motor side at 25.2 V, 23 W at 22.2 V and 18 W at 19.8 V. **Measure the idle current of the motors first.** If twelve motors need more than that, R1 has to change.
- With a short circuit on the motor side, the contactor does not close.

## Placement in the robot
![Placement](doku/placement.png)

Proposal, checked against the CAD model: the contactor (red) fits between the hip motors at the end where the battery cable leaves the body, with 1.5 mm clearance on each side. The box on top (yellow) holds the button, START and the control board. The box and the holder are only placeholders, because the size of the button is not known yet.

Two openings left and right of the upper centre profile let a 10 mm cable bundle through the motor mounting plate.

## Wiring rules
- Put F1 as close to the battery as possible. The wire before it is not protected.
- Use 10 AWG for the 40 A path, 0.5 mm² for F2, F3 and the buttons, and 0.25 mm² for J5 and J6.
- Put F2 and F3 directly at the contactor.
- Do not switch or fuse battery minus.
- Respect plus and minus on the load terminals of the Hongfa parts, as printed on the part and in the data sheet.
- XT60 connectors are rated for about 30 A continuous. The 40 A fuse does not protect them against a long overload. Measure the real current and feel the connector temperature after the first runs.

## First power-up
1. Without battery: check with a multimeter that there is no short between plus and minus, and that J2 opens when the button is pressed.
2. Laboratory supply at 24 V, limited to 1 A, no motors and no distribution board. READY lights. Press START: the contactor clicks. Press stop: it releases.
3. Release the stop button. The contactor must **stay off**.
4. Connect the distribution board without motors and repeat with the limit at 3 A.
5. Connect the battery with one motor, then all motors, with the robot hanging in a frame.
6. Press the stop while the motors run slowly. Repeat this test before every event.

See [PARTS.md](PARTS.md) for the shopping list.
