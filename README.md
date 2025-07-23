# Mark 1B Hardware

The ASDT/Icarus Mark 1B is a small rocketry flight computer and tracker.  It is dual-deploy and airstart capable, with advanced sensors and a high quality GPS chipset coupled with a powerful wifi- and bluetooth-capable microcontroller.

## Specifications
- 4 pyro channels with continuity detection
- 3.3-17V input range
- +22 dBm SX1262 LoRa radio
- U-blox MAX-M10S GPS reciever
- Low-G IMU (+/- 24G, +/- 2000 deg/s)
- High-G accelerometer (+/- 200G)
- Barometer (standard range -2300-30000 ft ASL, extended range -20000-85000 ft)
- Magnetometer
- Buzzer
- 5x RGB LED (one for each pyro channel + one for status)
- ESP32-S3 microcontroller
- USB-C
- 16 MiB of storage for logging
- Sleep mode consumption should be <100 uA (not yet tested)
- Mostly JLCPCB assembleable

## Detailed design information
### Microcontroller
The Mark 1B uses an ESP32-S3 microcontroller.  ESP32-S3 was chosen for its low sleep power consumption, small form factor, support for WiFi/bluetooth for configuration, and easy programmability through USB.  The microcontroller schematic is near-verbatim from the reference schematic, though the parallel resistor is omitted from the RTC crystal (it was validated on a previous revision) and the antenna matching is entirely absent (good WiFi/bluetooth performance is not needed).  Every single pin is used, either for peripherals or for expansion, with the sole exception of SPICS1, which is reserved.  The previous revision of the board used ESP32-S3-FH4R2, which incorporates 2 MiB of PSRAM and 4 MiB of flash in-package, but the PSRAM was not needed and the small flash size was limiting.  For this reason, this revision uses the base ESP32-S3 with no internal PSRAM or flash, and includes a W25Q128JVS flash chip.  This chip is cheap and readily available (a basic part at JLCPCB!), known to work with ESP32-S3, and has quadruple the capacity of the previous version.  If PSRAM is needed, ESP32-S3R2 can be used, because the included 2 MiB of PSRAM shares pins with the flash (the larger PSRAM variants use octal SPI, and those pins are in use).

ESP32-S3 also includes a powerful GPIO mux, so pins can be chosen for convenient positioning.  The only pins that needed special consideration are the ADC pins (pyro sense and battery voltage input), the pyro control pins, and the accelerometer interrupts.  The ADC inputs were chosen to be on GPIOs 1-10, because this corresponds to ADC1, which doesn't conflict with WiFi.  The pyro control pins were chosen to not have high-level glitches on startup (see ESP32-S3 series datasheet, page 17-18), because these would potentially fire the connected charges.  The accelerometer interrupts were chosen to be RTC GPIOs, because these can be set as a wakeup source from deep sleep (see ESP32-S3 technical reference manual page 580).  This could be useful if a very long time on the pad is expected, because it allows the computer to quickly wake up when launch is detected.

The JTAG interface is pinned out to a standard 2x5 pin 1.27mm pitch connector.  Because the chip supports JTAG over USB, this is not expected to be used as JTAG unless something is terribly wrong, but it does make a usable expansion header, because the JTAG pins can be reconfigured as GPIO.

The 32.768 kHz crystal was used because ESP32-S3 is known to have high clock drift in deep sleep mode, and accurate wakeup times could be useful for some radio protocols.

### Power
A TI TPS62162 step-down converter is used.  This converter was chosen for its acceptable output current (1A), low cost, small form factor, and low quiescent current.  The design is identical to the reference schematic.  The power good pin is connected to the microcontroller reset line.  PG is pulled low when the voltage is below usable levels, which means the RC circuit probably doesn't need tuning for the microcontroller to work reliably.

The Mark 1B features reverse polarity protection on the battery connector, using a single P channel MOSFET and a pulldown.  This design is taken from typical Adafruit feather boards (ones without charging circuitry).  This circuit also cuts off the battery if the USB is higher voltage than the battery, preventing overcharging.  Additionally, a schottkey diode is used to prevent high battery voltages from damaging connected USB devices.

### Indication
Five individually addressable RGB LEDs are used for status indication, one per pyro channel to show continuity, plus one for general status.  These LEDs, while rated for 5V, have been tested to work at 3.3V.  It is not clear how much current these LEDs consume in sleep mode, so a cuttable solder jumper is included in case it is found to be excessive.

A small magnetic buzzer is also included, closely mirroring its reference schematic.

### Sensors
The Mark 1B includes four sensors: the BMI088 low-G accelerometer and gyroscope, the ADXL375 high-G accelerometer, the MS5607 barometer, and the LIS2MDL magnetometer.  The BMI088 is highly accurate in its +/- 24G range, and is relatively inexpensive.  It is connected over SPI according to its reference schematic.  Only one accelerometer interrupt is connected, which as mentioned in the microcontroller section, could be used to wake the computer.  The ADXL375 is included because many rockets exceed 24G.  It is much less accurate at low G loads, and lacks a gyroscope, hence the inclusion of the BMI088 as well.  It similarly is connected over SPI, and has an interrupt connected as well.  The datasheet includes a note about SPI messages being interpreted as I2C, and it recommends an OR gate to hold the data line high when CS is high.  Several other flight computers using the ADXL375 omit this, and the SPI bus will probably be run at several megahertz, which will hopefully keep the commands from being misinterpreted.  The MS5607 is commonly used in rocketry due to its very wide extended pressure range: down to 10 millibars (though at questionable accuracy).  It is connected over I2C.  The LIS2MDL magnetometer is connected exactly according to the datasheet, in 4 line SPI mode.

The BMI088 is placed close to a mounting hole, because its measurements are highly sensitive to vibration.  The ADXL375, being less sensitive, is placed further away.

### GPS
The Mark 1B uses a U-blox MAX-M10S GPS reciever, and a Quectel YG0043AA ceramic patch antenna.  The previous version of the board used a U-blox SAM-M10Q, which has an integrated antenna of similar gain.  This version switches to the standalone reciever + antenna to save about $8 per board, or more in quantity.  The reciever is connected according to the reference design, in I2C mode for faster communication.  EXTINT is connected to the microcontroller so that it can wake up the reciver after putting it into sleep mode if needed.  The antenna trace is a 50 ohm line, calculated on JLCPCB's website for their standard 1.6mm stackup.  The area directly underneath the GPS antenna is almost fully intact groundplane.

### Radio
A Semtech SX1262 radio is used for the downlink.  The SX1262 is capable of high output power (+22 dBm) in the unlicensed 868/900 MHz band, so a HAM license is not required.  The Johnson 0900FM15K0039 IPD is used, which includes most of the filtering in one small (and more importantly easy to design for) package.  The radio circuitry is identical to the reference design, with the exception that the antenna matching is omitted.  The BGS12WN6E RF switch is used, again because of its inclusion in the SX1262 IPD reference design.  The switch's power supply is connected to a microcontroller pin, because it would otherwise about double the sleep power consumption.

The radio is operated in LDO mode, which is slightly less efficient than the DC-DC switching mode that it also supports.  This was chosen because the DC-DC mode is chiefly useful for reducing the power consumption while recieving, which the computer will spend little time doing.  LDO mode allows for skipping a component.

The radio uses a small 32 MHz TCXO, the OW7EL89CENUYO3YLC-32M.  The use of a TCXO is important because the flight computer is expected to perform well in a variety of weather conditions, and the board is very small so it is likely to heat up, which would disturb the frequency of a regular crystal.  The 220 ohm resistor and 10 pF capacitor are included from the SX1262 datasheet.

All of the RF lines are carefully kept as short and straight as possible, with special focus on the TX lines.  The trace impedance is probably not perfect (especially on the RX side), and keeping the traces short helps mitigate this.

### Pyro
Each of the four pyro channels includes a wire tied high (through a current-limiting resistor), and wire connected to a low-side switch.  The low-side switch is an N channel MOSFET, which connects the charge to ground, firing it.  Each low-side switch also includes a voltage divider, for measuring continuity (when a charge is connected, the other end will pull it high, allowing the computer to see that a charge is there).  Each MOSFET has a pulldown on its gate for safety.

## Acknowledgements
The Mark 1B is closely based off of the design of the [Mark 1](https://github.com/osu-asdt/mark-1), which is itself a re-layout of Anthony Rubio's, Alaxander Nutt's, Abdulrahman Almutairi, and Devasis Aryal's [senior capstone project](https://github.com/rubioanthony/SeniorDesignProject).  Many of the broad design decisions were based on Project Icarus's LDRC, and much of the software is reused verbatim (though that is not included in this repository).

