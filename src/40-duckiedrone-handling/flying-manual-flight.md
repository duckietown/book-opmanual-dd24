```{seo}
:description: Fly the Duckiedrone DD24-B by hand from the Dashboard in MANUAL FLIGHT, with the keyboard and PX4 STABILIZED mode, and set the Hover and Thrust Cap fields.
:keywords: Duckiedrone, DD24, manual flight, STABILIZED, keyboard control, Remote Control, Hover, Thrust Cap, first flight
```

(dd24-flying-manual)=
# Manual flight

```{needget}
- A Duckiedrone that passed the checks and the arm and disarm test: [](dd24-flying)

- Knowledge of the **Remote Control** widget and its keys: [](dd24-dashboard-remote-control)
---
- A Duckiedrone flown by hand

- **Hover %** and **Thrust Cap %** set for this Duckiedrone
```

In **MANUAL FLIGHT**, the pilot flies the Duckiedrone with the keyboard, through the **Remote Control** widget. PX4 runs in `STABILIZED` mode: it keeps the Duckiedrone level when roll and pitch are neutral, but it does not hold the height or the position.

```{figure} ../_images/dashboard/mission-control-remote-control.png
:name: fig-flying-manual-remote-control
:align: center
:width: 90%
:alt: Remote Control widget with the Roll, Pitch, Yaw, and Throttle bars, the Hover and Thrust Cap fields, the throttle gauge, the Roll / Pitch and Yaw / Throttle controllers, and the keyboard legend at the bottom

The **Remote Control** widget. The legend at the bottom lists the keys.
```

```{warning}
The throttle is **fully manual** for the whole flight. Lowering the throttle makes the Duckiedrone descend, and nothing stops it from drifting into a wall. Manage the throttle throughout the flight and be ready to click **KILL**.
```

## First flight

1. Check that **MANUAL FLIGHT** is selected in the **Flight Mode** bar, and that the **STABILIZED** button of the **Arm / Disarm** widget is highlighted. If it is not, click **STABILIZED** and wait for it to become highlighted.

    ```{figure} ../_images/dashboard/manual-flight-arm-disarm.png
    :name: fig-flying-manual-arm-disarm
    :align: center
    :width: 50%
    :alt: Arm / Disarm widget reading DISARMED, with the STABILIZED flight mode button highlighted and the KILL button

    The **Arm / Disarm** widget ready for manual flight: `DISARMED`, with **STABILIZED** highlighted.
    ```

2. Check that the throttle gauge of the **Remote Control** widget reads `0`. If it does not, press <kbd>Space</kbd>.

3. Arm the Duckiedrone with the **ARM / DISARM** button.

4. Take off:
    - **First flight of this Duckiedrone, or from a new browser**: **Thrust Cap %** starts deliberately low, so the Duckiedrone cannot take off yet. Raise **Thrust Cap %** a little at a time, and after each change hold <kbd>↑</kbd> in short bursts until the Duckiedrone just leaves the ground. PX4 disarms a Duckiedrone that has not taken off about 10 seconds after arming, so expect to arm again between attempts. Read the percentage printed under the throttle gauge at liftoff, enter it into **Hover %**, then set **Thrust Cap %** slightly above it. See [](dd24-dashboard-throttle-ramp) for what both fields do.

    - **Hover and Thrust Cap already set**: hold <kbd>↑</kbd> in short bursts to raise the throttle slowly until the Duckiedrone lifts off.

    ```{figure} ../_images/flying/manual-flight-throttle-gauge.png
    :name: fig-flying-manual-throttle-gauge
    :align: center
    :width: 80%
    :alt: Close-up of the Remote Control widget with the Hover % field at 10, the Thrust Cap % field at 40, and the throttle gauge reading 0%, with its upper red line at the Thrust Cap and its lower blue line at the Hover throttle

    The throttle gauge and its two fields, before the first flight: **Hover %** at `10` and **Thrust Cap %** at `40`.
    ```

5. Steer with <kbd>W</kbd>/<kbd>A</kbd>/<kbd>S</kbd>/<kbd>D</kbd> and turn with <kbd>←</kbd>/<kbd>→</kbd>. Keep adjusting the height with <kbd>↑</kbd>/<kbd>↓</kbd>.

6. To land, bring the Duckiedrone down gently: hold <kbd>↓</kbd> in short bursts so it descends slowly, and disarm with the **ARM / DISARM** button or <kbd>Space</kbd> once it touches down. If the Dashboard shows **Disarming failed**, the Duckiedrone is not yet on the ground: keep lowering the throttle and disarm again.

```{danger}
Keep hands away from the propellers while the Duckiedrone is armed. Always disarm before approaching it.
```

### Checkpoint ✅

After landing, before approaching the Duckiedrone:

```{testexpect}
Read the **Arm / Disarm** and **Motors PWM** widgets.
---
- **Arm / Disarm** reads `DISARMED`.

- **Motors PWM** shows all four motors at `0`.
```

Unplug the battery before handling the Duckiedrone.

**Congratulations on the first Duckiedrone flight.**

## Troubleshooting

```{trouble}
The Duckiedrone does not lift off, even with the throttle at the Thrust Cap.
---
**Thrust Cap %** starts deliberately low. Raise it a little at a time as described in the first flight steps. If the Duckiedrone still does not lift off, see [](dd24-troubleshooting-flight).
```

```{trouble}
The Duckiedrone climbs too fast.
---
**Thrust Cap %** is too far above **Hover %**. Land, lower **Thrust Cap %** until it is only slightly above **Hover %**, and raise the throttle in short bursts. See [](dd24-dashboard-throttle-ramp).
```

```{trouble}
The Duckiedrone drifts away while hovering.
---
In `STABILIZED` mode, PX4 does not hold the position, so some drift is expected. Correct it with <kbd>W</kbd>/<kbd>A</kbd>/<kbd>S</kbd>/<kbd>D</kbd>. For a Duckiedrone that stops its own drift, fly in [AUTO HOVER](dd24-flying-auto-hover). If the drift is strong and always in the same direction, see [](dd24-troubleshooting-flight).
```
