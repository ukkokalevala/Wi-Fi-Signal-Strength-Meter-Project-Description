Wi-Fi Signal Strength Meter — Project Description
Overview
A portable Wi-Fi signal strength meter built on the ESP32-C3 and a 16×2 HD44780 LCD. The device connects to a target Wi-Fi network and continuously displays the received signal strength (RSSI) in dBm, a 4-bar graphical indicator, and a human-readable quality assessment. It serves as a low-cost handheld tool for surveying Wi-Fi coverage, diagnosing weak spots, or verifying access point placement.

How It Works
The ESP32-C3 connects to the configured network in station mode. Once associated, the WiFi.RSSI() API returns the current signal strength as a negative dBm value, where values closer to zero indicate a stronger signal. The firmware polls this value once per second, maps it to a four-level quality scale (Excellent / Good / Fair / Weak), and updates the LCD. Signal bars are rendered using HD44780 CGRAM custom characters, avoiding the need for a graphical display.

Hardware Requirements
ESP32-C3 development board

16×2 HD44780-compatible LCD (4-bit parallel mode)

10 kΩ potentiometer (contrast)

220 Ω resistor (backlight current limit)

5 V supply capable of ~100 mA for the backlight

Optional: enclosure, battery pack for portable use

Pin Mapping
LCD Pin	Function	ESP32-C3 GPIO
1	VSS	GND
2	VDD	5 V
3	V0	10 kΩ pot wiper
4	RS	GPIO 4
5	RW	GND
6	EN	GPIO 5
11	D4	GPIO 18
12	D5	GPIO 19
13	D6	GPIO 20
14	D7	GPIO 21
15	A	5 V via 220 Ω
16	K	GND
Note: GPIO 18/19 are USB D-/D+ on many ESP32-C3 boards. If USB serial debugging is required, remap D4–D7 to GPIO 6, 7, 8, 9.

Display Layout
text
Line 1:  RSSI:-62dBm ▂▄▆█
Line 2:  Good
The bar graph uses four custom 5×8 characters that progressively fill from left to right. Lit bars indicate the current quality level; unlit positions remain blank.

Quality Thresholds
RSSI Range	Bars	Label
≥ −50 dBm	4	Excellent
−50 to −65 dBm	3	Good
−65 to −75 dBm	2	Fair
< −75 dBm	1	Weak
These thresholds follow common Wi-Fi survey conventions; adjust in firmware to match your environment.

Firmware Behaviour
Boot: LCD initializes, custom bar characters are registered in CGRAM, and a "Connecting..." message is shown.

Association: WiFi.begin() is called with the configured SSID and password; the loop waits until connected.

Main loop: Every second, the RSSI is read, mapped to a bar count and label, and both LCD lines are refreshed. Residual characters are overwritten with spaces to prevent artifacts.

Disconnect handling: If the link drops, line 1 displays "WiFi Lost" until reconnection.

Typical Use Cases
Site survey: Walk through a building and observe RSSI changes to identify dead zones or interference sources.

AP placement validation: Verify coverage after moving a router or access point.

IoT deployment check: Confirm that a device location has adequate signal before installing sensors.

Education: Demonstrate RSSI concepts, dBm scales, and HD44780 CGRAM custom characters in a single compact project.

Limitations
Measures only the currently connected network; scanning multiple SSIDs would require WiFi.scanNetworks() and a different UI.

RSSI is a coarse indicator and varies with orientation, antenna, and multipath; it is not a substitute for a calibrated spectrum analyzer.

The 16×2 LCD cannot render a continuous bar; the four-step indicator is an approximation.

Backlight current and 5 V logic levels must be respected; verify the LCD module's logic-level tolerance if driven from 3.3 V GPIO.
