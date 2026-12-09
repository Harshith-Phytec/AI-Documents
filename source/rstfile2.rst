.. START:section:1:0
**A Beginner's Guide to Edge Artificial Intelligence Using PHYTEC Solutions**
=============================================================================

.. END:section:1:0

.. START:main_content:1:0
**Introduction to Edge AI**

| What is Artificial Intelligence (AI)?
| Artificial Intelligence (AI) refers to the ability of computer systems and devices to perform tasks that require intelligent processing of information.
| In embedded systems, AI enables devices to collect data, analyze information and implement decisions based on the results.
| PHYTEC focuses on integrating AI technologies into embedded devices to develop smart applications.

| **Edge AI**
| Edge AI refers to the implementation of Artificial Intelligence directly on an embedded device rather than depending entirely on cloud-based processing.
| In Edge AI systems, devices collect data, evaluate it using AI and conventional algorithms, and implement the results directly on the device.
| This allows smart devices to process information locally and make decisions in real time.
| According to PHYTEC, Edge AI requires electronics that are:
|     • Powerful enough to process data.
|     • Compact in size.
|     • Energy-efficient.
|     • Suitable for integration into embedded devices.

.. END:main_content:1:0

**How Does Edge AI Work?** 
---------------------------

An Edge AI system generally involves the following activities:
    1. Data Collection: The embedded device collects information using connected sensors or cameras.
    2. Data Processing: The collected information is processed by the embedded hardware.
    3. AI Analysis: AI models analyze the input data and identify relevant information.
    4. Decision Making: The system evaluates the results and determines the appropriate response.
    5. Implementation: The device implements the result directly.
This approach allows AI-based processing to take place directly within the embedded system.

**Edge AI and Cloud-Based AI**

| Edge AI performs AI processing directly on the device, whereas cloud-based processing relies on external computing infrastructure.
| PHYTEC highlights local data processing as a way to achieve faster processing and reduce dependence on cloud connectivity.

**Hardware Requirements for Edge AI**
-------------------------------------

| Hardware Requirements
| Edge AI applications require suitable hardware capable of handling data processing and AI workloads.
| PHYTEC develops customized hardware and integrates processors and dedicated AI chips into embedded systems.
| The important hardware components include:

**Processor**
-------------

| The processor acts as the main computing unit of the embedded system.
| PHYTEC offers processor platforms based on different NXP processors, including:
|     • NXP i.MX 8M Plus
|     • NXP i.MX 95
|     • NXP i.MX 93
|     • TI AM68x
| These platforms provide different processing capabilities depending on the application requirements.

**Neural Processing Unit (NPU)**
--------------------------------

| An NPU is a specialized processing unit designed to accelerate neural network operations.
| PHYTEC provides embedded platforms with integrated NPU capabilities and support for additional AI acceleration chips.
| For example, the i.MX 8M Plus platform includes an integrated neural processing unit.

**AI Accelerator**
------------------

| An AI accelerator is additional hardware used to improve AI processing performance.
| PHYTEC supports the integration of the Hailo-8 AI chip into its phyBOARD-Pollux AI kit through an M.2 module.
| The Hailo-8 provides additional AI computing power for embedded applications.

**Camera and Image Signal Processor**
-------------------------------------

| In vision-based Edge AI applications, cameras are used to capture images.
| The Image Signal Processor (ISP) supports image acquisition and processing.
| PHYTEC's phyBOARD-Pollux AI kit uses a phyCAM-M camera and an image signal processor for image acquisition and processing.

.. START:table:1:0:7

.. csv-table:: **Important Hardware Components – Summary**
   :header: "**Component**", "**Purpose**"

   "Processor", "Main computing operations"
   "NPU", "Accelerates neural network processing"
   "AI Accelerator", "Provides additional AI computing performance"
   "Camera", "Captures image data"
   "ISP", "Supports image signal processing"

.. END:table:1:0:7

**PHYTEC Edge AI Platforms**
----------------------------

**PHYTEC and Edge AI**

| PHYTEC develops embedded hardware and integrates AI technologies into its System on Modules (SoMs) and Single Board Computers (SBCs).
| The company supports customers from the initial project idea through hardware development, software integration, prototyping and series production.
| PHYTEC provides AI development kits, software, tools and hardware platforms for embedded AI applications.

**phyBOARD-Pollux AI Kit**
--------------------------

| The phyBOARD-Pollux AI kit is a development platform designed for machine learning applications in embedded systems.
| Key Features
|     • Based on the NXP i.MX 8M Plus Quad processor.
|     • Four Arm Cortex-A53 cores operating at 1.6 GHz.
|     • HDR-capable Image Signal Processor.
|     • Integrated Neural Processing Unit.
|     • NXP eIQ Machine Learning software integrated into the BSP.
|     • Supports PyTorch, TensorFlow Lite and ONNX formats.
|     • Includes a face recognition demonstration application.
| The platform demonstrates how neural networks can be used for object comparison and AI-based processing.

**PHYTEC phyFLEX-i.MX 93 Kit**
------------------------------

| The phyFLEX-i.MX 93 development kit is another platform supporting Edge AI and embedded vision applications.
| Key Features
|     • Based on the NXP i.MX 93 processor.
|     • Dual-core Arm Cortex-A55 operating at up to 1.7 GHz.
|     • Arm Ethos-U65 microNPU for AI acceleration.
|     • Two Gigabit Ethernet interfaces.
|     • Two CAN FD interfaces.
|     • Two USB 2.0 interfaces.
|     • MIPI CSI-2 camera connectivity.
| The integrated microNPU accelerates AI inference directly on the System on Module.

**PHYTEC phyVIP Platform**
--------------------------

| PHYTEC also offers phyVIP, a modular Vision Integration Platform designed for industrial embedded vision and Edge AI applications.
| It supports processor platforms such as:
|     • NXP i.MX 8M Plus
|     • NXP i.MX 95
| The platform offers different AI expansion levels: Core, Edge and Max.
| Optional AI acceleration can be integrated using Hailo-8 or NXP ARA-240.

**Software Support for Edge AI**
--------------------------------

|  **Software Requirements**
| Hardware alone is not sufficient for developing an Edge AI application. Software frameworks, drivers and development tools are also required.
| PHYTEC provides software support through its Board Support Packages (BSPs), machine learning frameworks and development tools.

| **Board Support Package (BSP)**
| PHYTEC provides Linux-based Board Support Packages for its development platforms.
| The BSP provides the software foundation for the hardware and supports the integration of application software.
| For example, the phyBOARD-Pollux AI kit includes a Linux Yocto BSP with NXP eIQ Machine Learning software integrated.

| **NXP eIQ Machine Learning Software**
| The phyBOARD-Pollux AI kit includes NXP eIQ Machine Learning software.
| It supports the use of neural networks in embedded applications.

| **Supported AI Frameworks**
| PHYTEC's phyBOARD-Pollux AI kit supports the following AI frameworks and formats:
| PyTorch: A machine learning framework supported by the AI kit.
| TensorFlow Lite: A framework for deploying machine learning models on embedded devices.
| ONNX: A format supported for using machine learning models.
| These options allow developers to work with neural network models on the PHYTEC platform.

**Demonstration Applications**

| PHYTEC provides demonstration applications to help developers understand AI processing.
| The phyBOARD-Pollux AI kit includes a face recognition demonstration application.
| This demonstration shows how neural networks can extract facial features from captured images and compare them with previously trained faces.
| The example helps demonstrate the use of machine learning and deep learning algorithms in embedded systems.

 **Edge AI Applications and Conclusion**
----------------------------------------

| Applications of Edge AI
| PHYTEC identifies several areas where embedded AI technologies can be used.
| These include:

| **Industrial Automation**
| AI can be integrated into industrial systems to support intelligent processing and automation.

| **Smart Cameras**
| Embedded AI and image processing can be combined to develop smart camera systems.

| **Mobile Robots**
| AI-based processing can support intelligent functions in mobile robotic systems.

| **Traffic Control**
| Embedded AI can be used in intelligent traffic monitoring and control applications

| **Smart Devices**
| AI can be integrated into devices used in industrial and home environments.

**Conclusion** 
---------------

Edge AI enables embedded devices to collect, process and analyze information directly on the device. PHYTEC supports Edge AI development through customized hardware, processor platforms, AI accelerators, software tools and development kits. Platforms such as phyBOARD-Pollux AI kit, phyFLEX-i.MX 93 and phyVIP provide different hardware options for developing embedded AI applications. With support for machine learning frameworks, Linux BSPs and demonstration applications, PHYTEC provides a development environment for integrating AI capabilities into embedded products.
