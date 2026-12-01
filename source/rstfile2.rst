.. START:section:1:0
**Introduction to GPIO**
========================

.. END:section:1:0

.. START:main_content:1:0
GPIO stands for General Purpose Input/Output.
GPIO pins are configurable digital pins available on a microcontroller, processor or embedded development board. They allow the processor to interact with external hardware.
A GPIO pin can generally be configured in two modes:
    • Input mode: The processor reads the logic state of an external signal.
    • Output mode: The processor controls the logic state of an external signal.
GPIO is one of the most basic and commonly used interfaces in embedded systems.

.. END:main_content:1:0

**Where are GPIOs used?** 
~~~~~~~~~~~~~~~~~~~~~~~~~~

1. LED Control
    • GPIO Function: Output
    • Example: Turns an LED ON or OFF by setting the GPIO pin HIGH or LOW.
2. Push-Button Detection
    • GPIO Function: Input
    • Example: Detects when a push button is pressed or released.
3. Relay Control
    • GPIO Function: Output
    • Example: Controls a relay driver to switch external devices ON or OFF.
4. Sensor Status
    • GPIO Function: Input
    • Example: Reads the digital output of a sensor to determine its status.
5. Reset Control
    • GPIO Function: Output
    • Example: Controls the reset signal of an external device.
6. Interrupt Detection
    • GPIO Function: Input
    • Example: Detects external events through GPIO interrupt signals.
7. Chip Enable
    • GPIO Function: Output
    • Example: Enables or disables a peripheral device using a GPIO signal.

**GPIO input and output** 
~~~~~~~~~~~~~~~~~~~~~~~~~~

A. GPIO as an input
When a GPIO is configured as an input, the processor reads the electrical level present at the pin.
Example: A push button is connected to a GPIO pin.
    • Button not pressed: GPIO reads HIGH.
    • Button pressed: GPIO reads LOW.
This example assumes a pull-up resistor and a button connected to ground.
B. GPIO as an output
When a GPIO is configured as an output, the processor controls the logic level.
Example: An LED is connected through a suitable current-limiting resistor and driver arrangement.
    • GPIO output HIGH: LED may turn ON.
    • GPIO output LOW: LED may turn OFF.
The actual ON/OFF behaviour depends on the circuit and whether the signal is active-high or active-low.

**Basic GPIO operation** 
~~~~~~~~~~~~~~~~~~~~~~~~~

.. START:image:1:0:3

.. image:: _images/image1.png

.. END:image:1:0:3

|

Digital logic levels
A digital GPIO pin normally recognises two logic states:

.. START:table:1:0:5

.. csv-table::
   :header: "Logic state", "Binary value", "Meaning"

   "HIGH", "1", "Logic high voltage"
   "LOW", "0", "Logic low voltage"

.. END:table:1:0:5

.. START:list:1:0:6

.. LIST_META: {"type": "definition", "head": "", "items": ["Typical logic levels may be 1.8 V, 3.3 V or 5 V, depending on the processor and board design.", "For example, a 3.3 V GPIO system may use: :: • Approximately 0 V for LOW. • Approximately 3.3 V for HIGH.", "These are illustrative values. The valid input thresholds and output voltage levels must be checked in the processor datasheet.", "Important: A GPIO pin is not automatically 5 V tolerant. Applying an incorrect voltage may damage the processor.", "Figure 1. GPIO input/output operation, logic levels and pull-up/pull-down concepts.", "Logic Levels, Pull-up and Pull-down Resistors", "2. Understanding GPIO logic levels", "A GPIO pin recognises electrical voltage levels as digital HIGH or LOW.", "The voltage required to identify a HIGH or LOW signal depends on the processor's electrical specifications.", "Common GPIO voltage domains include: :: • 1.8 V • 3.3 V • 5 V (only where supported by the hardware)", "For example, a processor operating with 3.3 V GPIO may recognise a voltage close to 3.3 V as HIGH and a voltage close to 0 V as LOW.", "1. VIH (Input HIGH Voltage)", "Minimum input voltage recognised as a logic HIGH.", "2. VIL (Input LOW Voltage)", "Maximum input voltage recognised as a logic LOW.", "3. VOH (Output HIGH Voltage)", "Minimum output voltage guaranteed as a logic HIGH.", "4. VOL (Output LOW Voltage)", "Maximum output voltage guaranteed as a logic LOW.", "5. VDD / VIO (I/O Supply Voltage)", "Supply voltage for the relevant I/O domain.", "Important: Do not assume that every voltage between 0 V and 3.3 V has a guaranteed logic interpretation. The input thresholds and output specifications must be checked in the processor datasheet."]}

Typical logic levels may be 1.8 V, 3.3 V or 5 V, depending on the processor and board design.
For example, a 3.3 V GPIO system may use:
    • Approximately 0 V for LOW.
    • Approximately 3.3 V for HIGH.
These are illustrative values. The valid input thresholds and output voltage levels must be checked in the processor datasheet.
Important: A GPIO pin is not automatically 5 V tolerant. Applying an incorrect voltage may damage the processor.
Figure 1. GPIO input/output operation, logic levels and pull-up/pull-down concepts.
Logic Levels, Pull-up and Pull-down Resistors
2. Understanding GPIO logic levels
A GPIO pin recognises electrical voltage levels as digital HIGH or LOW.
The voltage required to identify a HIGH or LOW signal depends on the processor's electrical specifications.
Common GPIO voltage domains include:
    • 1.8 V
    • 3.3 V
    • 5 V (only where supported by the hardware)
For example, a processor operating with 3.3 V GPIO may recognise a voltage close to 3.3 V as HIGH and a voltage close to 0 V as LOW.
1. VIH (Input HIGH Voltage)
Minimum input voltage recognised as a logic HIGH.
2. VIL (Input LOW Voltage)
Maximum input voltage recognised as a logic LOW.
3. VOH (Output HIGH Voltage)
Minimum output voltage guaranteed as a logic HIGH.
4. VOL (Output LOW Voltage)
Maximum output voltage guaranteed as a logic LOW.
5. VDD / VIO (I/O Supply Voltage)
Supply voltage for the relevant I/O domain.

Important: Do not assume that every voltage between 0 V and 3.3 V has a guaranteed logic interpretation. The input thresholds and output specifications must be checked in the processor datasheet.

.. END:list:1:0:6

**PULL-UP & PULL-DOWN RESISTOR** 
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

What is a pull-up resistor?
A pull-up resistor connects a GPIO signal to the supply voltage through a resistor.
Its purpose is to maintain a stable HIGH state when no external device is actively pulling the signal LOW.
Without a pull-up resistor, an input pin may remain floating and randomly change between HIGH and LOW.
Example: Push button with pull-up
    • Button released: GPIO reads HIGH.
    • Button pressed: GPIO is connected to GND and reads LOW.

What is a pull-down resistor?
A pull-down resistor connects the GPIO signal to GND through a resistor.
It maintains a stable LOW state when no external device is driving the input HIGH.
Example: Push button with pull-down
    • Button released: GPIO reads LOW.
    • Button pressed: GPIO connects to the supply voltage and reads HIGH.

Active-high and active-low signals
Not all signals become active when the GPIO is HIGH.
Two common signal conventions are:
Active-high
A signal is considered active when it is HIGH.
Example:
    • GPIO HIGH → LED ON.
    • GPIO LOW → LED OFF.
Active-low
A signal is considered active when it is LOW.
Example:
    • GPIO LOW → Reset is asserted.
    • GPIO HIGH → Reset is deasserted.
Active-low signals are often identified using names such as:
    • RESET_N
    • ENABLE_N
    • INT_N
    • POWER_DOWN_N
The _N suffix commonly indicates active-low behaviour, although the exact naming convention should be confirmed from the hardware documentation.
GPIO voltage
Active-high signal
Active-low signal
HIGH
Active
Inactive
LOW
Inactive
Active
Testing point: Always understand whether a signal is active-high or active-low before writing software. Otherwise, the software may appear to work in reverse.

**GPIO Pin Identification and Routing on PHYTEC Boards** 
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Understanding PHYTEC board architecture
PHYTEC development kits commonly consist of two major hardware parts:
    1. System on Module (SoM): Contains the processor, memory and other essential components.
    2. Carrier Board: Provides connectors, power circuits, expansion interfaces and access to processor signals.
GPIO signals may originate from the processor on the SoM and be routed through the SoM connector to the carrier board.
Some GPIO signals may also be connected to onboard LEDs, buttons, reset circuits or external peripherals.

How GPIO signals are routed
Figure 4. General GPIO signal routing from the processor to the carrier-board connector.
A typical GPIO signal path is:
Processor GPIO → SoM connector → Carrier-board routing → Expansion connector / external hardware
However, not every processor GPIO is exposed on a carrier-board connector. Some pins are reserved for internal hardware functions.

**How to identify a GPIO pin on a PHYTEC board** 
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Before testing any GPIO, identify the correct physical pin and its corresponding processor signal.
Use the following documents:

.. START:table:1:0:12

.. csv-table::
   :header: "Document", "Information required"

   "PHYTEC Hardware Manual", "Connector pinout, board layout and electrical details"
   "PHYTEC Board Schematic", "Signal routing and connected components"
   "SoM Datasheet", "Processor pin details and I/O voltage information"
   "BSP Documentation", "Linux GPIO configuration and software examples"
   "Processor Datasheet", "GPIO bank, pinmux and electrical specifications"

.. END:table:1:0:12

Understanding GPIO naming
GPIO signals may be identified using names such as:
    • GPIO0_23
    • GPIO1_50
    • GPIO3_07
    • MAIN_GPIO0_07
The exact naming format depends on the processor family.
For example, on some processors, GPIO1_50 identifies GPIO line 50 of GPIO controller/bank 1. On other processors, the naming and numbering conventions differ.
Do not assume the GPIO name is the Linux GPIO chip number or line offset. These are separate identifiers.

Understanding GPIO chips in Linux
Linux represents GPIO controllers as GPIO chips.
They appear as device nodes such as:
/dev/gpiochip0
/dev/gpiochip1
/dev/gpiochip2
Each GPIO chip exposes a number of GPIO lines.
The chip number and line offset depend on the processor, kernel, Device Tree and other GPIO expanders available on the board.
For example, the PHYTEC phyCORE-AM64x documentation shows multiple GPIO chips, including processor GPIO controllers. PHYTEC also documents GPIO access using libgpiod tools. 

.. START:list:1:0:15

.. LIST_META: {"type": "definition", "head": "", "items": ["GPIO pin identification workflow :: 1. Identify the PHYTEC SoM and carrier-board model. 2. Open the correct carrier-board schematic. 3. Locate the expansion connector or user I/O pin. 4. Trace the connector pin to the processor GPIO signal. 5. Check whether the pin is already used by another peripheral. 6. Check the signal voltage and electrical characteristics. 7. Identify the corresponding Device Tree pinmux configuration. 8. Identify the corresponding Linux GPIO chip and line offset.", "Important: Never select a GPIO solely by guessing its number from another PHYTEC board's documentation. Pin mapping is board-specific."]}

GPIO pin identification workflow
    1. Identify the PHYTEC SoM and carrier-board model.
    2. Open the correct carrier-board schematic.
    3. Locate the expansion connector or user I/O pin.
    4. Trace the connector pin to the processor GPIO signal.
    5. Check whether the pin is already used by another peripheral.
    6. Check the signal voltage and electrical characteristics.
    7. Identify the corresponding Device Tree pinmux configuration.
    8. Identify the corresponding Linux GPIO chip and line offset.
Important: Never select a GPIO solely by guessing its number from another PHYTEC board's documentation. Pin mapping is board-specific.

.. END:list:1:0:15

**GPIO Configuration in the PHYTEC BSP** 
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

What is a BSP?
BSP stands for Board Support Package.
It contains the software components needed to support the hardware platform, including:
    • Linux kernel.
    • Device Tree files.
    • Peripheral drivers.
    • Bootloader configuration.
    • Hardware interface configuration.
    • Libraries and userspace utilities.
GPIO configuration in a PHYTEC BSP involves making sure the processor pin is correctly configured and available to Linux.

.. START:list:1:0:18

.. LIST_META: {"type": "definition", "head": "", "items": ["What is pin multiplexing?", "Modern processors have pins that can perform multiple functions.", "For example, a processor pin may support: :: • GPIO. • UART. • SPI. • I²C. • PWM. • Other peripheral functions.", "This selection is called pin multiplexing (pinmux).", "If a pin is configured for UART, it cannot normally be used as a GPIO at the same time.", "To use it as GPIO, the pinmux must be configured for the appropriate GPIO function.", "PHYTEC's AM64x documentation explains that many signals on the phyCORE connector can be used as GPIO through multiplexing. It also notes that GPIO use requires the correct mux configuration.", "Device Tree configuration", "In Embedded Linux, the Device Tree describes the hardware configuration to the kernel.", "GPIO pinmux configuration is commonly defined in the SoC pin controller section of the Device Tree.", "A simplified example:", "&pinctrl { :: my_gpio_pins: my-gpio-pins { pinctrl-single,pins = < /* Example pin configuration */ >; };", "};", "A GPIO controller or peripheral may then refer to the relevant pin configuration.", "For example:", "my_device { :: compatible = \"vendor,my-device\"; pinctrl-names = \"default\"; pinctrl-0 = <&my_gpio_pins>;", "reset-gpios = <&gpio1 23 GPIO_ACTIVE_LOW>;", "};", "Explanation:", "1. compatible", "Identifies the hardware device and helps the Linux kernel match it with the appropriate driver.", "2. pinctrl-names", "Defines the names of the pin configuration states used by the device.", "3. pinctrl-0", "References the default pin configuration for the device.", "4. reset-gpios", "Specifies the GPIO pin used to control the device reset signal.", "5. &gpio1", "Refers to the GPIO controller that manages the specified GPIO pin.", "6. 23", "Specifies the GPIO line offset within the GPIO controller.", "7. GPIO_ACTIVE_LOW", "Indicates that the GPIO signal is active when driven LOW.", "This is an illustrative example, not a ready-to-use PHYTEC Device Tree. Actual pinmux syntax, GPIO controller labels and flags depend on the SoC and kernel."]}

What is pin multiplexing?
Modern processors have pins that can perform multiple functions.
For example, a processor pin may support:
    • GPIO.
    • UART.
    • SPI.
    • I²C.
    • PWM.
    • Other peripheral functions.
This selection is called pin multiplexing (pinmux).
If a pin is configured for UART, it cannot normally be used as a GPIO at the same time.
To use it as GPIO, the pinmux must be configured for the appropriate GPIO function.
PHYTEC's AM64x documentation explains that many signals on the phyCORE connector can be used as GPIO through multiplexing. It also notes that GPIO use requires the correct mux configuration. 

Device Tree configuration
In Embedded Linux, the Device Tree describes the hardware configuration to the kernel.
GPIO pinmux configuration is commonly defined in the SoC pin controller section of the Device Tree.
A simplified example:
&pinctrl {
    my_gpio_pins: my-gpio-pins {
        pinctrl-single,pins = <
            /* Example pin configuration */
        >;
    };
};
A GPIO controller or peripheral may then refer to the relevant pin configuration.
For example:
my_device {
    compatible = "vendor,my-device";
    pinctrl-names = "default";
    pinctrl-0 = <&my_gpio_pins>;

    reset-gpios = <&gpio1 23 GPIO_ACTIVE_LOW>;
};
Explanation:
1. compatible
Identifies the hardware device and helps the Linux kernel match it with the appropriate driver.
2. pinctrl-names
Defines the names of the pin configuration states used by the device.
3. pinctrl-0
References the default pin configuration for the device.
4. reset-gpios
Specifies the GPIO pin used to control the device reset signal.
5. &gpio1
Refers to the GPIO controller that manages the specified GPIO pin.
6. 23
Specifies the GPIO line offset within the GPIO controller.
7. GPIO_ACTIVE_LOW
Indicates that the GPIO signal is active when driven LOW.

This is an illustrative example, not a ready-to-use PHYTEC Device Tree. Actual pinmux syntax, GPIO controller labels and flags depend on the SoC and kernel.

.. END:list:1:0:18

What happens if pinmux is incorrect?
If a processor pin is configured for another function instead of GPIO, the Linux GPIO command may not produce the expected result.
For example:
    • The pin may continue to behave as a UART TX pin.
    • The GPIO output may not appear at the physical connector.
    • The input state may not change as expected.
    • Another peripheral may claim the pin.
Therefore, GPIO testing must include both Device Tree/pinmux verification and physical pin verification.

PHYTEC GPIO software support
PHYTEC BSP documentation commonly demonstrates GPIO access using the libgpiod library.
The libgpiod tools allow Linux userspace applications to:
    • Detect GPIO chips.
    • Display GPIO line information.
    • Configure GPIO direction.
    • Read GPIO inputs.
    • Set GPIO outputs.
    • Monitor GPIO events.
PHYTEC recommends using libgpiod rather than the older GPIO sysfs interface, which is deprecated. 

**GPIO Input and Output Testing in Linux** 
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Understanding GPIO in Linux
In Embedded Linux, GPIO pins can be controlled from userspace using the GPIO character-device interface.
The libgpiod package provides command-line tools to interact with GPIO chips and lines.
The following commands are useful when testing GPIO on a PHYTEC board.
5.1 Check available GPIO chips
Command:
gpiodetect
This command lists the GPIO controllers registered in Linux.
Example output:
gpiochip0 [4201000.gpio] (23 lines)
gpiochip1 [600000.gpio] (87 lines)
gpiochip2 [601000.gpio] (88 lines)
Explanation:

 Display GPIO line information
Command:
gpioinfo -c gpiochip2
This displays detailed information about the GPIO lines belonging to the selected chip.
Information may include:
    • GPIO line offset.
    • GPIO line name.
    • Direction (input/output).
    • Consumer name.
    • Active state.
    • Configuration flags.
Example:
line  36: "GPIO_36" unused input active-high
line  37: "GPIO_37" unused output active-high
The exact format depends on the libgpiod version.
Why is this command useful?
It helps identify whether a GPIO line is available or already being used by a kernel driver or another application.
5.4 Configure a GPIO as an input
A GPIO input is used to read the logic state of an external signal.
For example, connect a push button to a GPIO line using an appropriate pull-up or pull-down arrangement.
Command:
gpioget -c gpiochip2 36
Example output:
1
Meaning:
    • 1 indicates HIGH.
    • 0 indicates LOW.
The actual result depends on the input voltage and active configuration.

Important note about GPIO command versions
PHYTEC BSPs may contain different versions of libgpiod. Command syntax can vary between versions.
Before executing the commands, check:
gpiodetect --version
and:
gpioset --help
If the commands are unavailable, check whether the gpiod package or the relevant utilities are included in the BSP image.

**Practical GPIO Testing on a PHYTEC Board** 
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Hardware setup for GPIO output testing
A simple output test can be performed by connecting a GPIO pin to an LED circuit.

Required components:
    • PHYTEC development board.
    • LED.
    • Current-limiting resistor.
    • Jumper wires.
    • Multimeter (optional).
Procedure:
    1. Identify an available GPIO pin using the PHYTEC schematic.
    2. Verify its output voltage and current capability.
    3. Connect the LED and suitable current-limiting resistor according to the board's electrical design.
    4. Configure the GPIO as output.
    5. Set the GPIO HIGH.
    6. Observe whether the LED turns ON.
    7. Set the GPIO LOW.
    8. Observe whether the LED turns OFF.
    9. Measure the GPIO voltage to confirm the output state.
Expected result: The GPIO should generate the requested logic level, and the LED should respond according to the circuit's polarity.
Do not connect an LED directly to a GPIO without a current-limiting arrangement. If the GPIO cannot supply the required current, use a suitable transistor or driver circuit.


**Hardware setup for GPIO input testing** 
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Required components:
    • PHYTEC development board.
    • Push button.
    • Pull-up or pull-down resistor, if needed.
    • Jumper wires.
    • Multimeter (optional).
Procedure:
    1. Identify an available GPIO input pin.
    2. Check the input voltage compatibility.
    3. Connect the push button using a pull-up or pull-down circuit.
    4. Configure the GPIO as input.
    5. Run gpioget to read the current value.
    6. Press the button and read the value again.
    7. Release the button and observe the value.
    8. Repeat the test several times.
Expected result: The GPIO should reliably detect both button states without floating or unexpected transitions.

Testing an onboard LED
Some PHYTEC carrier boards provide user-controllable LEDs.
Linux may expose these LEDs through the LED subsystem under:
ls /sys/class/leds/
You may find entries such as:
green:status
green:heartbeat
The LED brightness interface can be used to control supported LEDs.
For example:
echo 1 > /sys/class/leds/green:status/brightness
To switch it OFF:
echo 0 > /sys/class/leds/green:status/brightness
The actual LED names depend on the board and BSP.
Important: An onboard LED managed by the Linux LED subsystem should generally be controlled through that subsystem rather than requesting its underlying GPIO directly.

**GPIO Troubleshooting and Final Validation Checklist** 
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

GPIO testing workflow
The following sequence can be followed when validating GPIO on a new PHYTEC board.
    1. Identify the hardware
Confirm the PHYTEC SoM and carrier-board model.
    2. Check the schematic
Identify the connector pin, processor GPIO signal and electrical voltage.
    3. Verify pin multiplexing
Confirm that the processor pin is configured for GPIO rather than another peripheral.
    4. Check Linux GPIO chips
Run gpiodetect and identify the available GPIO controllers.
    5. Identify the GPIO line
Use gpioinfo to check the line offset, direction and whether it is already in use.
    6. Perform output testing
Configure an available GPIO as output and verify HIGH/LOW voltage.
    7. Perform input testing
Connect a suitable external input and verify HIGH/LOW readings.
    8. Validate signal behaviour
Check active-high/active-low behaviour and confirm the physical signal using a multimeter or oscilloscope.
    9. Perform stability testing
Repeat input and output operations and check for unexpected transitions or failures.

**Conclusion** 
~~~~~~~~~~~~~~~

GPIO is one of the fundamental hardware interfaces used in embedded systems. It allows an embedded processor to read external signals and control connected hardware through configurable digital input and output pins.
Successful GPIO testing requires both hardware and software validation.
Hardware validation involves identifying the correct connector pins, checking voltage compatibility, configuring pull-up or pull-down resistors and verifying the physical signal.
Software validation involves checking GPIO controllers, configuring pin multiplexing, identifying GPIO lines and using Linux libgpiod utilities to read inputs and control outputs.
For PHYTEC boards, the exact GPIO mapping and configuration depend on the processor, SoM, carrier board and BSP version. Therefore, the hardware schematic, hardware manual and BSP documentation should always be used together during GPIO testing.

