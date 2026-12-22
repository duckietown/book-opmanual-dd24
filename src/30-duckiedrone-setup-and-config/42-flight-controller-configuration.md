```{seo}
:description: Connect the Flight Controller of a Duckiedrone DD24-B or DD24-C to QGroundControl and check its PX4 firmware.
:keywords: Duckiedrone, DD24-B, DD24-C, flight controller, FC, QGroundControl, PX4, Mamba F405 MK2 V2, K320 F405 V2
```

```{needget}
- A base station computer with [QGroundControl installed](qgroundcontrol-installation)

- A Flight Controller running PX4: [](dd24-fc-init)

- A data-capable USB-A-to-USB-C cable
---
- A Flight Controller that is ready to be calibrated
```

(dd24-b-fc-config)=
# Checking the Flight Controller

This page is a quick check that the right firmware is installed. There is nothing to configure, because the firmware already contains all the Duckiedrone settings.

```{danger}
Before beginning, **remove the propellers** and **disconnect the battery from the PDB**.
```

(qgroundcontrol-connection)=
(dd24-b-fc-config-connect)=
## 1. Connect to QGroundControl

1. Connect the Flight Controller to the base station with its USB cable. On an assembled Duckiedrone, this cable is plugged into the Raspberry Pi: unplug it there, and plug that end into the base station.

2. Open QGroundControl. It finds the Flight Controller and connects to it by itself.

3. Click the QGroundControl icon in the top-left corner, select **Vehicle Configuration**, and open the **Summary** page.

(dd24-b-fc-config-check)=
## 2. Check the Summary page

In the **Airframe** section, check that these two versions match:

:::::{grid} 1 2 2 2
:gutter: 3

::::{grid-item-card} Firmware Version
:text-align: center

<p style="text-align: center; font-size: 1.8em; font-weight: bold; margin: 0">1.18.0</p>
::::

::::{grid-item-card} Custom Fw. Ver.
:text-align: center

<p style="text-align: center; font-size: 1.8em; font-weight: bold; margin: 0">1.0.0</p>
::::

:::::

```{figure} ../_images/fc-setup/qgc-summary-page.png
:align: center
:width: 100%
:alt: Summary page of QGroundControl. Firmware Version 1.18.0 and Custom Fw. Ver. 1.0.0 must match, Sensors is red until calibrated, and Radio is always red
:name: qgc-summary-page

**Summary** page of a new Flight Controller.
```

**Sensors** turns green after the [sensor calibration](dd24-sensor-calibration). **Radio** is always red, because the Duckiedrone has no radio transmitter.

(dd24-b-fc-config-parameters)=
## 3. Look at the parameters (optional)

Parameters are the settings of PX4, such as the number of battery cells. The flashed firmware already contains the right values for the Duckiedrone, so there is nothing to set. This is where to find them:

1. Click **Parameters** in the left sidebar.

2. Click the **Modified** tab. It lists the parameters that differ from the PX4 defaults.

```{figure} ../_images/fc-setup/qgc-parameters-check.png
:align: center
:width: 100%
:alt: Parameters page of QGroundControl with the Parameters entry of the sidebar and the Modified tab highlighted
:name: qgc-parameters-check

The **Modified** tab of the **Parameters** page. The numbers match the steps above.
```

The list also contains the calibrations of the Flight Controller, so it is slightly different on every Duckiedrone.

(dd24-fc-parameters)=
## Duckiedrone parameters

This file lists all the parameters that the Duckiedrone firmware sets:

{download}`duckiedrone-dd24-px4-v1.18.0-1.0.0.params <../_static/dd24-fc-parameters/duckiedrone-dd24-px4-v1.18.0-1.0.0.params>`

```{attention}
Do not load this file on the Flight Controller. The firmware already contains these values. The file is only for reference.
```

PX4 has many more parameters. All of them are described in the [PX4 parameter reference](https://docs.px4.io/v1.18/en/advanced_config/parameter_reference.html), and the PX4 guide explains [how to find and change parameters](https://docs.px4.io/v1.18/en/advanced_config/parameters.html).

::::::::{admonition} What each parameter does
:class: dropdown

:::::::{div}

Each name links to its description in the PX4 parameter reference.

```{rubric} Frame and motors
```

```{list-table}
:header-rows: 1
:widths: 28 30 42
:width: 100%

* - Parameter
  - Value
  - Meaning
* - [`SYS_AUTOSTART`](https://docs.px4.io/v1.18/en/advanced_config/parameter_reference.html#SYS_AUTOSTART)
  - 4001
  - Frame type: generic quadcopter.
* - [`PWM_MAIN_TIM0`](https://docs.px4.io/v1.18/en/advanced_config/parameter_reference.html#PWM_MAIN_TIM0)
  - -3, DShot600
  - Signal sent to the ESCs of outputs 1 and 2: DShot600.
* - [`PWM_MAIN_TIM1`](https://docs.px4.io/v1.18/en/advanced_config/parameter_reference.html#PWM_MAIN_TIM1)
  - -3, DShot600
  - Signal sent to the ESCs of outputs 3 and 4: DShot600.
* - [`PWM_MAIN_FUNC1`](https://docs.px4.io/v1.18/en/advanced_config/parameter_reference.html#PWM_MAIN_FUNC1) to `PWM_MAIN_FUNC4`
  - DD24-B: 101, 102, 103, 104

    DD24-C: 103, 104, 101, 102
  - Motor connected to each of the outputs 1 to 4. `101` is motor 1, `104` is motor 4.
```

```{rubric} Sensors
```

```{list-table}
:header-rows: 1
:widths: 28 30 42
:width: 100%

* - Parameter
  - Value
  - Meaning
* - [`SYS_HAS_MAG`](https://docs.px4.io/v1.18/en/advanced_config/parameter_reference.html#SYS_HAS_MAG)
  - 0
  - The Duckiedrone has no compass.
* - [`SYS_HAS_BARO`](https://docs.px4.io/v1.18/en/advanced_config/parameter_reference.html#SYS_HAS_BARO)
  - 0, Disabled
  - The Duckiedrone does not use a barometer.
* - [`SYS_HAS_GPS`](https://docs.px4.io/v1.18/en/advanced_config/parameter_reference.html#SYS_HAS_GPS)
  - 0, Disabled
  - The Duckiedrone has no GPS.
* - [`IMU_INTEG_RATE`](https://docs.px4.io/v1.18/en/advanced_config/parameter_reference.html#IMU_INTEG_RATE)
  - 250 Hz
  - How often the motion sensor data is passed on to the position estimate.
* - [`IMU_DGYRO_CUTOFF`](https://docs.px4.io/v1.18/en/advanced_config/parameter_reference.html#IMU_DGYRO_CUTOFF)
  - 20 Hz
  - Noise filter on the rotation measurement. A lower value removes more motor vibration, but reacts more slowly.
```

```{rubric} Height
```

```{list-table}
:header-rows: 1
:widths: 28 30 42
:width: 100%

* - Parameter
  - Value
  - Meaning
* - [`EKF2_HGT_REF`](https://docs.px4.io/v1.18/en/advanced_config/parameter_reference.html#EKF2_HGT_REF)
  - 2, Range sensor
  - Main source of the height: the range sensor (ToF) under the Duckiedrone.
* - [`EKF2_RNG_CTRL`](https://docs.px4.io/v1.18/en/advanced_config/parameter_reference.html#EKF2_RNG_CTRL)
  - 2, Enabled
  - The range sensor is always used for the height.
* - [`EKF2_MIN_RNG`](https://docs.px4.io/v1.18/en/advanced_config/parameter_reference.html#EKF2_MIN_RNG)
  - 0.01 m
  - Height assumed on the ground when the range sensor gives no valid reading.
```

```{rubric} Battery
```

```{list-table}
:header-rows: 1
:widths: 28 30 42
:width: 100%

* - Parameter
  - Value
  - Meaning
* - [`BAT1_N_CELLS`](https://docs.px4.io/v1.18/en/advanced_config/parameter_reference.html#BAT1_N_CELLS)
  - 4, 4S Battery
  - Number of battery cells.
* - [`BAT1_V_EMPTY`](https://docs.px4.io/v1.18/en/advanced_config/parameter_reference.html#BAT1_V_EMPTY)
  - 3.5 V
  - Voltage at which one cell counts as empty.
* - [`BAT1_CAPACITY`](https://docs.px4.io/v1.18/en/advanced_config/parameter_reference.html#BAT1_CAPACITY)
  - 1000 mAh
  - Battery capacity used to estimate the remaining charge.
* - [`BAT1_V_DIV`](https://docs.px4.io/v1.18/en/advanced_config/parameter_reference.html#BAT1_V_DIV)
  - 11
  - Converts the voltage measured by the Flight Controller to the battery voltage.
* - [`BAT1_A_PER_V`](https://docs.px4.io/v1.18/en/advanced_config/parameter_reference.html#BAT1_A_PER_V)
  - DD24-B: 125 A/V

    DD24-C: 55.56 A/V
  - Converts the signal of the ESC current sensor to amperes.
* - [`MC_BAT_SCALE_EN`](https://docs.px4.io/v1.18/en/advanced_config/parameter_reference.html#MC_BAT_SCALE_EN)
  - 1, Enabled
  - Compensates for the lower voltage as the battery empties.
* - [`CBRK_SUPPLY_CHK`](https://docs.px4.io/v1.18/en/advanced_config/parameter_reference.html#CBRK_SUPPLY_CHK)
  - 894281
  - Turns off the check of the board supply voltage, which the Flight Controller cannot measure.
```

```{rubric} Safety
```

```{list-table}
:header-rows: 1
:widths: 28 30 42
:width: 100%

* - Parameter
  - Value
  - Meaning
* - [`COM_LOW_BAT_ACT`](https://docs.px4.io/v1.18/en/advanced_config/parameter_reference.html#COM_LOW_BAT_ACT)
  - 2, Land mode
  - The Duckiedrone lands when the battery reaches the critical level.
* - [`COM_ARM_BAT_MIN`](https://docs.px4.io/v1.18/en/advanced_config/parameter_reference.html#COM_ARM_BAT_MIN)
  - 0.2, shown as 20%
  - Minimum battery charge to arm: 20%.
* - [`NAV_DLL_ACT`](https://docs.px4.io/v1.18/en/advanced_config/parameter_reference.html#NAV_DLL_ACT)
  - 0, Disabled
  - No action when the connection to a ground station is lost.
* - [`COM_RCL_EXCEPT`](https://docs.px4.io/v1.18/en/advanced_config/parameter_reference.html#COM_RCL_EXCEPT)
  - 4
  - In `OFFBOARD` mode, the loss of manual control is ignored.
```

```{rubric} Flight and communication
```

```{list-table}
:header-rows: 1
:widths: 28 30 42
:width: 100%

* - Parameter
  - Value
  - Meaning
* - [`MPC_THR_CURVE`](https://docs.px4.io/v1.18/en/advanced_config/parameter_reference.html#MPC_THR_CURVE)
  - 2, Rescale to parameter
  - In manual flight, the center of the throttle stick always gives the hover thrust set in `MPC_THR_HOVER`.
* - [`MAV_PROTO_VER`](https://docs.px4.io/v1.18/en/advanced_config/parameter_reference.html#MAV_PROTO_VER)
  - 2
  - Communication with the Raspberry Pi and QGroundControl uses MAVLink 2.
* - [`SYS_PARAM_VER`](https://docs.px4.io/v1.18/en/advanced_config/parameter_reference.html#SYS_PARAM_VER)
  - 2
  - Version of these default values. When a new firmware changes it, all the parameters are reset.
```

```{rubric} Set by PX4
```

These parameters are also in the **Modified** tab, but their values come from PX4 and not from the Duckiedrone firmware. They are not in the file above.

```{list-table}
:header-rows: 1
:widths: 28 30 42
:width: 100%

* - Parameter
  - Value
  - Meaning
* - [`CA_ROTOR_COUNT`](https://docs.px4.io/v1.18/en/advanced_config/parameter_reference.html#CA_ROTOR_COUNT)
  - 4
  - Number of motors.
* - [`CA_ROTOR0_PX`](https://docs.px4.io/v1.18/en/advanced_config/parameter_reference.html#CA_ROTOR0_PX) to `CA_ROTOR3_PY`
  - 1 m or -1 m
  - Side of the Duckiedrone on which each motor sits. These are not real distances.
* - [`CA_ROTOR2_KM`](https://docs.px4.io/v1.18/en/advanced_config/parameter_reference.html#CA_ROTOR2_KM) and `CA_ROTOR3_KM`
  - -0.05
  - Motors 3 and 4 turn in the opposite direction to motors 1 and 2.
* - [`MAV_TYPE`](https://docs.px4.io/v1.18/en/advanced_config/parameter_reference.html#MAV_TYPE)
  - 2, Quadrotor
  - Type of vehicle shown to QGroundControl.
* - [`IMU_GYRO_RATEMAX`](https://docs.px4.io/v1.18/en/advanced_config/parameter_reference.html#IMU_GYRO_RATEMAX)
  - 800 Hz
  - How often the Flight Controller corrects the rotation.
* - [`BAT1_V_CHARGED`](https://docs.px4.io/v1.18/en/advanced_config/parameter_reference.html#BAT1_V_CHARGED)
  - 4.05 V
  - Voltage at which one cell counts as full.
* - [`EKF2_RNG_FOG`](https://docs.px4.io/v1.18/en/advanced_config/parameter_reference.html#EKF2_RNG_FOG)
  - 1 m
  - A sudden jump of the range sensor to less than this height can be ignored as fog.
* - [`RTL_RETURN_ALT`](https://docs.px4.io/v1.18/en/advanced_config/parameter_reference.html#RTL_RETURN_ALT) and `RTL_DESCEND_ALT`
  - 30 m and 10 m
  - Heights of the Return mode, which needs a GPS.
* - [`MIS_YAW_TMT`](https://docs.px4.io/v1.18/en/advanced_config/parameter_reference.html#MIS_YAW_TMT)
  - -1 s
  - Setting for missions with waypoints, which need a GPS.
```

:::::::

::::::::

(dd24-fc-custom-parameters)=
::::::::{admonition} Load custom parameters (advanced)
:class: dropdown

:::::::{div}

QGroundControl can load new parameter values from a file.

```{warning}
Wrong values can make the Duckiedrone unstable or unsafe. Change only parameters whose effect is clear, a few at a time, and keep the propellers off until the new values are checked.
```

The buttons for these steps are in the **Tools** menu, at the top right of the **Parameters** page:

```{figure} ../_images/fc-setup/qgc-parameters-tools.png
:align: center
:width: 60%
:alt: Tools menu of the Parameters page in QGroundControl, with Save to file, Load from file for review, and Reboot Vehicle highlighted
:name: qgc-parameters-tools

**Tools** menu of the **Parameters** page. The letters match the steps below.
```

```{rubric} A. Save a backup
```

Select **Tools**, then **Save to file...**. This file contains all the current parameters, including the sensor calibrations of this Flight Controller.

```{rubric} B. Write the custom file
```

Create a text file with a name that ends in `.params`. Write one line for each parameter to change, and leave out all the others. This example raises the minimum battery charge to arm from 20% to 30%:

```
# Vehicle-Id Component-Id Name Value Type
1	1	COM_ARM_BAT_MIN	0.3	9
```

- The first two numbers are always `1` on the Duckiedrone.

- The last number is the type of the value: `6` for a whole number, `9` for a decimal number.

- A line that starts with `#` is a comment.

```{rubric} C. Load the custom file
```

Select **Tools**, then **Load from file for review...**, and select the file. QGroundControl lists the new value (**File**) next to the current value (**Vehicle**) of each parameter. Check the list, and click **Ok**.

```{rubric} D. Restart and check
```

Select **Tools**, then **Reboot Vehicle**, because some parameters only change after a restart. Then search for each parameter and check its value.

```{rubric} Going back
```

To undo the changes, load the backup file from step A in the same way.

```{note}
- Do not load the backup of another Duckiedrone. It contains the calibrations and the motor order of that Duckiedrone.

- A firmware update can reset all the parameters. Keep the custom file, and load it again after the update.
```

:::::::

::::::::

(dd24-fc-tuning)=
## Flight Controller tuning

**No tuning is needed.** The firmware already contains flight settings that work for the Duckiedrone.

(dd24-b-fc-config-tips)=
## Next step

Once the Duckiedrone is fully assembled, continue to [](dd24-sensor-calibration).

(dd24-b-fc-config-faq)=
## Troubleshooting

```{trouble}
**Firmware Version** or **Custom Fw. Ver.** is different.
---
The Flight Controller runs a different firmware. Repeat [](fc-init-flash-px4).
```

```{trouble}
The instructions on this page do not work as described.
---
The Duckietown team is happy to help and to hear feedback. Ask a question in the [duckietown-sky-help](https://duckietown.slack.com/archives/CJWNCG667) Slack channel. See [instructions for joining the Duckietown Slack workspace](https://docs.duckietown.com/ente/duckietown-manual/10-setup/01-accounts/duckietown-slack-account.html).
```
