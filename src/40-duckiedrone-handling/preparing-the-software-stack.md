```{seo}
:description: Update the Duckiedrone DD24-B software stack and check in the Dashboard that it is ready for flight.
:keywords: Duckiedrone, DD24, Dashboard, software setup, software update, mavros, PX4, rosbridge, ente
```

(dd24-environment-setup)=
# Preparing the software stack

Flying the Duckiedrone requires up-to-date software on both the base station and the Duckiedrone, and a browser on the base station that can reach the Dashboard.

```{needget}
- A fully assembled Duckiedrone DD24-B with a [configured Flight Controller](dd24-b-fc-config)

- A base station on the same network as the Duckiedrone (see [](dd24-first-connection))

- The Duckietown Shell (`dts`) installed on the base station

- A Duckietown account, to sign in to the Dashboard

- Several minutes; the exact duration depends on the images to download and the network connection
---
- Updated Duckiedrone containers and base-station tools

- A signed-in Dashboard

- A Duckiedrone ready to fly from the Dashboard
```

```{note}
On the `ente` distribution, the flight code runs inside Duckietown containers and is controlled from the Dashboard. There is no need to connect to the Duckiedrone through SSH to start scripts manually.
```

## 1. Update the base station

Check that `ente` is the active Duckietown Shell profile:

````{testexpect}
On the base station, run:

```bash
dts profile list
```
---
The `ente` row starts with `>>`, which marks the active profile.
````

Then, on the base station, update the Duckietown Shell, its commands, and the Duckietown desktop software, in this order:

```bash
pipx upgrade duckietown-shell
dts update
dts desktop update
```

## 2. Update the Duckiedrone

On the base station, pull the latest containers onto the Duckiedrone, replacing `ROBOT_NAME` with the hostname set during the [microSD card initialization](dd24-sw-init):

```bash
dts duckiebot update ROBOT_NAME
```

The first update can take several minutes. Wait for the command to finish before continuing.

When the update finishes, the Duckiedrone containers start automatically. For example:

- `dashboard`: the web UI used to fly the Duckiedrone.

- `ros2-mavros`: passes commands such as arm and disarm to the flight controller, and its state back to ROS 2.

- `driver-tof-bottom` and `ros2-tof-bottom`: the altitude sensor and its ROS 2 bridge.

- `driver-camera` and `ros2-camera`: the onboard camera and its ROS 2 bridge.

See [](duckiedrone-containers) for the complete list.

### Checkpoint ✅

To verify that the update completed:

````{testexpect}
On the base station, run:

```bash
dts fleet discover
```

Use Ctrl-C to stop the command.
---
The `ROBOT_NAME` row reads `duckiedrone` in the `Type` column and `Ready` in the `Status` column.
````

To verify that the containers are running:

```{testexpect}
Open Portainer at `http://ROBOT_NAME.local:9000`, click the `primary` endpoint, then click **Containers**.
---
Each container listed above reads `healthy` in the **State** column. The list can span several pages.
```

## 3. Open the Dashboard

On the base station, open a browser and go to:

```text
http://ROBOT_NAME.local/
```

If `ROBOT_NAME.local` does not resolve, use the Duckiedrone IP address instead, shown in the `Address` column of `dts fleet discover`:

```text
http://ROBOT_IP/
```

The first time the Dashboard is opened on a freshly flashed Duckiedrone, it shows a four-step **setup wizard**. Complete the steps until the **Overview** tab appears.

(dd24-dashboard-sign-in)=
### Sign in

Without signing in, the Dashboard is read-only. The widgets show live data, but the Duckiedrone ignores every command sent from the Dashboard: the **Flight Mode** bar, arming, flight modes, **KILL**, the **Remote Control** and **Auto Hover** widgets, and the **GYRO** and **LEVEL** calibrations.

Sign in before flying:

1. Click **Sign in** at the top right of the Dashboard.

2. Click **Sign in with Duckietown**.

3. Paste the personal Duckietown token and click **Login**. The **Get your token** link opens [hub.duckietown.com/profile](https://hub.duckietown.com/profile/), where the token is shown.

    ```{figure} ../_images/dashboard/dashboard-sign-in.png
    :name: fig-dashboard-sign-in
    :align: center
    :width: 70%
    :alt: Sign in with Duckietown window with the Your Token field, the Get your token link, and the Close and Login buttons

    The **Sign in with Duckietown** window.
    ```

4. The Dashboard opens the profile page, and the user name replaces **Sign in** at the top right. Click the name of the Duckiedrone at the top left to go back to the tabs.

Back on the tabs, the Dashboard shows the **Overview** tab.

```{figure} ../_images/dashboard/info-tab.png
:name: fig-environment-setup-info-tab
:align: center
:width: 700px
:alt: Dashboard Overview tab showing the host, type, configuration, board, model, and firmware, CPU, RAM, and disk bars, temperature, power and thermal status, battery charge, voltage, and current, and the network connection

The **Overview** tab of the Dashboard.
```

## 4. Check the connection

```{testexpect}
Click the **Mission Control** tab.
---
- The top bar reads **Bridge connected**.

- In **Heartbeats Monitor**, the `ALTITUDE` and `JOYSTICK` tiles read `OK`.
```

Together, these show that the Duckiedrone containers are running, the Dashboard is receiving ROS 2 data, and the Dashboard is signed in.

The software stack is ready. Next, explore the Dashboard in more detail in [](dd24-dashboard-overview), which explains each tab and every widget used to fly the Duckiedrone.

## Troubleshooting

```{trouble}
`dts profile list` shows `>>` on a profile other than `ente`.
---
Switch to it with `dts profile switch ente`, then continue with step 1.
```

```{trouble}
The Duckiedrone is missing from `dts fleet discover`, or its `Status` does not read `Ready`.
---
`Status` reads `Booting` while the Duckiedrone starts up. Wait for it to change to `Ready`. If the Duckiedrone does not appear at all, see [](dd24-first-connection) for network troubleshooting.
```

```{trouble}
A container does not read `healthy` in Portainer.
---
Update the Duckiedrone again as described in step 2. If the problem persists, see [](dd24-troubleshooting-containers).
```

```{trouble}
The `JOYSTICK` tile reads `STALE`.
---
The Dashboard is not signed in. Sign in as described in [](dd24-dashboard-sign-in).
```

```{trouble}
The top bar does not read **Bridge connected**.
---
The Dashboard receives ROS 2 data through the `ros2-rosbridge-websocket` container. Check in Portainer that it reads `healthy`, then see [](dd24-troubleshooting-containers).
```

```{trouble}
The Dashboard does not load.
---
Check that the Duckiedrone is reachable with `ping ROBOT_NAME.local` or `ping ROBOT_IP`. See [](dd24-first-connection) for network troubleshooting.
```

```{trouble}
The Dashboard opens through `ROBOT_IP` but the widgets show no data.
---
Older Dashboard images do not support access by IP address. Update the Duckiedrone as described in step 2.
```
