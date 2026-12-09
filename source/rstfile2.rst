.. START:section:1:0
**Introduction to Embedded Vision**
===================================

.. END:section:1:0

.. START:main_content:1:0
| What is Embedded Vision?
| Embedded Vision refers to the integration of image capturing and image processing capabilities into an embedded device or system.
| It enables embedded devices to capture images using camera sensors and process the captured image data within the device itself.
| Embedded Vision is useful for integrating image processing into products in an efficient, cost-effective manner, especially when the products are designed for high-volume production.

.. END:main_content:1:0

**PHYTEC Embedded Vision Solutions**
------------------------------------

| PHYTEC provides embedded vision solutions that combine camera modules, processor platforms, software drivers and development kits.
| The company integrates digital image processing into a range of microcontroller and processor modules.
| PHYTEC's embedded vision solutions focus on:
|     • Easy integration of camera sensors into embedded systems.
|     • Flexible camera interfaces.
|     • Efficient image data transmission.
|     • Support for different camera modules.
|     • Development kits with software drivers and middleware.
|     • Solutions optimized for industrial and professional applications.

**Main Components of an Embedded Vision System** 
-------------------------------------------------

The PHYTEC embedded vision portfolio includes the following major components:

The PHYTEC embedded vision portfolio includes the following major components

.. START:list:1:0:3

.. LIST_META: {"type": "enumerated", "head": "", "items": ["Camera Modules: Used to capture images and provide image data to the embedded system.", "Vision Integration Platform: Provides a modular platform for developing embedded vision applications.", "Imaging Kits: Development kits containing the required hardware and software components.", "Accessories: Includes lenses, cables, power supplies, laboratory equipment and spare parts.", "These components help developers build and integrate image processing solutions into embedded products."]}

1. Camera Modules: Used to capture images and provide image data to the embedded system.
2. Vision Integration Platform: Provides a modular platform for developing embedded vision applications.
3. Imaging Kits: Development kits containing the required hardware and software components.
4. Accessories: Includes lenses, cables, power supplies, laboratory equipment and spare parts.
5. These components help developers build and integrate image processing solutions into embedded products.

.. END:list:1:0:3

**phyCAM Camera Modules**
-------------------------

**Introduction to phyCAM**

| PHYTEC provides phyCAM camera modules for integrating camera sensors into embedded vision systems.
| The phyCAM concept is designed to simplify camera integration through standardized interfaces.
| One of its important features is compatibility between different camera interfaces. This allows camera modules to be replaced or adapted during the hardware design phase.
| The camera modules also follow standardized dimensions and attachment points.

 **Types of phyCAM Interfaces**
-------------------------------

PHYTEC offers four main camera interface systems:

**phyCAM-M**

|     • Based on the MIPI CSI-2 standard.
|     • Designed for professional and industrial applications.
|     • Supports different compatible camera modules.
|     • Internal cable routing can be up to 15 cm.
|     • Supports different supply voltages, including 3.3 V and 5 V.
|     • Includes additional control lines.
| The phyCAM-M interface provides flexibility in camera selection and hardware design.

**phyCAM-L**

|     • Connects camera modules using a single coaxial cable.
|     • Supports cable lengths of up to 15 metres.
|     • Uses the same cable for data transmission and power supply.
|     • Supports FPD-Link III and V³Link transmission protocols.
|     • Converts the received signal back to MIPI CSI-2 using a deserializer.
|     • Supports additional hardware such as lighting and focus controls.
| This interface provides flexibility when the camera and main processing unit need to be placed apart.

**phyCAM-P**

|     • Uses a parallel data interface.
|     • Transmits data and control signals through a 33-pin FFC cable.
|     • Provides a cost-effective camera integration option.
|     • Supports compatibility between camera types.

**phyCAM-S**

|     • Based on LVDS technology.
|     • Uses an eight-wire cable.
|     • Supports cable lengths of up to 5 metres.
|     • Allows the camera head and main processing unit to be separated.

**Camera Lens Options**

| PHYTEC camera modules are available with different lens mounting options.
| These include:
|     • C-mount lenses.
|     • CS-mount lenses.
|     • M12 lenses.
| The camera can be selected according to the optical requirements of the application.

**Camera Specifications and Vision Integration Platform**
---------------------------------------------------------

| Camera Module Specifications
| PHYTEC provides different camera modules with varying image resolutions, sensor types and frame rates.
| The available camera modules include different resolutions, such as:
|     • 1 Megapixel
|     • 2.3 Megapixels
|     • 5 Megapixels
|     • 8.3 Megapixels
| The camera modules use different image sensors, including:
|     • AR0144
|     • AR0234
|     • AR0521
|     • AR0830
|     • Vita1300

**Important Camera Parameters**
-------------------------------

| The PHYTEC camera product tables provide several technical parameters.
| Image Resolution: Indicates the number of pixels captured by the camera. Higher resolution allows more image detail.
| Image Sensor: Identifies the sensor used in the camera module.
| Shutter Type: Camera modules are available with Global Shutter and Rolling Shutter options.
| Frame Rate: Indicates the number of frames captured per second (fps).
| Optical Format: Specifies the optical format of the image sensor.
| Trigger: Indicates the availability of camera triggering functionality.
| Strobe: Indicates the availability of strobe functionality.
| HDR: Refers to High Dynamic Range support in selected camera modules.

**phyVIP – Vision Integration Platform**
----------------------------------------

| PHYTEC also offers the phyVIP (Vision Integration Platform).
| It is a modular vision platform designed for industrial vision systems.
| The platform aims to reduce Non-Recurring Engineering (NRE) effort during development.
| PHYTEC provides phyVIP solutions based on different processor platforms.

**phyVIP with i.MX 8M Plus**

|     • Based on the NXP i.MX 8M Plus processor.
|     • Includes four Arm Cortex-A53 cores operating at up to 1.8 GHz.
|     • Includes an Arm Cortex-M7 core operating at up to 800 MHz.
|     • Provides scalable AI performance.

| **phyVIP with i.MX 95**
|     • Based on the NXP i.MX 95 processor.
|     • Includes six Arm Cortex-A55 cores operating at up to 2 GHz.
|     • Includes Cortex-M33 and Cortex-M7 cores.
|     • Includes GPU and NPU processing capabilities.
| These platforms provide different processing options for embedded vision applications.

 **Imaging Kits and Software Support**
--------------------------------------

|  Introduction to Imaging Kits
| PHYTEC provides imaging kits for developing embedded systems with digital cameras.
| These kits combine the necessary hardware and software components required to develop image processing applications.
| The imaging kits help developers start their embedded vision development more quickly.

| **Main Features of Imaging Kits**
| The imaging kits provide:
|     • Processor platforms.
|     • Compatible camera modules.
|     • Camera interfaces.
|     • Software drivers.
|     • Middleware libraries.
|     • Development support for image processing applications.
| The camera properties can also be adapted during the hardware design phase because of the standardized phyCAM interfaces.
| Processor computing power can be scaled using different processor platforms.

**Software Drivers and Middleware**
-----------------------------------

| PHYTEC imaging kits include software drivers and middleware libraries to access camera modules from user applications.
| The camera driver can be accessed through V4L2 (Video4Linux2) under Embedded Linux.
| PHYTEC also provides demonstration applications to test camera functionality and display captured images.
| These applications allow developers to:
|     • Display image streams.
|     • Transmit image data.
|     • Capture individual images.
|     • Save image sequences in different formats.

 **Supported Software Tools**
-----------------------------

| The imaging kits include software support such as:
| V4L2: Provides the standard Linux interface for accessing camera devices.
| GStreamer: Used through scripts for working with image data streams.
| OpenCV: An image processing library included as part of the available middleware options.
| HALCON Embedded: An image processing library supported by the imaging kit environment.
| PHYTEC also provides a C-based demonstration program, including its source code, for testing camera functionality.

 **Examples of PHYTEC Imaging Kits**
------------------------------------

| Some of the imaging kits listed on the PHYTEC website include:
|     • phyFLEX-i.MX 95: Features six Cortex-A55 cores, Cortex-M33 and Cortex-M7 cores, and two MIPI CSI-2 inputs.
|     • phyBOARD-Pollux: Based on the i.MX 8M Plus processor, with Linux BSP, integrated NPU and ISP, and a 1 MP camera.
|     • phyBOARD-Polis: Based on the i.MX 8M Mini processor with four ARM Cortex-A53 cores and a phyCAM-M MIPI CSI-2 interface.
|     • phyBOARD-Nash: Based on the i.MX 93 processor, with dual Cortex-A55 cores, integrated NPU and Linux camera driver.
|     • phyBOARD-segin: Based on the i.MX 6UL processor with a phyCAM-P interface.

**Accessories and Conclusion**
------------------------------

| Accessories for Embedded Vision
| In addition to camera modules and development kits, PHYTEC provides accessories required for embedded vision systems.
| These accessories help complete the camera hardware setup.
| The main accessories include:

| **Lenses**
| PHYTEC offers different types of lenses for its camera modules.
| Available options include:
|     • C-mount lenses.
|     • CS-mount lenses.
|     • M12 lenses.
| Special lenses can also be configured as part of OEM projects.

| **Cables and Power Supplies**
| PHYTEC provides suitable connection cables and power supplies for camera modules and development kits.
| These accessories help establish the required hardware connections.

| **Laboratory Equipment**
| PHYTEC provides laboratory equipment and spare parts required for professional image processing systems.

| **Embedded Vision Services**
| PHYTEC also provides embedded vision services to support the integration of image processing into customer products.
| These services focus on integrating professional image processing solutions into embedded devices, with an emphasis on efficient solutions suitable for large production quantities.

| **Summary**
| PHYTEC offers a complete range of embedded vision solutions, including camera modules, vision integration platforms, imaging kits, software drivers and accessories.
| The phyCAM interface family provides different connectivity options such as MIPI CSI-2, coaxial cable-based transmission, parallel interfaces and LVDS.
| The phyVIP platform provides processor-based solutions for embedded vision development.
| The imaging kits further simplify development by providing hardware, camera drivers, demonstration applications and middleware libraries.
| Together, these products and solutions provide developers with the hardware and software components needed to integrate camera-based image processing into embedded systems.
