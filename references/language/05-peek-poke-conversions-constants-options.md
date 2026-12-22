<!-- Annex32 manuale 2.99.29, sezione "PEEK and POKE FUNCTIONS" (testo verbatim, immagini omesse) -->

PEEK and POKE FUNCTIONS
The functions PEEK and POKE are commands used for accessing the contents of a specific memory cell referenced by its memory address.
PEEK gets the byte located at the specified memory address.
POKE sets the memory byte at the specified address.
The memory can be accessed by byte (uint8_t), by word (uint8_16) or by double word (uint32_t).
Generally the internal CPU registers are 32 bits so this should be the “normal” access mode
The following functions / commands are available

          FUNCTION    DESCRIPTION

Read a double word (32 bits) from ‘addr’ memory address
BAS.PEEK(addr)

Read a word (16 bits) from ‘addr’ memory address
BAS.PEEK16(addr)

Read a byte(8 bits) from ‘addr’ memory address
BAS.PEEK8(addr)

Write a double word (32 bits) ‘data’ into ‘addr’ memory address
BAS.POKE addr, data

Write a word (16 bits) ‘data’ into ‘addr’ memory address
BAS.POKE16 addr, data

Write a byte (8 bits) ‘data’ into ‘addr’ memory address
BAS.POKE8 addr, data

Example
'EXAMPLE SHOWING THE USE OF PEEK AND POKE FOR BLINKING LEDS
'-------------------------------------------------------------
'Name Description Address Access
'GPIO_OUT_REG GPIO 0-31 output register 0x3FF44004 R/W
'GPIO_OUT_W1TS_REG GPIO 0-31 output register_W1TS 0x3FF44008 WO
'GPIO_OUT_W1TC_REG GPIO 0-31 output register_W1TC 0x3FF4400C WO
'GPIO_OUT1_REG GPIO 32-39 output register 0x3FF44010 R/W
'GPIO_OUT1_W1TS_REG GPIO 32-39 output bit set register 0x3FF44014 WO
'GPIO_OUT1_W1TC_REG GPIO 32-39 output bit clear register 0x3FF44018 WO
'GPIO_ENABLE_REG GPIO 0-31 output enable register 0x3FF44020 R/W
'GPIO_ENABLE_W1TS_REG GPIO 0-31 output enable register_W1TS 0x3FF44024 WO
'GPIO_ENABLE_W1TC_REG GPIO 0-31 output enable register_W1TC 0x3FF44028 WO
'GPIO_ENABLE1_REG GPIO 32-39 output enable register 0x3FF4402C R/W
'GPIO_ENABLE1_W1TS_REG GPIO 32-39 output enable bit set register 0x3FF44030 WO
'GPIO_ENABLE1_W1TC_REG GPIO 32-39 output enable bit clear register 0x3FF44034
WO
'-------------------------------------------------------------
pin.mode 4, output
pin.mode 5, output
do
  pin(4) = 0
  pin(5) = 0
  print bin$(bas.peek(&h3FF44004))
  pause 1000
  pin(4) = 1
  pin(5) = 1
  print bin$(bas.peek(&h3FF44004))
  pause 1000
   bas.poke &h3FF4400C, &b110000
  print bin$(bas.peek(&h3FF44004))
  pause 1000
   bas.poke &h3FF44008, &b110000
  print bin$(bas.peek(&h3FF44004))
  pause 1000
loop

CONVERSION FUNCTIONS
A set of conversion functions have been implemented.
These permit conversion from different units / formats in a simple way.
All these functions share the same prefix CONVERT. followed by the specific conversion name.

The functions implemented are :

FUNCTION    DESCRIPTION

Converts from °C to °F
CONVERT.DEGC_TO_F(degC)

Converts from °F to °C
CONVERT.F_TO_DEGC(degF)

Converts from float number to IEEE754 binary format
CONVERT.TO_IEEE754(num)

Converts from IEEE754 binary format to float number
CONVERT.FROM_IEEE754(iee754_bin)

Re-maps a number from one range to another. That is,
CONVERT.MAP(number, fromLow,    a value of fromLow would get mapped to toLow, a
fromHigh, toLow, toHigh)    value of fromHigh to toHigh, values in-between to
values in-between, etc.

Converts a byte to BCD format
CONVERT.TO_BCD(number)

Convert to a byte from BCD format
CONVERT.FROM_BCD(number)

Restricts a number within a specified range.
CONVERT.LIMITS(number, min, max)    `number` is the value to be limited.
`min` is the minimum allowed value for the number.
`max` is the maximum allowed value for the number.

BAS CONSTANTS
Several constants are available in the interpreter using the BAS.xxx format.
All these constants share the same prefix BAS. followed by the specific option.
Some of them (i.e. BAS.RTCMEM$) can also be written using it as a destination..

    CONSTANT    DESCRIPTION

Returns the version of the Basic in numerical format
BAS.VER    Example:
Print BAS.VER
1.37

Returns the version of the Basic in string format
BAS.VER$    Example:
Print BAS.VER$
Annex32 WI-Fi 1.37

Returns the line number where the error happened. Value of 0 means no error.
BAS.ERRLINE    It is reset to 0 with the command ONERROR CLEAR or running the program or with
the command ONERROR IGNORE or ONERROR SKIP.

Returns a number where non zero means that there was an error.
BAS.ERRNUM    It is reset to 0 with the command ONERROR CLEAR or running the program or with
the command ONERROR IGNORE or ONERROR SKIP.

Return a string representing the error message that would have normally been
BAS.ERRMSG$    displayed on the console. It is reset to “No Error” running the program or with the
command ONERROR CLEAR or ONERROR IGNORE or ONERROR SKIP.

Returns the name of the current basic file
BAS.FILENAME$

Returns the content of the CPU RTC internal memory.
BAS.RTCMEM$    This memory maintains the content between reset so it is useful in association with
the SLEEP command when the module goes in low power mode.
This memory is limited at 7680 bytes and can be set with the corresponding
command BAS.RCTMEM$ = “xxx”.
The content of this memory is lost in case of power OFF.

Returns the login used for the STATION wifi connection.
BAS.SSID$

Returns the password used for the STATION wifi connection.
BAS.PASSWORD$

Loads another .bas program and runs it immediately.
BAS.LOAD    Returns 0 if successful or -1 if the file was not found
Example:
Print BAS.LOAD "/test.bas"

Returns the reason for the last reset.
BAS.RESETREASON    The reason is defined in the table below
VALUE    REASON

0    Unknown

1    Power on reset

2    Unknown

3    Software reset digital core

4    Legacy watch dog reset digital core

5    Deep Sleep reset digital core

6    Reset by SLC module, reset digital core

7    Timer Group0 Watch dog reset digital core

8    Timer Group1 Watch dog reset digital core

9    RTC Watch dog reset digital core

10    Intrusion tested to reset CPU

11    Time Group reset CPU

12    Software reset CPU

13    RTC Watch dog reset CPU

14    for APP CPU, reset by PRO CPU

15    Reset when the vdd voltage is not stable

16    RTC Watch dog reset digital core and rtc module

Returns the reason for the wake up if the module was in deep sleep
BAS.WAKEUPREASON The reason is defined in the table below
VALUE    REASON

0    Unknown

1    N/A

2    EXT0 - Input Pin

3    EXT1

4    Timer

5    Touch - Touch pin

6    ULP

7    GPIO (in light sleep only)

8    UART (in light sleep only)

9    WIFI (in light sleep only)

10    COCPU interrupt

11    COCPU crash

12    BT (in light sleep only)

Returns a number representing the current module connected
BAS.DEVICE
VALUE    MODULE

0    Generic ESP32

1    Custom

100    M5 Stack

101    M5 ATOM

102    M5 ATOM ECHO

103    M5 ATOM MATRIX

104    M5 Tough

120    WIFI loRa 32

150    ODROID GO

151    ESP32-2432S028

152    ESP32-3248S035R

153    ESP32-3248S035C

160    ESP32-4848S040

161    ESP32-8048S070C

201    ESP32-CAM

202    M5 CAMERA

Returns a number representing the TFT display connected
BAS.TFT
VALUE    DISPLAY

0 to 7    ST7735

11    GC9A01

51    SSD1351

81    ILI9481

86    ILI9486

88    ILI9488

89    ST7789 #0

91    ILI9163

93    ILI9341

94    M5stack

95    M5stack with different TFT

96    ST7796

101 to 106    ST7789 #1 to ST7789 #6

255    NO TFT

OPTION COMMANDS
It is possible to define some options in the interpreter using the OPTION.xxx commands.
All these commands share the same prefix OPTION. followed by the specific option.

The options available are :

      COMMAND    DESCRIPTION

Defines the lower limit for array subscripts.
OPTION.BASE 0 | 1    Can be 0 (default) or 1.
This command must be executed before the declaration of any array (best in the
first lines of the program)

Define CPU speed in Mhz of the module.
OPTION.CPUFREQ    The value can be 80, 160 or 240.
80|160|240    The default value is 240Mhz.
Setting the speed at 80Mhz, will divide by 3 the speed of the module but lower
the power requirement of the module to around 5mA

Enable the ES8388 Codec for the AI-Thinker Audio Kit
OPTION.ES8388    It uses the following pins:
I2C SDA -> pin 33
I2C SCL -> pin 32
I2S_MCLK -> pin 0
PA_ENABLE -> pin 21
The other pins must be defined in the advanced config page

Define an arbitrary MAC address for the module.
OPTION.MAC mac$    ‘mac$’ must be a valid MAC address.
Example :
OPTION.MAC "AA:BB:CC:DD:EE:FF"

Define the RAM available lower limit. If during the execution of the program this
OPTION.LOWRAM    limit is reached, the program automatically stops with an OUT OF MEMORY
value    error message. By default the value is defined at 10000.

As it introduces a little overhead, it can be disabled setting this option at 0
(however this is not recommended).

Sync the local time with the remote NTP servers
OPTION.NTPSYNC

Define the time for the Watchdog timer.
OPTION.WDT time    If the WDT is not reset regularly with the command OPTION.WDTRESET within
the defined time, the module will reset automatically.
Setting time at 0, will disable the watchdog.

Reset the Watchdog timer
OPTION.WDTRESET

Define how the log will be printed in the Editor page
OPTION.WLOG value
value    Description

0    WLOG will be ignored

1    WLOG will be printed (default)

2    All will be logged, including the command HTML,
CSS, JSCALL, ....

Define the kind of touchscreen controller to use
OPTION.TOUCH value
value    Description

0    Resistive based on XPT2046 (default)

1    Capacitive based on GT911

Set / override the default pins allocated for the I2S output
OPTION.I2S
BCLK_pin,
WSEL_pin, DOUT_pin

When external memory is in use, the allocation strategy is to initially try to satisfy
OPTION.PSRAM limit    smaller allocation requests with internal memory and larger requests with
external memory.
The limit parameter helps balance the use of internal and external memory.
Adjusting this value can optimise memory allocation based on the specific needs
and constraints of your application.
By default the limit is 8192.
When changed the value is stored internally and will be automatically loaded at
the next restart.

HALL Sensor (Internal):
The ESP32 contains an internal sensor that can be read using the following function:

BAS.HALL

Example
PRINT BAS.HALL
However, this functionality is very marginal as the sensor is not sensitive at all.
