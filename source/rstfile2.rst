.. START:section:1:0
**Introduction to CAN Protocol**
================================

.. END:section:1:0

.. START:main_content:1:0
CAN stands for Controller Area Network. It is a serial communication protocol designed to allow multiple electronic control units (ECUs) or embedded devices to communicate with each other without requiring a dedicated communication connection between every pair of devices.
CAN is widely used in:
    • Automotive systems.
    • Industrial automation.
    • Medical equipment.
    • Robotics.
    • Embedded control systems.
    • Battery management systems (BMS).
    • Motor controllers.
For example, in a vehicle, the engine control unit, ABS controller, dashboard and transmission controller can exchange information through a common CAN network.

.. END:main_content:1:0

How CAN communication works
~~~~~~~~~~~~~~~~~~~~~~~~~~~

CAN uses a message-based broadcast communication mechanism.
A device transmits a message onto the shared CAN bus. All other nodes receive the message, but each node decides whether the message is relevant based on its CAN identifier.
Unlike I²C, CAN does not use a separate address for each receiving device in the same way. The CAN identifier identifies the message and also determines its priority during bus arbitration.

**Important CAN characteristics** 
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~


    • Multi-node communication.
    • Message-based communication.
    • Two-wire differential signalling in high-speed CAN.
    • Priority-based bus arbitration.
    • Error detection and fault confinement.
    • Robust communication in electrically noisy environments.
    • Supports Classical CAN and CAN FD.
 CAN vs I²C
1. Communication
    • I²C: Serial, synchronous communication.
    • CAN: Serial, synchronous communication.
2. Physical Signals
    • I²C: Uses SDA (Serial Data Line) and SCL (Serial Clock Line).
    • CAN: Uses CAN_H and CAN_L differential signal lines.
3. Communication Model
    • I²C: Uses a controller and addressed target devices.
    • CAN: Uses message-based communication with broadcast messages.
4. Device Selection
    • I²C: Devices are selected using their unique addresses.
    • CAN: Messages are identified using message identifiers (IDs).
5. Clock
    • I²C: Clock is supplied by the controller through the SCL line.
    • CAN: Uses bit timing configured in CAN controllers. No separate clock line is required.
6. Acknowledgement
    • I²C: Uses ACK/NACK responses after address and data transfers.
    • CAN: Uses an ACK field in the message frame to confirm successful reception.
7. Typical Applications
    • I²C: Sensors, EEPROMs and RTCs.
    • CAN: Automotive systems and industrial control.
8. Wiring
    • I²C: Short-distance, board-level communication bus.
    • CAN: Differential bus commonly used for communication across modules and longer distances.
Basic CAN network architecture
A CAN node generally consists of three main parts:
    1. Microcontroller / Processor: Runs the application software.
    2. CAN Controller: Handles CAN frame generation, arbitration, bit timing and error detection.
    3. CAN Transceiver: Converts the controller's logic-level TX/RX signals into differential CAN_H and CAN_L bus signals.
Multiple nodes connect to the same CAN bus.
Important: A CAN controller and CAN transceiver are not the same component. The controller handles the CAN protocol, while the transceiver handles the electrical interface to the physical bus.
CAN Hardware and Physical Layer
CAN bus connections
High-speed CAN commonly uses two communication wires:
    • CAN_H: CAN High.
    • CAN_L: CAN Low.

These two wires carry differential signals. The receiver detects the voltage difference between CAN_H and CAN_L rather than depending only on the voltage of one wire.
A twisted-pair cable is commonly used to reduce the effect of external electromagnetic interference.

CAN node connection
~~~~~~~~~~~~~~~~~~~

CAN node connection

1. TXD (Transmit Data)
CAN controller transmit signal to the CAN transceiver.
2. RXD (Receive Data)
Transceiver receive signal to the CAN controller.
3. CAN_H (CAN High)
Differential high signal line used for CAN bus communication.
4. CAN_L (CAN Low)
Differential low signal line used for CAN bus communication.
5. GND (Ground)
Provides a common electrical reference, as required by the system design.
6. VCC (Supply Voltage)
Provides the required supply voltage to the CAN transceiver.
CAN termination resistors
CAN bus termination is essential for reliable communication, especially at higher bit rates.
A typical high-speed CAN network uses:
    • One 120 Ω termination resistor at one physical end of the bus.
    • One 120 Ω termination resistor at the other physical end.
The two resistors are connected across CAN_H and CAN_L.
Why is termination required?
    • Reduces signal reflections.
    • Improves signal integrity.
    • Helps prevent communication errors.
    • Supports reliable communication over the bus cable.
Practical hardware check:
With the network powered OFF, measure the resistance between CAN_H and CAN_L.
For a correctly terminated bus with two 120 Ω terminators in parallel:
\[ R_{total}=\frac{120\times120}{120+120}=60\ \Omega \]
Expected typical measurement: approximately 60 Ω
This check assumes both terminators are connected and there are no other significant parallel paths. A different reading does not automatically mean the board is faulty; first check the network topology and termination design.
 CAN dominant and recessive states
CAN uses two logical bus states:
    • Dominant: Logical 0.
    • Recessive: Logical 1.
These are typical illustrative values, not universal guaranteed voltage limits. Actual values depend on the transceiver and the applicable physical-layer specification.

**Why differential signalling** 
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Differential signalling improves noise immunity.
If external noise affects both CAN_H and CAN_L similarly, the receiver can reject much of that common-mode noise because it detects the voltage difference between the two lines.
This makes CAN suitable for electrically noisy environments such as vehicles and industrial equipment.
CAN Frame Structure and Arbitration
 Understanding a CAN frame
CAN communication takes place through frames. A frame contains an identifier, control information, data and error-checking information.
The most commonly encountered Classical CAN data frame contains up to 8 data bytes.
There are two common identifier formats:
    • Standard CAN: 11-bit identifier.
    • Extended CAN: 29-bit identifier.
The identifier is not simply the physical address of a device. It identifies the message and establishes its priority.
 Classical CAN data frame.

.. START:table:1:0:5

.. csv-table::
   :header: "Frame field", "Description"

   "SOF (Start of Frame)", "Indicates the beginning of a frame"
   "Identifier", "Identifies the message and determines priority"
   "RTR", "Remote Transmission Request bit in Classical CAN"
   "Control field", "Contains control information"
   "DLC", "Data Length Code; indicates the number of data bytes"
   "Data field", "Contains the actual message data"
   "CRC", "Cyclic Redundancy Check for error detection"
   "ACK", "Acknowledgement field"
   "EOF", "End of Frame"

.. END:table:1:0:5

Data length
CAN type
Maximum payload
Classical CAN
8 bytes
CAN FD
64 bytes
For example, a temperature sensor message may contain:
Byte
Example data
Meaning
Byte 0
0x19
Temperature information
Byte 1
0x02
Additional measurement information
Byte 2
0x00
Status
Byte 3–7
0x00
Reserved or unused
The meaning of each byte is defined by the application's CAN message specification or database, such as a DBC file. CAN itself does not define that 0x19 means a particular temperature.
 CAN arbitration
One of the important features of CAN is non-destructive bitwise arbitration.
What happens if two nodes try to transmit at the same time?
CAN uses dominant and recessive bits to decide which message gets priority.
    • Dominant bit = 0.
    • Recessive bit = 1.
    • The lower numerical identifier generally has higher priority when comparing identifiers in the same frame format.
For example:
Node
CAN ID
Priority
Node A
0x100
Higher
Node B
0x200
Lower
If both start transmitting simultaneously, Node A wins arbitration because its identifier has higher priority.
Node B detects that the bus state does not match the bit it attempted to transmit, stops transmitting and retries later.
Important: Arbitration does not corrupt the winning message. The losing node can retry after the bus becomes available.

Types of CAN frames
~~~~~~~~~~~~~~~~~~~

Data Frame - Carries application data
Remote Frame - Requests a data frame with a specified identifier in Classical CAN
Error Frame - Signals an error detected on the bus
Overload Frame - Provides additional delay between frames


.. START:list:1:0:9

.. LIST_META: {"type": "bullet", "head": "", "items": ["CAN FD does not support the Classical CAN remote frame format.", "CAN Bit Rate, Frame Rate and CAN FD", "What is CAN bit rate?", "The bit rate is the number of bits transmitted over the CAN bus in one second.", "It is generally expressed in bits per second (bps) or kilobits per second (kbps).", "Common Classical CAN bit rates include:", "Bit rate", "Meaning", "125 kbps", "125,000 bits per second", "250 kbps", "250,000 bits per second", "- -500 kbps - 500,000 bits per second", "1 Mbps - 1,000,000 bits per second", "The selected bit rate must be supported by all nodes on the network and must be suitable for the bus length, cable characteristics, transceivers and timing configuration."]}

CAN FD does not support the Classical CAN remote frame format.
CAN Bit Rate, Frame Rate and CAN FD
 What is CAN bit rate?
The bit rate is the number of bits transmitted over the CAN bus in one second.
It is generally expressed in bits per second (bps) or kilobits per second (kbps).
Common Classical CAN bit rates include:
Bit rate
Meaning
125 kbps
125,000 bits per second
250 kbps
250,000 bits per second
- -500 kbps - 500,000 bits per second
1 Mbps - 1,000,000 bits per second
The selected bit rate must be supported by all nodes on the network and must be suitable for the bus length, cable characteristics, transceivers and timing configuration.

.. END:list:1:0:9

frame rate?
The frame rate is the number of complete CAN frames transmitted per second.
It is expressed in frames per second (frames/s or fps).
For example:
If a CAN network transmits 1,000 complete frames in one second, its frame rate is 1,000 frames/s.
Unlike bit rate, frame rate is not normally configured directly on the CAN controller. It depends on how much time is required to transmit each complete frame and how frequently the application sends messages.

**How to calculate frame rate** 
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

The basic relationship is:
\[ \text{Frame Rate}= \frac{\text{CAN Bit Rate (bits/s)}}{\text{Average Bits per Frame}} \]
For an illustrative calculation, assume a Classical CAN standard frame with 8 data bytes requires approximately 130 transmitted bits, including an allowance for bit stuffing and inter-frame spacing.
Example: 500 kbps CAN bus
Given:
    • CAN bit rate = 500,000 bits/s
    • Approximate bits per frame = 130
\[ \text{Frame Rate}=\frac{500000}{130} \]
\[ \boxed{\text{Frame Rate}\approx3846\text{ frames/s}} \]
This is an approximate theoretical transmission capacity under the stated assumption, not a guaranteed application frame rate.
Example frame rate comparison
Using the same illustrative assumption of 130 bits per 8-byte frame:
CAN bit rate
Approximate maximum frame rate
125 kbps
962 frames/s
250 kbps
1,923 frames/s
500 kbps
3,846 frames/s
1 Mbps
7,692 frames/s
Illustrative estimates only. Actual frame lengths vary with identifier format, payload size, bit stuffing, frame type and inter-frame spacing. Real application throughput is also affected by arbitration, errors and bus load.
 What affects CAN frame rate?
    1. Bit rate: A higher bit rate allows more bits to be transmitted per second.
    2. Payload size: Larger data fields require more transmission time.
    3. Identifier format: An extended 29-bit identifier requires more bits than a standard 11-bit identifier.
    4. Bit stuffing: Additional bits may be inserted to maintain synchronisation.
    5. Bus load: Multiple nodes share the same bus bandwidth.
    6. Arbitration: Lower-priority messages may need to wait.
    7. Error frames and retransmissions: Errors consume additional bus time.
 Practical example: Message transmission interval
Suppose a controller sends a temperature message every 10 ms.
\[ \text{Frame Rate}=\frac{1000}{10} \]
\[ \boxed{100\text{ frames/s}} \]
If the same message is sent every 100 ms:
\[ \boxed{10\text{ frames/s}} \]
This illustrates an important distinction: the CAN bus may be configured for 500 kbps, while a particular application message is transmitted only 100 times per second.
CAN FD – Flexible Data-rate CAN
CAN FD is an improved version of Classical CAN designed to support larger payloads and higher data throughput.
Feature
Classical CAN
CAN FD
Maximum payload
8 bytes
64 bytes
Identifier
11-bit or 29-bit
11-bit or 29-bit
Bit rate
Up to 1 Mbps
Higher data-phase rates, depending on implementation
Bit-rate switching
No
Yes, optional
Application
Smaller control messages
Larger and higher-throughput messages
CAN FD can use two bit rates within one frame:
    • Arbitration phase: Uses the nominal bit rate.
    • Data phase: Can use a faster bit rate when bit-rate switching is enabled.
    • End of frame / acknowledgement phase: Returns to the nominal bit rate.
For example, a CAN FD network may use:
    • Nominal bit rate: 500 kbps.
    • Data bit rate: 2 Mbps.
This does not mean the entire frame operates at 2 Mbps. The faster rate applies to the relevant data-phase portion of the frame.
Important: All participating nodes must support compatible CAN FD operation and bit timing. Classical CAN-only nodes cannot correctly participate in CAN FD data frames.

**CAN Hardware Testing and Signal Validation** 
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Hardware testing procedure
Before testing CAN software, verify that the physical bus is correctly connected.
Step 1: Identify the CAN hardware
From the board schematic and datasheet, identify:
    • CAN controller.
    • CAN transceiver.
    • CAN_H and CAN_L pins.
    • Transceiver supply voltage.
    • Termination resistor locations.
    • Connector pin numbers.
Step 2: Check physical connections
Signal
Expected connection
CAN_H
Connected to CAN_H of the other node
CAN_L
Connected to CAN_L of the other node
GND
Common reference as required by design
Power
Correct transceiver and board supply
Step 3: Check termination
With power OFF, measure the resistance across CAN_H and CAN_L.
For two 120 Ω termination resistors connected in parallel, the expected resistance is approximately 60 Ω.
Step 4: Check transceiver power
Verify that the transceiver receives the correct supply voltage and that its standby or enable pin is configured correctly.
Step 5: Verify signal activity
Use an oscilloscope or CAN analyser to check CAN_H and CAN_L during transmission.
Page 6 – CAN Software Testing in Embedded Linux
6. Understanding CAN in Embedded Linux
Linux supports CAN communication through a framework called SocketCAN.
SocketCAN integrates CAN interfaces into the Linux networking subsystem. As a result, CAN interfaces behave like network interfaces and can be controlled using standard Linux networking commands.
Examples of CAN interfaces:
    • can0
    • can1
    • can2
The interface names depend on the board and BSP configuration.

**Software communication path** 
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Application → SocketCAN → CAN controller driver → CAN controller → CAN transceiver → CAN bus
The CAN controller handles frame transmission and reception. The transceiver converts the controller's TX/RX logic signals into differential CAN bus signals.

**CAN Functional Testing, Troubleshooting and Checklist** 
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Functional CAN testing
A basic CAN functional test verifies that one node can transmit a message and another node can receive it correctly.
Example: Two-node CAN communication
Figure 5. Two-node CAN communication test setup.
Test procedure:
    1. Connect two CAN nodes through CAN_H and CAN_L.
    2. Ensure that both nodes share the required common reference.
    3. Verify termination at the two physical ends of the bus.
    4. Configure both nodes for the same nominal bit rate.
    5. Bring both CAN interfaces UP.
    6. Run candump can0 on the receiving node.
    7. Run cansend can0 123#1122334455667788 on the transmitting node.
    8. Verify the received CAN ID.
    9. Verify the data length.
    10. Compare all received bytes with the transmitted bytes.
    11. Repeat the test with different message identifiers and payloads.
    12. Check the CAN error counters and communication stability.
Expected result: The receiving node should receive the correct CAN identifier, data length and payload without unexpected communication errors.

CAN frame rate testing
Frame rate testing is useful when validating periodic communication and bus performance.
For example, suppose an application is expected to transmit a CAN message every 10 ms.
Expected frame rate:
\[ \frac{1000}{10}=100\text{ frames/s} \]
To validate this:
    1. Configure the CAN interface.
    2. Start receiving messages using candump.
    3. Record the timestamps of received messages.
    4. Calculate the interval between consecutive frames.
    5. Compare the measured interval with the expected 10 ms.
    6. Repeat the test under different bus-load conditions.
The average frame rate can be calculated as:
\[ \text{Frame Rate}= \frac{\text{Total Frames Received}}{\text{Measurement Time in Seconds}} \]
For example, if 1,000 frames are received over 10 seconds:
\[ \text{Frame Rate}=\frac{1000}{10}=100\text{ frames/s} \]
Important: candump can help observe traffic, but timestamps and measurement accuracy depend on the tool, kernel, timestamp source and system load. For precise timing validation, use hardware timestamps or a CAN analyser when available.
7.2 CAN bus load
Bus load indicates how much of the available bus transmission capacity is being used.
For example:
    • 20% bus load means approximately 20% of the available bus time is occupied by CAN traffic.
    • 80% bus load means the bus is heavily occupied.
    • Higher bus load can increase the waiting time for lower-priority messages.
A useful Linux command is:
canbusload can0
The exact options and output depend on the installed version of can-utils.
Difference between frame rate and bus load:
Parameter
Meaning
Frame rate
Number of CAN frames transmitted per second
Bus load
Percentage of available bus capacity being used
Bit rate
Number of bits transmitted per second
A network transmitting many short frames may have a different bus load from a network transmitting fewer long frames, even when both have the same frame rate.


7.4 CAN testing checklist
No.
Test parameter
Expected result
1)C - AN controller availability
Controller enabled

2) CAN transceiver supply
Within specification

3) CAN_H connection
Correct

4) CAN_L connection
Correct

5) Termination -  resistance
Approximately 60 Ω for two 120 Ω terminators

6 ) Nominal bit rate - 
Matches network configuration

7) CAN interface - 
Available in Linux

8)bInterface state
UP

9) CAN transmission
Successful

10) CAN reception
Expected frame received

11)  CAN identifier- 
Matches transmitted ID

12)  Payload -
Matches transmitted data

13)Error counter - - 
No unexpected increase

14) Frame rate - 
Meets application requirement

15)Bus load
 - Within system design limits

16) Stability test - No unexpected communication interruptions
 

**Conclusion** 
~~~~~~~~~~~~~~~

CAN is a reliable communication protocol widely used in embedded and automotive systems. It supports multiple nodes communicating through a shared bus using message identifiers and priority-based arbitration.
Successful CAN testing requires both hardware and software validation. Hardware validation includes checking the CAN transceiver, CAN_H and CAN_L connections, termination resistors, supply voltage and signal quality. Software validation includes configuring the CAN interface, setting the correct bit rate, transmitting and receiving messages, checking frame identifiers and monitoring communication errors.
Understanding bit rate, frame rate and bus load is particularly important when testing real-time communication systems. These parameters help engineers verify that messages are transmitted at the expected frequency and that the network has sufficient communication capacity.
