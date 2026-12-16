(lx-dd-sensor-camera)=
# LX: Sensors - Camera

```{seo}
:description: Learn how the Duckiedrone camera takes images, calibrate it, and use it to locate objects on the floor with physical and virtual Duckiedrones.
:keywords: Duckietown, Duckiedrone, DD24-B, LX, learning experience, camera, camera calibration, intrinsics, extrinsics, homography, ROS2
```

```{needget}
- Computer setup `dts`: [](dd24-initial-setup)
- (recommended) A successful Duckiematrix installation: [Duckiematrix first steps](https://docs.duckietown.com/ente/duckietown-manual/50-duckiematrix/getting-started/duckiematrix-first-steps.html)
- (recommended) A physical Duckiedrone connected to the computer: [](dd24-first-connection)
- (recommended) The calibration pattern that comes with the Duckiedrone, or a [print of it](https://github.com/duckietown/lib-dt-computer-vision/blob/ente/assets/extrinsics/camera_calibration_pattern_A3_rev0424.pdf) on A3 paper at 100% scale
---
- Running the Sensors - Camera learning experience
```

This Learning Experience introduces cameras, and in particular the one equipped on the front of the Duckiedrone (DD24-B). You will learn what an image is made of and where to look at the Duckiedrone's images, how the camera acquires them, how to calibrate the camera's lens (intrinsics) and its position on the Duckiedrone (extrinsics), and how to use both calibrations to find where a duckie on the floor is relative to the Duckiedrone.

```{figure} ../../_images/lxs/camera/camera-pixel-to-floor.png
:alt: A camera looking at a duckie on the floor, with the ray through its contact point and the ray through its head
:width: 80%
:name: duckiedrone-lx-sensor-camera
:align: center

The question of the last notebook: the pixel where the duckie touches the floor locates it, while the pixel of its head points to a spot of floor behind it ([source](https://github.com/duckietown/lx-dd-sensors-camera/blob/ente/notebooks/5-find-the-duckie.ipynb)).
```

```{admonition} Intended Learning Outcomes
:class: tip

After completing this learning experience, learners will be able to:
- Retrieve images from a Duckiedrone's camera in the dashboard, in the Image Viewer, and on the ROS 2 topic, and explain what each view shows.
- Adjust lens focus and camera settings, and inspect their effects on sharpness, brightness, motion blur, image size, and delivery rate.
- Calibrate the intrinsics of a Duckiedrone's camera, and check the result against what is known about the camera and by undistorting an image.
- Calibrate the extrinsics of a Duckiedrone's camera, and check the result with a view of the floor from above.
- Estimate the body-frame position of a visible floor contact from a recorded pixel and compare it with a measurement on the checkerboard.
```

```{admonition} Available repositories
:class: seealso

- [Camera LX - Learning Experience](https://github.com/duckietown/lx-dd-sensors-camera)
- [Camera LX - Recipe](https://github.com/duckietown/lx-dd-sensors-camera-recipe)
- [Camera LX - Solution](https://github.com/duckietown/lx-dd-sensors-camera-solution)

Access to the solution repository is reserved to Duckietown instructors. Reach out to [info@duckietown.com](mailto:info@duckietown.com) or [upgrade your plan](https://hub.duckietown.com/plans/?plan=institutional) through the Duckietown Hub. 
```

{{ dt_workspace_matrix_lx_warning.format(dt_workspace_note_prefix) }}

## About these learning activities

```{note}
Notebook 1 runs on a [physical Duckiedrone](https://get.duckietown.com/products/autonomous-raspberrypi-quadcopter-duckiedrone-dd24) or on a virtual Duckiedrone in [the Duckiematrix](https://docs.duckietown.com/ente/duckietown-manual/50-duckiematrix/getting-started/duckiematrix-first-steps.html). Notebooks 2 to 4 use a physical Duckiedrone for their live activities. Every notebook also runs offline with the images and calibration files supplied in the repository.
```

## Notebooks

Each notebook includes hands-on learning activities and a checkpoint to self-assess understanding. Work through the notebooks in order, since each one uses what the one before it measured.

| Notebook | Topics |
| --- | --- |
| 1 | What an image is made of, and the same images in the dashboard, the Image Viewer, and on the ROS 2 topic |
| 2 | Where the camera driver runs, focusing the lens, and the driver's settings: exposure, resolution, and frame rate |
| 3 | The pinhole model, lens distortion, and calibrating and checking the intrinsics |
| 4 | The camera's pose, the homography to the floor, and calibrating and checking the extrinsics |
| 5 | The four notebooks chained, from a pixel of an image to a position on the floor |

(lx-forking-dd-sensor-camera)=
## Forking the Repository

The recommended way to use the repository of an LX is to make a fork, and then clone that fork. Forking can be done through the GitHub web interface, and creates a personal copy that can still be synchronized with the upstream Duckietown code.

Cloning the repository directly also works, at the cost of not being able to push personal changes.

1. **Create a fork**: navigate to [the `lx-dd-sensors-camera` repository](https://github.com/duckietown/lx-dd-sensors-camera).

    Find and press the "Fork" button on the top right:

    ```{figure} ../../_images/lxs/camera/lx-dd-sensors-camera-forking.png
    :alt: how to fork a Duckietown LX repository
    :width: 90%
    :name: dd-lx-forking-sensor-camera
    :align: center

    Fork the LX to be able to make local changes while still being able to receive updates.
    ```

    This creates a new repository at `<your_github_username>/lx-dd-sensors-camera`.

2. **Clone the fork**: clone the fork on the computer, replacing the GitHub username in the command below, and navigate to the new folder:

        git clone git@github.com:<your_github_username>/lx-dd-sensors-camera
        cd lx-dd-sensors-camera

3. **Configure upstream repo**: configure the Duckietown version of this repository as the upstream repository to synchronize with the fork.

    List the current remote repository for the fork,

        git remote -v

    Specify a new remote upstream repository,

        git remote add upstream https://github.com/duckietown/lx-dd-sensors-camera

    Confirm that the new upstream repository was added to the list,

        git remote -v

    Work can now be pushed to the personal repository using the standard GitHub workflow, and the beginning of every exercise prompts a pull from the upstream repository, updating the exercises to the latest version.

(lx-system-update-dd-sensor-camera)=
## Keeping the System Up To Date

- 💻 These instructions are for `ente` learning experiences. Ensure that the Duckietown Shell is set to an `ente` profile (and not a `daffy` one). The current profile is shown by:

    ```bash
    dts profile list
    ```

    To switch to an `ente` profile, follow [](dd24-initial-setup).

- 💻 Pull from the upstream remote to synchronize the fork with the upstream repo:

    ```bash
    git pull upstream ente
    ```

- 💻 Make sure the Duckietown Shell is updated to the latest version:

    ```bash
    pipx upgrade duckietown-shell
    ```

- 💻 Update the shell commands:

    ```bash
    dts update
    ```

- 💻 Update the computer and the Duckiedrone: follow [](dd24-lx-system-update).

(lx-ssl-setup-dd-sensor-camera)=
## SSL Certificate Setup

```{note}
This procedure is only needed the first time an LX is run on a new computer.
```

Duckietown uses SSL certificates and TLS encryption to guarantee the highest standard of safety and privacy. Set up a local SSL certificate needed to run the LX editor inside the browser:

```bash
sudo apt install libnss3-tools
dts setup mkcert
```

```{note}
If a [Duckietown Workspace](https://docs.duckietown.com/ente/duckietown-manual/10-setup/00-computer/setup-duckietown-workspace.html) is in use, install `mkcert` on the host system by following the workspace setup instructions instead of running these commands inside the dev container.
```

(lx-code-editor-dd-sensor-camera)=
## Launching the Code Editor

```{important}
All `dts code` commands must be executed inside the root directory of the learning experience.
```

From inside the directory of the learning experience, open the code editor by running:

```bash
dts code editor
```

Wait for a URL to appear on the terminal, then click on it or copy-paste it in the address bar of the browser to access the code editor. The first thing shown in the code editor is a version of these instructions. The indications shown in the code editor take precedence over this page.

(lx-navigating-notebooks-dd-sensor-camera)=
## Walkthrough of Notebooks

Inside the code editor, use the navigator sidebar on the left-hand side to navigate to the `notebooks` directory and open the first notebook.

Follow the instructions on the notebook and work through them in sequence.

This learning experience has no code to build or deploy. The notebooks run in the code editor, while the dashboard, the Image Viewer, and the calibration tools run in a browser or a separate terminal on the computer, as the README of the repository explains.

(lx-matrix-testing-dd-sensor-camera)=
### Using the Duckiematrix

Notebook 1 can use a virtual Duckiedrone instead of a physical one. Its camera publishes images only while it is attached to an ongoing Duckiematrix session.

(lx-create-vdrone-dd-sensor-camera)=
#### 1. Creating and starting a virtual Duckiedrone

If this has not been done already (e.g., for a different LX), create a virtual Duckiedrone with the command:

```bash
dts duckiebot virtual create --type duckiedrone --configuration DD24 [VDRONE]
```

where `[VDRONE]` is the hostname. It can be any name, subject to the [same naming constraints of physical Duckiedrones](dd24-hostname-constraints).

When the command runs, DTS prompts for a password for the virtual Duckiedrone's `duckie` account, and asks to confirm it. The password must contain at least eight characters and cannot contain colons or line breaks. The typed characters are not displayed.

Then start the virtual robot with the command:

```bash
dts duckiebot virtual start [VDRONE]
```

The virtual Duckiedrone appears with status `Booting` and finally `Ready` in the output of `dts fleet discover`:

```
         | Hardware |    Type     | Model |  Status  |    Address
-------- | -------- | ----------- | ----- | -------- | --------------
[VDRONE] |  virtual | duckiedrone | DD24  |  Ready   | [VDRONE].local
```

```{note}
The Duckiedrone software stack runs on ROS 2 on the default ROS domain. Do not set `ROS_DOMAIN_ID` on the computer or in the containers when running ROS 2 commands against a virtual or physical Duckiedrone; a different value hides the robot's topics.
```

(lx-start-matrix-dd-sensor-camera)=
#### 2. Starting the Duckiematrix with the virtual Duckiedrone

Once the virtual robot is ready, start the Duckiedrone simulation environment:

```bash
dts matrix run --standalone --map sandbox_drone --embedded
```

where `--standalone` starts both the Duckiematrix Engine and the Renderer in the same environment, and `--embedded` loads `sandbox_drone`, the Duckiedrone map shipped with the Duckiematrix.

```{note}
This command must be run from a local terminal and not from inside a Duckietown Workspace.
```

The Unity-based Duckiematrix simulator starts up in the `sandbox_drone` map, which contains a single Duckiedrone. For more details about using the Duckiematrix see the [Duckiematrix manual](https://docs.duckietown.com/ente/duckietown-manual/50-duckiematrix/introduction-to-the-duckiematrix-virtual-environment.html).

```{figure} ../../_images/lxs/duckiematrix-drone-sandbox.png
:alt: the Duckiedrone in the Duckiematrix sandbox map
:width: 80%
:name: dd-lx-sensor-camera-matrix-sandbox
:align: center

The Duckiedrone in the Duckiematrix sandbox map used by this learning experience.
```

To activate the Duckiematrix window, click anywhere on it and press <kbd>ENTER</kbd>. Press <kbd>ESC</kbd> at any time to disengage the mouse.

While the window is active, the point of view is moved with the <kbd>W</kbd>, <kbd>A</kbd>, <kbd>S</kbd>, and <kbd>D</kbd> keys, and the viewing angle with the mouse. All available keyboard commands are summarized in the "Settings" tab at the bottom left of the Duckiematrix window.

(lx-attach-vdrone-dd-sensor-camera)=
#### 3. Attaching the virtual Duckiedrone to the Duckiematrix

The virtual Duckiedrone and the Duckiematrix run as separate entities, and are connected with:

```bash
dts matrix attach [VDRONE] map_0/vehicle_0
```

where `[VDRONE]` is the name of the virtual Duckiedrone, and `map_0/vehicle_0` is the name of the Duckiedrone entity in the `sandbox_drone` map. Once attached, the sensor data produced by the Duckiematrix reaches the robot, and the commands produced by the robot move the Duckiedrone in the simulation.

(lx-stop-list-vdrone-dd-sensor-camera)=
#### Other useful virtual Duckiedrone commands

To disconnect the virtual Duckiedrone from the Duckiematrix without stopping it:

```bash
dts matrix detach [VDRONE]
```

Once the work session is over, stop the virtual robot:

```bash
dts duckiebot virtual stop [VDRONE]
```

The status of all virtual robots can be checked at any time with:

```bash
dts duckiebot virtual list
```

(lx-troubleshooting-dd-sensor-camera)=
## Troubleshooting

For more detailed instructions, refer to [](dd24-lx-general-procedure). For help troubleshooting common problems, refer to [its troubleshooting section](dd24-lx-troubleshooting).
