```{seo}
:description: Fly the Duckiedrone DD24-B in AUTO HOVER from the Dashboard, where optical flow and the hover controller hold its height and its speed over the floor at zero, and nudges move it.
:keywords: Duckiedrone, DD24, auto hover, optical flow, hover controller, OFFBOARD, nudge, take off, land, Dashboard
```

(dd24-flying-auto-hover)=
# Auto hover

```{needget}
- A Duckiedrone that passed the checks and the arm and disarm test: [](dd24-flying)

- A first flight in **MANUAL FLIGHT**: [](dd24-flying-manual)

- An up-to-date Duckiedrone: [](dd24-environment-setup)

- A matte, highly textured floor under the flight area
---
- A Duckiedrone that takes off, hovers, moves on request, and lands on its own

- A duckie captain with both hands free
```

In **AUTO HOVER**, two programs running on the Duckiedrone fly it instead of the keyboard:

- **Optical flow** measures the speed of the Duckiedrone over the floor, from the camera image.

- The **hover controller** holds the height, read from the altitude node, and holds the speed over the floor at zero, read from optical flow. It flies PX4 in `OFFBOARD` mode.

The Dashboard only sends requests, such as take off, move forward, or land. The controller decides how to fly them, and answers in the **DRONE SAYS** section of the **Auto Hover** widget, described in [](dd24-dashboard-auto-hover).

```{figure} ../_images/dashboard/mission-control-auto-hover.png
:name: fig-flying-auto-hover-card
:align: center
:width: 90%
:alt: Auto Hover widget while the Duckiedrone hovers, with the FLIGHT, MOVE, HEIGHT, and DRONE SAYS sections, and DRONE SAYS reading Holding at 60 cm

The **Auto Hover** widget while the Duckiedrone hovers.
```

```{attention}
The hover controller holds the speed of the Duckiedrone over the floor at zero, not its position. After a push or a draft, it stops where it ended up and does not come back, and a slow drift adds up over a long hover. It does not see walls or obstacles.
```

(dd24-flying-auto-hover-install)=
## Before the first flight

Update the Duckiedrone before the first flight in **AUTO HOVER**, as described in [](dd24-environment-setup). The update installs the two containers of **AUTO HOVER**, `optical-flow` and `pid-controller`, without starting them, and the default camera calibration that optical flow needs.

## Switch to AUTO HOVER

1. Place the Duckiedrone on the floor, camera forward, and keep it disarmed.

2. In the **Flight Mode** bar, click **AUTO HOVER**. The Dashboard starts `optical-flow`, then `pid-controller`, and **AUTO HOVER** reads `starting...` with the seconds elapsed.

    ```{figure} ../_images/dashboard/flight-mode-starting.png
    :name: fig-flying-auto-hover-starting
    :align: center
    :width: 60%
    :alt: Flight Mode bar with AUTO HOVER selected and reading starting... 1 s

    **AUTO HOVER** starting.
    ```

3. Wait for **AUTO HOVER** to read `● ready`.

    ```{figure} ../_images/dashboard/flight-mode-ready.png
    :name: fig-flying-auto-hover-flight-mode
    :align: center
    :width: 60%
    :alt: Flight Mode bar with AUTO HOVER selected and reading ready

    **AUTO HOVER** ready.
    ```

4. Check that the **Auto Hover** widget has replaced the **Remote Control** widget, and that **DRONE SAYS** reads `Ready: press ARM, then TAKE OFF.`

    ```{figure} ../_images/dashboard/auto-hover-ready.png
    :name: fig-flying-auto-hover-ready
    :align: center
    :width: 90%
    :alt: Auto Hover widget before arming, with the TAKE OFF and LAND buttons, striped arrows with a dashed border, and DRONE SAYS reading Ready, press ARM, then TAKE OFF

    The **Auto Hover** widget before arming. The striped arrows with a dashed border are unavailable. Later in the climb they look normal, but they respond only once the Duckiedrone hovers.
    ```

The keyboard does not fly the Duckiedrone in **AUTO HOVER**, and <kbd>Space</kbd> does nothing. The **FLIGHT MODE** column of the **Arm / Disarm** widget shows only **OFFBOARD**.

```{note}
Fly from one Dashboard tab only. The tab that switched to **AUTO HOVER**, or that sent a flight command, is the pilot tab. If the pilot tab is closed or loses its connection for `2 s` while the Duckiedrone flies, the Duckiedrone lands. Other tabs show the flight but do not keep it alive.
```

## Take off

1. Click the **ARM / DISARM** button. In **AUTO HOVER**, the request goes to the hover controller, which switches PX4 to `OFFBOARD`, arms it, and keeps the current heading. The button reads `ARMED`, **OFFBOARD** becomes highlighted, and the motors spin at idle speed.

    ```{figure} ../_images/dashboard/auto-hover-arm-disarm.png
    :name: fig-flying-auto-hover-armed
    :align: center
    :width: 50%
    :alt: Arm / Disarm widget reading ARMED, with the OFFBOARD flight mode button highlighted and the KILL button

    The **Arm / Disarm** widget, armed in **AUTO HOVER**.
    ```

2. Click **TAKE OFF**. PX4 disarms a Duckiedrone that has not taken off about 10 seconds after arming, so click **TAKE OFF** soon after arming, or arm again. The Duckiedrone climbs to `0.6 m` in about 6 seconds, and **DRONE SAYS** reads `Taking off to 60 cm, holding position.`

    ```{figure} ../_images/dashboard/auto-hover-taking-off.png
    :name: fig-flying-auto-hover-taking-off
    :align: center
    :width: 90%
    :alt: Auto Hover widget during takeoff, with striped arrows and DRONE SAYS reading Taking off to 60 cm, holding position

    Taking off. The arrows stay unavailable during the climb.
    ```

3. Wait for **DRONE SAYS** to read `Holding at 60 cm.` The Duckiedrone now holds its height and keeps its speed over the floor near zero, the arrows become available, and the **Altitude** widget reads about `0.6 m`.

    ```{figure} ../_images/dashboard/auto-hover-altitude.png
    :name: fig-flying-auto-hover-altitude
    :align: center
    :width: 60%
    :alt: Altitude widget with the altitude line flat at about 0.6 meters

    The **Altitude** widget while the Duckiedrone hovers at `0.6 m`.
    ```

```{danger}
Keep hands away from the propellers while the Duckiedrone is armed. Keep the mouse pointer near **KILL**: it stops the motors immediately, in both flight modes.
```

(dd24-flying-auto-hover-nudge)=
## Move the Duckiedrone with nudges

A nudge is one small move: press an arrow once, the Duckiedrone moves a little, then stops on its own. There is no button to hold down.

- **MOVE**: **FORWARD**, **BACK**, **LEFT**, and **RIGHT** move the Duckiedrone about `15 cm`, relative to its nose, the side with the camera. **LEFT** and **RIGHT** slide it sideways; the nose keeps pointing the same way.

- **HEIGHT**: **UP** and **DOWN** move the hover height by `10 cm`, between `0.4 m` and `0.7 m`. At `0.7 m` **UP** becomes unavailable, and at `0.4 m` **DOWN** does.

```{figure} ../_images/dashboard/auto-hover-nudge.png
:name: fig-flying-auto-hover-nudge
:align: center
:width: 90%
:alt: Auto Hover widget during a LEFT nudge, with the LEFT arrow filled and DRONE SAYS reading Moving to the left 15 cm

A **LEFT** nudge running: the pressed arrow is filled until the Duckiedrone has moved and settled.
```

One nudge runs at a time. While the Duckiedrone moves, the other arrows are disabled. The next press is accepted `2 s` after the move ends. To move further, press the same arrow again after each move ends.

## Land

1. Click **LAND**. The Duckiedrone descends at `10 cm/s`, and **DRONE SAYS** reads `Landing.` Close to the floor, the controller brings the motors down to idle.

    ```{figure} ../_images/dashboard/auto-hover-landing.png
    :name: fig-flying-auto-hover-landing
    :align: center
    :width: 90%
    :alt: Auto Hover widget during landing, with striped arrows and DRONE SAYS reading Landing

    Landing. The arrows stay unavailable until the next takeoff.
    ```

2. Disarm with the **ARM / DISARM** button, or wait a few seconds for PX4 to disarm on its own.

The **ARM / DISARM** button refuses to disarm while the Duckiedrone is in the air. **DRONE SAYS** then reads `Cannot disarm in the air: press LAND, or KILL in an emergency.`

### Checkpoint ✅

After the first flight in **AUTO HOVER**:

```{testexpect}
Arm, take off, and wait for `Holding at 60 cm.` Press **LEFT** once, wait for `Holding at 60 cm.` again, then land and disarm.
---
- After takeoff, the **Altitude** widget reads about `0.6 m`, and the Duckiedrone stays near its takeoff spot, drifting slowly at most.

- After **LEFT**, the Duckiedrone slides about a hand width to its left, then stops.

- After landing, **Arm / Disarm** reads `DISARMED`, and **Motors PWM** shows all four motors at `0`.
```

## Back to MANUAL FLIGHT

While the Duckiedrone is armed, **MANUAL FLIGHT** is locked and reads `land and disarm to switch`.

```{figure} ../_images/dashboard/flight-mode-armed.png
:name: fig-flying-auto-hover-locked
:align: center
:width: 60%
:alt: Flight Mode bar with AUTO HOVER reading armed and MANUAL FLIGHT striped and reading land and disarm to switch

**MANUAL FLIGHT** locked while the Duckiedrone is armed.
```

With the Duckiedrone landed and disarmed, click **MANUAL FLIGHT**. The Dashboard stops `pid-controller`, then `optical-flow`, and sets PX4 back to `STABILIZED`. **MANUAL FLIGHT** reads `stopping...` until both containers have stopped, then the **Remote Control** widget comes back.

```{figure} ../_images/dashboard/flight-mode-stopping.png
:name: fig-flying-auto-hover-stopping
:align: center
:width: 60%
:alt: Flight Mode bar with MANUAL FLIGHT reading stopping

Back to **MANUAL FLIGHT**: the two containers stopping.
```

```{note}
The two containers restart with the Duckiedrone if they were running when it was switched off. After a reboot, the **Flight Mode** bar can show **AUTO HOVER** selected. Click **MANUAL FLIGHT** to stop them.
```

(dd24-flying-auto-hover-safety)=
## What the Duckiedrone does on its own

The hover controller never arms the Duckiedrone by itself. Once it flies, it reacts to these events without waiting for the pilot:

| Event | What the Duckiedrone does |
| --- | --- |
| The pilot tab closes or loses its connection for `2 s` | Lands. |
| Optical flow stops | Keeps the height and flies level, without holding its speed over the floor at zero, so it can drift. **DRONE SAYS** reads `Optical flow stopped: press LAND.`, and **LAND** stays available. Press **LAND**. |
| The height reading stops | Flies level and descends slowly, and stops the motors after `6 s`. |
| It climbs above `0.8 m` (`1.5 m` on a virtual Duckiedrone in the Duckiematrix) | Lands. |
| It leans at its tilt limit of `5°` for `2 s`, for example against a strong push | Stops holding its speed over the floor and lands. |
| **KILL** is clicked | The motors stop immediately, so a flying Duckiedrone falls. |
| PX4 leaves `OFFBOARD` | The hover controller stops sending commands and no longer flies the Duckiedrone. Be ready to click **KILL**. |

```{warning}
The hover controller does not land on a low battery. Watch the **Battery** widget and land before it reads `LOW`.
```

(dd24-flying-auto-hover-messages)=
## Status and messages

### Flight Mode bar

The small text under each button of the **Flight Mode** bar gives its state:

| Text | Meaning |
| --- | --- |
| `starting...` | The containers are starting. |
| `● ready` | **AUTO HOVER** is ready to arm. |
| `● armed` | The Duckiedrone is armed in **AUTO HOVER**. |
| `optical flow stopped` | The controller runs, but optical flow stopped. Land. |
| `stopping...` | The containers are stopping. |
| `land and disarm to switch` | The Duckiedrone is armed, so the switch is locked. |
| `waiting for the drone` | No fresh state from the flight controller yet, so the switch is locked. |
| `not installed` | The Duckiedrone needs an update: see [](dd24-environment-setup). The bar also prints a `dts stack up` command, which installs the same containers and starts them. |

### DRONE SAYS

**DRONE SAYS** shows the answer of the hover controller to the last request, in plain words. The messages that need an action are:

| Message | Meaning | What to do |
| --- | --- | --- |
| `Sign in to fly.` | The Dashboard is read-only. | Sign in as described in [](dd24-dashboard-sign-in). |
| `Starting optical flow and the controller...` | The containers are starting. | Wait for **AUTO HOVER** to read `● ready`. |
| `Checking the controller...` | The Dashboard does not know yet whether the hover controller runs, for example right after a reload. | Wait a few seconds. **LAND** works if the Duckiedrone is flying. |
| `No answer from the controller. Is AUTO HOVER still starting?` | The request reached no controller. | Wait for `● ready`, then try again. |
| `Cannot take off: press ARM first.` | The Duckiedrone is not armed in `OFFBOARD`. | Click the **ARM / DISARM** button, then **TAKE OFF**. |
| `Cannot take off: already in the air.` | **TAKE OFF** works only from the floor. | Nothing: the Duckiedrone is flying. |
| `Cannot take off: the drone is not on the floor (... m).` | The height reading is above `5 cm`. | Disarm, place the Duckiedrone on the floor, and try again. |
| `Cannot take off: no height reading yet.` | The altitude node does not publish. | Check that the `ALTITUDE` tile of **Heartbeats Monitor** reads `OK`. |
| `Cannot take off: optical flow is not running yet.` | Optical flow has not started. | Wait for `● ready`. If it does not come, see the troubleshooting below. |
| `Nudges work once it hovers.` | A reminder shown before the hover, while the arrows are unavailable. | Wait for `Holding at 60 cm.` |
| `Wait: the drone is still moving.` | A move requested from another tab is still running. | Press again `2 s` after the move ends. |
| `Cannot move: optical flow has no speed reading.` | Optical flow cannot measure the speed. | Land, and check the floor and the light. |
| `Already at the top: 70 cm.` or `Already at the bottom: 40 cm.` | A height limit is reached. | Press the other height arrow. |
| `Optical flow stopped: press LAND.` | Optical flow stopped while the controller runs. | Press **LAND**. |
| `Height reading lost: the drone is already coming down.` | The height reading stopped, and the failsafe descent is running. | Keep clear, and click **KILL** if needed. |
| `Cannot disarm in the air: press LAND, or KILL in an emergency.` | The Duckiedrone is flying. | Press **LAND**. |

## Troubleshooting

```{trouble}
**Mission Control** has no **Flight Mode** bar and no **Auto Hover** widget.
---
Update the Duckiedrone as described in [](dd24-environment-setup), then reload the Dashboard.
```

```{trouble}
The **AUTO HOVER** button is disabled.
---
- Under the button, `not installed`: update the Duckiedrone as described in [](dd24-environment-setup).

- `land and disarm to switch`: the Duckiedrone is armed. Land and disarm first.

- `waiting for the drone`: the Dashboard has no fresh state from the flight controller. Check that the top bar reads **Bridge connected**.

- A red `Sign in to change the flight mode.` in the bar, next to the buttons: sign in as described in [](dd24-dashboard-sign-in).
```

```{trouble}
**AUTO HOVER** stays on `starting...` and never reads `● ready`.
---
Optical flow is not publishing. Check that the **Camera** widget shows a live image, then open **Portainer** and read the logs of the `optical-flow` container, as described in [](dd24-troubleshooting-containers). Optical flow does not start without the camera calibration files of the Duckiedrone: update the Duckiedrone as described in [](dd24-environment-setup).
```

```{trouble}
**AUTO HOVER** shows a red `Could not start AUTO HOVER` message.
---
A container failed to start. Read the logs of the container named in the message in **Portainer**, as described in [](dd24-troubleshooting-containers).
```

```{trouble}
The Duckiedrone drifts in **AUTO HOVER**, or a nudge moves it much less or much more than `15 cm`.
---
A slow drift is expected: **AUTO HOVER** holds the speed over the floor at zero, not the position. Optical flow needs texture to measure the speed. Fly over a matte, highly textured floor, such as a patterned carpet or a printed poster, in a well-lit room. Plain, shiny, or dark floors give poor readings. If the drift is strong and always in the same direction, check the level horizon calibration in [](dd24-sensor-calibration).
```

```{trouble}
The Duckiedrone lands on its own while hovering.
---
Check the cause in [](dd24-flying-auto-hover-safety). The most common one is the pilot tab: keep the Dashboard tab open, in the foreground, and on a stable network for the whole flight.
```
