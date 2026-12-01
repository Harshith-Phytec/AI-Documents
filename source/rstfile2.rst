.. START:section:1:0
**Configure the Bootloader and Use Essential U-Boot Commands**
==============================================================

.. END:section:1:0

.. START:main_content:1:0
Introduction to U-Boot
U-Boot (Das U-Boot) is an open-source bootloader widely used in embedded Linux systems. It is responsible for initializing the hardware platform and preparing the system to load and execute the Linux operating system.
When an embedded board is powered ON, the processor does not directly start Linux. Instead, it executes a sequence of boot stages. U-Boot is one of the important stages in this process.
The primary responsibilities of U-Boot include:
    • Initializing essential hardware components such as RAM, clocks and interfaces.
    • Identifying the boot source, such as eMMC, SD card, NAND or USB.
    • Locating and loading the Linux kernel into RAM.
    • Loading the Device Tree Blob (DTB) required by the Linux kernel.
    • Passing boot parameters to the kernel.
    • Transferring control from the bootloader to the Linux kernel.
Understanding the embedded Linux boot sequence

.. END:main_content:1:0

.. START:image:1:0:0

.. image:: _images/image1.png
   :width: **Understanding the embedded Linux boot sequence**

.. END:image:1:0:0

|

Understanding the embedded Linux boot sequence

**Accessing the U-Boot Console** 
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

The U-Boot console is generally accessed through the UART serial interface available on the embedded board.
A USB-to-UART adapter can be used to connect the board to a computer. A serial terminal application such as PuTTY, Tera Term or minicom allows engineers to view boot messages and execute U-Boot commands.
Steps to access the U-Boot console
Step 1: Identify the UART interface
Refer to the PHYTEC board documentation to identify the UART debug connector, TX, RX and GND pins.
Step 2: Establish the serial connection
Connect the USB-to-UART adapter to the board.
    • Adapter TX should connect to board RX.
    • Adapter RX should connect to board TX.
    • GND should connect to GND.
Verify the UART voltage level and pinout before connecting. Avoid connecting the adapter's VCC pin unless specifically required by the board documentation.
Step 3: Configure the serial terminal
Open a serial terminal application and select the appropriate COM port.
A commonly used serial configuration is:
    • Baud Rate: 115200
    • Data Bits: 8
    • Parity: None
    • Stop Bits: 1
    • Flow Control: None
These are common settings; always confirm the actual configuration from the board documentation.
Step 4: Power ON the board
Once the board is powered ON, boot messages will appear in the serial terminal.
During the boot countdown, press any key if required to interrupt automatic boot.
The U-Boot command prompt generally appears as:
=>
This indicates that the U-Boot console is ready to accept commands.
Initial commands to inspect U-Boot
The following commands are useful when accessing the U-Boot console for the first time.
version
Displays the installed U-Boot version and build information.
=> version
bdinfo
Displays board-specific information, including memory details and architecture information.
=> bdinfo
help
Displays the list of commands supported by the current U-Boot build.
=> help
printenv
Displays the environment variables currently configured in U-Boot.
=> printenv
These commands help engineers understand the bootloader version, board configuration and available functionality.

 **Understanding U-Boot Environment Variables**
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

U-Boot uses environment variables to store configuration information that controls the boot process.
These variables determine how the system boots, which storage device is used, where the kernel is loaded and which parameters are passed to Linux.
The environment may be stored in flash memory, eMMC or another configured storage location. Some platforms use default environment variables compiled into the U-Boot image.
Important U-Boot environment variables
1. bootcmd
The bootcmd variable contains the commands that U-Boot executes automatically to start the Linux operating system.
It may contain instructions to:
    • Select the boot device.
    • Locate the kernel image.
    • Load the Device Tree.
    • Configure boot parameters.
    • Start the Linux kernel.
To inspect the boot command:
=> printenv bootcmd
The output displays the sequence of commands executed during automatic boot.
2. bootargs
The bootargs variable contains the command-line parameters passed from U-Boot to the Linux kernel.
These parameters provide information required during Linux startup.
Common parameters include:
    • console: Specifies the serial console device and baud rate.
    • root: Specifies the location of the root filesystem.
    • rootfstype: Specifies the root filesystem type.
    • rw: Mounts the root filesystem in read-write mode.
Example:
=> printenv bootargs
An illustrative boot argument might look like:
console=ttyS0,115200 root=/dev/mmcblk0p2 rootwait rw
Here, console identifies the serial console, root identifies the root filesystem partition, rootwait instructs the kernel to wait for the root device to become available, and rw requests read-write mounting.
The actual console and root device names depend on the board configuration.
3. bootdelay
The bootdelay variable specifies the number of seconds U-Boot waits before executing the automatic boot command.
For example:
=> printenv bootdelay
To change the boot delay temporarily:
=> setenv bootdelay 5
This sets the boot delay to five seconds in the current environment.
4. fdtfile
The fdtfile variable specifies the Device Tree filename used by certain U-Boot boot scripts.
The Device Tree must correspond to the correct board model and hardware configuration.
To inspect it:
=> printenv fdtfile
5. kernel_addr_r and fdt_addr_r
These variables specify the RAM addresses used by certain boot configurations to load the kernel image and Device Tree.
kernel_addr_r identifies the memory address where the kernel is loaded.
fdt_addr_r identifies the memory address where the Device Tree is loaded.
To inspect these variables:
=> printenv kernel_addr_r
=> printenv fdt_addr_r
The addresses must be compatible with the board's memory map and must not overlap other loaded images.

**Essential U-Boot Commands** 
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

U-Boot provides several commands for inspecting hardware, accessing storage devices, loading files and starting the Linux kernel.
Understanding these commands is important when performing embedded Linux board bring-up and debugging.
Environment-related commands
printenv
Displays the current environment variables.
=> printenv
To display a specific variable:
=> printenv bootcmd
setenv
Creates or modifies an environment variable.
Example:
=> setenv bootdelay 3
This changes the boot delay to three seconds for the current environment session.
saveenv
Saves modified environment variables to persistent storage, if supported by the board configuration.
=> saveenv
Changes made using setenv may not survive a reset unless saved using the appropriate persistent environment mechanism.
reset
Restarts the embedded board.
=> reset
Storage-related commands
mmc list
Displays the available MMC devices.
=> mmc list
mmc dev
Selects an MMC device.
=> mmc dev 0
mmc info
Displays information about the selected MMC device.
=> mmc info
ls
Displays files and directories available on a supported filesystem.
=> ls mmc 0:1 /
Here, mmc 0:1 refers to device 0 and partition 1.
Image-loading commands
load
Loads a file from a supported storage device into RAM.
Example:
=> load mmc 0:1 ${kernel_addr_r} Image
This command loads the kernel image named Image from the first partition of MMC device 0 into the RAM address specified by kernel_addr_r.
iminfo
Displays information about supported U-Boot image formats.
=> iminfo ${loadaddr}
bootm
Loads and executes supported U-Boot image formats, including legacy uImage and FIT images.
=> bootm <address>
booti
Used to start a Linux ARM64 kernel in the raw Image format when supported.
=> booti <kernel_address> - <fdt_address>
bootz
Used to start a Linux zImage when supported.
=> bootz <kernel_address> - <fdt_address>
The command used depends on the kernel image format and U-Boot configuration.
Important: Not all commands are available in every U-Boot build. Use help and help <command> to verify command availability and syntax.

**Loading the Linux Kernel and Device Tree Using U-Boot** 
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

One of the most important responsibilities of U-Boot is loading the Linux kernel and Device Tree into RAM before transferring control to Linux.
The kernel image contains the Linux operating system code, while the Device Tree Blob describes the hardware configuration of the embedded board.
Understanding the kernel image
The Linux kernel is responsible for managing the processor, memory, device drivers, peripherals and operating system functions.
Depending on the platform, the kernel image may be named Image, zImage or uImage.
The image format determines which U-Boot command is required to start the kernel.
Understanding the Device Tree Blob (DTB)
The Device Tree provides hardware information to the Linux kernel.
It describes components such as:
    • Processor and memory configuration.
    • GPIO controllers.
    • UART interfaces.
    • I2C and SPI peripherals.
    • Ethernet controllers.
    • PWM and ADC interfaces.
    • Interrupt connections and clock configurations.
The kernel uses this information to identify and initialize the hardware available on the board.
A DTB that does not match the actual board variant may result in missing peripherals or incorrect hardware configuration.

.. START:image:1:0:6

.. image:: _images/image1.png

.. END:image:1:0:6

|

Example: Loading the kernel and Device Tree from eMMC or SD card
The following commands demonstrate a typical MMC-based boot workflow.
Step 1: Identify the available storage devices
=> mmc list
This displays the MMC devices detected by U-Boot.
Step 2: Select the boot device
=> mmc dev 0
This selects MMC device 0.
Step 3: Check storage information
=> mmc info
Displays information about the selected storage device.
Step 4: Locate the kernel and Device Tree files
=> ls mmc 0:1 /
This lists files available in the first partition.
Step 5: Load the Linux kernel
=> load mmc 0:1 ${kernel_addr_r} Image
This loads the kernel image into the RAM address specified by kernel_addr_r.
Step 6: Load the Device Tree
=> load mmc 0:1 ${fdt_addr_r} <board>.dtb
This loads the Device Tree Blob into the memory address specified by fdt_addr_r.
Replace <board>.dtb with the actual DTB filename for the target board.
Step 7: Verify boot arguments
=> printenv bootargs
This checks the Linux kernel command-line parameters before starting the kernel.
Step 8: Start the Linux kernel
For a typical ARM64 Linux Image:
=> booti ${kernel_addr_r} - ${fdt_addr_r}
This transfers control to the Linux kernel using the loaded kernel image and Device Tree.
These commands are illustrative. The actual storage device, partition, filesystem, filenames, memory addresses and boot command must be verified against the specific PHYTEC board and BSP. Some PHYTEC platforms use boot scripts, FIT images, extlinux configurations or other vendor-specific boot procedures.

**Checking boot settings and troubleshooting** 
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

During board bring-up, engineers may encounter different issues while accessing U-Boot or loading Linux.
Issue 1: U-Boot console is not accessible
Possible areas to investigate include UART TX/RX connections, incorrect baud rate, power supply, boot-mode configuration and early boot-stage failures.
Issue 2: Kernel image cannot be located
Verify the selected storage device, partition number, filesystem, filename and file location.
Issue 3: Kernel loading fails
Check whether the kernel image exists, whether the image format is supported, whether sufficient RAM is available and whether the configured load address is valid.
Issue 4: Linux starts but hardware peripherals are missing
Verify that the correct Device Tree is loaded. Check the board variant, hardware revision and any required Device Tree overlays.
Issue 5: Linux cannot mount the root filesystem
Inspect the root parameter in bootargs. Verify the storage device, partition number, root filesystem type and required kernel drivers.

**Practical U-Boot validation checklist** 
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

During PHYTEC board validation, the following checks can be performed:
    1. Verify that the U-Boot console is accessible through the serial interface.
    2. Check the U-Boot version using the version command.
    3. Inspect board and memory information using bdinfo.
    4. Capture the current environment using printenv.
    5. Verify the automatic boot sequence using printenv bootcmd.
    6. Check the Linux kernel parameters using printenv bootargs.
    7. Confirm that the correct boot device and partition are selected.
    8. Verify that the kernel and Device Tree files are available.
    9. Check the kernel and DTB load addresses.
    10. Confirm that Linux starts successfully and detects the expected hardware.
PHYTEC-specific considerations
PHYTEC boards may use different SoCs, boot media, U-Boot versions, memory configurations and boot procedures.
Therefore, the exact U-Boot commands, environment variables, memory addresses, kernel filenames and Device Tree filenames should always be verified using the documentation for the specific PHYTEC board.

Conclusion
~~~~~~~~~~

U-Boot plays a critical role in the embedded Linux boot process by initializing the platform, identifying the boot source, loading the Linux kernel and Device Tree, and passing the required boot parameters.
Understanding the U-Boot console, environment variables and essential commands helps embedded engineers configure boot settings, validate storage devices, troubleshoot startup failures and perform board bring-up more effectively.

