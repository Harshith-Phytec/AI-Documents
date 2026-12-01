.. START:section:1:0
**INTRODUCTION TO USB COMMUNICATION**
=====================================

.. END:section:1:0

.. START:main_content:1:0
USB (Universal Serial Bus) is a standard communication interface used to connect external devices to computers and embedded systems.

USB supports two primary functions:

Data communication
Power delivery
Examples:

USB flash drives
Keyboards and mice
USB cameras
USB-to-serial converters
Development boards
External storage devices
USB Ethernet adapters
In embedded systems, USB is commonly used to connect an embedded processor to external peripherals or a development computer.


.. END:main_content:1:0

**Technical Definition** 
~~~~~~~~~~~~~~~~~~~~~~~~~

USB is a host-controlled serial communication protocol.

The two main participants are:

USB Host

Initiates communication.
Detects connected devices.
Assigns USB addresses.
Controls data transfers.
Manages device configuration.
USB Device

Responds to host requests.
Provides device descriptors.
Receives and transmits data when scheduled by the host.
Implements the required USB device class.
Example:

PC (Host) ↔ USB Cable ↔ Embedded Board (Device)

Alternatively:

Embedded Board (Host) ↔ USB Cable ↔ USB Flash Drive (Device)

**USB Operating Modes** 
~~~~~~~~~~~~~~~~~~~~~~~~

USB controllers can operate in different roles.

.. START:table:1:0:2

.. csv-table::
   :header: "Mode", "Description", "Example"

   "Host", "Controls connected devices", "Embedded board reading a pendrive"
   "Device", "Responds to an external host", "Board connected to a PC"
   "OTG", "Supports host and peripheral roles", "Dual-role USB interface"

.. END:table:1:0:2

An important point is that a USB connector does not automatically determine the operating mode. The controller configuration and board-level hardware determine the available roles.

**USB Versions and Speeds** 
~~~~~~~~~~~~~~~~~~~~~~~~~~~~

.. START:table:1:0:5

.. csv-table::
   :header: "USB Version", "Mode", "Signaling speed"

   "USB 1.1", "Low Speed", "1.5 Mbps"
   "USB 1.1", "Full Speed", "12 Mbps"
   "USB 2.1", "High Speed", "480 Mbps"
   "USB 3.0", "SuperSpeed", "5 Gbps"
   "USB 3.1", "Gen 2", "10 Gbps"

.. END:table:1:0:5

Note: The phyBOARD-Pollux has USB 3.0-capable connectivity. Actual negotiated speed depends on the port, cable, peripheral and configuration.

 **USB IN EMBEDDED SYSTEMS**
~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Consider a practical embedded development scenario.

You have developed a Linux-based embedded system using the i.MX 8M Plus processor.

You need to:

Connect a USB flash drive.
Transfer application data.
Connect a USB keyboard.
Connect a USB camera.
Transfer firmware from a development PC.
Provide a virtual serial interface.
Debug the embedded Linux system.
USB provides a standardized interface for these operations.

2.1 Real-World Embedded Example
Scenario: USB Flash Drive Connected to phyBOARD-Pollux

Connect a USB flash drive to the board.
The USB host controller detects the device.
Linux performs USB enumeration.
Linux identifies the device as USB Mass Storage.
The USB storage driver communicates with the device.
The SCSI subsystem creates a block device.
Linux creates a device node such as /dev/sda.
The filesystem can be mounted.
Applications can read and write files.
Complete flow:

USB Flash Drive
↓
USB Connector
↓
USB PHY
↓
USB Controller
↓
Linux USB Core
↓
USB Storage Driver
↓
SCSI Layer
↓
Block Device
↓
Filesystem
↓
Application

This is the complete practical USB communication path in an embedded Linux system.


**USB PROTOCOL ARCHITECTURE** 
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

USB communication is organized into multiple layers.

**USB Communication Layers** 

Application Layer
↓
USB Class Layer
↓
USB Device Driver
↓
USB Core
↓
USB Host Controller Driver
↓
USB Controller Hardware
↓
USB PHY
↓
USB Cable and Connector

Application Layer
Applications interact with USB devices through Linux interfaces.

Examples:

File operations
Serial communication
Camera applications
Keyboard input
Storage applications
USB Class Layer
USB defines standard device classes.


.. START:table:1:0:10

.. csv-table::
   :header: "Class", "Purpose", "Example"

   "HID", "Human Interface", "Device	Keyboard, mouse"
   "MSC", "Mass Storage Class", "Pendrive"
   "CDC ACM", "Serial communication", "Virtual COM port"
   "UVC", "USB Video Class", "USB camera"
   "Audio", "Audio communication", "USB microphone"

.. END:table:1:0:10

**USB Device Layer** 
~~~~~~~~~~~~~~~~~~~~~

This layer handles:

USB descriptors
Interfaces
Endpoints
Device configurations
Device addresses
USB Protocol Layer
Handles:

USB packets
Tokens
Data packets
Handshake packets
CRC
Protocol sequencing
Physical Layer
Handles electrical communication using USB PHY hardware.

For USB 2.0 this includes D+ and D-.

For USB 3.x, additional SuperSpeed differential pairs are used.

**USB COMMUNICATION WORKFLOW** 
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Complete USB Workflow
USB communication follows a structured process.

Physical device connection
Device detection
Bus reset
USB enumeration
Address assignment
Descriptor reading
Configuration selection
Endpoint activation
Data communication

**Device Connection and Detection** 
When a USB device is connected:

The connector establishes the physical connection.
VBUS and ground provide the power/reference path.
The device advertises its connection and speed according to the USB specification.
The host detects the connection.
The host starts the enumeration procedure.
USB 2.0 uses pull-up and pull-down mechanisms on D+ and D- for connection and speed detection.

**Bus Reset** 
The host generates a USB bus reset.

During reset, the host drives both USB 2.0 data lines LOW.

This condition is called SE0 (Single-Ended Zero).

After reset, the device returns to its default USB state.

**Important:** 

Device address returns to zero.
Endpoint 0 is available.
The host can begin enumeration.

**USB Enumeration** 
~~~~~~~~~~~~~~~~~~~~

Enumeration means identifying and configuring a connected USB device.

Typical sequence:

Step 1 – Initial Descriptor Request

Host requests the device descriptor.

The initial request may retrieve the first portion of the descriptor to determine the maximum packet size of endpoint 0.

Step 2 – Address Assignment

Host sends SET_ADDRESS.

The device receives its assigned USB address.

Step 3 – Complete Device Descriptor

Host reads the complete device descriptor.

Information includes:

Vendor ID (VID)
Product ID (PID)
USB version
Device class information
Maximum packet size
Step 4 – Configuration Descriptor

Host reads configuration and interface information.

Step 5 – Endpoint Information

Host identifies the available endpoints.

Step 6 – Configuration Selection

Host sends SET_CONFIGURATION.

The device enters the configured state.

The exact sequence can include additional requests, such as string descriptors and alternate-setting selection, depending on the device.

**USB Transfer Types** 
~~~~~~~~~~~~~~~~~~~~~~~

USB supports four main transfer types.

.. START:table:1:0:17

.. csv-table::
   :header: "Transfer", "Purpose", "Example"

   "Control", "Configuration and commands", "Enumeration"
   "Bulk", "Large data transfer", "USB storage"
   "Interrupt", "Small, scheduled transfers", "Keyboard"
   "Isochronous", "Time-sensitive streaming", "USB Audio"

.. END:table:1:0:17

**Control Transfer** 
~~~~~~~~~~~~~~~~~~~~~

Used for device setup and configuration.


Three stages:

Setup
Optional Data
Status
Endpoint 0 is mandatory.

Bulk Transfer
Used for large amounts of data.

Features:

CRC protection
Error detection
Retries
No guaranteed periodic bandwidth
Example: USB flash drive data transfer.

Interrupt Transfer
Used for small amounts of scheduled data.

Example: Keyboard and mouse.

Isochronous Transfer
Used for time-sensitive data.

Example:

USB audio
Video streaming
Isochronous transfers prioritize timing over retransmission.

An endpoint is a logical communication channel inside a USB device.

Endpoint 0:

Mandatory
Used for control transfers
Required for enumeration
Other endpoints can support:

Bulk
Interrupt
Isochronous transfers
Endpoint direction is defined from the USB device's perspective:

IN: Device to host
OUT: Host to device

**USB ELECTRICAL CHARACTERISTICS** 
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

USB 2.0 Signal Wires
USB 2.0 uses four basic electrical connections.


.. START:table:1:0:22

.. csv-table::
   :header: "Signal", "Function"

   "D+", "Positive data line"
   "D-", "Negative data line"
   "VBUS", "USB power"
   "GND", "Ground"

.. END:table:1:0:22

USB 3.x adds additional SuperSpeed differential pairs.

**Differential Signaling** 
~~~~~~~~~~~~~~~~~~~~~~~~~~~

USB 2.0 uses differential signaling on D+ and D-.

The receiver detects the differential voltage:

Vdiff = D+ - D-

The signaling states include:

J state
K state
SE0
SE1

The actual interpretation of bits also depends on USB line encoding and protocol rules. J and K should not simply be treated as universal logic 1 and logic 0.


**USB Pull-Up and Pull-Down** 
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

USB 2.0 connection detection uses resistor networks.

Typical USB 2.0 device connection signaling:

Full Speed: 1.5 kΩ pull-up on D+.
Low Speed: 1.5 kΩ pull-up on D-.
High-Speed-capable devices initially attach using Full-Speed signaling and negotiate High-Speed operation during reset/chirp negotiation.


**USB HARDWARE ARCHITECTURE INSIDE i.MX 8M PLUS** 
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

What Exists Inside the SoC?
The NXP i.MX 8M Plus contains USB controller and PHY-related hardware.

The USB subsystem includes:

USB controller
Protocol handling logic
Endpoint management
DMA support
PHY interface
Clock and reset controls
Interrupt handling
The CPU does not manually generate every USB electrical signal.

The hardware controller and PHY handle the low-level USB communication.


.. START:list:1:0:27

.. LIST_META: {"type": "definition", "head": "", "items": ["**Internal Architecture**", "i.MX 8M PLUS SoC", "+---------------------------+", "|                                   |", "|            ARM CPU        |", "|                  |                |     |          AXI BUS            |", "|                  |                |", "|     USB Controller       |", "|                  |                     |", "|     Protocol Engine     |", "|                  |                |", "|     Endpoint Logic      |", "|                 |                |", "|        DMA / FIFO        |", "|                 |                |", "|          USB PHY          |", "|                 |                |", "+------------+------------+ :: | USB Pins | PCB Routing | USB Connector"]}

**Internal Architecture** 

             i.MX 8M PLUS SoC
+---------------------------+
|                                   |
|            ARM CPU        |
|                  |                |     |          AXI BUS            |
|                  |                |    
|     USB Controller       |
|                  |                     |
|     Protocol Engine     |
|                  |                |
|     Endpoint Logic      |
|                 |                |
|        DMA / FIFO        |
|                 |                |
|          USB PHY          |
|                 |                |
+------------+------------+
                  |
            USB Pins
                  |
        PCB Routing
                  |
       USB Connector

.. END:list:1:0:27

**Hardware Responsibilities** 
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

The controller and PHY handle:

Packet transmission and reception
USB protocol timing
CRC generation and checking
Line encoding and decoding
USB reset detection
Endpoint communication
Interrupt generation

**Software Responsibilities** 
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Linux software handles:

Controller initialization
USB role configuration
USB device enumeration
Driver binding
Endpoint configuration
Data buffer management
USB class implementation
Device removal handling
The hardware handles low-level signaling while the Linux software manages device communication and application-level functionality.

**USB HOST MODE IMPLEMENTATION** 
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

 What Is Host Mode?
In host mode, Pollux controls the USB communication.

Examples:

Reading USB flash drives
Connecting keyboards
Connecting USB mice
Connecting supported USB peripherals

**Host Mode Communication Flow** 

       USB Flash Drive
              |
              v
       USB Connector
              |
              v
          USB PHY
              |
              v
       USB Controller
              |
              v
          Linux USB
             Core
              |
              v
        USB Storage Driver
              |
              v
           SCSI Layer
              |
              v
        Linux Block Device
              |
              v
          Filesystem

**Check USB Controller Initialization** 
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Open the Linux terminal.

.. START:code:1:0:34

.. code-block:: python

   
   bash
   dmesg | grep -i usb
   Check the controller initialization messages.
   
   Also run:
   
   bash
   dmesg | grep -i dwc3
   bash
   dmesg | grep -i phy
   Check USB devices:
   
   bash
   lsusb
   Check USB topology:
   
   bash
   lsusb -t
   Check the sysfs USB devices:
   
   bash
   ls /sys/bus/usb/devices/

.. END:code:1:0:34

**Expected Result** 
USB controller initializes successfully.
USB PHY is operational.
USB root hub is registered.
USB device is detected when connected.
USB descriptors are read successfully.
No repeated controller initialization failures.
Note: Exact kernel log messages and controller driver names depend on the BSP release.


 **USB MASS STORAGE IMPLEMENTATION**
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

USB Mass Storage Class (MSC) allows Linux to communicate with storage devices.

Examples:

USB flash drives
External hard drives
USB card readers
Linux generally uses the USB storage or UAS driver, followed by the SCSI and block subsystems.


**Complete Storage Data Flow** 
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

USB Flash Drive
↓
USB Controller
↓
USB Core
↓
USB Storage / UAS Driver
↓
SCSI Layer
↓
Block Device
↓
Filesystem
↓
Linux Application

**Practical USB Storage Test** 
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Connect a USB flash drive to the Pollux host port.

Run:


.. START:code:1:0:39

.. code-block:: python

   bash
   dmesg | tail -n 30
   Check:
   
   bash
   lsusb
   Check block devices:
   
   bash
   lsblk

.. END:code:1:0:39

**Mount USB Drive** 
~~~~~~~~~~~~~~~~~~~~

Create a mount directory:

.. START:code:1:0:42

.. code-block:: python

   bash
   mkdir -p /mnt/usb
   Mount the detected partition:
   
   bash
   mount /dev/sda1 /mnt/usb
   Verify:
   
   bash
   df -h
   List files:
   
   bash
   ls -l /mnt/usb
   11.5 Read and Write Test
   Create a test file:
   
   bash
   dd if=/dev/zero \
   of=/mnt/usb/test.bin \
   bs=1M count=50
   Flush data:
   
   bash
   sync
   Read the file:
   
   bash
   dd if=/mnt/usb/test.bin \
   of=/dev/null bs=1M
   Remove the file:
   
   bash
   rm /mnt/usb/test.bin
   Unmount:
   
   bash
   sync
   umount /mnt/usb

.. END:code:1:0:42

**USB DATA TRANSFER MECHANISMS** 
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

USB Host-to-Device Communication
The host initiates a transfer.


text
        HOST                 DEVICE

          |                     |
          |------ OUT --------->|
          |                     |
          |------ DATA -------->|
          |                     |
          |<------ ACK ---------|
          |                     |
15.2 USB Device-to-Host Communication

text
        HOST                 DEVICE

          |                     |
          |------- IN --------->|
          |                     |
          |<------ DATA --------|
          |                     |
          |------- ACK -------->|
          |                     |
The host controls the bus schedule. A USB device does not independently initiate ordinary USB transfers.


**USB Packet Structure** 
USB communication uses several packet categories.

Token Packet

PID
Address
Endpoint
CRC
Data Packet

PID
Data
CRC
Handshake Packet

ACK
NAK
STALL
Other protocol elements include SOF packets and special packet types.

 **USB HARDWARE-LEVEL DEBUGGING**
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Hardware debugging should be completed before assuming a Linux software problem.

HW01 – USB Connector Wiring Verification
Objective: Verify USB connector wiring.

Tools:

Multimeter
Board schematic
Procedure:

Power OFF the board.
Disconnect all USB cables.
Check VBUS continuity.
Check GND continuity.
Check D+ continuity.
Check D- continuity.
Check for unintended shorts.
Expected result:

All intended nets have continuity.
No unintended shorts are present.
Important: USB data lines may show non-obvious resistance because of protection and termination components. Interpret resistance measurements using the schematic.

HW02 – VBUS Power Verification
Objective: Verify USB supply voltage.

Tools:

Multimeter
USB power meter
Procedure:

Power ON the board.
Measure VBUS at the connector.
Connect a USB device.
Observe voltage under load.
Measure current if required.
Expected result:

Voltage is within the limits applicable to the USB port and operating mode.
No unexpected voltage collapse.
No overcurrent condition.
Do not apply generic USB 2.0 current limits to USB 3.x or USB Type-C power delivery without checking the applicable power specification.

HW03 – Pull-Up and Connection Detection
Objective: Verify USB 2.0 connection-detection circuitry.

Procedure:

Refer to the board schematic.
Identify the pull-up and pull-down implementation.
Check the applicable resistor values.
Verify connection detection using an oscilloscope or suitable USB analyzer.
Expected result:

Connection is advertised correctly.
Correct speed detection occurs.
Note: Pull-ups may be integrated into the controller/PHY. Do not assume that every board has a discrete 1.5 kΩ component.

HW04 – ESD and Short Circuit Verification
Objective: Verify USB data line protection.

Procedure:

Power OFF the board.
Check D+ to GND resistance.
Check D- to GND resistance.
Check D+ to D- resistance.
Inspect the ESD components.
Compare measurements with the schematic.
Expected result:

No unintended short circuits.
ESD devices are correctly populated.
No visible component damage.
HW05 – USB Reset Verification
Objective: Verify USB reset and idle behavior.

Tool:

Oscilloscope
Procedure:

Connect oscilloscope probes to D+ and D-.
Connect a USB peripheral.
Capture the bus reset.
Verify the SE0 interval.
Observe the bus idle state.
Expected result:

Valid reset sequence.
Correct idle signaling.
No unexpected line instability.
HW06 – USB Enumeration Capture
Objective: Verify USB enumeration.

Tool:

USB protocol analyzer
Check:

Bus reset
GET_DESCRIPTOR
SET_ADDRESS
SET_CONFIGURATION
Control transfer responses
Error and retry events
Expected result:

Enumeration completes.
Device receives an address.
Device configuration succeeds.
No unexplained timeout or repeated failures.
HW07 – USB Signal Integrity
Objective: Check electrical signal quality.

Tools:

Suitable oscilloscope
Appropriate probes
USB compliance test equipment where required
Check:

Signal amplitude
Rise and fall time
Overshoot
Undershoot
Jitter
Differential impedance
Eye diagram
Use USB-version-specific compliance limits rather than generic waveform thresholds.

HW08 – USB Speed Verification
Objective: Verify negotiated speed.

Command:


bash
lsusb -t
Possible output speeds include:


text
12M
480M
5000M
These represent Full Speed, High Speed and SuperSpeed respectively.

Expected result:

The connected device operates at the speed supported by the device, port, cable and negotiated connection.

HW09 – USB Shield and Ground Verification
Objective: Verify grounding.

Procedure:

Power OFF the board.
Measure shield-to-ground resistance.
Check connector GND continuity.
Compare results against the intended shield-ground design.
Expected result:

Ground path is correct.
Shield connection follows the board schematic.
No unintended floating or open ground connection.
17. USB LINUX BSP-LEVEL DEBUGGING
This section is based on the PHYTEC Linux BSP approach.

T01 – USB Controller Initialization
Objective:

Verify that the Linux kernel initializes the USB controller.

Commands:


.. START:code:1:0:47

.. code-block:: python

   bash
   dmesg | grep -i usb
   
   bash
   dmesg | grep -i dwc3
   
   bash
   dmesg | grep -i phy
   
   bash
   ls /sys/bus/usb/devices/

.. END:code:1:0:47

Confirm that the USB controller is operating in host mode.

Commands:


.. START:code:1:0:49

.. code-block:: python

   bash
   lsusb
   
   bash
   lsusb -t
   Connect a USB flash drive.
   
   Check:
   
   
   bash
   dmesg | tail -n 30

.. END:code:1:0:49

**USB Read/Write Integrity Test** 
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Verify data transfer.


.. START:code:1:0:51

.. code-block:: python

   bash
   dd if=/dev/zero \
   of=/mnt/usb/test_50M.bin \
   bs=1M count=50
   
   bash
   sync
   
   bash
   dd if=/mnt/usb/test_50M.bin \
   of=/dev/null bs=1M
   
   bash
   rm /mnt/usb/test_50M.bin
   
   bash
   sync
   umount /mnt/usb

.. END:code:1:0:51

Expected result:

Write succeeds.
Read succeeds.
No I/O errors.
No unexpected disconnect.
T06 – USB Hot-Plug Test

USB Hot-Plug Test
Objective:

Verify insertion and removal behavior.

Procedure:

Boot Pollux.
Connect USB flash drive.
Run lsusb.
Run lsblk.
Mount the device.
Unmount the device safely.
Remove the USB device.
Observe kernel messages.
Repeat several times.
Command:

 Important Diagnostic Commands
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

bash

.. START:code:1:0:55

.. code-block:: python

   dmesg | grep -i usb
   lsusb
   lsusb -t
   lsblk
   lsmod | grep -i usb
   find /sys/bus/usb/devices/ -maxdepth 2
   cat /proc/cmdline

.. END:code:1:0:55
