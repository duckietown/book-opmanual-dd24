```{seo}
:description: Learn how to calibrate the PX4 gyroscope, accelerometer, and level horizon on the Duckiedrone with QGroundControl for stable flight.
:keywords: Duckiedrone accelerometer calibration, Duckiedrone gyroscope calibration, PX4 calibration, IMU calibration, flight controller calibration, DD24 setup, QGroundControl
```

```{needget}
- A base station computer with [QGroundControl installed](qgroundcontrol-installation)

- A Flight Controller with the Duckiedrone firmware: [](dd24-b-fc-config)

- A data-capable USB-A-to-USB-C cable and any required adapter

- A level surface
---
- A Flight Controller with a calibrated gyroscope, accelerometer, and level horizon
```

(dd24-sensor-calibration)=
# Sensor calibration

The Flight Controller estimates the attitude of the Duckiedrone from its gyroscope and accelerometer. The firmware contains no calibration values, because they belong to one specific board, so these sensors must be calibrated on the actual Flight Controller before the first flight.

```{danger}
Remove the propellers before calibrating the Flight Controller.
```

Connect QGroundControl to the Flight Controller over USB, as described in [](dd24-b-fc-config-connect). Then do the three calibrations below, in this order.

(dd24-calibrate-gyroscope)=
## 1. Gyroscope

```{figure} ../_images/fc-setup/qgc-calibrate-gyroscope.gif
:align: center
:width: 100%
:alt: Animation of the gyroscope calibration in QGroundControl, next to a Duckiedrone standing flat on a table
:name: qgc-calibrate-gyroscope

Gyroscope calibration. The numbers match the steps below.
```

1. Open **Sensors**, then **Gyroscope**.

2. Click **Calibrate Gyroscope**.

3. Place the Duckiedrone flat on a level table, and click **Ok**.

4. Do not touch the Duckiedrone until the picture shows **Completed**.

(dd24-calibrate-accelerometer)=
## 2. Accelerometer

```{figure} ../_images/fc-setup/qgc-calibrate-accelerometer.gif
:align: center
:width: 100%
:alt: Animation of the accelerometer calibration in QGroundControl, next to a Duckiedrone turning to each of the six sides
:name: qgc-calibrate-accelerometer

Accelerometer calibration. The Duckiedrone on the right shows how to hold each side.
```

1. Open **Sensors**, then **Accelerometer**.

2. Click **Calibrate Accelerometer**.

3. Keep **No rotation** selected, and click **Ok**.

4. Hold the Duckiedrone still on each of the six sides, until the picture of that side shows **Completed**. The sides can be done in any order:

   - Level

   - Right side down

   - Left side down

   - Front up

   - Front down

   - Upside down

5. Wait for **Calibration complete**.

```{note}
The front is the side with the camera. Hold the Duckiedrone by its frame, so that it does not rest on the camera.
```

(dd24-calibrate-level-horizon)=
## 3. Level horizon

```{figure} ../_images/fc-setup/qgc-calibrate-level-horizon.gif
:align: center
:width: 100%
:alt: Animation of the level horizon calibration in QGroundControl, next to a Duckiedrone standing flat on a table
:name: qgc-calibrate-level-horizon

Level horizon calibration. The numbers match the steps below.
```

1. Open **Sensors**, then **Level Horizon**.

2. Click **Level Horizon**.

3. Place the Duckiedrone flat on a level table, and click **Ok**.

4. Do not touch the Duckiedrone until the text `calibration done: level` appears.

## Checkpoint ✅

To verify that the calibrations completed:

```{testexpect}
Open the **Summary** page of QGroundControl.
---
**Sensors** has a green dot, and **Gyro** and **Accelerometer** show **Ready**.
```

```{figure} ../_images/fc-setup/qgc-summary-calibrated.png
:align: center
:width: 100%
:alt: Summary page of QGroundControl with the Sensors section highlighted, with a green dot and the text Ready for the gyroscope and the accelerometer
:name: qgc-summary-calibrated

**Summary** page after the three calibrations.
```

## Next step

Continue to [](dd24-motor-configuration).
