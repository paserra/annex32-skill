<!-- Annex32 manuale 2.99.29, sezione "TM1637 display module" (testo verbatim, immagini omesse) -->

TM1637 display module
A display module based on the chipset TM1637 with 4 7-segments display can be connected to the module.
These modules are very cheap and available on Ebay at around 1€.
This picture shows a module with 4 digits at 0.36”.

The following picture shows another module with 4 digits at 0.56”.

The following picture shows another module with 6 digits at 0.56”.

Notice that some modules have the “colon” points in the middle, some have the decimal points and some other have 6 digits including the decimal points

The connection is very simple, just 2 pins and the power supply are required.

Even if the protocol is very similar to the I2C, it is quite different, so the I2C pins used for other I2C devices cannot be shared as this will conflict.

Available Instructions are:
TM1637.SETUP data_pin, clock_pin [, bit_delay] [, display_type]
TM1637.PRINT msg$ [, brightness]

To use it, is very simple.
First initialise the display with the command TM1637.SETUP
With the wiring above, the command must be :
TM1637.SETUP 15, 16
Note that some modules may already include i2c pullup resistors on board (so simply try first without).
It is important to highlight that some display modules may have a capacitor on the input pins.
In that case it will require an extra parameter (bit_delay) at the end of the setup command.
This value can be experimentally found, but a value of 100 should be appropriate for all the modules.
Example : TM1637.SETUP 15 16, 100
If a “6 digits display” must be connected, another extra parameter (display_type) is required.
Example : TM1637.SETUP 15 16, 100, 1
The display can be used with the command TM1637.PRINT msg$ [, brightness]
Where
msg$ is a text string that contains the message to show
brightness defines the luminosity of the display from 0 (OFF) to 7 (MAX); if omitted the value is 7

All ASCII characters can be used but will be shown within the limitation of the 7 segments of the display.
The decimal point and the colon (:) are automatically managed so, to print 12:34 on the display, simply use
TM1637.PRINT "12:34" or TM1637.PRINT "1.234"

Example
TM1637.SETUP 15, 16, 100
For i = 0 to 9999
  TM1637.PRINT str$(i), 4
Next i

TM1638 display module
A display module based on the chipset TM1638 with 8 7-segments display can be connected to the module.
These modules provide 8 LEDs, 8 Digits and 8 Keypad Interface.
These modules are very cheap and available on Ebay at around 2€.
This picture shows a module with 8 digits at 0.36”, 8 leds and 8 buttons

The connection requires 3 pins plus the power supply.

Available Instructions are:
TM1638.BUTTONS
TM1638.PRINT msg$ [, brightness ]
TM1638.SETUP data_pin, clock_pin, strobe_pin
TM1638.LEDS val

To use it is very simple.
First initialise the display with the command TM1638.SETUP data_pin, clock_pin, strobe_pin
With the wiring above, the command must be :
TM1638.SETUP 21, 22, 15
The display can then be used with the command TM1638.PRINT msg$ [, brightness ]
Where

msg$ is a text string that can contain up to 8 chars ,
brightness defines the luminosity of the display from 0 (OFF) to 15 (MAX); if omitted the value is 15
All ASCII characters can be used but will be shown within the limitation of the 7 segments of the display.

Example
TM1638.SETUP 21, 22, 15
For i = 0 to 9999
  TM1638.PRINT str$(i)
Next i

As the module also contains 8 leds, it is possible to control them using the command TM1638.LEDS val.
val is a 8 bit number where each bit is associated to a led.
Example

TM1638.SETUP 21, 22, 15
For i = 0 to 255
  TM1638.LEDS i
Next i

It is also possible to get the status of the buttons with the function TM1638.BUTTONS
Example
TM1638.SETUP 21, 22, 15
For i = 0 to 5000
  Print TM1638.BUTTONS
Next i

MAX7219 8-Digits 7-segment display
A display module based on the chipset MAX7219 with 8 7-segments display can be connected to the module.
These modules provides 8 Digits 7-segments display including dot points.
These modules are very cheap and available on Ebay at around 2€.
This picture shows a module with 8 digits at 0.36”.

The wiring is done using the SPI bus plus a dedicated CS pin.

Available Instructions are:
MAXDISPLAY.SETUP CS_pin
MAXDISPLAY.PRINT msg$ [,brightness]

To use it is very simple.
First initialise the display with the command MAXDISPLAY.SETUP CS_pin
With the wiring above, the command must be :
MAXDISPLAY.SETUP 15
The display can then be used with the command MAXDISPLAY.PRINT msg$ [,brightness]
Where
msg$ is a text string that can contains up to 8 chars ,
brightness defines the luminosity of the display from 0 (OFF) to 15 (MAX); if omitted the value is 15
All ASCII characters can be used but will be shown within the limitation of the 7 segments of the display.

Example

MAXDISPLAY.SETUP 15
For i = 0 to 9999
  MAXDISPLAY.PRINT str$(i)
Next i

MAX7219 Dot Matrix Display
It is also possible to connect dot matrix modules based on the chipset MAX7219.
These modules contain 4 8x8 dot matrix displays each one with a dedicated MAX7219 chip.
These modules can be chained in order to compose a larger display.
The picture shows a module available on Ebay at around 5€.

The wiring is done using the SPI bus plus a dedicated CS pin.

Available Instructions are:
MAXSCROLL.SETUP nb_devices, CS_pin
MAXSCROLL.PRINT msg$
MAXSCROLL.NEXT msg$
MAXSCROLL.TEXT msg$
MAXSCROLL.SHOW position [, brightness]
MAXSCROLL.SCROLL [brightness]
MAXSCROLL.OSCILLATE [brightness]

To use it, the first command required is the setup of the display.
This can be done with the command MAXSCROLL.SETUP nb_devices, CS_pin.
The first argument defines the number of 8x8 displays connected; using the module shown above, the number is 4.
The 2nd argument defines the pin used for the CS signal; using the schematic shown above the pin is 15 (GPIO15). In our case the command must be :
MAXSCROLL.SETUP 4, 15

The text can then be set on the display with 3 different commands :
            1. MAXSCROLL.PRINT msg$
            2. MAXSCROLL.NEXT msg$
            3. MAXSCROLL.TEXT msg$
The first will set the text that will be shown at the beginning, the 2nd will set the text that will be shown when the first one will be scrolled out of the display and the 3rd will permit to modify immediately the
text shown.

For example,
MAXSCROLL.PRINT "Hello"
MAXSCROLL.NEXT "Friend"

Will permit to show “Hello” at the beginning; then as soon as “Hello” is scrolled out of the screen, the text “Friend” will be shown and it will scroll on the display forever until the next execution of the
command MAXSCROLL.NEXT msg$

The command MAXSCROLL.TEXT msg$ will permit to modify the text during the scrolling sequence, useful for “dynamic” messages (i.e time/date information).

The command MAXSCROLL.SHOW position [, brightness] will permit to move the text in a given position.
The position 1 is the rightmost line of the display, and increasing this value will move the text more to the left.
Optionally it is possible to define the brightness of the display.

The last set of commands is composed of
           1. MAXSCROLL.SCROLL [brightness]
           2. MAXSCROLL.OSCILLATE [brightness]

The first will permit to scroll the text from the right to the left and, when the text will be completely scrolled out, it will restart again with the same text or, if defined, with the text set with the command
MAXSCROLL.NEXT.

The 2nd will permit to scroll the text from the right to the left and, when the text will be completely scrolled out, it will be scrolled back in the opposite direction until it will reach the initial position, then the
process will restart again.

These 2 commands have an optional parameter permitting to define the luminosity of the display in a range from 0 (min) to 15 (max); the default value is 0.

As the message requires a continuous scrolling, these commands must be called on a timed interval (using a timer).

Let us show an example using the SCROLL command
'Set 4 8x8 displays with GPIO15 as CS pin
MAXSCROLL.SETUP 4, 15
'Set the first message as the current time
MAXSCROLL.PRINT TIME$
'Set the second message as the current date
MAXSCROLL.NEXT DATE$
'Set the refresh rate of the display (50 msec) - lower values -> scroll faster
TIMER0 50, SCROLLME
WAIT

SCROLLME:
 'Scroll the display with an intensity of 5
 MAXSCROLL.SCROLL 5
RETURN

This is another example using the OSCILLATE command:
'Set 4 8x8 displays with GPIO15 as CS pin
MAXSCROLL.SETUP 4, 15
'Set the message
MAXSCROLL.PRINT "Hello World"
'Set the refresh rate of the display (50 msec) - lower values -> scroll faster
TIMER0 50, SCROLLME
WAIT

SCROLLME:
 'Oscillate the display with an intensity of 5
 MAXSCROLL.OSCILLATE 5
RETURN
