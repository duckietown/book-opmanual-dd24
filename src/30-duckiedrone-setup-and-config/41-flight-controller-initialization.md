```{seo}
:description: Instructions to initialize the Flight Controller of the Duckiedrone DD24-B and DD24-C by installing PX4 with QGroundControl.
:keywords: Duckiedrone, Duckietown, autonomous drone, uav, flight controller, initialization, PX4, QGroundControl, bootloader, dfu-util
```

```{needget}
- A base station computer running Linux (Ubuntu) or macOS

- A Duckiedrone Flight Controller: Mamba F405 MK2 V2 (DD24-B) or K320 F405 V2 (DD24-C)

- A data-capable USB-A-to-USB-C cable
---
- A Flight Controller running the Duckiedrone version of PX4
```

(dd24-fc-init)=
# Initializing the Flight Controller

This page describes how to install PX4 on the Flight Controller. PX4 replaces Betaflight, the firmware that was used in [](dd24-esc-init) to set up the ESCs.

```{danger}
Before beginning, **remove the propellers** and **disconnect the battery from the PDB**.
```

(qgroundcontrol-installation)=
## 1. Install QGroundControl

QGroundControl is the desktop application that installs, checks, and calibrates PX4.

- Go to the [QGroundControl website](https://qgroundcontrol.com/) and download it for the operating system of the base station.

- **macOS**: open the `.dmg` file and drag the QGroundControl icon into the Applications folder.

- **Linux**: follow the instructions on the QGroundControl download page. They also give the current user access to the USB port.

(fc-init-bootloader)=
## 2. Flash the bootloader (only if needed)

```{note}
Proceed only if the bootloader is needed:

- **The Flight Controller already runs PX4:** the bootloader is already there. Skip to [](fc-init-flash-px4).

- **The Flight Controller is new, or runs Betaflight:** the bootloader is needed. Open the steps below.
```

::::::::{admonition} Bootloader flashing steps
:class: dropdown

:::::::{div}

The bootloader is a small program that lets QGroundControl install PX4 over USB. It is installed only once, with a command-line tool called [`dfu-util`](https://dfu-util.sourceforge.net/).

```{rubric} A. Install dfu-util
```

Install `dfu-util` on the base station. Pick the tab matching its operating system.

:::::{tab-set}

::::{tab-item} Linux (Ubuntu)

```bash
sudo apt update
sudo apt install dfu-util
```

```{todo}
DTSW-8044: "Failed to send reload request: No such file or directory" - uncomment after error solved
```

<!--

```bash
sudo tee /etc/udev/rules.d/45-stm32-dfu.rules > /dev/null <<'EOF'
SUBSYSTEM=="usb", ATTR{idVendor}=="0483", ATTR{idProduct}=="df11", MODE="0664", GROUP="plugdev"
SUBSYSTEM=="usb", ATTR{idVendor}=="26ac", MODE="0664", GROUP="plugdev"
EOF
sudo udevadm control --reload && sudo udevadm trigger
```
-->
::::

::::{tab-item} macOS

```bash
brew install dfu-util
```

```{note}
macOS does not need udev rules: `dfu-util` accesses USB devices directly via IOKit, without requiring `sudo`. Run the `dfu-util` commands in this guide **without** `sudo`.
```

::::
:::::

```{rubric} Checkpoint ✅
```

````{testexpect}
Check the installed version. It must be `0.9` or later, because older versions can write incomplete files. This procedure was tested with `0.11`.

```shell
dfu-util --version
```
---
```shell
dfu-util 0.11

Copyright 2005-2009 Weston Schmidt, Harald Welte and OpenMoko Inc.
Copyright 2010-2021 Tormod Volden and Stefan Schmidt
This program is Free Software and has ABSOLUTELY NO WARRANTY
Please report bugs to http://sourceforge.net/p/dfu-util/tickets/
```
````

```{rubric} B. Boot the Flight Controller in DFU mode
```

DFU mode is the mode in which the Flight Controller accepts a bootloader over USB.

- Unplug the USB cable of the Flight Controller.

```{note}
On a fully assembled Duckiedrone, the Flight Controller USB cable is plugged into the Raspberry Pi. Unplug it at the Raspberry Pi end and use it to connect the Flight Controller to the base station.
```

- Press and hold the **BOOT** button on the Flight Controller, and connect the USB cable to the base station.

```{figure} ../_images/fc-setup/mamba-boot-button.png
:align: center
:width: 50%
:alt: Mamba Flight Controller BOOT button location
:name: mamba-boot-button

BOOT button on the Mamba F405 MK2 V2 (DD24-B).
```

- After a couple of seconds, release the BOOT button.

- Check that the base station finds the Flight Controller:

```bash
dfu-util -l
```

The output contains one or more lines with `0483:df11`, as in the following image:

```{figure} ../_images/fc-setup/dfu-util-devices-list.png
:align: center
:width: 90%
:alt: Terminal output from dfu-util -l showing STM32 DFU interfaces with vendor/product ID 0483:df11

Output of `dfu-util -l` with the Flight Controller in DFU mode.
```

```{rubric} C. Write the bootloader
```

Download the bootloader and convert it to the `.bin` format that `dfu-util` needs:

:::::{tab-set}

::::{tab-item} Linux (Ubuntu)

```bash
sudo apt install binutils-arm-none-eabi   # provides arm-none-eabi-objcopy
curl -L -o omnibusf4sd_bl.hex \
  https://github.com/PX4/PX4-user_guide/raw/main/assets/flight_controller/omnibus_f4_sd/omnibusf4sd_bl_d52b70cb39.hex
arm-none-eabi-objcopy -I ihex -O binary omnibusf4sd_bl.hex omnibusf4sd_bl.bin
```

::::

::::{tab-item} macOS

```bash
brew install --cask gcc-arm-embedded   # provides arm-none-eabi-objcopy
curl -L -o omnibusf4sd_bl.hex \
  https://github.com/PX4/PX4-user_guide/raw/main/assets/flight_controller/omnibus_f4_sd/omnibusf4sd_bl_d52b70cb39.hex
arm-none-eabi-objcopy -I ihex -O binary omnibusf4sd_bl.hex omnibusf4sd_bl.bin
```

```{tip}
If the PX4 dev toolchain is already installed via `brew tap PX4/px4 && brew install px4-dev`, skip the cask install: `arm-none-eabi-objcopy` is already on the `PATH`.
```

::::

:::::

````{admonition} The bootloader download link does not work
:class: dropdown

Find the current link to the `omnibusf4sd_bl` file on
[this page of the PX4 documentation](https://docs.px4.io/main/en/advanced_config/bootloader_update_from_betaflight.html).
The bootloader can also be built from source with `make omnibusf4sd_bl` from a clone of [`PX4/PX4-Bootloader`](https://github.com/PX4/PX4-Bootloader).
````

With the Flight Controller still in DFU mode, write the bootloader:

```bash
dfu-util -a 0 --dfuse-address 0x08000000:leave -d 0483:df11 -D omnibusf4sd_bl.bin
```

````{admonition} Explanation of the dfu-util command
:class: dropdown

- `-a 0`: selects the internal memory of the Flight Controller.

- `--dfuse-address 0x08000000:leave`: writes to the start of the memory, then reboots the Flight Controller.

- `-d 0483:df11`: selects the Flight Controller in DFU mode.

- `-D omnibusf4sd_bl.bin`: the file to write.
````

````{admonition} Successful bootloader flashing output (macOS)
:class: dropdown

```
user@MacBook-Pro-2 ~ % dfu-util -a 0 --dfuse-address 0x08000000:leave -d 0483:df11 -D omnibusf4sd_bl.bin
dfu-util 0.11

Copyright 2005-2009 Weston Schmidt, Harald Welte and OpenMoko Inc.
Copyright 2010-2021 Tormod Volden and Stefan Schmidt
This program is Free Software and has ABSOLUTELY NO WARRANTY
Please report bugs to http://sourceforge.net/p/dfu-util/tickets/

dfu-util: Warning: Invalid DFU suffix signature
dfu-util: A valid DFU suffix will be required in a future dfu-util release
Opening DFU capable USB device...
Device ID 0483:df11
Device DFU version 011a
Claiming USB DFU Interface...
Setting Alternate Interface #0 ...
Determining device status...
DFU state(10) = dfuERROR, status(10) = Device's firmware is corrupt. It cannot return to run-time (non-DFU) operations
Clearing status
Determining device status...
DFU state(2) = dfuIDLE, status(0) = No error condition is present
DFU mode device DFU version 011a
Device returned transfer size 2048
DfuSe interface name: "Internal Flash  "
Downloading element to address = 0x08000000, size = 9612
Erase           [=========================] 100%         9612 bytes
Erase    done.
Download        [=========================] 100%         9612 bytes
Download done.
File downloaded successfully
Submitting leave request...
Transitioning to dfuMANIFEST state
```
````

````{admonition} Successful bootloader flashing output (Ubuntu)
:class: dropdown

```
user@ubuntu:~$ dfu-util -a 0 --dfuse-address 0x08000000:leave -d 0483:df11 -D omnibusf4sd_bl.bin
dfu-util 0.11

Copyright 2005-2009 Weston Schmidt, Harald Welte and OpenMoko Inc.
Copyright 2010-2021 Tormod Volden and Stefan Schmidt
This program is Free Software and has ABSOLUTELY NO WARRANTY
Please report bugs to http://sourceforge.net/p/dfu-util/tickets/

dfu-util: Warning: Invalid DFU suffix signature
dfu-util: A valid DFU suffix will be required in a future dfu-util release
Opening DFU capable USB device...
Device ID 0483:df11
Device DFU version 011a
Claiming USB DFU Interface...
Setting Alternate Interface #0 ...
Determining device status...
DFU state(10) = dfuERROR, status(10) = Device's firmware is corrupt. It cannot return to run-time (non-DFU) operations
Clearing status
Determining device status...
DFU state(2) = dfuIDLE, status(0) = No error condition is present
DFU mode device DFU version 011a
Device returned transfer size 2048
DfuSe interface name: "Internal Flash  "
Downloading element to address = 0x08000000, size = 9612
Erase           [=========================] 100%         9612 bytes
Erase    done.
Download        [=========================] 100%         9612 bytes
Download done.
File downloaded successfully
Submitting leave request...
Transitioning to dfuMANIFEST state
```
````

After a few seconds the Flight Controller reboots and runs the bootloader. Check that the base station finds it:

:::::{tab-set}

::::{tab-item} Linux (Ubuntu)

```bash
lsusb                         # look for a 26AC:xxxx entry
ls /dev/serial/by-id/
```

```{figure} ../_images/fc-setup/lsusb-output.png
:align: center
:width: 90%
:alt: lsusb output on Ubuntu after successful bootloader flashing
:name: ubuntu-lsusb-output

Example successful `lsusb` output on Ubuntu.
```

::::

::::{tab-item} macOS

`lsusb` is not shipped with macOS. Use these built-in tools instead:

```bash
system_profiler SPUSBDataType | grep -A 3 -E "PX4|26AC"
ls /dev/tty.usbmodem*         # PX4 bootloader appears as e.g. /dev/tty.usbmodem01
```

```{note}
macOS does **not** populate `/dev/serial/by-id/`. The Flight Controller appears only as `/dev/tty.usbmodem*` and `/dev/cu.usbmodem*`. It can take a few seconds to appear.
```

```{todo}
DTSW-8047: PX4 bootloader installer - `lsusb` approach does not work on macOS
```

::::

:::::

:::::::

::::::::

(fc-init-flash-px4)=
## 3. Flash the PX4 firmware

QGroundControl writes the Duckiedrone version of PX4 to the Flight Controller. This takes a few minutes.

### Before starting

::::{grid} 1 1 3 3
:gutter: 3

:::{grid-item-card} {octicon}`download;1.5em` Download
:text-align: center

<p style="text-align: center">The same file for the DD24&#8209;B and the DD24&#8209;C.</p>

+++
```{button-link} https://github.com/duckietown/PX4-Autopilot/releases/download/duckiedrone-dd24-px4-v1.18.0-1.0.0/duckiedrone-dd24-px4-v1.18.0-1.0.0.px4
:color: primary
:expand:

PX4 v1.18.0-1.0.0
```
:::

:::{grid-item-card} {octicon}`plug;1.5em` Connect
:text-align: center

<p style="text-align: center">Connect the Flight Controller to the base station with its USB cable. On an assembled Duckiedrone, unplug this cable from the Raspberry Pi first.</p>
:::

:::{grid-item-card} {octicon}`device-desktop;1.5em` Open
:text-align: center

<p style="text-align: center">Open QGroundControl on the base station.</p>
:::

::::

### Flashing steps

The animation shows the whole process. The numbers match the table below.

```{figure} ../_images/fc-setup/qgc-install-px4.gif
:align: center
:width: 100%
:alt: Animation of the eight steps to flash the PX4 firmware with QGroundControl, with the button of each step highlighted
:name: qgc-install-px4

Flashing the PX4 firmware with QGroundControl 5.1.5. Other versions can look slightly different.
```

```{list-table}
:header-rows: 1
:widths: 10 40 50
:width: 100%

* - Step
  - Action
  - Details
* - **1**
  - Open the **Firmware** page
  - Click the QGroundControl icon in the top-left corner, then **Vehicle Configuration**.
* - **2**
  - Click **Flash**
  - The Flight Controller is in the list as `DiatoneMambaF405 MK2`. With only the bootloader installed, it can be `PX4 OmnibusF4SD`.
* - **3**
  - Unplug the USB cable, then plug it back in
  - The **Firmware Setup** window opens.
* - **4**
  - Select **Advanced settings**
  - Keep **PX4 Pro** selected.
* - **5**
  - Choose **Custom firmware file...**
  - It is the last option of the drop-down menu.
* - **6**
  - Click **Ok**
  - The file window opens.
* - **7**
  - Select the file, then click **Open**
  - This is the downloaded `.px4` file.
* - **8**
  - Wait for **Upgrade complete**
  - Keep the USB cable connected until then.
```

```{attention}
Do not leave the drop-down menu on **Standard Version (stable)**. That is the general version of PX4, without the Duckiedrone settings.
```

The Flight Controller restarts by itself and runs PX4. Continue to [](dd24-b-fc-config).

## Troubleshooting

```{trouble}
`dfu-util` shows no devices.
---
The Flight Controller has not entered DFU mode. Disconnect USB, hold the BOOT button while reconnecting, then run `dfu-util -l` again. On Linux, also confirm there is no kernel driver claiming the device (e.g., `ModemManager`) by checking `dmesg` after plug-in. On macOS, run `system_profiler SPUSBDataType | grep -i stm` and confirm that the board appears as `STM32 BOOTLOADER`. If it does not, the BOOT button was released too early.
```

```{trouble}
On macOS, `dfu-util -l` lists the board but the write step hangs or errors with `Cannot open DFU device`.
---
Another process is holding the USB interface. The usual culprit is a previous `dfu-util` run that did not exit cleanly, or QGroundControl scanning for serial devices. Quit QGroundControl, then run `pkill -9 dfu-util` before retrying. Unlike Linux, macOS does **not** need any permissions or group changes for DFU access.
```

```{trouble}
QGroundControl does not find the Flight Controller, or keeps waiting for it after **Flash** is clicked.
---
Unplug the USB cable and plug it back in, without pressing the BOOT button. If nothing changes, the bootloader is missing: follow [](fc-init-bootloader).
```

```{trouble}
The instructions on this page do not work as described.
---
The Duckietown team is happy to help and to hear feedback. Ask a question in the [duckietown-sky-help](https://duckietown.slack.com/archives/CJWNCG667) Slack channel. See [instructions for joining the Duckietown Slack workspace](https://docs.duckietown.com/ente/duckietown-manual/10-setup/01-accounts/duckietown-slack-account.html).
```
