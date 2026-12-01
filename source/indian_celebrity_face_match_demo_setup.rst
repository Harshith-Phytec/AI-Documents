.. _indian-celebrity-face-match-demo-setup:

========================================
Indian Celebrity Face Match Demo – Setup
========================================

.. START:section:0:0
Introduction
============

.. END:section:0:0

.. START:main_content:0:0
This guide explains how to download and flash the PHYTEC Celebrity Face Match image, replace the preinstalled German demo with the Indian demo package, connect the camera and displays, and run the Indian Celebrity Face Match demonstration.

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

This guide covers setup only, including replacement of the complete demo directory on the freshly flashed SD-card root partition. Service file internals, model and application source locations, dataset internals and display rotation are reserved for AI Document 03.

.. START:note:0:0:2

.. note::

   The Indian package path and replacement procedure are supplied by the project team. The private archive and live demo output have not been independently verified; use an authorized, matching package from PHYTEC.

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
   "Development host", "Ubuntu/Linux PC; administrator access; GParted, GNU dd and unzip"
   "Power", "Approved Pollux 24 V DC adapter for X23"
   "Debug", "USB data cable for X1; Minicom or Picocom"
   "Camera", "Compatible phyCAM-M MIPI CSI-2 camera; AI Kit example VM-016-COL-M and ribbon cable"
   "HDMI", "Monitor and HDMI cable for X20"
   "LVDS (optional)", "PEB-AV-10 adapter and compatible KPEB-AV-010 display kit"
   "Input", "USB mouse if the display is not touch-enabled"
   "Indian demo package", "Authorized 200-celebrities.zip from the PHYTEC team; normal variant"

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

Verify the flashed SD card
--------------------------

.. START:code:0:3:8

.. code-block:: bash

   $ lsblk -f

.. END:code:0:3:8

After flashing, safely eject and reconnect the SD card. Ubuntu normally detects the boot and root partitions and mounts them. If they are not mounted, open them in the file manager. Keep the SD card connected for the Indian demo setup.

Expected result — A freshly flashed SD card containing the original German demo. Do not boot the target yet; replace the demo directory as described next.

.. START:section:0:4
Download the Indian Celebrity Face Match package
================================================

.. END:section:0:4

.. START:main_content:0:4
The base v0.6 SD-card image contains the German demo. To prepare the Indian version, replace its complete installed demo directory on the SD-card root filesystem with the normal variant of the Indian package supplied by the PHYTEC team. No separate full-disk image is required for this workflow.

.. END:main_content:0:4

Request the package from the PHYTEC team
----------------------------------------

Request access to 200-celebrities.zip from the PHYTEC team using the internal SharePoint link below. Sign in with an authorized account and download the file to the Linux development host, for example ~/Downloads. If access is denied, contact the PHYTEC team for the approved package.

`PHYTEC Indian Celebrity Face Match demo package (200-celebrities.zip) <https://phytecembeddedin-my.sharepoint.com/:u:/r/personal/adarsh_k_phytecembedded_in/Documents/work/source-codes/celebrity-facematch/200-celebrities.zip?e=4%3adb34e6a681b94d6ba98ae286c1c243ee&web=1&sharingv2=true&fromShare=true&at=9>`_

.. START:note:0:4:1

.. note::

   This is an internal package link. The archive contents and access permissions have not been independently checked. Confirm the package is intended for the flashed v0.6 image before replacing any files.

.. END:note:0:4:1

Extract the downloaded ZIP
--------------------------

.. START:code:0:4:3

.. code-block:: bash

   $ cd ~/Downloads
   $ unzip 200-celebrities.zip

.. END:code:0:4:3

Extract the archive into Downloads (use the file manager if unzip is not installed). Confirm that the following directory exists before continuing.

.. START:code:0:4:5

.. code-block:: bash

   $ ls ~/Downloads/200-celebrities/normal/demo-celebrity-face-match
   Expected result — The extracted normal/demo-celebrity-face-match directory is present and contains the supplied Indian demo files. If the layout differs, obtain clarification from the PHYTEC team before continuing.

.. END:code:0:4:5

.. START:section:0:5
Identify the SD-card root partition
===================================

.. END:section:0:5

.. START:main_content:0:5
Keep the flashed SD card connected to Ubuntu. Open the root partition in the file manager if it is not already mounted. Use lsblk to identify the SD card and the root partition mount path.

.. END:main_content:0:5

.. START:code:0:5:0

.. code-block:: bash

   $ lsblk -f

.. END:code:0:5:0

.. START:list:0:5:1

.. LIST_META: {"type": "auto", "head": "", "items": ["Identify the SD card from its size and the root partition from its filesystem label and mount point. It may be /dev/sdb2, but use the actual partition reported by lsblk.", "This guide uses /media/$USER/root as an example mount path. If Ubuntu displays a different mount path, replace it in every command below.", "Open the root partition and confirm it contains the usr and etc directories. Do not select the boot partition or the Ubuntu host filesystem."]}

1. Identify the SD card from its size and the root partition from its filesystem label and mount point. It may be /dev/sdb2, but use the actual partition reported by lsblk.
2. This guide uses /media/$USER/root as an example mount path. If Ubuntu displays a different mount path, replace it in every command below.
3. Open the root partition and confirm it contains the usr and etc directories. Do not select the boot partition or the Ubuntu host filesystem.

.. END:list:0:5:1

.. START:warning:0:5:2

.. warning::

   Never delete files directly from the Ubuntu host /usr/share directory. Verify that the path belongs to the mounted SD-card root partition before continuing.

.. END:warning:0:5:2

.. START:section:0:6
Replace the German demo with the Indian demo
============================================

.. END:section:0:6

.. START:main_content:0:6
Replace the entire German demo directory with the Indian demo directory. Keep the original downloaded disk image so that the German demo can be restored by reflashing if required.

.. END:main_content:0:6

Check the existing German demo
------------------------------

.. START:code:0:6:1

.. code-block:: bash

   $ ls /media/"$USER"/root/usr/share/demo-celebrity-face-match
   $ ls ~/Downloads/200-celebrities/normal/demo-celebrity-face-match

.. END:code:0:6:1

Both directories must exist and contain files. If a path is not found, stop and check the SD-card mount point or extraction path. Optionally save a copy of the German folder on the PC using the file manager.

Delete the old directory and copy the new directory
---------------------------------------------------

.. START:warning:0:6:4

.. warning::

   Confirm the SD-card root mount path using lsblk before deleting. The command removes the old demo folder from the SD card, not from Ubuntu.

.. END:warning:0:6:4

.. START:code:0:6:5

.. code-block:: bash

   $ sudo rm -r /media/"$USER"/root/usr/share/demo-celebrity-face-match
   $ cd ~/Downloads/200-celebrities/normal
   $ sudo cp -r demo-celebrity-face-match /media/"$USER"/root/usr/share/

.. END:code:0:6:5

Run the commands in order. Continue only if each command succeeds. The complete Indian demo folder is copied into usr/share on the SD card. Use the exact mount and extraction paths on your PC.

.. START:section:0:7
Verify the replacement and safely remove the card
=================================================

.. END:section:0:7

.. START:main_content:0:7
Check the copied directory and safely eject the SD card before booting the board.

.. END:main_content:0:7

.. START:code:0:7:0

.. code-block:: bash

   $ ls /media/"$USER"/root/usr/share/demo-celebrity-face-match
   Expected result — The Indian demo files are present under /usr/share/demo-celebrity-face-match on the SD-card root filesystem. Check that there is no extra nested demo directory.

.. END:code:0:7:0

Safely remove the SD card
-------------------------

.. START:code:0:7:2

.. code-block:: bash

   $ sync

.. END:code:0:7:2

.. START:list:0:7:3

.. LIST_META: {"type": "auto", "head": "", "items": ["Close any file manager windows or terminals using the SD card. Safely eject the entire SD card using the Ubuntu file manager before disconnecting it.", "Safely eject the SD card from the development host. Insert it into the powered-off Pollux board at X7.", "Continue with the HDMI, camera, boot switch and power setup in the following sections."]}

1. Close any file manager windows or terminals using the SD card. Safely eject the entire SD card using the Ubuntu file manager before disconnecting it.
2. Safely eject the SD card from the development host. Insert it into the powered-off Pollux board at X7.
3. Continue with the HDMI, camera, boot switch and power setup in the following sections.

.. END:list:0:7:3

.. START:section:0:8
Connect the Pollux board and HDMI display
=========================================

.. END:section:0:8

.. START:main_content:0:8
Use the front-side connector photograph to locate the USB debug port, HDMI, microSD slot, boot switch and power input.

.. END:main_content:0:8

.. START:image:0:8:0

.. figure:: _images/figure_02.png
   :width: 100%
   :align: center

   Figure 2. phyBOARD-Pollux front side with connector and switch labels (supplied image).

.. END:image:0:8:0

|

.. START:table:0:8:1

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

.. END:table:0:8:1

.. START:list:0:8:2

.. LIST_META: {"type": "auto", "head": "", "items": ["Keep X23 disconnected during assembly. Insert the flashed card into X7.", "Connect the USB debug cable from X1 to the host. Connect the HDMI monitor to X20, power on the monitor and select the matching HDMI input.", "Connect an input device at X5 if required. Do not connect power to X22 and X23 simultaneously."]}

1. Keep X23 disconnected during assembly. Insert the flashed card into X7.
2. Connect the USB debug cable from X1 to the host. Connect the HDMI monitor to X20, power on the monitor and select the matching HDMI input.
3. Connect an input device at X5 if required. Do not connect power to X22 and X23 simultaneously.

.. END:list:0:8:2

.. START:section:0:9
Connect the MIPI CSI-2 camera
=============================

.. END:section:0:9

.. START:main_content:0:9
The official Pollux AI Kit uses a compatible VM-016-COL-M camera through CSI1. The rear-side photograph shows both camera connectors and the LVDS0 interface.

.. END:main_content:0:9

.. START:image:0:9:0

.. figure:: _images/figure_03.png
   :width: 100%
   :align: center

   Figure 3. phyBOARD-Pollux rear side showing CSI1 (X11), CSI2 (X12), and LVDS0 (X25/X15).

.. END:image:0:9:0

|

Camera assembly
---------------

.. START:list:0:9:2

.. LIST_META: {"type": "auto", "head": "", "items": ["With the board powered off, locate X11 (CSI1) on the rear side.", "Open the ribbon-cable connector latch carefully. Insert the compatible camera ribbon straight into X11, with the blue stiffener facing up as shown in the official AI Kit quickstart for that cable.", "Close the latch. Attach the other end to the camera module using its documented orientation. Fit the lens, if not already fitted, and place the camera facing the user.", "Inspect that both cable ends are fully seated and the camera is securely supported."]}

1. With the board powered off, locate X11 (CSI1) on the rear side.
2. Open the ribbon-cable connector latch carefully. Insert the compatible camera ribbon straight into X11, with the blue stiffener facing up as shown in the official AI Kit quickstart for that cable.
3. Close the latch. Attach the other end to the camera module using its documented orientation. Fit the lens, if not already fitted, and place the camera facing the user.
4. Inspect that both cable ends are fully seated and the camera is securely supported.

.. END:list:0:9:2

.. START:warning:0:9:3

.. warning::

   Do not insert or remove camera cables while powered. Connector and cable orientation can vary with the camera assembly; use the matching quickstart and never force a latch.

.. END:warning:0:9:3

Camera verification after boot
------------------------------

.. START:code:0:9:5

.. code-block:: bash

   $ ls /dev/video*

.. END:code:0:9:5

Run this command on the target after booting. Verify the live camera preview in the demo; the correct video device may differ by BSP.

.. START:section:0:10
Select SD boot mode and run the demo
====================================

.. END:section:0:10

.. START:main_content:0:10
Use S3 to select SD boot mode while power is disconnected. The supplied switch image and the PHYTEC AI Kit quickstart show the SD-card setting.

.. END:main_content:0:10

.. START:image:0:10:0

.. figure:: _images/figure_04.png
   :width: 100%
   :align: center

   Figure 4. S3 SD-card boot selection: switch 1 ON; switches 2, 3 and 4 OFF (supplied image).

.. END:image:0:10:0

|

Open the debug terminal
-----------------------

On the host, identify the USB serial device before starting Picocom. Use the confirmed port in place of the example /dev/ttyUSB0.

.. START:code:0:10:2

.. code-block:: bash

   $ ls /dev/ttyUSB* /dev/ttyACM*
   $ sudo picocom -b 115200 /dev/ttyUSB0

.. END:code:0:10:2

Use 115200 baud, 8 data bits, no parity, one stop bit and no flow control for the standard debug connection. If Picocom is missing, install it with sudo apt install picocom.

Power on and verify HDMI output
-------------------------------

.. START:list:0:10:5

.. LIST_META: {"type": "auto", "head": "", "items": ["Connect the approved 24 V adapter to X23 and apply power. Use S2 if the board requires switching on.", "Observe boot messages in the serial terminal. Log in using the credentials supplied with the image if target access is needed.", "Wait for Weston and the demo application to finish starting. The HDMI screen should show the Indian Celebrity Face Match interface after the replacement procedure.", "Check the live camera preview, adjust focus and lighting, and use the on-screen trigger or continuous mode if present."]}

1. Connect the approved 24 V adapter to X23 and apply power. Use S2 if the board requires switching on.
2. Observe boot messages in the serial terminal. Log in using the credentials supplied with the image if target access is needed.
3. Wait for Weston and the demo application to finish starting. The HDMI screen should show the Indian Celebrity Face Match interface after the replacement procedure.
4. Check the live camera preview, adjust focus and lighting, and use the on-screen trigger or continuous mode if present.

.. END:list:0:10:5

.. START:code:0:10:6

.. code-block:: bash

   $ systemctl status demo-celebrity-face-match.service --no-pager
   Expected result — A live camera preview and Indian celebrity-similarity output on HDMI. Verify the Indian dataset is being used on the actual board.

.. END:code:0:10:6

.. START:section:0:11
Set up the LVDS display hardware
================================

.. END:section:0:11

.. START:main_content:0:11
The alternate display path uses the Pollux rear-side LVDS0 connectors X25 and X15, a PEB-AV-10 adapter and the compatible KPEB-AV-010 display kit specified by the project.

.. END:main_content:0:11

.. START:image:0:11:0

.. figure:: _images/figure_05.png
   :width: 100%
   :align: center

   Figure 5. PHYTEC LVDS display and adapter assembly (supplied display kit image; exact part revision must match the hardware).

.. END:image:0:11:0

|

Attach the LVDS display
-----------------------

.. START:list:0:11:2

.. LIST_META: {"type": "auto", "head": "", "items": ["Shut the running target down cleanly with systemctl poweroff and disconnect the 24 V input.", "Align the PEB-AV-10 adapter with both rear-side connectors X25 and X15 shown in Figure 3. Install the adapter evenly in the correct orientation, using suitable mechanical support.", "Connect the matching LVDS panel and its backlight/touch connections to the adapter as specified by the display kit. Do not use the front-side LVDS1 connectors X24/X26 for this procedure.", "Keep the debug cable attached and reconnect the power supply. Boot from the same SD card."]}

1. Shut the running target down cleanly with systemctl poweroff and disconnect the 24 V input.
2. Align the PEB-AV-10 adapter with both rear-side connectors X25 and X15 shown in Figure 3. Install the adapter evenly in the correct orientation, using suitable mechanical support.
3. Connect the matching LVDS panel and its backlight/touch connections to the adapter as specified by the display kit. Do not use the front-side LVDS1 connectors X24/X26 for this procedure.
4. Keep the debug cable attached and reconnect the power supply. Boot from the same SD card.

.. END:list:0:11:2

.. START:warning:0:11:3

.. warning::

   Only connect an approved matching panel and adapter; pin assignments, supply voltages and panel revisions differ. Do not hot-plug LVDS or force the connectors.

.. END:warning:0:11:3

.. START:section:0:12
Switch the display from HDMI to LVDS
====================================

.. END:section:0:12

.. START:main_content:0:12
Weston is the display compositor. Changing the application alone does not select the display output; edit the Weston configuration on the target. Keep serial access available because HDMI will be disabled.

.. END:main_content:0:12

Stop the demo and back up the configuration
-------------------------------------------

Run on the target with root privileges.

.. START:code:0:12:1

.. code-block:: bash

   $ systemctl stop demo-celebrity-face-match.service
   $ cp /etc/xdg/weston/weston.ini /etc/xdg/weston/weston.ini.bak
   $ ls /sys/class/drm/

.. END:code:0:12:1

Check the actual LVDS connector name in the output before editing Weston. Use LVDS-0 or LVDS-1 as reported by the target.

Edit weston.ini
---------------

.. START:code:0:12:4

.. code-block:: bash

   $ vi /etc/xdg/weston/weston.ini

.. END:code:0:12:4

Modify the relevant existing [output] sections without deleting unrelated settings. The project-supplied configuration is shown below. In vi, press i to edit, Esc and :wq to save.

.. START:code:0:12:6

.. code-block:: console

   [output]
   name=HDMI-A-1
   mode=off
   
   [output]
   name=LVDS-0
   mode=current

.. END:code:0:12:6

.. START:important:0:12:7

.. important::

   Use LVDS-0 only if the target exposes that name. Other PHYTEC BSP guides use LVDS-1 for the PEB-AV-10 path. If the target reports LVDS-1, use name=LVDS-1 instead. Confirm the display overlay is active; Weston cannot enable hardware missing from the device tree.

.. END:important:0:12:7

Apply the display configuration
-------------------------------

Restart the demo after applying the Weston configuration. Rebooting the target is a simple way to reload Weston without needing to identify its service name.

.. START:code:0:12:9

.. code-block:: bash

   $ sync
   $ reboot

.. END:code:0:12:9

After the target has rebooted, log in through the serial console. If the demo has not started automatically, run systemctl start demo-celebrity-face-match.service. The expected output is the demo on LVDS, with HDMI disabled.

.. START:code:0:12:11

.. code-block:: bash

   $ systemctl start demo-celebrity-face-match.service

.. END:code:0:12:11

.. START:section:0:13
Verify operation and troubleshoot
=================================

.. END:section:0:13

.. START:main_content:0:13
Confirm the display, camera and demo service independently. The following commands are executed on the target.

.. END:main_content:0:13

.. START:code:0:13:0

.. code-block:: bash

   $ systemctl status demo-celebrity-face-match.service
   $ ls /dev/video*

.. END:code:0:13:0

.. START:table:0:13:1

.. csv-table:: Table 3. Common setup issues and checks.
   :header: "Observation", "Check / corrective action"
   :align: center
   :class: align-center

   "No boot messages", "Verify X1 serial device, 24 V power, S3 setting and flashed SD card."
   "Linux boots, HDMI blank", "Check monitor input, cable, Weston status and HDMI output mode. Try another compatible monitor."
   "LVDS blank", "Check X25/X15 seating, backlight, panel compatibility, active overlay and actual Weston output name."
   "No camera preview", "Check X11 ribbon, camera type, camera overlay and device nodes. Power off before reseating."
   "Demo does not start", "Inspect service status and journal. Confirm the correct release image; deeper configuration is covered in AI Document 03."
   "German results still appear", "Confirm the correct SD root partition was modified, the entire directory was replaced, and the board booted from that card."

.. END:table:0:13:1

Restore the HDMI configuration
------------------------------

If LVDS fails, use the serial console to restore the saved configuration.

.. START:code:0:13:3

.. code-block:: bash

   $ systemctl stop demo-celebrity-face-match.service
   $ cp /etc/xdg/weston/weston.ini.bak /etc/xdg/weston/weston.ini
   $ reboot

.. END:code:0:13:3

After reboot, start the demo service if necessary and verify HDMI output.

Setup completion checklist
--------------------------

.. START:list:0:13:6

.. LIST_META: {"type": "bullet", "head": "", "items": ["Correct image written to the SD card; board boots from SD.", "Camera preview and Indian celebrity-similarity results appear on HDMI.", "LVDS output shows the Indian demo after the Weston configuration change.", "Record the board revision, image filename, Indian package version, display name and test evidence."]}

- Correct image written to the SD card; board boots from SD.
- Camera preview and Indian celebrity-similarity results appear on HDMI.
- LVDS output shows the Indian demo after the Weston configuration change.
- Record the board revision, image filename, Indian package version, display name and test evidence.

.. END:list:0:13:6

.. START:section:0:14
References and further reading
==============================

.. END:section:0:14

.. START:main_content:0:14
The project-provided replacement workflow and AI Document 01 are the primary references. The following PHYTEC resources supplement the setup. Links use Sphinx/reStructuredText syntax.

.. END:main_content:0:14

.. START:list:0:14:0

.. LIST_META: {"type": "bullet", "head": "", "items": ["`PHYTEC Celebrity Face Match v0.6 image downloads <https://download.phytec.de/Software/Linux/BSP-Yocto-CelebrityFaceMatch/BSP-Yocto-CelebrityFaceMatch-i.MX8MP-v0.6/images/>`_", "`PHYTEC phyCORE-i.MX 8M Plus AI Kit Quickstart (L-1016e.A3) <https://download.phytec.de/Products/phyBOARD-Pollux-iMX8M_Plus/Quickstart/phyCORE-i.MX%208M%20Plus%20AI-KIT_L-1016e.A3_web.pdf>`_ — camera ribbon connection, boot switch and HDMI setup.", "`PHYTEC Pollux AI Kit <https://www.phytec.in/en/produkte/development-kits/phyboard-pollux-ki-kit/>`_ — supported platform and camera information.", "`PHYTEC i.MX8MP BSP documentation <https://phytec.github.io/doc-bsp-yocto/bsp/imx8/imx8mp/head.html>`_ — display hardware, device-tree overlays and Weston output configuration. This describes a different BSP release; verify actual target names.", "`PHYTEC Pollux hardware documentation <https://www.phytec.de/cdocuments/?doc=fAC7E>`_ — A/V connector functions and board interface references.", "`GNU dd documentation <https://www.gnu.org/software/coreutils/manual/html_node/dd-invocation.html>`_ — command options and raw disk image writing.", "`GParted manual <https://gparted.org/display-doc.php?name=help-manual>`_ — selecting devices, unmounting, deleting partitions and applying changes.", "PHYTEC team: Indian demo package 200-celebrities.zip, internal SharePoint link provided in the download section. AI Document 01: German Celebrity Face Match Demo – Setup (base image and hardware assembly).", "Project-provided images: Pollux board front and rear, development kit product image, SD boot switch and LVDS display assembly."]}

- `PHYTEC Celebrity Face Match v0.6 image downloads <https://download.phytec.de/Software/Linux/BSP-Yocto-CelebrityFaceMatch/BSP-Yocto-CelebrityFaceMatch-i.MX8MP-v0.6/images/>`_
- `PHYTEC phyCORE-i.MX 8M Plus AI Kit Quickstart (L-1016e.A3) <https://download.phytec.de/Products/phyBOARD-Pollux-iMX8M_Plus/Quickstart/phyCORE-i.MX%208M%20Plus%20AI-KIT_L-1016e.A3_web.pdf>`_ — camera ribbon connection, boot switch and HDMI setup.
- `PHYTEC Pollux AI Kit <https://www.phytec.in/en/produkte/development-kits/phyboard-pollux-ki-kit/>`_ — supported platform and camera information.
- `PHYTEC i.MX8MP BSP documentation <https://phytec.github.io/doc-bsp-yocto/bsp/imx8/imx8mp/head.html>`_ — display hardware, device-tree overlays and Weston output configuration. This describes a different BSP release; verify actual target names.
- `PHYTEC Pollux hardware documentation <https://www.phytec.de/cdocuments/?doc=fAC7E>`_ — A/V connector functions and board interface references.
- `GNU dd documentation <https://www.gnu.org/software/coreutils/manual/html_node/dd-invocation.html>`_ — command options and raw disk image writing.
- `GParted manual <https://gparted.org/display-doc.php?name=help-manual>`_ — selecting devices, unmounting, deleting partitions and applying changes.
- PHYTEC team: Indian demo package 200-celebrities.zip, internal SharePoint link provided in the download section. AI Document 01: German Celebrity Face Match Demo – Setup (base image and hardware assembly).
- Project-provided images: Pollux board front and rear, development kit product image, SD boot switch and LVDS display assembly.

.. END:list:0:14:0

Verification status
-------------------

The base hardware setup is reused from AI Document 01. The v0.6 directory listing, private Indian archive contents, package permissions, service behavior, panel revision, runtime connector name and working demo output have not been independently verified. The commands are proposed procedures; no live hardware test or demo screenshot is claimed.
