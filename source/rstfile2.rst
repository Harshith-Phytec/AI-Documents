.. START:section:1:0
**Introduction to ADC**
=======================

.. END:section:1:0

.. START:main_content:1:0
ADC stands for Analog-to-Digital Converter. It is a hardware component that converts a continuous analog voltage into a digital value that a processor can understand.
Microcontrollers and processors work with digital data, but many real-world signals are analog.
Examples include:
    • Temperature sensor output
    • Light sensor output
    • Battery voltage
    • Pressure sensor output
    • Potentiometer voltage
    • Analog output from industrial sensors
An ADC allows the processor to measure these signals and use the results in software.

.. END:main_content:1:0

.. START:image:1:0:0

.. image:: _images/image1.png

.. END:image:1:0:0

|

**How does analog-to-digital conversion work** 
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

An ADC generally performs three operations:
    1. Sampling: Measures the analog signal at specific time intervals.
    2. Quantization: Maps the measured voltage to the nearest available digital level.
    3. Encoding: Represents that level as a binary number.
For example, suppose an ADC has an input range of 0–3.3 V and a 12-bit resolution. It can represent the input using digital values from 0 to 4095.

.. START:table:1:0:2

.. csv-table::
   :header: "Analog input", "Approximate 12-bit ADC reading"

   "0 V", "0"
   "0.825 V", "1024"
   "1.65 V", "2048"
   "2.475 V", "3071"
   "3.3 V", "4095"

.. END:table:1:0:2

These are illustrative values. Actual readings depend on the ADC's reference voltage, input circuitry, calibration and conversion characteristics.

**ADC block diagram**
~~~~~~~~~~~~~~~~~~~~~

.. START:image:1:0:5

.. image:: _images/image1.png
   :width: Example: A temperature sensor produces an analog voltage. The ADC converts that voltage into a digital number. Linux software reads the number and calculates the corresponding voltage or temperature.

.. END:image:1:0:5

|

**ADC Resolution, Reference Voltage and Input Range** 
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

ADC resolution determines how many discrete digital values can represent the input voltage.
It is expressed in bits.
The number of possible digital levels is:
\[ \text{Number of levels}=2^N \]
Where \(N\) is the ADC resolution in bits.

.. START:table:1:0:8

.. csv-table::
   :header: "ADC resolution", "Number of levels", "Digital output range"

   "8-bit", "256", "0-255"
   "10-bit", "1,024", "0-1,023"
   "12-bit", "4,096", "0-4,095"
   "16-bit", "65,536", "0-65,535"

.. END:table:1:0:8

A higher resolution provides more digital steps across the same input range. However, it does not automatically guarantee higher measurement accuracy.

**What is reference voltage?** 
The reference voltage (Vref) is the voltage used by the ADC as its conversion reference.
For a typical unipolar ADC, the input range is from 0 V to Vref.
For example:
    • Vref = 3.3 V
    • Resolution = 12 bits
    • Digital range = 0 to 4095
The ADC maps the input voltage across this range.
Important: Do not assume that the board's 3.3 V supply is also the ADC reference voltage. Check the SoC datasheet, board schematic and BSP documentation.

The input voltage range is the permitted voltage range at the ADC input pin.
For example, an ADC may support an input range of 0–1.8 V, while another may support 0–3.3 V.
Applying a voltage above the permitted input range can produce incorrect readings or damage the SoC.
Before connecting a sensor:
    • Check the ADC input limits in the SoC datasheet.
    • Check whether the carrier board includes a voltage divider or signal-conditioning circuit.
    • Verify the sensor's output voltage.
    • Confirm whether the ADC input is single-ended or differential.

What is sampling rate?
Sampling rate indicates how many times per second the ADC measures an analog signal.
It is usually expressed in samples per second (SPS).
Sampling rate
1 SPS - One sample per second - 10 SPS
Ten samples per second
1 kSPS - 1,000 samples per second
100 kSPS - 100,000 samples per second
A low sampling rate may be sufficient for slowly changing signals, such as temperature. Faster-changing signals require a higher sampling rate.
Remember: The maximum ADC sampling rate is hardware-dependent. The rate achievable through Linux may also be affected by the ADC driver, buffering, trigger support and system load.

**ADC Hardware Connections on PHYTEC Boards** 
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

How ADC channels are routed
An ADC channel is a physical analog input connected to the ADC controller inside the processor or to an external ADC chip.
A typical signal path is:

.. START:list:1:0:13

.. LIST_META: {"type": "auto", "head": "", "items": ["An analog sensor generates a voltage.", "The voltage is connected to an ADC input pin.", "The pin is routed through the PHYTEC SoM and carrier-board circuitry.", "The processor's ADC controller converts the voltage into a digital value.", "The Linux ADC driver exposes the channel to userspace."]}

1.        An analog sensor generates a voltage.
2.        The voltage is connected to an ADC input pin.
3.        The pin is routed through the PHYTEC SoM and carrier-board circuitry.
4.        The processor's ADC controller converts the voltage into a digital value.
5.        The Linux ADC driver exposes the channel to userspace.

.. END:list:1:0:13

How to identify ADC pins on a PHYTEC board
Before connecting a sensor, identify the correct ADC input using:
    • PHYTEC SoM hardware manual
    • Carrier-board schematic
    • Connector pinout
    • Processor datasheet
    • PHYTEC BSP documentation
Check the following details:
Item
What to verify
ADC channel
Which ADC input is available?
Connector pin
Which physical connector pin carries the signal?
Voltage limit
What is the maximum permitted input voltage?
Reference voltage
What reference voltage does the ADC use?
Ground
Which ground connection should be used?
Pin multiplexing
Is the pin configured for ADC operation?
External circuitry
Is there a voltage divider or filter?
PHYTEC examples – these are board-specific, not universal pin mappings:
    • On the phyCORE-AM64xx, the module documentation describes an 8-channel, 12-bit ADC with its reference connected to 1.8 V. The module exposes ADC inputs through its connector. 
device.report

On the phyBOARD-Nash with phyCORE-i.MX 93, PHYTEC documents ADC_IN0 and ADC_IN2 on pins 47 and 49 of the X16 expansion connector. 

**Important hardware precautions** 
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~


    • Never apply 3.3 V to an ADC input unless the specific input is rated for it.
    • Use the correct analog ground reference.
    • Check whether the input is already connected to another circuit.
    • Avoid leaving an analog input floating.
    • Use a suitable voltage divider or signal-conditioning circuit when required.
    • Check the schematic before connecting external hardware.
Example: If an ADC input supports only 0–1.8 V, a sensor producing 0–3.3 V must not be connected directly. A properly designed voltage divider or signal-conditioning circuit may be required.

 **How ADC Channels Are Exposed to Linux**
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

 Linux Industrial I/O (IIO) subsystem
Linux commonly uses the Industrial I/O (IIO) subsystem to support ADC devices.
The ADC hardware is controlled by a kernel driver. The driver registers the ADC with the IIO subsystem, which exposes information and measurements to userspace.
The usual sysfs location is:
/sys/bus/iio/devices/
ADC devices generally appear as:
iio:device0
iio:device1
iio:device2
The device number is assigned dynamically. Do not assume that iio:device0 is always the ADC.

 Step 1: Check whether the IIO interface exists

.. START:code:1:0:17

.. code-block:: python

   //Run:
   ls /sys/bus/iio/devices/
   //Example output:
   //iio:device0
   //iio:device1
   //If the directory does not exist, the kernel may not have IIO support enabled, or the relevant driver may not be available or loaded.

.. END:code:1:0:17

Identify the ADC device
Run:
for f in /sys/bus/iio/devices/iio:device*/name
do
    echo "$f: $(cat "$f")"
done
Example output:
/sys/bus/iio/devices/iio:device0/name: <device-name>
The actual name depends on the ADC controller and its driver.

Step 3: Identify available ADC channels
List the attributes:
ls /sys/bus/iio/devices/iio:device0/
Look for files similar to:
in_voltage0_raw
in_voltage1_raw
in_voltage0_scale
in_voltage1_scale
Their general meanings are:

Identifies the ADC device
in_voltage0_raw - Raw reading from voltage channel 0
in_voltage1_raw - 
Raw reading from voltage channel 1
in_voltage0_scale - 
Scale factor for channel 0, if provided
in_voltage0_offset - 
Offset for channel 0, if provided
sampling_frequency
Sampling-frequency control, if supported

The available attributes vary by driver. Not every ADC provides every attribute. 

.. START:list:1:0:20

.. LIST_META: {"type": "definition", "head": "", "items": ["Device Tree configuration", "On many embedded Linux boards, Device Tree describes the hardware configuration to the kernel.", "For ADC operation, the relevant configuration may include: :: • Enabling the ADC controller node. • Configuring pin multiplexing, where required. • Defining ADC channels or channel properties. • Specifying reference-voltage supplies. • Ensuring the correct ADC driver is enabled in the kernel.", "A Device Tree node may contain an enable property such as:", "&adc_controller { :: status = \"okay\";", "};", "Illustrative example only", "This is not a universal PHYTEC Device Tree configuration. The actual controller label, compatible string, pinctrl settings and channel definitions must come from the exact SoC and PHYTEC BSP.", "After changing Device Tree or kernel configuration, rebuild and deploy the appropriate BSP components, then reboot and check whether the ADC appears under /sys/bus/iio/devices/.", "Page 5 – Reading ADC Raw Values in Linux", "5.1 Read the raw ADC value", "Once the ADC is detected and its channel is available, read the raw value using cat.", "Example:", "cat /sys/bus/iio/devices/iio:device0/in_voltage0_raw", "Possible output:", "2048", "This is the digital value returned by the ADC. It is not necessarily a voltage in volts or millivolts.", "The actual meaning depends on the ADC resolution, input configuration and driver.", "5.2 Read the ADC value repeatedly", "To observe how the reading changes when the input voltage changes:", "while true", "do :: cat /sys/bus/iio/devices/iio:device0/in_voltage0_raw sleep 1", "done", "This reads the channel once per second.", "You can stop the loop using Ctrl + C.", "5.3 Test using a known voltage", "For a basic hardware test: :: 1. Check the permitted ADC input voltage. 2. Connect the signal source to the selected ADC input. 3. Connect the signal source ground to the board's appropriate ground. 4. Apply a known voltage within the permitted range. 5. Read the raw ADC value. 6. Change the input voltage and observe whether the raw value changes.", "Example test conditions:", "Test", "Applied voltage", "Expected behaviour", "1", "0 V", "Reading near minimum", "2", "0.45 V", "Low reading", "3", "0.90 V", "Mid-range reading", "4", "1.35 V", "Higher reading", "5", "1.80 V", "Reading near maximum", "These test voltages are illustrative for an ADC with a 0–1.8 V input range. Use only voltages permitted by your actual board."]}

Device Tree configuration
On many embedded Linux boards, Device Tree describes the hardware configuration to the kernel.
For ADC operation, the relevant configuration may include:
    • Enabling the ADC controller node.
    • Configuring pin multiplexing, where required.
    • Defining ADC channels or channel properties.
    • Specifying reference-voltage supplies.
    • Ensuring the correct ADC driver is enabled in the kernel.
A Device Tree node may contain an enable property such as:
&adc_controller {
    status = "okay";
};
Illustrative example only
This is not a universal PHYTEC Device Tree configuration. The actual controller label, compatible string, pinctrl settings and channel definitions must come from the exact SoC and PHYTEC BSP.
After changing Device Tree or kernel configuration, rebuild and deploy the appropriate BSP components, then reboot and check whether the ADC appears under /sys/bus/iio/devices/.
Page 5 – Reading ADC Raw Values in Linux
5.1 Read the raw ADC value
Once the ADC is detected and its channel is available, read the raw value using cat.
Example:
cat /sys/bus/iio/devices/iio:device0/in_voltage0_raw
Possible output:
2048
This is the digital value returned by the ADC. It is not necessarily a voltage in volts or millivolts.
The actual meaning depends on the ADC resolution, input configuration and driver.
5.2 Read the ADC value repeatedly
To observe how the reading changes when the input voltage changes:
while true
do
    cat /sys/bus/iio/devices/iio:device0/in_voltage0_raw
    sleep 1
done
This reads the channel once per second.
You can stop the loop using Ctrl + C.
5.3 Test using a known voltage
For a basic hardware test:
    1. Check the permitted ADC input voltage.
    2. Connect the signal source to the selected ADC input.
    3. Connect the signal source ground to the board's appropriate ground.
    4. Apply a known voltage within the permitted range.
    5. Read the raw ADC value.
    6. Change the input voltage and observe whether the raw value changes.
Example test conditions:
Test
Applied voltage
Expected behaviour
1
0 V
Reading near minimum
2
0.45 V
Low reading
3
0.90 V
Mid-range reading
4
1.35 V
Higher reading
5
1.80 V
Reading near maximum
These test voltages are illustrative for an ADC with a 0–1.8 V input range. Use only voltages permitted by your actual board.

.. END:list:1:0:20

**Converting ADC Raw Values into Voltage** 
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Basic voltage conversion formula
For a typical unipolar ADC with a zero offset:
\[ V_{in}=\frac{\text{Raw ADC Value}}{2^N-1}\times V_{ref} \]
Where:
    • \(V_{in}\) = measured input voltage
    • Raw ADC Value = digital value read from Linux
    • \(N\) = ADC resolution in bits
    • \(V_{ref}\) = ADC reference voltage

Practical calculation example
Assume:
    • ADC resolution = 12 bits
    • Reference voltage = 1.8 V
    • Raw ADC value = 2048

Step 1: Calculate the maximum digital value.
\[ 2^{12}-1=4095 \]
Step 2: Apply the conversion formula.
\[ V_{in}=\frac{2048}{4095}\times1.8 \]
\[ V_{in}\approx0.9002V \]
Calculated voltage: approximately 0.90 V
This is an idealised calculation. The exact transfer function, endpoint behaviour, offset and calibration must be checked in the ADC datasheet.

 Using the Linux IIO scale attribute
When the ADC driver exposes a scale attribute, Linux provides a conversion factor for the raw reading.
Check the scale:
cat /sys/bus/iio/devices/iio:device0/in_voltage0_scale
Check the offset, if available:
cat /sys/bus/iio/devices/iio:device0/in_voltage0_offset
For a common IIO representation, the conversion is:
\[ V_{mV}=(Raw+Offset)\times Scale \]
Here, Scale is typically expressed in millivolts per raw count. Follow the specific driver's documented units and conversion rules.
Example:
Suppose:
    • Raw value = 2048
    • Offset = 0
    • Scale = 0.43956 mV
Then:
\[ V_{mV}=(2048+0)\times0.43956 \]
\[ V_{mV}\approx900.2mV \]
Therefore:
\[ V\approx0.9002V \]
If the driver does not expose a scale attribute, use the ADC datasheet and hardware reference-voltage information to determine the correct conversion.
6.4 Difference between raw value and voltage
Raw ADC value
Converted voltage
0
0 V
1024
Approximately 0.45 V
2048
Approximately 0.90 V
3071
Approximately 1.35 V
4095
Approximately 1.80 V
Illustrative 12-bit ADC with a 0–1.8 V range.

Simple shell example
The following example uses the basic 12-bit conversion formula. Replace the sysfs path and reference voltage with the values for your board.
RAW=$(cat /sys/bus/iio/devices/iio:device0/in_voltage0_raw)

awk -v raw="$RAW" 'BEGIN {
    voltage = (raw / 4095) * 1.8
    printf "Raw ADC: %d\nVoltage: %.3f V\n", raw, voltage
}'
This example assumes a 12-bit unipolar ADC with a 1.8 V reference and zero offset. It is not suitable without modification for ADCs with different resolutions, reference voltages, offsets or transfer functions.

**Hardware and software testing checklist** 
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

**Hardware checks** 

.. START:list:1:0:24

.. LIST_META: {"type": "bullet", "head": "", "items": ["ADC channel identified from the schematic.", "Correct connector pin selected.", "Input voltage is within the permitted range.", "Analog ground is connected correctly.", "Sensor output voltage verified using a multimeter.", "No conflicting peripheral connection or pin multiplexing."]}

- ADC channel identified from the schematic.
-  Correct connector pin selected.
- Input voltage is within the permitted range.
-  Analog ground is connected correctly.
- Sensor output voltage verified using a multimeter.
- No conflicting peripheral connection or pin multiplexing.

.. END:list:1:0:24

**Software checks** 
~~~~~~~~~~~~~~~~~~~~

ADC driver is enabled and loaded.
Device Tree configuration is correct.
ADC device appears in the IIO directory.
Correct channel is identified.
Raw ADC values can be read.
Voltage conversion is verified.
Readings are stable and repeatable.

**Conclusion** 
~~~~~~~~~~~~~~~

ADC allows an embedded Linux processor to measure real-world analog signals such as temperature, light, pressure and battery voltage.
When testing ADC on a PHYTEC board, it is important to understand both the hardware connections and Linux software configuration. The ADC input pin, reference voltage, resolution and Device Tree configuration must all be verified before reading values.
Using the Linux IIO interface, raw ADC readings can be accessed from userspace and converted into meaningful voltage measurements. Comparing these measurements against a known input voltage helps verify that the ADC hardware and software are functioning correctly.
References
    1. PHYTEC BSP documentation – phyCORE-i.MX 93 ADC.
    2. PHYTEC phyCORE-AM64xx hardware manual.
    3. Linux Kernel documentation – IIO ADC interface.
    4. Linux Kernel IIO sysfs attributes.
