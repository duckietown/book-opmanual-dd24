```{seo}
:description: Configure the motor order and spinning direction of the Duckiedrone in QGroundControl, and reverse a motor that turns the wrong way.
:keywords: Duckiedrone, DD24, motor order, motor direction, spin direction, QGroundControl, PX4, DShot, Bluejay, Mamba F405 MK2 V2, K320 F405 V2
```

```{needget}
- A base station computer with [QGroundControl installed](qgroundcontrol-installation)

- An initialized Flight Controller running PX4: [](dd24-b-fc-config)

- ESCs already flashed with Bluejay

- The Duckiedrone battery and a long data-capable USB-A-to-USB-C cable
---
- A Flight Controller that drives the four motors in the correct order, each turning the right way
```

(dd24-motor-configuration)=
# Motor configuration

The Flight Controller expects each motor at a specific corner of the Duckiedrone, turning in a specific direction. If either is wrong, the Duckiedrone will not fly and may flip over the instant it leaves the ground. Work through this page slowly.

```{danger}
Keep the propellers off the entire time while following instructions on this page.
```

```{attention}
Make sure the battery is charged, and connect it to the Duckiedrone, since the motors need power to spin.
```

## 1. Connect the Flight Controller to the base station

Connect the Flight Controller to QGroundControl over USB, as described in [](dd24-b-fc-config-connect).

(dd24-motor-order)=
## 2. Motor order

Each motor has a number, a corner, and a direction. The front is the side with the camera, and the arrow in the diagram of QGroundControl points to it.

```{figure} ../_images/motors-esc/dd24-motor-directions.gif
:align: center
:width: 100%
:alt: Duckiedrone seen from above without propellers. Motor 1, front right, black nut, and motor 2, rear left, black nut, turn counter-clockwise. Motor 3, front left, red nut, and motor 4, rear right, red nut, turn clockwise.
:name: dd24-motor-directions

The four motors of the Duckiedrone, seen from above.
```

The **Actuators** page of QGroundControl connects each motor number to a real motor. The letters in this picture are used in the steps below:

```{figure} ../_images/motors-esc/qgc-actuators-marked.png
:align: center
:width: 100%
:alt: QGroundControl Actuators page with five marked areas. A is the Actuators entry in the sidebar, B the Identify and Assign Motors button, C the switch that enables the sliders, D the four motor sliders, and E the two Set Spin Direction buttons.
:name: qgc-actuators-marked

**Actuators** page of QGroundControl.
```

To set the motor order:

1. Open the **Actuators** page (**A**).

2. Click **Identify & Assign Motors** (**B**). This message appears:

   ```{image} ../_images/motors-esc/qgc-identify-motors.png
   :align: center
   :width: 60%
   :alt: Motor Order Identification and Assignment message of QGroundControl with the Yes button highlighted
   ```

3. Check that the propellers are removed, and click **Yes**. One motor spins for half a second.

4. In the diagram of QGroundControl, click the motor at the corner that just spun. The next motor then spins.

   - To see the same motor spin again, click **Spin Motor Again**.
   - After a wrong click, click **Abort** and start again from step 2. The motor order has not changed yet.

5. Continue until all four motors are done. QGroundControl then assigns the motors in the selected order.

## 3. Motor spin direction

Once every motor has the correct number, check the direction in which each one turns:

1. Turn on the switch **Propellers are removed - Enable sliders** (**C**).

2. Move the slider of **Motor 1** (**D**) up a little, and compare the direction of the motor with [the picture of the four motors](dd24-motor-directions). Then move the slider back down.

3. Repeat for the other three motors, and make a note of any motor that turns the wrong way.

If all four motors turn the right way, continue to the [checkpoint](dd24-motor-checkpoint).

### Reverse a motor

```{warning}
Before reversing a motor, compare the color of its nut with [the picture of the four motors](dd24-motor-directions). A motor with the wrong nut color was mounted on the wrong arm. Do not reverse it: its propeller nut would then unscrew in flight. Fix the assembly instead, by following [](duckiedrone-dd24-b-assembly-instructions).
```

1. Turn off the switch (**C**). The **Set Spin Direction** buttons work only while it is off.

2. Click **Set Spin Direction 2** (**E**) and select the motor.

3. Turn the switch on again and spin the motor. If it still turns the wrong way, repeat with **Set Spin Direction 1**. QGroundControl cannot show the current direction, so both may have to be tried.

4. Disconnect and reconnect the battery, then spin the motor once more to check that the new direction was saved.

Repeat these steps for every motor that was turning the wrong way.

(dd24-motor-checkpoint)=
## Checkpoint ✅

To verify the motor order and the spin directions:

```{testexpect}
With the propellers off and the battery connected, spin each of the four motors from the **Actuators** page.
---
Each motor spins at the corner and in the direction shown in [the picture of the four motors](dd24-motor-directions).
```

## Next step

Disconnect the battery. Then unplug the USB cable of the Flight Controller from the base station, and plug it back into the Raspberry Pi.

The Duckiedrone setup and configuration is now complete: continue to [](dd24-environment-setup).

## Troubleshooting

```{trouble}
The motor identification popup does not appear.
---
Assign the motors by hand. Turn on the switch that enables the motor sliders on the **Actuators** page, then move one slider by a small amount and watch which motor on the frame spins. Note the corner that moved. Then turn the switch off, because the outputs can be changed only while it is off, and assign that output to the corresponding motor function in the interface. Repeat for all four motors until every number lines up with the real position on the frame.

Move the sliders only a little and keep the propellers off. Just enough movement to see which motor turns is needed.
```

```{trouble}
A setup step does not work as described.
---
See [](dd24-troubleshooting-faq).
```
