.. START:section:1:0
**A Beginner-Level Technical Guide Based on PHYTEC Documentation**
==================================================================

.. END:section:1:0

.. START:main_content:1:0
| Introduction
| Bluetooth and Wi-Fi are wireless communication technologies used in embedded systems to exchange information between electronic devices without requiring a direct wired connection.
| PHYTEC provides hardware platforms and software support for wireless communication through its development boards, expansion boards and Board Support Packages (BSPs).
| The PHYTEC documentation describes Bluetooth and Wi-Fi support in platforms such as the phyCORE-i.MX 6, phyBOARD-Mira, phyBOARD-Subra and phyCORE-AM335x.

.. END:main_content:1:0

**Bluetooth Communication**
---------------------------

| Bluetooth enables wireless communication between devices over a short distance. In embedded systems, it can be used to exchange sensor readings and other information between a development board and an external device.
| PHYTEC's IoT Enablement Kit documentation describes Bluetooth communication using the Linux operating system. It covers both:
|     • Regular Bluetooth communication (Bluetooth 2.x–3.x).
|     • Bluetooth Low Energy (BLE), introduced in Bluetooth 4.x.
| The manual also demonstrates accessing environmental sensor values from the phyNODE board using Bluetooth Low Energy.

**Wi-Fi Communication**
-----------------------

| Wi-Fi provides wireless network connectivity to embedded platforms. It allows a board to connect to a wireless network or operate as an Access Point, depending on the supported hardware and software configuration.
| The PHYTEC Yocto i.MX 6 BSP Manual describes Wi-Fi support through the TiWi-BLE Bluetooth and Wi-Fi combo module.
| The BSP supports the module in:
|     • Client mode: The board connects to an existing Wi-Fi network.
|     • Access Point (AP) mode: The board provides a wireless access point.
| The manual also describes support for WEP, WPA and WPA2 encryption.

**Bluetooth and Wi-Fi in Embedded Systems**
-------------------------------------------

| Both technologies provide wireless connectivity, but their implementation depends on the hardware module, interfaces, firmware and Linux software support available on the embedded platform.
| PHYTEC documentation provides examples of these implementations through its BSP manuals and hardware manuals.

**Bluetooth Architecture and Linux Software Support**
-----------------------------------------------------

| **Bluetooth Support in Linux**
| The PHYTEC IoT Enablement Kit manual explains that the Linux operating system provides a Bluetooth software stack.
| This stack supports regular Bluetooth communication as well as Bluetooth Low Energy.
| The Linux Bluetooth stack used in the documented platform is called **BlueZ**.

BlueZ provides the software functionality required for Bluetooth communication between the embedded Linux board and Bluetooth devices.

**BlueZ Bluetooth Stack**
-------------------------

| BlueZ is the Bluetooth protocol stack used in Linux.
| According to the PHYTEC manual, tools such as hcitool can be used along with BlueZ to analyse and maintain connections to Bluetooth devices.
| The PHYTEC IoT Enablement Kit demonstrates the use of these tools with the phyNODE board.

 **Bluetooth Low Energy (BLE)**
-------------------------------

| Bluetooth Low Energy is an extension of Bluetooth technology that supports low-energy wireless communication.
| The PHYTEC IoT Enablement Kit uses BLE to access environmental sensor information.
| The documented demonstration includes sensor data such as:
|     • Temperature
|     • Humidity
|     • Pressure
|     • Magnetic field measurements
|     • Colour sensor values
| The manual explains how these sensor values can be accessed using Linux tools, Python scripts and an Apple iOS application.

**Accessing Bluetooth Sensor Data**
-----------------------------------

The PHYTEC IoT Enablement Kit provides different methods for retrieving sensor values through BLE.
These include:
    1. Linux gatttool: Used to access sensor information through Bluetooth.
    2. Python script: Used to retrieve sensor values automatically.
    3. Apple iOS application: Used to access sensor information through a mobile device.
The manual also explains how GATT data fields are converted into actual environmental sensor values.

 **Bluetooth Software Components**
----------------------------------

.. START:table:1:0:8

.. csv-table::
   :header: "**Component**", "**Purpose**"

   "BlueZ", "Linux Bluetooth protocol stack"
   "hcitool", "Tool used to analyse and maintain Bluetooth connections"
   "gatttool", "Used in the documented example to access BLE sensor information"
   "Python script", "Used to retrieve sensor values automatically"
   "BLE", "Bluetooth Low Energy communication"

.. END:table:1:0:8

**Wi-Fi Architecture and BSP Support**
--------------------------------------

| Wi-Fi Support in PHYTEC BSP
| A Board Support Package provides the software components required to operate the hardware on an embedded development platform.
| The PHYTEC Yocto i.MX 6 BSP Manual describes support for a TiWi-BLE Bluetooth and Wi-Fi combo module.
| This module provides both wireless technologies through a single hardware solution.
| The BSP supports the module in client and Access Point modes.

**Supported Wi-Fi Module**
--------------------------

| The PHYTEC i.MX 6 BSP documentation identifies the TiWi-BLE module as its supported Bluetooth and Wi-Fi combination module.
| The documented software support includes:
|     • Wi-Fi client mode.
|     • Wi-Fi Access Point mode.
|     • WEP encryption.
|     • WPA encryption.
|     • WPA2 encryption.
|     • Firmware support through the Linux firmware repository.

**Wi-Fi Expansion Boards**
--------------------------

The PHYTEC BSP supports two expansion boards for the TiWi-BLE Bluetooth and Wi-Fi combo module.

.. START:table:1:0:12

.. csv-table::
   :header: "Expansion board", "Supported PHYTEC platform"

   "PEB-B-001", "phyBOARD-Subra i.MX 6"
   "PEB-WLBT-01", "phyBOARD-Mira i.MX 6"

.. END:table:1:0:12

These expansion boards provide the required hardware connection for wireless communication.

 **Device Tree Configuration**
------------------------------

| The PHYTEC BSP manual describes enabling Wi-Fi expansion boards through device tree configuration.
| For the phyBOARD-Subra, the manual specifies Wi-Fi-specific device tree files.
| The documented files include:
|     • zImage-imx6dl-phytec-phyboard-subra-wifi.dtb
|     • zImage-imx6q-phytec-phyboard-subra-wifi.dtb
| The appropriate device tree file is selected according to the processor configuration.
| For the phyBOARD-Mira, the manual describes enabling the expansion board through the bootloader environment configuration.

**Hardware Integration of Bluetooth and Wi-Fi**
-----------------------------------------------

| Wi-Fi and Bluetooth Hardware Interface
| Wireless communication requires the appropriate hardware module and connections to the processor or carrier board.
| The PHYTEC phyCORE-AM335x R2 Hardware Manual describes a dedicated Wi-Fi/Bluetooth connector identified as X27.
| A compatible Wi-Fi/Bluetooth module, such as the PHYTEC PCM-958, can be connected to this header.

**Interfaces Used by the Wireless Module**
------------------------------------------

The X27 connector provides three different interface groups to connect the wireless module.

.. START:table:1:0:17

.. csv-table::
   :header: "Interface", "Function"

   "Audio", "Carries audio-related signals"
   "UART", "Provides serial communication signals"
   "SD/MMC", "Provides data communication signals"

.. END:table:1:0:17

The connector also provides power supply, ground and module detection signals.

 **Important Hardware Signals**
-------------------------------

The hardware manual identifies the following signals on the Wi-Fi/Bluetooth connector:

.. START:table:1:0:20

.. csv-table::
   :header: "Signal", "Description"

   "WIFI_TX", "UART1 serial transmit data"
   "WIFI_RX", "UART1 serial receive data"
   "X_UART1_RTS", "UART1 request-to-send signal"
   "X_UART1_CTS", "UART1 clear-to-send signal"
   "WIFI_DETECT", "Wireless module detection signal"
   "VCC_3V3", "3.3 V supply voltage"
   "VDIG1_1P8V", "1.8 V supply voltage"
   "GND", "Ground connection"

.. END:table:1:0:20

These signals allow the wireless module to interface with the embedded platform.

**Jumper Configuration**
------------------------

| The phyCORE-AM335x hardware manual explains that jumper settings are required to enable the Wi-Fi interface.
| The documented configuration includes:
|     • Populating resistor R1952 with a 0-ohm resistor.
|     • Configuring jumpers JP3 and JP4 to enable the required interface.
|     • Configuring jumpers JP7 and JP8 to connect UART1 signals to the Wi-Fi/Bluetooth connector.
| The manual also identifies LED D10 as the indicator for the active Wi-Fi/Bluetooth connector.

**Hardware Limitations**
------------------------

| The PHYTEC hardware manual specifies certain restrictions for the phyCORE-AM335x R2 platform:
|     • Wi-Fi/Bluetooth cannot be used simultaneously with Ethernet ETH1.
|     • The Wi-Fi/Bluetooth connector shares UART1 signals with the CAN interface.
|     • When a Wi-Fi module is installed, the CAN transceiver is automatically disabled through the module detection signal.
| These hardware considerations must be taken into account when configuring the platform.

**Configuration Overview and Conclusion**
-----------------------------------------

Wi-Fi Expansion Board Configuration
The PHYTEC Yocto i.MX 6 BSP Manual describes the steps required to enable Wi-Fi expansion boards.
For the phyBOARD-Subra, the documented procedure includes:
    1. Select the appropriate Wi-Fi device tree file.
    2. Copy the device tree file to the TFTP server directory.
    3. Update the kernel and root filesystem as described in the BSP manual.
    4. Erase the existing device tree partition.
    5. Copy the Wi-Fi-specific device tree file to the partition.
    6. Boot the board from NAND Flash.
For the phyBOARD-Mira, the documented procedure involves editing the bootloader environment configuration and enabling the relevant expansion-board configuration entry.
Note: These are platform-specific instructions from the older i.MX 6 BSP. They should not be directly applied to other PHYTEC boards or newer BSP releases.

**Bluetooth Communication Workflow**
------------------------------------

The PHYTEC IoT Enablement Kit demonstrates Bluetooth communication using the following general workflow:
    1. Start the Linux system on the phyNODE platform.
    2. Use the Linux Bluetooth software stack, BlueZ.
    3. Use the available Bluetooth tools to access the BLE device.
    4. Establish communication with the sensor device.
    5. Retrieve the available sensor information.
    6. Convert the received GATT data into meaningful sensor values.
The manual also demonstrates retrieving sensor data automatically through a Python script.

 **Conclusion**
---------------

| Bluetooth and Wi-Fi are important wireless communication technologies supported by PHYTEC hardware and software platforms.
| The PHYTEC IoT Enablement Kit demonstrates Bluetooth Low Energy communication using the Linux BlueZ stack to access environmental sensor data.
| The Yocto i.MX 6 BSP Manual explains Wi-Fi and Bluetooth combo module support, firmware requirements and expansion board configuration.
| The phyCORE-AM335x Hardware Manual provides additional information about the physical connector, interface signals and jumper configuration required for wireless module integration.
| Together, these documents provide an overview of wireless communication support at both the hardware and software levels in PHYTEC embedded platforms.
