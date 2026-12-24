```{seo}
:description: Calibrate the camera of a physical or virtual Duckiedrone, first the lens (intrinsic), then its position (extrinsic), and check both in the Dashboard.
:keywords: Duckiedrone, DD24, camera calibration, intrinsic calibration, extrinsic calibration, fisheye, checkerboard, Duckiematrix, Dashboard
```

```{needget}
- Physical Duckiedrone / Virtual Duckiedrone

- A base station computer

- [Camera calibration pattern](component-camera-calibration-pattern)
---
- A Duckiedrone with a calibrated camera
```

(dd24-camera-calibration)=
# Camera calibration

This section calibrates the camera of the Duckiedrone, in two steps:

1. **Intrinsic calibration:** removes the distortion of the fisheye lens from the image.

2. **Extrinsic calibration:** finds where the camera is with respect to the body of the Duckiedrone: its position and its angle.

(dd24-camera-calibration-when)=
## When to calibrate

The calibration is a property of the camera. It changes with the focal length of the lens and with the position of the camera, so calibrate:

- After building a new Duckiedrone

- After turning the lens or replacing the camera

- After a crash, or when the camera has moved

(dd24-camera-calibration-the-pattern)=
## Camera calibration pattern

```{figure} ../_images/components-official-dd24/dd24-camera-calibration-pattern.jpg
:align: center
:width: 60%
:alt: Camera calibration pattern. On the left, two circles and the x and y arrows. On the right, a black and white checkerboard.
:name: dd24-camera-calibration-pattern-figure

The intrinsic calibration uses the checkerboard. The extrinsic calibration also uses the two circles, where the front legs stand.
```

````{admonition} Only for a self-printed pattern
:class: dropdown

Print the [camera calibration pattern](https://github.com/duckietown/lib-dt-computer-vision/blob/ente/assets/extrinsics/camera_calibration_pattern_A3_rev0424.pdf) on A3 paper at 100% scale. Then measure one square with a ruler: each side must be **31 mm**. With any other size, the calibration is wrong.
````

(dd24-camera-calibration-intrinsic)=
## 1. Intrinsic calibration

::::{tab-set}

:::{tab-item} Physical Duckiedrone
:sync: physical

```{danger}
Keep the propellers off during the calibration.
```

<video autoplay loop muted playsinline controls style="width:100%" aria-label="Intrinsic calibration step by step: lay the pattern flat, start the tool, hold the camera over the checkerboard, move until the four bars are full, click Calibrate, turn on Undistort."><source src="../_static/videos/calibrate-intrinsic.mp4" type="video/mp4"></video>

1. Lay the pattern on a flat surface in bright, even light, and tape it down.

2. On the base station, start the calibration tool, replacing `ROBOT_NAME` with the hostname of the Duckiedrone:

   ```bash
   dts duckiebot calibrate_intrinsics ROBOT_NAME
   ```

3. Hold the Duckiedrone above the pattern, with the camera pointing at it, until colored lines connect the corners of the checkerboard.

4. Move the Duckiedrone slowly until all four bars are full. Keep the whole checkerboard in the image.

   | Bar to fill | How to move the Duckiedrone |
   | --- | --- |
   | **x** | Left and right |
   | **y** | Forward and back |
   | **Size** | Closer and farther |
   | **Skew** | Tilt in different directions |

5. Click **Calibrate**, and wait for `Calibration saved`.

6. Turn on **Undistort**. The edges of the checkerboard must look straight. Then close the calibration tool.

```{attention}
Do not turn the lens after this calibration. If it turns, repeat both calibrations.
```

:::

:::{tab-item} Virtual Duckiedrone
:sync: virtual

<video autoplay loop muted playsinline controls style="width:100%" aria-label="Intrinsic calibration in the Duckiematrix step by step: mount the Duckiedrone and fly to the laboratory, press F to enter, click Intrinsics Calibration, start the tool, move the pattern with the sliders until the four bars are full, click Calibrate, turn on Undistort."><source src="../_static/videos/calibrate-intrinsic-virtual.mp4" type="video/mp4"></video>

1. [Start the virtual Duckiedrone](dd24-lx-create-vdrone) and [the Duckiematrix](dd24-lx-start-matrix), then [attach one to the other](dd24-lx-attach-vdrone).

   Press <kbd>E</kbd> to mount the Duckiedrone, and fly to the laboratory with <kbd>W</kbd> <kbd>A</kbd> <kbd>S</kbd> <kbd>D</kbd>. <kbd>Space</kbd> and <kbd>Left Shift</kbd> change the altitude.

2. Land in front of the laboratory, and press <kbd>F</kbd> to enter.

3. Press <kbd>Esc</kbd> to release the mouse, and click **Intrinsics Calibration**. The pattern appears in front of the camera, together with the sliders that move it.

4. On the base station, start the calibration tool, replacing `ROBOT_NAME` with the name of the virtual Duckiedrone:

   ```bash
   dts duckiebot calibrate_intrinsics ROBOT_NAME
   ```

5. Move the pattern with the sliders until all four bars are full. Keep the whole checkerboard in the image.

   | Bar to fill | Slider | How the pattern moves |
   | --- | --- | --- |
   | **x** | X | Left and right |
   | **y** | Y | Up and down |
   | **Size** | Z | Closer and farther |
   | **Skew** | Pan and Tilt | Tilts in different directions |

6. Click **Calibrate**, and wait for `Calibration saved`.

7. Turn on **Undistort**. The edges of the checkerboard must look straight. Then close the calibration tool.

:::

::::

(dd24-camera-calibration-extrinsic)=
## 2. Extrinsic calibration

::::{tab-set}

:::{tab-item} Physical Duckiedrone
:sync: physical

<video autoplay loop muted playsinline controls style="width:100%" aria-label="Extrinsic calibration step by step: lay the pattern flat, put the front legs on the two circles, start the tool, click Calibrate, turn on Project."><source src="../_static/videos/calibrate-extrinsic.mp4" type="video/mp4"></video>

1. Lay the pattern on a flat surface.

2. Place the Duckiedrone on the pattern, with its front legs on the two circles and the camera facing the checkerboard. Do not touch it until the last step.

3. On the base station, start the calibration tool, replacing `ROBOT_NAME` with the hostname of the Duckiedrone:

   ```bash
   dts duckiebot calibrate_extrinsics ROBOT_NAME
   ```

4. Wait until **Smallest Found Error** stops going down, and click **Calibrate**.

5. Turn on **Project**. The checkerboard must look like it is seen from straight above, with square corners.

:::

:::{tab-item} Virtual Duckiedrone
:sync: virtual

<video autoplay loop muted playsinline controls style="width:100%" aria-label="Extrinsic calibration in the Duckiematrix step by step: mount the Duckiedrone and fly to the laboratory, press F to enter, click Extrinsics Calibration, start the tool, click Calibrate, turn on Project."><source src="../_static/videos/calibrate-extrinsic-virtual.mp4" type="video/mp4"></video>

Right after the intrinsic calibration, click **Close Tool** in the Duckiematrix and continue with step 3.

1. Mount the virtual Duckiedrone and fly to the laboratory, as in the [intrinsic calibration](dd24-camera-calibration-intrinsic).

2. Land in front of the laboratory, and press <kbd>F</kbd> to enter.

3. Press <kbd>Esc</kbd> to release the mouse, and click **Extrinsics Calibration**. The pattern appears under the Duckiedrone.

4. On the base station, start the calibration tool, replacing `ROBOT_NAME` with the name of the virtual Duckiedrone:

   ```bash
   dts duckiebot calibrate_extrinsics ROBOT_NAME
   ```

5. Wait until **Smallest Found Error** stops going down, and click **Calibrate**.

6. Turn on **Project**. The checkerboard must look like it is seen from straight above, with square corners.

:::

::::

(dd24-camera-calibration-checkpoint)=
## Checkpoint ✅

To verify that both calibrations were saved, open the **Calibrations** page of the Dashboard:

```bash
dts duckiebot dashboard ROBOT_NAME --page robot/calibrations
```

```{testexpect}
Open **Camera Intrinsic**, then **Camera Extrinsic**.
---
Both show a check mark next to **Completed** (1), and **Calibration date** (2) is the moment **Calibrate** was clicked, in GMT.
```

```{figure} ../_images/dashboard/calibrations-page-camera.png
:align: center
:width: 100%
:alt: Calibrations page of the Dashboard, with a check mark next to Completed and the calibration date for Camera Intrinsic and Camera Extrinsic
:name: dd24-dashboard-calibrations-page

(1) The calibration is saved. (2) The date and time it was saved.
```

```{attention}
If there is no calibration yet, `dts duckiebot update` installs a default one, which also shows a check mark. An older **Calibration date** means that the new calibration was not saved.
```

## Next step

The Duckiedrone setup and configuration is now complete: continue to [](dd24-environment-setup).

To learn how both calibrations work, follow the learning experience [](lx-dd-sensor-camera).

## Troubleshooting

```{trouble}
The intrinsic calibration tool shows `The calibration error is ... px, above 1.5 px`.
---
The calibration was not saved, and the four bars are empty again. Check that the pattern is flat and sharp in the image, then fill the bars again with slower movements and more angles.
```

```{trouble}
The extrinsic calibration tool shows `Not all calibration corners are visible`.
---
Check that both front legs are on the circles, that the camera is firmly mounted, and that the pattern is sharp and well lit.
```
