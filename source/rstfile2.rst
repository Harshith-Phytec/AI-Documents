.. START:section:1:0
**Configure and Test PWM on PHYTEC Boards**
===========================================

.. END:section:1:0

.. START:main_content:1:0
A practical guide to PWM fundamentals, signal parameters, board-level routing, Linux configuration, and waveform verification. 

Pulse Width Modulation (PWM) is a technique for controlling the average power delivered to a load by switching a digital output between active and inactive states at a defined rate. The signal is a repeating pulse train. The proportion of each cycle spent in the active state is its duty cycle. 

PWM is widely used in embedded systems because a microcontroller or SoC can generate a controllable output without requiring a true analogue output voltage. The load or its driver responds to the average energy, pulse timing, or pulse width. 

Common applications 

Application: LED brightnessHow PWM is used: Changing duty cycle changes average current/brightness when used with a suitable LED driver or resistor circuit. 

Application: DC motor / fanHow PWM is used: Adjusting duty cycle changes average drive power and can control speed; motor drivers are normally required. 

Application: Servo controlHow PWM is used: Pulse width encodes a position command; frequency and pulse-width range must match the servo specification. 

Application: Buzzer / toneHow PWM is used: Changing frequency can generate different audible tones. 

Application: Power conversionHow PWM is used: Switching duty cycle controls energy transfer in a power stage; this requires a properly designed controller and power circuit. 

.. END:main_content:1:0

**Understanding PWM Parameters** 
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

PWM behaviour is described mainly by frequency, period, duty cycle, and polarity. These values must be selected according to the peripheral being controlled and the capabilities of the SoC PWM controller. 

Parameter: Frequency (f)Meaning: Number of complete PWM cycles per second.Unit / notes: Hertz (Hz). Higher frequency means shorter period. 

Parameter: Period (T)Meaning: Time for one complete cycle: active plus inactive time.Unit / notes: Seconds; often configured in nanoseconds in Linux sysfs. 

Parameter: Duty cycleMeaning: Percentage of one period for which the output is active.Unit / notes: 0–100%. Normal polarity: active time is typically HIGH. 

Parameter: PolarityMeaning: Defines which electrical level represents the active portion.Unit / notes: Normal or inversed; support depends on controller/driver. 

 

Important formulas 

Period and frequency are inversely related: 

T = 1 / f 

Duty cycle (%) = (T_ON / T) × 100 

T_OFF = T − T_ON 

Worked example: 1 kHz at 25%, 50%, and 75% 

Setting: 1 kHz, 25%Period: 1 msActive time: 0.25 msInactive time: 0.75 ms 

Setting: 1 kHz, 50%Period: 1 msActive time: 0.50 msInactive time: 0.50 ms 

Setting: 1 kHz, 75%Period: 1 msActive time: 0.75 msInactive time: 0.25 ms 

 

A 1 kHz signal has a 1 millisecond period. At 50% duty cycle, the output is active for 0.5 ms and inactive for 0.5 ms. At 75%, the active portion is 0.75 ms. 

Polarity explained 

Normal polarity: the signal is active HIGH for the configured duty-cycle duration and LOW for the remainder. 

Inversed polarity: the active portion is LOW and the inactive portion is HIGH. 

Do not assume that a 50% duty cycle means a 50% supply voltage. PWM is a digital waveform; the average voltage depends on the signal levels, polarity, load, and circuit. Some applications also require filtering or a dedicated driver. 

**How PWM Channels Are Routed and Configured on a PHYTEC Board** 
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

A PHYTEC System-on-Module (SoM) may expose selected SoC pins through the carrier board. A pin can often serve several alternate functions. To use it as PWM, the correct SoC PWM controller must be enabled and the pin must be muxed to the corresponding PWM function. 

Typical configuration steps 

Identify the exact PHYTEC SoM, carrier board, hardware revision, and BSP release. 

Consult the board Hardware Manual / interface guide to identify which PWM signal is routed to an accessible connector pin. 

Check whether the selected pin is already assigned to another function, such as display backlight, audio, or another peripheral. 

Inspect the Linux device tree and pinctrl configuration. The PWM controller node and the relevant pin mux must be enabled for the target board. 

Build/deploy the updated device tree or device-tree overlay if a software change is required, then reboot and verify the PWM controller appears in Linux. 

Why device tree and pin multiplexing matter 

Enabling a PWM controller in software is not enough if the physical pin remains configured for GPIO or another alternate function. Similarly, a pin muxed to PWM will not produce a signal if the controller, driver, or channel is disabled. Both the SoC-side configuration and the board-level routing must be correct. 

Layer: SoC PWM controllerWhat to verify: Correct PWM instance/channel exists and is enabled in the device tree. 

Layer: Pin control (pinctrl)What to verify: Pad is configured for the correct PWM alternate function, with appropriate electrical settings. 

Layer: Carrier-board routingWhat to verify: The signal is actually connected to the expected header/pad and is not shared with an active peripheral. 

Layer: Linux driverWhat to verify: PWM controller driver probes successfully; no resource conflict or probe error. 

Layer: External connectionWhat to verify: Correct ground reference, voltage level, connector pin, and load wiring. 

 

PHYTEC-specific caution: PWM channel numbers, connector pins, overlays, and default peripheral conflicts differ between boards. Never copy a pin number or device-tree fragment from another PHYTEC product without checking the matching hardware manual. 

 

 **Enabling and Configuring PWM in Linux** 
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Many PHYTEC Linux BSPs expose PWM through the Linux PWM framework. On systems using the standard sysfs interface, PWM controllers appear under /sys/class/pwm/ as pwmchipN. The actual chip number and channel index are platform-dependent. 

Step 1: Find available PWM controllers 

ls -l /sys/class/pwm/ 

for p in /sys/class/pwm/pwmchip*; do 

    echo "$p" 

    cat "$p/npwm" 

    cat "$p/device/of_node/compatible" 2>/dev/null 

done 

npwm reports the number of channels exposed by that controller. Match the controller and channel to the board documentation; do not assume pwmchip0 is always the required PWM. 

Step 2: Export a channel and configure it 

# Example only: pwmchip0, channel 0 

cd /sys/class/pwm/pwmchip0 

echo 0 > export 

cd pwm0 

 

# 1 kHz period = 1,000,000 ns 

echo 1000000 > period 

 

# 50% duty cycle = 500,000 ns 

echo 500000 > duty_cycle 

 

# Set polarity only if supported, and while disabled 

echo normal > polarity 

 

# Enable output 

echo 1 > enable 

Sysfs attribute: exportPurpose: Requests a PWM channel for userspace control.Value / unit: Channel index, usually 0 to npwm−1. 

Sysfs attribute: periodPurpose: Total time for one complete cycle.Value / unit: Nanoseconds. 

Sysfs attribute: duty_cyclePurpose: Active time within one period.Value / unit: Nanoseconds; must be ≤ period. 

Sysfs attribute: polarityPurpose: Selects normal or inversed output polarity.Value / unit: normal / inversed; driver support required. 

Sysfs attribute: enablePurpose: Starts or stops waveform generation.Value / unit: 1 = enabled; 0 = disabled. 

 

Step 3: Change duty cycle and observe the effect 

echo 100000 > duty_cycle   # 10% at 1 kHz 

echo 500000 > duty_cycle   # 50% at 1 kHz 

echo 900000 > duty_cycle   # 90% at 1 kHz 

The example values follow the standard Linux PWM sysfs interface documented by the kernel and used in PHYTEC board guides. Some older PHYTEC BSPs may provide vendor-specific PWM sysfs attributes instead; follow the documentation for the exact BSP. 

Safety: configure the period and duty cycle before enabling the output. Keep duty_cycle less than or equal to period. If polarity must be changed, disable the PWM first. Ensure the external load is electrically safe for the board pin. 

**Testing PWM Output and Troubleshooting** 
~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~~

Waveform verification using an oscilloscope or logic analyser 

Connect the probe ground to board GND and the probe tip to the documented PWM output pin. 

Confirm the expected voltage level and use a suitable probe setting. Do not connect the probe to an unknown or power pin. 

Enable the PWM and capture several cycles. 

Measure the period (time between equivalent edges) and calculate frequency as 1 / period. 

Measure the active pulse width and calculate duty cycle = active time / period × 100. 

Repeat at different duty-cycle values (for example 10%, 50%, and 90%) and verify the pulse width changes while the period remains constant. 

Expected results for a 1 kHz test 

Configured duty: 10%Expected period: 1 msExpected active time: 0.1 msExpected frequency: 1 kHz 

Configured duty: 50%Expected period: 1 msExpected active time: 0.5 msExpected frequency: 1 kHz 

Configured duty: 90%Expected period: 1 msExpected active time: 0.9 msExpected frequency: 1 kHz 

Troubleshooting guide 

Symptom: PWM controller directory is missingPossible cause / action: Controller node disabled, driver not built/probed, wrong BSP, or device tree not deployed. 

Symptom: export returns Device or resource busyPossible cause / action: Channel may already be requested by a kernel consumer such as a backlight or fan driver. 

Symptom: No waveform at connectorPossible cause / action: Wrong PWM channel/pin, incorrect pinmux, conflicting overlay, disabled output, or wrong connector pin. 

Symptom: Frequency differs from expectedPossible cause / action: Controller clock/divider limitations, requested period not exactly achievable, or measurement setup issue. 

Symptom: Duty cycle cannot be changedPossible cause / action: PWM may be owned by another driver; requested value may be invalid or unsupported. 

Symptom: Signal polarity appears invertedPossible cause / action: Check polarity setting and whether the board circuit/load is active-low. 

Symptom: LED/fan does not respondPossible cause / action: Check load wiring, current/voltage requirements, common ground, driver stage, and peripheral compatibility. 

 

Disable and release the PWM 

echo 0 > /sys/class/pwm/pwmchip0/pwm0/enable 

echo 0 > /sys/class/pwm/pwmchip0/unexport 

Board validation checklist 

Exact PHYTEC board and BSP version recorded. 

PWM-capable connector pin verified from the hardware manual. 

No conflicting peripheral or overlay is using the pin/channel. 

Device tree, pinctrl, and PWM driver are enabled. 

Period, duty cycle, polarity, and enable state read back correctly. 

Oscilloscope/logic-analyser measurements match the expected frequency and duty cycle. 

PWM is disabled and unexported after testing, where appropriate. 

References 

PHYTEC, PWM interface guide for phyCORE-AM65x: https://docs.phytec.com/projects/yocto-phycore-am65x/en/latest/interfaceguides/pwm.html 

PHYTEC, PWM interface guide for phyCORE-i.MX 7: https://docs.phytec.com/projects/yocto-phycore-imx7/en/bsp-yocto-nxp-i.mx7-pd23.1.2/interfaceguides/pwm.html 

Linux kernel, PWM interface documentation: https://docs.kernel.org/driver-api/pwm.html 

Note: Examples in this document use the standard Linux PWM sysfs interface and illustrative channel identifiers. Confirm the correct channel, pin, device-tree overlay, and BSP-specific procedure for the exact PHYTEC board before running commands. 

Document format note: All tabular information has been converted into explanatory text entries. The guide now uses continuous paragraphs instead of tables. 
