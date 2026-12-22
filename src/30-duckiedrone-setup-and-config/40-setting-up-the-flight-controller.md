```{seo}
:description: Learn how to initialize and configure the Duckiedrone Flight Controller for the first time.
:keywords: Duckiedrone, Duckietown, autonomous drone, uav, flight controller, initialization, PX4, QGroundControl
```

```{needget}
- A base station computer running Linux (Ubuntu) or macOS

- A Duckiedrone Flight Controller: Mamba F405 MK2 V2 (DD24-B) or K320 F405 V2 (DD24-C)

- A data-capable USB cable and any required adapter to connect the base station to the Flight Controller's USB-C port

- ESCs already flashed with Bluejay
---
- A Flight Controller running the Duckiedrone version of PX4
```

(dd24-fc-setup)=
# Setting up the Flight Controller

The Flight Controller keeps the Duckiedrone stable in the air: it measures how the Duckiedrone moves and adjusts the speed of the four motors.

The Duckiedrone uses an open-source autopilot called [PX4](https://px4.io/). At this point the Flight Controller still runs Betaflight, which was needed to set up the ESCs. The next pages replace it with PX4.

The steps are the same for the DD24-B and the DD24-C.

```{attention}
Follow these pages on the base station itself, not inside a Duckietown Workspace, because the tools need direct access to the USB port.
```

## Flight Controller setup steps

1. Flash the PX4 firmware: [](dd24-fc-init).

2. Check that it works: [](dd24-b-fc-config).

3. Once the Duckiedrone is fully assembled, calibrate the sensors: [](dd24-sensor-calibration).

4. Check the motors: [](dd24-motor-configuration).

Repeat these steps every time PX4 is installed again.

```{tableofcontents}
```
