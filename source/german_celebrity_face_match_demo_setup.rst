.. _german-celebrity-face-match-demo-setup:

========================================
German Celebrity Face Match Demo – Setup
========================================

.. START:section:0:0
Introduction
============

.. END:section:0:0

.. START:main_content:0:0
This guide explains how to download the PHYTEC Celebrity Face Match image, prepare a microSD card, connect the camera and display, and start the German Celebrity Face Match demonstration. The demo presents a camera preview and a celebrity similarity result on the selected screen.

.. END:main_content:0:0

.. START:image:0:0:0

.. figure:: _images/figure_01.png
   :width: 100%
   :align: center

   Figure 1. PHYTEC phyBOARD-Pollux development kit with phyCORE-i.MX 8M Plus (supplied product image).

.. END:image:0:0:0

|

Scope
-----

This guide covers installation and operation of the prebuilt image only. Dataset replacement, model and application source locations, systemd unit internals and display rotation are covered separately in AI Document 03.

.. START:note:0:0:2

.. note::

   The v0.6 release path, German demo designation and target service name are supplied by the project team. No live target or successful demo screenshot was supplied; the steps describe expected operation, not a completed test.

.. END:note:0:0:2

.. START:section:0:1
Hardware and software requirements
==================================

.. END:section:0:1

.. START:main_content:0:1
Prepare the following components before downloading or flashing the image. Keep the board disconnected from power while assembling the camera and LVDS hardware.

.. END:main_content:0:1

.. START:table:0:1:0

.. csv-table:: Table 1. Hardware and software needed for the demo.
   :header: "Component", "Requirement / purpose"
   :align: center
   :class: align-center

   "Development board", "phyBOARD-Pollux with phyCORE-i.MX 8M Plus"
   "Storage", "microSD card large enough for the extracted image, plus a card reader"
   "Development host", "Ubuntu/Linux PC; administrator access; GParted and GNU dd"
   "Power", "Approved Pollux 24 V DC adapter for X23"
   "Debug", "USB data cable for X1; Minicom or Picocom"
   "Camera", "Compatible phyCAM-M MIPI CSI-2 camera; AI Kit example VM-016-COL-M and ribbon cable"
   "HDMI", "Monitor and HDMI cable for X20"
   "LVDS (optional)", "PEB-AV-10 adapter and compatible KPEB-AV-010 display kit"
   "Input", "USB mouse if the display is not touch-enabled"

.. END:table:0:1:0

Download the demo image
-----------------------

Open the project-specified PHYTEC v0.6 image directory and select the full bootable disk image for the Pollux imx8mp-3 machine.

`PHYTEC Celebrity Face Match v0.6 image downloads <https://download.phytec.de/Software/Linux/BSP-Yocto-CelebrityFaceMatch/BSP-Yocto-CelebrityFaceMatch-i.MX8MP-v0.6/images/>`_

.. START:list:0:1:2

.. LIST_META: {"type": "auto", "head": "", "items": ["Download the complete image to the Linux host, for example to ~/Downloads.", "If the image is compressed, extract it using the appropriate archive utility before using dd. If a checksum is provided, verify it against the downloaded artifact.", "Identify the actual uncompressed filename. The supplied flashing pattern refers to phytec-qt6demo-image-phyboard-pollux-imx8mp-3 with a .wic or .rootfs.wic suffix; a raw .sdcard image may also be provided."]}

1. Download the complete image to the Linux host, for example to ~/Downloads.
2. If the image is compressed, extract it using the appropriate archive utility before using dd. If a checksum is provided, verify it against the downloaded artifact.
3. Identify the actual uncompressed filename. The supplied flashing pattern refers to phytec-qt6demo-image-phyboard-pollux-imx8mp-3 with a .wic or .rootfs.wic suffix; a raw .sdcard image may also be provided.

.. END:list:0:1:2

.. START:important:0:1:3

.. important::

   The exact contents of the v0.6 download directory could not be independently retrieved. Use the filename and format actually published there; do not flash an archive, checksum file, rootfs-only tarball or .bmap file.

.. END:important:0:1:3

.. START:section:0:2
Prepare and flash the microSD card
==================================

.. END:section:0:2

.. START:main_content:0:2
The complete disk image contains the partition layout required for booting. The project workflow clears the existing SD-card partitions with GParted before writing the image.

.. END:main_content:0:2

Identify the SD card on the Linux host
--------------------------------------

.. START:code:0:2:1

.. code-block:: bash

   $ sudo apt install gparted
   $ lsblk

.. END:code:0:2:1

.. START:list:0:2:2

.. LIST_META: {"type": "auto", "head": "", "items": ["Insert the microSD card into the host card reader and repeat lsblk.", "Identify the SD card by its size. In this guide /dev/sdb is an example of the whole SD card. Your device name may be different.", "Back up all required data from the card. Close file managers or applications using the card."]}

1. Insert the microSD card into the host card reader and repeat lsblk.
2. Identify the SD card by its size. In this guide /dev/sdb is an example of the whole SD card. Your device name may be different.
3. Back up all required data from the card. Close file managers or applications using the card.

.. END:list:0:2:2

.. START:warning:0:2:3

.. warning::

   Deleting partitions and writing with dd destroys data on the selected device. Never use the host system disk or a partition such as /dev/sdb1 as the output device. Recheck the whole-disk name immediately before flashing.

.. END:warning:0:2:3

Clear old partitions in GParted
-------------------------------

.. START:code:0:2:5

.. code-block:: bash

   $ sudo gparted

.. END:code:0:2:5

.. START:list:0:2:6

.. LIST_META: {"type": "auto", "head": "", "items": ["Select the verified SD card in the device drop-down at the top right of GParted. Check its capacity again.", "Unmount every mounted partition on that SD card using the context menu. If a partition is swap, disable swap on that partition before deleting it.", "Delete each existing partition on the selected card, then apply the pending operations with the Apply button.", "Verify that the device is unallocated and close GParted. Do not create a new filesystem; the disk image provides its own partitions."]}

1. Select the verified SD card in the device drop-down at the top right of GParted. Check its capacity again.
2. Unmount every mounted partition on that SD card using the context menu. If a partition is swap, disable swap on that partition before deleting it.
3. Delete each existing partition on the selected card, then apply the pending operations with the Apply button.
4. Verify that the device is unallocated and close GParted. Do not create a new filesystem; the disk image provides its own partitions.

.. END:list:0:2:6

.. START:note:0:2:7

.. note::

   A raw full-disk image normally overwrites the existing partition table, so pre-deletion is not a technical requirement for dd. It is included here as the project-specified preparation workflow.

.. END:note:0:2:7

.. START:section:0:3
Write the image and verify the SD card
======================================

.. END:section:0:3

.. START:main_content:0:3
Perform the following commands on the Linux development host, not on the Pollux target. The dollar sign and following space represent the terminal prompt; do not type them.

.. END:main_content:0:3

Select the downloaded image and target disk
-------------------------------------------

.. START:code:0:3:1

.. code-block:: bash

   $ cd ~/Downloads
   $ ls
   $ lsblk

.. END:code:0:3:1

Use the exact downloaded and extracted image filename. The command below uses an example .rootfs.wic filename and /dev/sdb as the SD card. Replace both with your actual values.

.. START:warning:0:3:3

.. warning::

   Confirm the SD card in lsblk and unmount all its partitions before flashing. dd overwrites the entire selected disk. Never select the Ubuntu system disk or an individual partition such as /dev/sdb1.

.. END:warning:0:3:3

Flash the bootable image
------------------------

.. START:code:0:3:5

.. code-block:: bash

   $ sudo dd if=phytec-qt6demo-image-phyboard-pollux-imx8mp-3.rootfs.wic \
     of=/dev/sdb bs=1M conv=fsync status=progress
   $ sync

.. END:code:0:3:5

Replace the example image filename if your downloaded file has a different name or a .sdcard extension. Wait until dd and sync finish successfully.

Verify and remove the card
--------------------------

.. START:code:0:3:8

.. code-block:: bash

   $ lsblk -f

.. END:code:0:3:8

After flashing, safely eject and reconnect the SD card if the new partitions do not appear. The boot and root partitions should now be visible in the file manager. Eject the card safely before inserting it into Pollux.

Expected result — A bootable SD card containing the PHYTEC demo image. This is an expected result, not a captured terminal output.

.. START:section:0:4
Connect the Pollux board and HDMI display
=========================================

.. END:section:0:4

.. START:main_content:0:4
Use the front-side connector photograph to locate the USB debug port, HDMI, microSD slot, boot switch and power input.

.. END:main_content:0:4

.. START:image:0:4:0

.. figure:: _images/figure_02.png
   :width: 100%
   :align: center

   Figure 2. phyBOARD-Pollux front side with connector and switch labels (supplied image).

.. END:image:0:4:0

|

.. START:table:0:4:1

.. csv-table:: Table 2. Front-side connectors used during HDMI setup.
   :header: "Connector", "Connection"
   :align: center
   :class: align-center

   "X1", "USB debug connection to the host PC"
   "X20", "HDMI cable to an external monitor"
   "X7", "Flashed microSD card"
   "X23", "24 V DC power adapter (connect last)"
   "S3", "Boot-source DIP switch"
   "S2", "Board on/off control, if needed"
   "X5", "USB mouse or keyboard, if needed"

.. END:table:0:4:1

.. START:list:0:4:2

.. LIST_META: {"type": "auto", "head": "", "items": ["Keep X23 disconnected during assembly. Insert the flashed card into X7.", "Connect the USB debug cable from X1 to the host. Connect the HDMI monitor to X20, power on the monitor and select the matching HDMI input.", "Connect an input device at X5 if required. Do not connect power to X22 and X23 simultaneously."]}

1. Keep X23 disconnected during assembly. Insert the flashed card into X7.
2. Connect the USB debug cable from X1 to the host. Connect the HDMI monitor to X20, power on the monitor and select the matching HDMI input.
3. Connect an input device at X5 if required. Do not connect power to X22 and X23 simultaneously.

.. END:list:0:4:2

.. START:section:0:5
Connect the MIPI CSI-2 camera
=============================

.. END:section:0:5

.. START:main_content:0:5
The official Pollux AI Kit uses a compatible VM-016-COL-M camera through CSI1. The rear-side photograph shows both camera connectors and the LVDS0 interface.

.. END:main_content:0:5

.. START:image:0:5:0

.. figure:: _images/figure_03.png
   :width: 100%
   :align: center

   Figure 3. phyBOARD-Pollux rear side showing CSI1 (X11), CSI2 (X12), and LVDS0 (X25/X15).

.. END:image:0:5:0

|

Camera assembly
---------------

.. START:list:0:5:2

.. LIST_META: {"type": "auto", "head": "", "items": ["With the board powered off, locate X11 (CSI1) on the rear side.", "Open the ribbon-cable connector latch carefully. Insert the compatible camera ribbon straight into X11, with the blue stiffener facing up as shown in the official AI Kit quickstart for that cable.", "Close the latch. Attach the other end to the camera module using its documented orientation. Fit the lens, if not already fitted, and place the camera facing the user.", "Inspect that both cable ends are fully seated and the camera is securely supported."]}

1. With the board powered off, locate X11 (CSI1) on the rear side.
2. Open the ribbon-cable connector latch carefully. Insert the compatible camera ribbon straight into X11, with the blue stiffener facing up as shown in the official AI Kit quickstart for that cable.
3. Close the latch. Attach the other end to the camera module using its documented orientation. Fit the lens, if not already fitted, and place the camera facing the user.
4. Inspect that both cable ends are fully seated and the camera is securely supported.

.. END:list:0:5:2

.. START:warning:0:5:3

.. warning::

   Do not insert or remove camera cables while powered. Connector and cable orientation can vary with the camera assembly; use the matching quickstart and never force a latch.

.. END:warning:0:5:3

Camera verification after boot
------------------------------

.. START:code:0:5:5

.. code-block:: bash

   $ ls /dev/video*

.. END:code:0:5:5

Run this command on the target after booting. Verify the live camera preview in the demo; the correct video device may differ by BSP.

.. START:section:0:6
Select SD boot mode and run the demo
====================================

.. END:section:0:6

.. START:main_content:0:6
Use S3 to select SD boot mode while power is disconnected. The supplied switch image and the PHYTEC AI Kit quickstart show the SD-card setting.

.. END:main_content:0:6

.. START:image:0:6:0

.. figure:: _images/figure_04.png
   :width: 100%
   :align: center

   Figure 4. S3 SD-card boot selection: switch 1 ON; switches 2, 3 and 4 OFF (supplied image).

.. END:image:0:6:0

|

Open the debug terminal
-----------------------

On the host, identify the USB serial device before starting Picocom. Use the confirmed port in place of the example /dev/ttyUSB0.

.. START:code:0:6:2

.. code-block:: bash

   $ ls /dev/ttyUSB* /dev/ttyACM*
   $ sudo picocom -b 115200 /dev/ttyUSB0

.. END:code:0:6:2

Use 115200 baud, 8 data bits, no parity, one stop bit and no flow control for the standard debug connection. If Picocom is missing, install it with sudo apt install picocom.

Power on and verify HDMI output
-------------------------------

.. START:list:0:6:5

.. LIST_META: {"type": "auto", "head": "", "items": ["Connect the approved 24 V adapter to X23 and apply power. Use S2 if the board requires switching on.", "Observe boot messages in the serial terminal. Log in using the credentials supplied with the image if target access is needed.", "Wait for Weston and the demo application to finish starting. The HDMI screen should show the German Celebrity Face Match interface, according to the project setup.", "Check the live camera preview, adjust focus and lighting, and use the on-screen trigger or continuous mode if present."]}

1. Connect the approved 24 V adapter to X23 and apply power. Use S2 if the board requires switching on.
2. Observe boot messages in the serial terminal. Log in using the credentials supplied with the image if target access is needed.
3. Wait for Weston and the demo application to finish starting. The HDMI screen should show the German Celebrity Face Match interface, according to the project setup.
4. Check the live camera preview, adjust focus and lighting, and use the on-screen trigger or continuous mode if present.

.. END:list:0:6:5

.. START:code:0:6:6

.. code-block:: bash

   $ systemctl status demo-celebrity-face-match.service --no-pager
   Expected result — A live camera preview and celebrity-similarity output on HDMI. Actual startup time, UI appearance and dataset contents depend on the installed image and must be verified on the board.

.. END:code:0:6:6

.. START:section:0:7
Set up the LVDS display hardware
================================

.. END:section:0:7

.. START:main_content:0:7
The alternate display path uses the Pollux rear-side LVDS0 connectors X25 and X15, a PEB-AV-10 adapter and the compatible KPEB-AV-010 display kit specified by the project.

.. END:main_content:0:7

.. START:image:0:7:0

.. figure:: _images/figure_05.png
   :width: 100%
   :align: center

   Figure 5. PHYTEC LVDS display and adapter assembly (supplied display kit image; exact part revision must match the hardware).

.. END:image:0:7:0

|

Attach the LVDS display
-----------------------

.. START:list:0:7:2

.. LIST_META: {"type": "auto", "head": "", "items": ["Shut the running target down cleanly with systemctl poweroff and disconnect the 24 V input.", "Align the PEB-AV-10 adapter with both rear-side connectors X25 and X15 shown in Figure 3. Install the adapter evenly in the correct orientation, using suitable mechanical support.", "Connect the matching LVDS panel and its backlight/touch connections to the adapter as specified by the display kit. Do not use the front-side LVDS1 connectors X24/X26 for this procedure.", "Keep the debug cable attached and reconnect the power supply. Boot from the same SD card."]}

1. Shut the running target down cleanly with systemctl poweroff and disconnect the 24 V input.
2. Align the PEB-AV-10 adapter with both rear-side connectors X25 and X15 shown in Figure 3. Install the adapter evenly in the correct orientation, using suitable mechanical support.
3. Connect the matching LVDS panel and its backlight/touch connections to the adapter as specified by the display kit. Do not use the front-side LVDS1 connectors X24/X26 for this procedure.
4. Keep the debug cable attached and reconnect the power supply. Boot from the same SD card.

.. END:list:0:7:2

.. START:warning:0:7:3

.. warning::

   Only connect an approved matching panel and adapter; pin assignments, supply voltages and panel revisions differ. Do not hot-plug LVDS or force the connectors.

.. END:warning:0:7:3

.. START:section:0:8
Switch the display from HDMI to LVDS
====================================

.. END:section:0:8

.. START:main_content:0:8
Weston is the display compositor. Changing the application alone does not select the display output; edit the Weston configuration on the target. Keep serial access available because HDMI will be disabled.

.. END:main_content:0:8

Stop the demo and back up the configuration
-------------------------------------------

Run on the target with root privileges.

.. START:code:0:8:1

.. code-block:: bash

   $ systemctl stop demo-celebrity-face-match.service
   $ cp /etc/xdg/weston/weston.ini /etc/xdg/weston/weston.ini.bak
   $ ls /sys/class/drm/

.. END:code:0:8:1

Check the actual LVDS connector name in the output before editing Weston. Use LVDS-0 or LVDS-1 as reported by the target.

Edit weston.ini
---------------

.. START:code:0:8:4

.. code-block:: bash

   $ vi /etc/xdg/weston/weston.ini

.. END:code:0:8:4

Modify the relevant existing [output] sections without deleting unrelated settings. The project-supplied configuration is shown below. In vi, press i to edit, Esc and :wq to save.

.. START:code:0:8:6

.. code-block:: console

   [output]
   name=HDMI-A-1
   mode=off
   
   [output]
   name=LVDS-0
   mode=current

.. END:code:0:8:6

.. START:important:0:8:7

.. important::

   Use LVDS-0 only if the target exposes that name. Other PHYTEC BSP guides use LVDS-1 for the PEB-AV-10 path. If the target reports LVDS-1, use name=LVDS-1 instead. Confirm the display overlay is active; Weston cannot enable hardware missing from the device tree.

.. END:important:0:8:7

Apply the display configuration
-------------------------------

Restart the demo after applying the Weston configuration. Rebooting the target is a simple way to reload Weston without needing to identify its service name.

.. START:code:0:8:9

.. code-block:: bash

   $ sync
   $ reboot

.. END:code:0:8:9

After the target has rebooted, log in through the serial console. If the demo has not started automatically, run systemctl start demo-celebrity-face-match.service. The expected output is the demo on LVDS, with HDMI disabled.

.. START:code:0:8:11

.. code-block:: bash

   $ systemctl start demo-celebrity-face-match.service

.. END:code:0:8:11

.. START:section:0:9
Verify operation and troubleshoot
=================================

.. END:section:0:9

.. START:main_content:0:9
Confirm the display, camera and demo service independently. The following commands are executed on the target.

.. END:main_content:0:9

.. START:code:0:9:0

.. code-block:: bash

   $ systemctl status demo-celebrity-face-match.service
   $ ls /dev/video*

.. END:code:0:9:0

.. START:table:0:9:1

.. csv-table:: Table 3. Common setup issues and checks.
   :header: "Observation", "Check / corrective action"
   :align: center
   :class: align-center

   "No boot messages", "Verify X1 serial device, 24 V power, S3 setting and flashed SD card."
   "Linux boots, HDMI blank", "Check monitor input, cable, Weston status and HDMI output mode. Try another compatible monitor."
   "LVDS blank", "Check X25/X15 seating, backlight, panel compatibility, active overlay and actual Weston output name."
   "No camera preview", "Check X11 ribbon, camera type, camera overlay and device nodes. Power off before reseating."
   "Demo does not start", "Inspect service status and journal. Confirm the correct release image; deeper configuration is covered in AI Document 03."

.. END:table:0:9:1

Restore the HDMI configuration
------------------------------

If LVDS fails, use the serial console to restore the saved configuration.

.. START:code:0:9:3

.. code-block:: bash

   $ systemctl stop demo-celebrity-face-match.service
   $ cp /etc/xdg/weston/weston.ini.bak /etc/xdg/weston/weston.ini
   $ reboot

.. END:code:0:9:3

After reboot, start the demo service if necessary and verify HDMI output.

Setup completion checklist
--------------------------

.. START:list:0:9:6

.. LIST_META: {"type": "bullet", "head": "", "items": ["Correct image written to the SD card; board boots from SD.", "Camera preview and similarity demo appear on HDMI.", "LVDS output works after the Weston configuration change.", "Record board revision, image filename, display name and test evidence."]}

- Correct image written to the SD card; board boots from SD.
- Camera preview and similarity demo appear on HDMI.
- LVDS output works after the Weston configuration change.
- Record board revision, image filename, display name and test evidence.

.. END:list:0:9:6

.. START:section:0:10
References and further reading
==============================

.. END:section:0:10

.. START:main_content:0:10
The project-provided workflow is the primary basis of this guide. The following PHYTEC documents supplement the hardware and software setup. Links use Sphinx/reStructuredText syntax.

.. END:main_content:0:10

.. START:list:0:10:0

.. LIST_META: {"type": "bullet", "head": "", "items": ["`PHYTEC Celebrity Face Match v0.6 image downloads <https://download.phytec.de/Software/Linux/BSP-Yocto-CelebrityFaceMatch/BSP-Yocto-CelebrityFaceMatch-i.MX8MP-v0.6/images/>`_", "`PHYTEC phyCORE-i.MX 8M Plus AI Kit Quickstart (L-1016e.A3) <https://download.phytec.de/Products/phyBOARD-Pollux-iMX8M_Plus/Quickstart/phyCORE-i.MX%208M%20Plus%20AI-KIT_L-1016e.A3_web.pdf>`_ — camera ribbon connection, boot switch and HDMI setup.", "`PHYTEC Pollux AI Kit <https://www.phytec.in/en/produkte/development-kits/phyboard-pollux-ki-kit/>`_ — supported platform and camera information.", "`PHYTEC i.MX8MP BSP documentation <https://phytec.github.io/doc-bsp-yocto/bsp/imx8/imx8mp/head.html>`_ — display hardware, device-tree overlays and Weston output configuration. This describes a different BSP release; verify actual target names.", "`PHYTEC Pollux hardware documentation <https://www.phytec.de/cdocuments/?doc=fAC7E>`_ — A/V connector functions and board interface references.", "`GNU dd documentation <https://www.gnu.org/software/coreutils/manual/html_node/dd-invocation.html>`_ — command options and raw disk image writing.", "`GParted manual <https://gparted.org/display-doc.php?name=help-manual>`_ — selecting devices, unmounting, deleting partitions and applying changes.", "Project-provided images: Pollux board front and rear, development kit product image, SD boot switch and LVDS display assembly."]}

- `PHYTEC Celebrity Face Match v0.6 image downloads <https://download.phytec.de/Software/Linux/BSP-Yocto-CelebrityFaceMatch/BSP-Yocto-CelebrityFaceMatch-i.MX8MP-v0.6/images/>`_
- `PHYTEC phyCORE-i.MX 8M Plus AI Kit Quickstart (L-1016e.A3) <https://download.phytec.de/Products/phyBOARD-Pollux-iMX8M_Plus/Quickstart/phyCORE-i.MX%208M%20Plus%20AI-KIT_L-1016e.A3_web.pdf>`_ — camera ribbon connection, boot switch and HDMI setup.
- `PHYTEC Pollux AI Kit <https://www.phytec.in/en/produkte/development-kits/phyboard-pollux-ki-kit/>`_ — supported platform and camera information.
- `PHYTEC i.MX8MP BSP documentation <https://phytec.github.io/doc-bsp-yocto/bsp/imx8/imx8mp/head.html>`_ — display hardware, device-tree overlays and Weston output configuration. This describes a different BSP release; verify actual target names.
- `PHYTEC Pollux hardware documentation <https://www.phytec.de/cdocuments/?doc=fAC7E>`_ — A/V connector functions and board interface references.
- `GNU dd documentation <https://www.gnu.org/software/coreutils/manual/html_node/dd-invocation.html>`_ — command options and raw disk image writing.
- `GParted manual <https://gparted.org/display-doc.php?name=help-manual>`_ — selecting devices, unmounting, deleting partitions and applying changes.
- Project-provided images: Pollux board front and rear, development kit product image, SD boot switch and LVDS display assembly.

.. END:list:0:10:0

Verification status
-------------------

The supplied images and PHYTEC references were reviewed. The v0.6 directory listing, exact image extension, service behavior, panel part revision, runtime connector name and working demo output were not independently verified on hardware. No screenshots of a completed flash or running demo are fabricated.
