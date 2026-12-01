.. _german-and-indian-celebrity-face-match-demos-on-target-configuration:

======================================================================
German and Indian Celebrity Face Match Demos – On-Target Configuration
======================================================================

.. START:section:0:0
Introduction and scope
======================

.. END:section:0:0

.. START:main_content:0:0
This guide explains where the Celebrity Face Match application is installed, how its systemd service starts it, how its models and datasets are organized, how to switch application packages and how to configure HDMI and LVDS portrait output and dual-display operation. Setup and SD-card flashing are covered in AI Documents 01 and 02.

.. END:main_content:0:0

.. START:table:0:0:0

.. csv-table:: Table 1. Supplied image and application references.
   :header: "Reference", "Observed information"
   :align: center
   :class: align-center

   "German image", "phytec-facematch-image-phyboard-pollux-imx8mp-3.sdcard"
   "Kernel module directory", "5.10.72-bsp-yocto-nxp-i.mx8mp-pd22.1.0-celebrityfacematch-v0.6"
   "Indian package", "200-celebrities.zip: normal and verticaldemo variants"
   "Application path", "/usr/share/demo-celebrity-face-match/"
   "Display configuration", "/etc/xdg/weston/weston.ini"

.. END:table:0:0:0

What was verified
-----------------

The German filesystem was inspected by the project team using a read-only loop mount. The Indian ZIP was inspected directly, including Python files, model files, embedding JSON and directory contents. The supplied screenshot shows an edited HDMI portrait configuration. No running board was available; all target commands are procedures to execute when hardware is available.

.. START:note:0:0:2

.. note::

   The module directory identifies the installed kernel release reference; /etc/os-release contents and the active kernel version were not supplied. Do not interpret an offline image as a live target.

.. END:note:0:0:2

.. START:section:0:1
Inspect the image from Ubuntu
=============================

.. END:section:0:1

.. START:main_content:0:1
The disk image has two partitions: a FAT16 boot partition and an ext4 root partition. The root partition contains the target Linux files. A read-only mount is useful for inspection without altering the original image.

.. END:main_content:0:1

.. START:code:0:1:0

.. code-block:: bash

   $ lsblk -f /dev/loop24
   $ findmnt /media/prasath/root

.. END:code:0:1:0

.. START:table:0:1:1

.. csv-table:: Table 2. Partition information from the supplied terminal output.
   :header: "Partition", "Filesystem / label", "Observed mount point"
   :align: center
   :class: align-center

   "/dev/loop24p1", "vfat / boot", "/media/prasath/boot"
   "/dev/loop24p2", "ext4 / root", "/media/prasath/root (ro)"

.. END:table:0:1:1

Inspect the installed files
---------------------------

.. START:code:0:1:3

.. code-block:: bash

   $ cd /media/prasath/root
   $ cat etc/os-release
   $ ls lib/modules
   $ cat lib/systemd/system/demo-celebrity-face-match.service
   $ ls usr/share/demo-celebrity-face-match
   $ cat etc/xdg/weston/weston.ini

.. END:code:0:1:3

These commands read the files from the mounted image, not the Ubuntu host. The actual target paths are the same without the /media/prasath/root prefix. The loop number and mount path can differ on other computers. The installed etc/os-release is a regular file; usr/lib/os-release was absent in the supplied image.

.. START:warning:0:1:5

.. warning::

   Use the read-only image for documentation. To change configuration, use a running Pollux target or a writable flashed SD card. Do not run target systemctl commands on the Ubuntu host.

.. END:warning:0:1:5

.. START:section:0:2
Systemd service and automatic startup
=====================================

.. END:section:0:2

.. START:main_content:0:2
The German image contains the service at /lib/systemd/system/demo-celebrity-face-match.service and a multi-user.target.wants entry. The latter indicates that the image is configured to request the demo at multi-user startup. Replacing the application directory does not require replacing this unit, provided aidemo.py remains at its expected path.

.. END:main_content:0:2

.. START:code:0:2:0

.. code-block:: console

   [Unit]
   Description=Celebrity Face Match Demo Service
   Wants=systemd-udev-settle.service weston.service
   After=systemd-udev-settle.service weston.service
   
   [Service]
   Type=simple
   User=root
   ExecStart=bash -c ". /etc/profile ;/usr/bin/python3 /usr/share/demo-celebrity-face-match/aidemo.py"
   WorkingDirectory=/usr/share/demo-celebrity-face-match/
   StandardOutput=syslog
   KillSignal=SIGINT
   TimeoutStopSec=5
   
   [Install]
   WantedBy=multi-user.target

.. END:code:0:2:0

Source: German image service file, supplied terminal output. The ExecStart line is reproduced as supplied.

.. START:table:0:2:2

.. csv-table:: Table 3. Service configuration and its purpose.
   :header: "Setting", "Meaning"
   :align: center
   :class: align-center

   "Wants / After", "Requests udev-settle and Weston, and orders startup after them. Not a guarantee that display or camera is ready."
   "ExecStart", "Sources /etc/profile and launches aidemo.py using Python 3."
   "WorkingDirectory", "Application directory; also relevant to relative file paths and delegate cache."
   "User / Type", "Runs as root; simple service follows the launched process."
   "KillSignal / TimeoutStopSec", "Sends SIGINT when stopping; allows five seconds for shutdown."

.. END:table:0:2:2

.. START:section:0:3
Manage the application on the target
====================================

.. END:section:0:3

.. START:main_content:0:3
Run these commands from the Pollux serial console or SSH session, as root. Stop the demo before editing files, changing packages or restarting Weston.

.. END:main_content:0:3

.. START:code:0:3:0

.. code-block:: bash

   $ systemctl status demo-celebrity-face-match.service
   $ systemctl stop demo-celebrity-face-match.service
   $ systemctl start demo-celebrity-face-match.service
   $ systemctl restart demo-celebrity-face-match.service
   $ journalctl -u demo-celebrity-face-match.service -b -n 50

.. END:code:0:3:0

Locate the application source
-----------------------------

.. START:code:0:3:2

.. code-block:: bash

   $ cd /usr/share/demo-celebrity-face-match
   $ ls -lah
   $ ls demo-data
   $ ls demo-data/models/tflite
   $ ls demo-data/Celebs_faces

.. END:code:0:3:2

.. START:table:0:3:3

.. csv-table:: Table 4. Installed application files and their functions.
   :header: "File", "Role (verified in Indian package)"
   :align: center
   :class: align-center

   "aidemo.py", "Main GTK application, camera stream, detection, GUI and matching requests."
   "ai.py", "TensorFlow Lite inference, CPU/NPU selection and distance comparison."
   "camusb.py", "USB camera capture and BGR-to-RGB conversion."
   "camvm016.py", "VM-016 CSI camera pipeline and Bayer-to-RGB conversion."
   "loadscreen.py", "Application loading screen."
   "ioctl_h.py", "IOCTL helper definitions used by the CSI camera module."
   "demo-data/", "Models, reference images, embeddings and face detector configuration."

.. END:table:0:3:3

.. START:note:0:3:4

.. note::

   The German file names were verified from the supplied listing; the detailed source behavior below is based on the Indian ZIP, not on an independently inspected German Python source.

.. END:note:0:3:4

.. START:section:0:4
How the Face Match application works
====================================

.. END:section:0:4

.. START:main_content:0:4
The Indian application captures a frame using OpenCV, locates a face with a Haar cascade, extracts a face representation through TensorFlow Lite, compares that representation against stored vectors and updates the GTK interface. This is a look-alike demo; the nearest vector is not proof of a person’s identity.

.. END:main_content:0:4

.. START:list:0:4:0

.. LIST_META: {"type": "auto", "head": "", "items": ["Capture frames through camusb.py or camvm016.py.", "Detect faces with the cascade in demo-data/haarcascade_frontalface.xml.", "Select and crop a face; normal aidemo.py selects the face nearest the horizontal center.", "Resize the face for inference; ai.py specifies 224 × 224 and performs model-specific preprocessing.", "Run the TensorFlow Lite interpreter and calculate Euclidean distances against stored embeddings.", "Sort the selected five nearest entries and display the matching image and ranking."]}

1. Capture frames through camusb.py or camvm016.py.
2. Detect faces with the cascade in demo-data/haarcascade_frontalface.xml.
3. Select and crop a face; normal aidemo.py selects the face nearest the horizontal center.
4. Resize the face for inference; ai.py specifies 224 × 224 and performs model-specific preprocessing.
5. Run the TensorFlow Lite interpreter and calculate Euclidean distances against stored embeddings.
6. Sort the selected five nearest entries and display the matching image and ranking.

.. END:list:0:4:0

Model and accelerator configuration
-----------------------------------

.. START:code:0:4:2

.. code-block:: python

   model_file = 'demo-data/models/tflite/quantized_modelh5-15.tflite'
   embeddings_file = 'demo-data/EMBEDDINGS_quantized_modelh5-15.json'

.. END:code:0:4:2

Source: Indian normal/aidemo.py. Both Indian active entry scripts pass modeltype='normal' to Ai. In ai.py this selects the non-quant preprocessing branch, despite the model filename. Do not change this value merely because the filename contains quantized.

.. START:code:0:4:4

.. code-block:: python

   ext_delegate = '/usr/lib/libvx_delegate.so'

.. END:code:0:4:4

The Indian ai.py initializes a CPU interpreter and an interpreter with the VX delegate. The GUI defaults to NPU enabled and requests NPU warm-up. Actual accelerator execution and speed must be verified on the board; the source also initializes the delegate even when CPU operation is selected.

.. START:note:0:4:6

.. note::

   The archive contains .nb cache files. Keep each package together and avoid mixing model files, cached graphs, embeddings or source scripts between variants.

.. END:note:0:4:6

.. START:section:0:5
Models and celebrity datasets
=============================

.. END:section:0:5

.. START:main_content:0:5
The following relative paths are present in the German listing and in the Indian packages. They are located under /usr/share/demo-celebrity-face-match/ on the target.

.. END:main_content:0:5

.. START:table:0:5:0

.. csv-table:: Table 5. Model and dataset locations.
   :header: "Relative path", "Purpose"
   :align: center
   :class: align-center

   "demo-data/models/tflite/quantized_modelh5-15.tflite", "TensorFlow Lite face embedding model"
   "demo-data/EMBEDDINGS_quantized_modelh5-15.json", "Precomputed Embedding, Name and File records"
   "demo-data/Celebs_faces/", "Celebrity image folders"
   "demo-data/haarcascade_frontalface.xml", "OpenCV face detection cascade"
   "demo-data/*.jpg", "GUI example and placeholder images"

.. END:table:0:5:0

Indian package comparison
-------------------------

.. START:table:0:5:2

.. csv-table:: Table 6. Observations from the uploaded Indian archive.
   :header: "Property", "normal", "verticaldemo"
   :align: center
   :class: align-center

   "Celebrity image folders", "100", "199"
   "Images in those folders", "1,000", "1,885"
   "Embedding records", "990", "1,885"
   "Unique names in JSON", "99", "199"
   "Embedding dimensions", "2,048", "2,048"
   "USB camera index", "1", "0"
   "Active entry script", "aidemo.py", "aidemo.py"
   "Model SHA-256 prefix", "6bac8cdbd781", "0acb5806ff47"

.. END:table:0:5:2

Despite identical model and JSON filenames, the two variants have different file contents. The normal package has 100 JSON entries whose exact image paths do not exist in the archive (including leading/trailing spaces in names); the vertical package had no such mismatches in this check. A selected missing image may cause an OpenCV error. Request a corrected package from the PHYTEC team; no supplied data has been changed.

.. START:note:0:5:4

.. note::

   German celebrity count and model hash are not known from the supplied listing. A package named 200-celebrities does not imply exactly 200 identities in every variant.

.. END:note:0:5:4

.. START:section:0:6
Switch between German and Indian demos
======================================

.. END:section:0:6

.. START:main_content:0:6
Obtain the approved package from the PHYTEC team, extract it on the PC, and transfer the chosen demo-celebrity-face-match directory to /tmp on the running target using USB storage or SCP. For an Indian landscape demo use normal; for the supplied portrait GUI use verticaldemo. Both variants contain the full directory.

.. END:main_content:0:6

.. START:code:0:6:0

.. code-block:: bash

   $ unzip 200-celebrities.zip
   $ ls 200-celebrities/normal
   $ ls 200-celebrities/verticaldemo

.. END:code:0:6:0

Replace the complete directory on Pollux
----------------------------------------

Assume the chosen folder has been transferred to /tmp/demo-celebrity-face-match. Confirm the folder contents before replacing the existing application. The following example keeps a rollback copy; use a different backup name if one already exists.

.. START:code:0:6:2

.. code-block:: bash

   $ ls /tmp/demo-celebrity-face-match
   $ systemctl stop demo-celebrity-face-match.service
   $ mv /usr/share/demo-celebrity-face-match /usr/share/facematch-backup
   $ cp -a /tmp/demo-celebrity-face-match /usr/share/
   $ ls /usr/share/demo-celebrity-face-match
   $ systemctl start demo-celebrity-face-match.service

.. END:code:0:6:2

Restore the previous package
----------------------------

.. START:code:0:6:4

.. code-block:: bash

   $ systemctl stop demo-celebrity-face-match.service
   $ mv /usr/share/demo-celebrity-face-match /usr/share/facematch-current
   $ mv /usr/share/facematch-backup /usr/share/demo-celebrity-face-match
   $ systemctl start demo-celebrity-face-match.service

.. END:code:0:6:4

.. START:note:0:6:5

.. note::

   Check free storage, paths and backup names before moving files. Use the complete package, not just its image directory. When installing a portrait variant also configure Weston as shown later. For offline SD-card replacement refer to AI Document 02.

.. END:note:0:6:5

.. START:section:0:7
Camera and application layout configuration
===========================================

.. END:section:0:7

.. START:main_content:0:7
The Indian normal and verticaldemo aidemo.py files both select USB by default, with VM-016 available as an alternate source. This differs from the CSI1 hardware setup described in the earlier guides. Confirm which camera is connected before running the application.

.. END:main_content:0:7

.. START:code:0:7:0

.. code-block:: python

   #CAMERA = 'VM-016'
   CAMERA = 'USB'

.. END:code:0:7:0

Source: Indian aidemo.py in both variants. For the supported CSI module, select CAMERA = 'VM-016' instead. camvm016.py checks the I2C driver path 2-0010, runs setup-pipeline-csi1 for 1280 × 800 and uses /dev/video-csi1 through GStreamer. A USB camera uses cv2.VideoCapture(1) in normal and cv2.VideoCapture(0) in verticaldemo.

.. START:code:0:7:2

.. code-block:: bash

   $ systemctl stop demo-celebrity-face-match.service
   $ cd /usr/share/demo-celebrity-face-match
   $ ls /dev/video*
   $ v4l2-ctl --list-devices
   $ vi aidemo.py
   $ vi camusb.py
   $ systemctl start demo-celebrity-face-match.service

.. END:code:0:7:2

.. START:note:0:7:3

.. note::

   Edit only the applicable file. USB indices are not fixed across all systems. The CSI path requires the correct supported camera and BSP pipeline; do not assume any generic CSI camera will work.

.. END:note:0:7:3

Landscape and portrait application layouts
------------------------------------------

The normal active aidemo.py resizes the camera preview to 896 × 560. The verticaldemo active aidemo.py defines STREAM_W = 820, STREAM_H = 640, THUMB = 150, DEMO_W = 1060 and DEMO_H = 920; it uses a vertical Gtk.Paned and maximizes the window. The archive also includes alternative scripts, but the unit launches aidemo.py. Weston rotation changes output orientation, not the GUI layout itself.

.. START:note:0:7:5

.. note::

   For the German demo, rotation of the display can be configured as described next; a dedicated German portrait GUI was not supplied for inspection.

.. END:note:0:7:5

.. START:section:0:8
Weston: HDMI portrait orientation
=================================

.. END:section:0:8

.. START:main_content:0:8
The actual German image uses HDMI-A-1 and LVDS-1. Its original configuration enables HDMI with mode=current and disables LVDS with mode=off. To rotate the HDMI output, add transform=rotate-90 inside the HDMI output section. The supplied screenshot and Indian verticaldemo/weston.ini both show this setting.

.. END:main_content:0:8

.. START:code:0:8:0

.. code-block:: console

   [output]
   name=HDMI-A-1
   mode=current
   transform=rotate-90
   
   [output]
   name=LVDS-1
   mode=off

.. END:code:0:8:0

.. START:image:0:8:1

.. figure:: _images/figure_01.png
   :width: 100%
   :align: center

   Figure 1. Supplied Weston editor screenshot showing HDMI-A-1 enabled with transform=rotate-90 and LVDS-1 disabled.

.. END:image:0:8:1

|

.. START:note:0:8:2

.. note::

   This screenshot demonstrates the configuration, not a verified display capture. Keep the existing [core], [launcher] and other sections unchanged.

.. END:note:0:8:2

.. START:section:0:9
Weston: LVDS portrait orientation and restart
=============================================

.. END:section:0:9

.. START:main_content:0:9
For LVDS-1 portrait mode, disable HDMI and enable LVDS-1. Add the transform to the LVDS-1 output section. The PEB-AV-10 display connection is covered in Documents 01 and 02. Verify the actual connector name on the target before editing.

.. END:main_content:0:9

.. START:code:0:9:0

.. code-block:: console

   [output]
   name=HDMI-A-1
   mode=off
   
   [output]
   name=LVDS-1
   mode=current
   transform=rotate-90

.. END:code:0:9:0

Apply the selected display configuration
----------------------------------------

.. START:code:0:9:2

.. code-block:: bash

   $ ls /sys/class/drm/
   $ systemctl stop demo-celebrity-face-match.service
   $ cp /etc/xdg/weston/weston.ini /etc/xdg/weston/weston.ini.bak
   $ vi /etc/xdg/weston/weston.ini
   $ systemctl restart weston.service
   $ systemctl start demo-celebrity-face-match.service

.. END:code:0:9:2

Use vi to update only the two output sections. Save with :wq. Restarting Weston can temporarily blank the display; use a serial console or SSH session. If the Indian portrait package is installed, its included weston.ini is a reference configuration for HDMI; it is not automatically the system-wide Weston file.

Return to landscape
-------------------

Remove or comment out transform=rotate-90 in the active output section. For single-display operation, keep mode=current for the desired output and mode=off for the unused output. Restart Weston and the demo as above. If needed, restore the backup weston.ini after stopping the demo.

.. START:important:0:9:6

.. important::

   Use LVDS-1 for the supplied v0.6 image configuration, not LVDS-0. Other BSP builds may expose different names. The actual DRM connector and successful portrait rendering require target verification.

.. END:important:0:9:6

.. START:section:0:10
Weston: Dual Display
====================

.. END:section:0:10

.. START:main_content:0:10
Dual view mode allows HDMI and the LVDS0 display connected through the PEB-AV-10 adapter to be enabled at the same time. In the supplied BSP configuration, this LVDS0 hardware output is named LVDS-1 in Weston.

.. END:main_content:0:10

.. START:note:0:10:0

.. note::

   For dual and triple display output, LVDS1 (onboard) and HDMI cannot be used together. Do not confuse the hardware LVDS1 interface with the Weston output name LVDS-1 used for the PEB-AV-10 connection.

.. END:note:0:10:0

Configure HDMI and LVDS0 in dual view mode
------------------------------------------

.. START:code:0:10:2

.. code-block:: bash

   $ systemctl stop demo-celebrity-face-match.service
   $ vi /etc/xdg/weston/weston.ini

.. END:code:0:10:2

Update the two output sections as shown below. Leave the other Weston settings unchanged. Remove any existing transform=rotate-90 setting for this landscape dual-view example.

.. START:code:0:10:4

.. code-block:: console

   [output]
   name=HDMI-A-1
   mode=preferred
   
   [output]
   name=LVDS-1
   mode=current

.. END:code:0:10:4

Save the file with :wq. HDMI uses its preferred display mode, while the LVDS output uses its current mode. Restart Weston and start the demo again.

.. START:code:0:10:6

.. code-block:: bash

   $ systemctl restart weston.service
   $ systemctl start demo-celebrity-face-match.service
   Expected result — Both supported displays are enabled as separate Weston outputs. Dual view does not guarantee that the demo window is duplicated on both screens; application placement and actual display operation must be verified on the target.

.. END:code:0:10:6

.. START:section:0:11
Verification and troubleshooting
================================

.. END:section:0:11

.. START:main_content:0:11
After completing the configuration, check the service, display and camera on the running board. The following commands are proposed checks, not captured results.

.. END:main_content:0:11

.. START:code:0:11:0

.. code-block:: bash

   $ systemctl status weston.service
   $ systemctl status demo-celebrity-face-match.service
   $ journalctl -u weston.service -b -n 50
   $ journalctl -u demo-celebrity-face-match.service -b -n 50
   $ v4l2-ctl --list-devices

.. END:code:0:11:0

.. START:table:0:11:1

.. csv-table:: Table 7. Troubleshooting the demo configuration.
   :header: "Symptom", "Check"
   :align: center
   :class: align-center

   "No demo after boot", "Service status, ExecStart, aidemo.py and Python dependencies."
   "Blank display", "Active output name, cable, mode and Weston logs."
   "Display rotated but GUI clipped", "Select the matching portrait package; rotation alone does not reflow GTK."
   "No camera feed", "USB index or VM-016 selection, /dev/video nodes and camera driver."
   "Model/delegate failure", "Model path, matching package, libvx_delegate.so and logs."
   "Matching image missing", "Exact JSON Name/File paths and image folder names. Request a corrected package."

.. END:table:0:11:1

References and further reading
------------------------------

.. START:list:0:11:3

.. LIST_META: {"type": "bullet", "head": "", "items": ["German v0.6 image: supplied read-only filesystem listing, systemd unit and weston.ini terminal output.", "Indian demo: supplied 200-celebrities.zip, normal and verticaldemo application source, model and data files.", "Supplied Weston configuration screenshot.", "AI Schedule 2 Documents 01 and 02: German and Indian setup guides.", "Supplied PHYTEC Dual Display configuration excerpt (HDMI and LVDS0 via PEB-AV-10).", "`PHYTEC Celebrity Face Match v0.6 image downloads <https://download.phytec.de/Software/Linux/BSP-Yocto-CelebrityFaceMatch/BSP-Yocto-CelebrityFaceMatch-i.MX8MP-v0.6/images/>`_"]}

- German v0.6 image: supplied read-only filesystem listing, systemd unit and weston.ini terminal output.
- Indian demo: supplied 200-celebrities.zip, normal and verticaldemo application source, model and data files.
- Supplied Weston configuration screenshot.
- AI Schedule 2 Documents 01 and 02: German and Indian setup guides.
- Supplied PHYTEC Dual Display configuration excerpt (HDMI and LVDS0 via PEB-AV-10).
- `PHYTEC Celebrity Face Match v0.6 image downloads <https://download.phytec.de/Software/Linux/BSP-Yocto-CelebrityFaceMatch/BSP-Yocto-CelebrityFaceMatch-i.MX8MP-v0.6/images/>`_

.. END:list:0:11:3

.. START:note:0:11:4

.. note::

   No physical hardware, service execution, inference, portrait output or dual-display operation was tested. Do not treat source-based observations as measured results.

.. END:note:0:11:4
