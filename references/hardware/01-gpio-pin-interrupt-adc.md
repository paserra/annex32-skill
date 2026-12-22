<!-- Annex32 manuale 2.99.29, sezione "WIRING" (testo verbatim, immagini omesse) -->

WIRING

This diagram shows pin mapping for the popular ESP32 DEV Board module.
(*) pins GPIO6 to GPIO11 are not available.

Annex 32, as it supports by default the M5stack wiring, assumes the following pins already allocated/dedicated

PIN    FUNCTION    DESCRIPTION
32    PWM BL TFT    Backlight TFT display
 33    RST TFT    RST pin TFT
 27    D/C TFT    D/C pin TFT
 14    CS TFT    CS pin TFT
 23    SPI MOSI    SPI MOSI pin (shared with SD and TFT)
 19    SPI MISO    SPI MISO pin (shared with SD and TFT)
 18    SPI SCK    SPI CLOCK pin (shared with SD and TFT)
  4    CS SDCARD    CS pin SDCARD
 0    CS TFT TOUCH    CS pin Touchscreen (from the TFT)

 3    RX0    Serial Port RX pin
 1    TX0    Serial Port TX pin

 25    SPEAKER    Speaker or mono audio output
 21    SDA I2C    I2C SDA pin
 22    SCL I2C    I2C SCL pin

 2    I2S DATA    Audio DAC I2S DATA pin
  5    I2S BCLK    Audio DAC I2S BCLK pin
 26    I2S LRCK    Audio DAC I2S LRCK pin
 16    PSRAM    Optional PSRAM
 17    PSRAM    Optional PSRAM

DIGITAL I/O

Pin numbers correspond directly to the ESP32 GPIO pin numbering.
The function of the pin (input / output) must be defined before using the function PIN.MODE as below :

To define the pin 5 as input :
PIN.MODE 5, INPUT

To define the pin 4 as input with a pullup:
PIN.MODE 4, INPUT, PULLUP

To define the pin 4 as input with a pulldown:
PIN.MODE 4, INPUT, PULLDOWN

To define the pin 2 as output
PIN.MODE 2, OUTPUT

To define the pin 2 as output open collector
PIN.MODE 2, OUTPUT, 1

Pins may also serve other functions, like Serial, I2C, SPI.
These functions are normally activated by the corresponding library.

The value from a pîn can be read as shown below :
A = PIN(5) ‘ read from GPIO5 pin

The pin value can be set as below
PIN(2) = 0 ‘ set 0 on the GPIO2 pin

The pin value (0 or 1) can also be easily toggled by subtracting it from 1 (because 1-0=1 and 1-1=0), eg:
PIN(2) = 1 - PIN(2) ‘ toggles the value of GPIO2 pin

This part is applicable only to the “classic” ESP32 as the other members of the family have different H/W characteristics and
Although pin numbers can be from 0 to 39, gpio pins 6 to 11 should not be used because they are connected to flash memory chips on most modules. Trying to use these pins as IOs will likely cause the
program to crash.

Pins 34 to 39 are INPUT only and cannot be configured as PULLUP or PULLDOWN.
Pins 0 to 33 can be INPUT, OUTPUT, INPUT, PULLUP or INPUT, PULLDOWN.
Note:
If the module is equipped with PSRAM, the gpio pins 16 and 17 are reserved and must not be used.

The command PIN.STRENGTH can be used to define the drive capability of the output pins from a scale from 0 to 3.
For example, the following command set the pin 15 with a drive capability of 2.

PIN.STRENGTH 15, 2
The ESP32 provides four drive strength levels for its GPIO pins:

   -    0: Weakest drive strength, approximately 5 mA.
   -    1: Low drive strength, approximately 10 mA.
   -    2: Medium drive strength, approximately 20 mA.
   -    3: Maximum drive strength, approximately 40 mA.

PIN SERIAL SHIFTING
Annex supports two commands for serially shifting data:
   - PIN.SHIFTOUT for sending data
   - PIN.SHIFTIN for receiving data.
Both commands allow control over bit order, bit count, and timing delays.
These commands are in particular useful to control external shift registers or simple SPI bus devices.

The PIN.SHIFTOUT command is used to send data out serially through a specified data pin. It shifts out data bits one at a time, synchronised with a clock signal. The command allows you to specify the
order in which bits are shifted (least significant bit first or most significant bit first), the number of bits to shift, and the timing delay between each bit. This command drives the data pin high or low according
to the current bit in the data, and toggles the clock pin to indicate when each bit should be read by the receiving device.

Syntax:

PIN.SHIFTOUT pin_data, pin_clk, data [, bit_order] [, nb_bits] [, delay_us]

Parameters:

   - pin_data:
          - Description: GPIO pin number used for the data line.
   - pin_clk:
          - Description: GPIO pin number used for the clock line that synchronises the data transfer.
   - data :
          - Description: Data to be shifted out.
   - Bit_order (optional):
          - Description: Specifies the bit order for shifting data. Possible values:
■ 0 (default) : LSBFIRST Least Significant Bit first.
■ 1    : MSBFIRST Most Significant Bit first.
   - Nb_bits (optional):
          - Description: Number of bits to shift out from the data. Default is 8 bits.
   - Delay_us (optional):
          - Description: Delay in microseconds between each bit shift. Default is 1 microsecond.

Details:

   - This command uses critical section management to ensure atomic operations during the data shift process. However, because it relies on software delays, the timing may not be very precise,
     particularly for delays shorter than 10 microseconds
   - Bit Order: The bit order determines whether the least significant bit (LSBFIRST) or the most significant bit (MSBFIRST) is shifted out first.
   - Number of Bits: Specifies how many bits from the data value will be shifted out. If not specified, the default is 8 bits.
   - Delay: Introduces a delay between the setting of the data pin and toggling of the clock pin to control the timing of the data shift.

Example:

 PIN.SHIFTOUT 13, 14, 0xFF   ' Shift out 8 bits from data 0xFF
 PIN.SHIFTOUT 13, 14, 0xFF, 1' Shift out 8 bits from data 0xFF with MSBFIRST
 PIN.SHIFTOUT 13, 14, 0xFFFF, 1, 16, 2 ' Shift out 16 bits from data 0xFFFF
 with MSBFIRST, 2 µs delay

The PIN.SHIFTIN function is used to receive data serially through a specified data pin. It shifts in data bits one at a time, using a clock signal to determine when to sample the data pin. Similar to
PIN.SHIFTOUT, it allows you to specify the bit order, the number of bits to shift, and the timing delay between each bit. This function reads the state of the data pin in sync with the clock signal, capturing
each bit as it arrives and storing it in a variable.

Syntax:

PIN.SHIFTIN( pin_data, pin_clk [, bit_order] [, nb_bits] [, delay_us] )

Parameters:

   - pin_data:
          - Description: GPIO pin number used for the data line.
   - pin_clk :
          - Description: GPIO pin number used for the clock line that synchronises the data reading.
   - Bit_order (optional):
          - Description: Specifies the bit order for shifting data. Possible values:
■ 0 (default) : LSBFIRST Least Significant Bit first.
■ 1    : MSBFIRST Most Significant Bit first.
   - Nb_bits (optional):
          - Description: Number of bits to read from the data line. Default is 8 bits.
   - Delay_us (optional):
          - Description: Delay in microseconds between each bit read. Default is 1 microsecond.

Details:

     - This command uses critical section management to ensure atomic operations during the data shift process. However, because it relies on software delays, the timing may not be very precise,
       particularly for delays shorter than 10 microseconds
     - Bit Order: Determines whether the least significant bit (LSBFIRST) or the most significant bit (MSBFIRST) is read first.
     - Number of Bits: Specifies how many bits will be read from the data line. If not specified, the default is 8 bits.
     - Delay: Introduces a delay between each bit read, allowing for control over timing and synchronisation.

Example:

    A = PIN.SHIFTIN(21, 22) ' Shift in 8 bits from data pin 21 with clock pin 22
    B = PIN.SHIFTIN(13, 14, 1) ' Shift in 8 bits from data pin 13 with clock pin
    14, reading MSBFIRST
    C = PIN.SHIFTIN(13, 14, 1, 16, 2) ' Shift in 16 bits from data pin 13 with
    clock pin 14, reading MSBFIRST, 2 µs delay

PIN INTERRUPTS
The INTERRUPT command permits to trigger an event when the signal on an input pin changes.
The interrupt is triggered BOTH when the signal goes from LOW to HIGH and HIGH to LOW.
Therefore a momentary pulse actually generates 2 interrupts which need testing for Hi or Lo as appropriate.
Example:

    pin.mode 12, input   ' set pin 12 as input
    interrupt 12, change_input ' set interrupt on pin 12

    wait

    change_input:
    if pin(12) = 0 then return   ' if the pin is low, returns back
    print "The pin changed to HIGH"
    Return

It is possible to add an optional parameter, mode, that specify if the interrupt must be generated on the rising edge, the falling edge or on change:
Syntax:
INTERRUPT pin_no, {OFF | label} [, mode]

Parameters:
- pin_no: The input pin number for which the interrupt is being defined. It must be an integer value ranging from 0 to the maximum pin number supported by the specific variant of the ESP32 (-s2, -c3, -s3).
- label: The branch label to which the program will jump when the designated input pin signal changes. It must be a valid label in the program's context.
- OFF: Use this keyword to remove the interrupt associated with the specified input pin.
- mode (optional): An integer parameter or keyword specifying the trigger condition for the interrupt. It can take one of the following values:
  - 1, RISING: Rising edge trigger
  - 2, FALLING: Falling edge trigger
  - 3, CHANGE: Any change in signal trigger (default if 'mode' parameter is omitted)

Examples:
   - To set up an interrupt that jumps to the 'PIN5_CHANGE' label when a rising edge is detected on pin 5:

INTERRUPT 5, PIN5_CHANGE, RISING

     -     To remove the interrupt associated with pin 5:
INTERRUPT 5, OFF

     -     To set up an interrupt that jumps to the 'PIN13_TRANSITION' label when any change is detected on pin 13:
INTERRUPT 13, PIN13_TRANSITION , CHANGE

     -     To set up an interrupt without specifying the trigger mode (defaulting to any change in signal) that jumps to the 'PIN7_UPDATE' label when pin 7 signal changes:
INTERRUPT 7, PIN7_UPDATE

Note:
   - Interrupts can provide a way to respond to external events asynchronously.
   - The optional 'mode' parameter allows you to customize the trigger condition for the interrupt to match your specific application requirements.
The input pin (pin_no) must be previously configured as an input before setting up the interrupt.
Ensure that the specified 'pin_no' and 'label' are valid within the scope of your program.
The maximum pin number supported by the ESP32 variant should be considered based on the specific model (-s2, -c3, -s3).

Analog inputs
Annex32 has 8 ADC pins with 12 bits resolution which are available to users.
The function ADC(pin) can be used to read voltage on the pins defined in the table below.

GPIO Pins Available as Analog Input
32    33    34    35    36    37    38    39

To read the voltage applied at the pin, the function ADC can be used as below :

print ADC(39)' read voltage from the pin 39

The voltage range is 0 ... 3.3V and the corresponding range returned by the function is 0 … 4095.

NOTE: When using the function ADC, the pin is automatically configured as an Analog Input

TOUCH inputs
Annex32 supports an additional ESP32 feature, the capacitive touch.
With this feature, it is possible to activate inputs with your fingers with just one wire attached to the pin.
The function PIN.TOUCH(pin) can be used to read the touch value on the pins defined in the tables below.

ESP32 “classic”
GPIO Pins Available as Touch Input
0    2    4    12    13    14    15    27    32    33

The function PIN.TOUCH(pin) returns a value that drops as soon as the pin is touched.
Normal values are around 70 when not touched and lower than 20 when touched.

ESP32-C3
This variant does not support capacitive touch inputs.

ESP32-S2 and ESP32-S3

GPIO Pins Available as Touch Input
1    2    3    4    5   6    7     8    9     10    11    12    13    14
The function PIN.TOUCH(pin) returns a value that increases as soon as the pin is touched.

ESP32-P4
GPIO Pins Available as Touch Input
2    3    4    5   6    7    8     9     10    11    12    13    14    15
The function PIN.TOUCH(pin) returns a value that increases as soon as the pin is touched.

'Pin Touch example
'Place a wire on pin 13 and look how the value changes when touching it
while 1
  print pin.touch(13)
  pause 100
wend
end

Analog outputs (ESP32 and ESP32-S2 only)
The classic ESP32 has 2 DAC output pins with 8 bits resolution which are available to users.
This function is available only on the pin GPIO25 and GPIO26
The ESP32-S2 also has 2 DAC output pins with 8 bits resolution available only on the pins GPIO17 and GPIO18

The function PIN.DAC pin, value can be used to set the output voltage on the pin.

The output voltage is approximately 0V @ value=0 and 3.3V @ value=255

'DAC output example
PIN.DAC 25, 128 'Set the pin 25 at ~1.65V
PIN.DAC 26, 64 'Set the pin 26 at ~0.82V

NOTE: When using the command PIN.DAC, the pin is automatically configured as an Analog Output.
