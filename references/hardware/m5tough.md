<!-- Annex32 manuale 2.99.29, sezione "M5 Tough" (testo verbatim, immagini omesse) -->

M5 Tough

The M5Stack Tough is a Waterproof ESP32 Module that includes a combination of 8M PSRAM + 16M FLASH memory, a rich set of peripherals and an expansion interface.
M5 TOUGH has full-coverage support dustproof and waterproof`, which can ensure the stability of circuit operation even in complex industrial applications. The M5 TOUGH is ideal for industrial control,
smart buildings, outdoor node data acquisition, and other applications.
The peripherals included are :
   - 2 inches LCD capacitive Multi-touch screen
   - NS4168 16 bits I2S power amplifier + 1W speaker
   - TFCard slot
   - AXP192 power management chip
   - BM8563-RTC clock
   - RS485 interface

More detailed information can be found on the official page
This module is fully supported by Annex32, including the power management functions through a set of dedicated commands / functions starting with the prefix M5Tough.

The Config Menu includes a dedicated choice for this module, including the selection of the right TFT driver

   -   The touch screen is supported and operational with all the GUI functions and requires no calibration
   -   The SDcard is supported and can be enabled
   -   The I2S audio chip is automatically configured for using the internal speaker.
   -   The RTC is supported using the same RTC.xxx functions already implemented
   -   The power and battery management, including the sleep functionalities, are fully supported

FUNCTIONS / COMMANDS    DESCRIPTION

Returns the charge status of the battery in %
M5Tough.BatLevel

Returns the battery voltage in Volts
M5Tough.BatVoltage

Returns the battery current in mA.
M5Tough.BatCurrent    A positive value means that the battery is charging
A negative value means that the battery is discharging

Returns the input voltage in Volts
M5Tough.VinVoltage

Returns the input current in mA
M5Tough.VinCurrent

Returns the VBUS voltage in Volts
M5Tough.VBusVoltage

Returns the VBUS current in mA
M5Tough.VBusCurrent

Returns the battery charge current in mA.
M5Tough.BatChgCurrent

Returns the battery power in mW
M5Tough.BatPower

Returns the AXP192 internal temperature in °C
M5Tough.AxpTemp

Returns the APS voltage in Volts ????
M5Tough.ApsVoltage

Returns the Axp192 state
M5Tough.AxpState
Bit Value    Description

128    isACIN()

32    isVBUS()

4    isCharging()

Select the power for the TFT (1 = on, 0 = off)
M5Tough.TftPower
power

Select the power for the internal speaker (1 = on, 0 = off)
M5Tough.SpeakerPower
power

Select the input power mode :
M5Tough.SetBusPowerMode    0 - From USB or Battery
mode    1 - From external input

Turn off the power from the module and power on it again after sec
M5Tough.PowerOff sec    seconds.
The max time is 15300 seconds (approx 4.25 Hours)
During the power off time, it can be restarted using the power button.
This mode remove completely the power from the module (minimal
power consumption) as it rely on the external RTC for restarting the
power (and not using the deep sleep mode of the ESP32)

Puts the module in light sleep for sec seconds
M5Tough.LightSleep
sec

Puts the module in deep sleep for sec seconds
M5Tough.DeepSleep sec

Example
 ' Example for the M5 Tough
 ' The RTC must be set before running this
 ' program to show the correct time
 wlog rtc.time$
 wlog rtc.date$

 wlog "BATLEVEL ", M5Tough.BATLEVEL
 wlog "BATVOLTAGE ", M5Tough.BATVOLTAGE
 wlog "BATCURRENT ", M5Tough.BATCURRENT
 wlog "VINVOLTAGE ", M5Tough.VINVOLTAGE
 wlog "VINCURRENT ", M5Tough.VINCURRENT
 wlog "VBUSVOLTAGE ", M5Tough.VBUSVOLTAGE
 wlog "VBUSCURRENT ", M5Tough.VBUSCURRENT
 wlog "AXPTEMP ", M5Tough.AXPTEMP
 wlog "BATPOWER ", M5Tough.BATPOWER
 wlog "BATCHGCURRENT ", M5Tough.BATCHGCURRENT
 wlog "APSVOLTAGE ", M5Tough.APSVOLTAGE
 wlog "AXPSTATE", M5Tough.AXPSTATE
