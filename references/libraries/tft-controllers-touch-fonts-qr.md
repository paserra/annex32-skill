<!-- Annex32 manuale 2.99.29, sezione "TFT DISPLAY ILI9341" (testo verbatim, immagini omesse) -->

TFT DISPLAY ILI9341
A TFT Display based on chipset ILI9341 can be connected to the module using the SPI interface.
These displays are available on Ebay at different sizes from 2.2” to 3.2” and are very cheap.
The resolution of the display is 320 x 240 pixels with 65K colors.
They can also include a touchscreen controller to receive positional feedback via the SPI interface.
The model shown below is a 2.8” and contains an interface for the Touch Screen.
As the interface is SPI, the display requires at least 5 pins when connected as a display only and 6 when the touch screen is enabled.
Additionally these displays also include a reader that can be used to connect an SDCARD to the module.

The image below shows an 2.8” display provided with touch screen interface:

These displays have a little jumper zone (J1) that must be solder-bridged if powering the module from 3.3V else it will be configured to work at 5v.

Wiring with touch and SDCARD

In order to use the TFT, the first step is to initialise the Display
This can be done with the following commands :
TFT.INIT Orientation

Orientation is a number between 0 and 3 specifying the TFT orientation:

0    Portrait

1    Landscape

2    Portrait reversed

3    Landscape reversed

The display is initialised, by default, at 40MHz (40 000 000) but many displays can also work at 80Mhz.
This can be changed with the command
TFT.SETFREQ 80000000
Increasing the speed at 80 Mhz improve the performances of the display but this does not work for all the displays (for example does not works for the M5Stack)

The display can then be cleared with the command
TFT.FILL color

The display is now ready to receive drawing commands.

The list of commands and functions available is described further below in the Chapter “Lovyan GFX”

The color is defined as a number between 0 and 65535; this corresponds to the color format named 565 where 5 bits are dedicated to Red, 6 to green and 5 to blue.
The function TFT.RGB permits to specify the R,G,B components as numbers from 0 to 255.
For example the function TFT.RGB(255,0,0) defines the color RED and TFT.RGB(0,255,0) defines the color green.

It is also possible to define a color giving directly its name.
The function is TFT.COLOR(colorname)
Colorname can be :

BLACK    NAVY    DARKGREEN    DARKCYAN

MAROON    PURPLE    OLIVE    LIGHTGREY

DARKGREY    BLUE    GREEN    CYAN

RED    MAGENTA    YELLOW    WHITE

ORANGE    GREENYELLOW    PINK    BROWN

GOLD    SILVER    SKYBLUE    VIOLET

Optionally it is also possible to define the color directly with its name even without using the TFT.COLOR syntax.
For sake of clarity this shows all the possible ways to define the same color :
TFT.FILL 0
Or
TFT.FILL TFT.RGB(0, 0, 0)
Or
TFT.FILL TFT.COLOR(black)
Or
TFT.FILL black

The same logic can be applied for any command requiring a color such as
TFT.TEXT.COLOR red

However, TFT.COLOR(colorname) can be used into regular expressions as it returns the numeric value of the color whilst the colorname itself can be used only as argument in the functions that
require a color.

For example
Col = TFT.COLOR(red) + TFT.COLOR(blue)
Is a valid expression

but
Col = Red + blue
Is not a valid expression.

The backlight of the display is controlled using a PWM output on the pin defined in the configuration of the module. By default, for the classic ESP32, it is assigned to GPIO32.
The command TFT.BRIGHTNESS value (from 0 to 255) can be used to control the luminosity.

Look at the documentation for the details of each command.

Example :
Tft.init 1
tft.fill 0
for r = 0 to 30000 step 0.02
 d=r/6
 s=sin(r)*sin(5*r+d)*140+160
 c=cos(r)*sin(5*r+d)*100+120
 tft.circle s,c,10,rnd(65535),1
next r

It is also possible to save (dump) the content of the screen into a file on the disk (LFS or SDCARD).
Note: This will not work for all modules/TFTs because some do not allow reading through the SPI input bus or simply because the SPI input is not wired to the TFT.
This is the case, in particular, for the M5Stack.

The command is
TFT.SAVE “/dumpfile.bmp”.
The file will be stored in .BMP format.

TFT DISPLAY ILI9163
A TFT Display based on chipset ILI9163 can be connected to the module using the SPI interface.
These displays are available on Ebay in different sizes and are very cheap.
The model shown below is a 1.8” with a resolution of 160 x 128 pixels with 65K colors.

As the interface is SPI, the display requires at least 5 pins.
Additionally these displays also include a card reader that can be used to connect an SDCARD to the module.

These displays have a little jumper zone (J1) that must be solder-bridged if powering the module from 3.3V else it will be configured to work at 5v.

TFT DISPLAY ILI9486
A TFT Display based on chipset ILI9486 can be connected to the module using the SPI interface.
These displays are available on Ebay with a size of 3.5” and are quite cheap.
The resolution of the display is 480 x 320 pixels with 65K colors.
They can also include a touchscreen controller to receive positional feedback via the SPI interface.
As the interface is SPI, the display requires at least 5 pins when connected as a display only, and 6 when the touch screen is used.
This display is a great option compared to the ILI9341 as the higher resolution enables the creation of nicer GUI pages with a better touchscreen interaction.
These displays have a connector adapter for the Raspberry Pi but can easily be used with Annex.
They are built on the Waveshare design and use a 16 bit serial interface based on the 74HC04, 74HC4040 and 2 x 74HC4094 logic chips.
The SPI max speed for these displays is 20Mhz.
This display is configured to be supplied with 5V so the Voltage regulator must be bypassed (solder- bridged) if it is supplied with 3.3V.

TFT DISPLAY ILI9481
A TFT Display based on chipset ILI9481 can be connected to the module using the SPI interface.

These displays are available on Ebay with a size of 3.5” and are quite cheap.
The resolution of the display is 480 x 320 pixels with 65K colors.
They can also include a touchscreen controller to receive positional feedback via the SPI interface.
As the interface is SPI, the display requires at least 5 pins when connected as a display only, and 6 when the touch screen is used.
This display is a great option compared to the ILI9341 as the higher resolution and the quite large size of the screen enables the creation of nicer GUI pages with a better touchscreen interaction.
In addition it shares the same connector pinout with the ILI9341 modules so can then be used on PCBs already designed for the ILI9341.
The SPI max speed for these displays is 10 Mhz so it is quite slow.
Additionally these displays also include a reader that can be used to connect an SDCARD to the module.

TFT DISPLAY ILI9488
A TFT Display based on chipset ILI9488 can be connected to the module using the SPI interface.
These displays are available on Ebay with a size of 3.5” and are quite cheap.
The resolution of the display is 480 x 320 pixels with 65K colors.
They can also include a touchscreen controller to receive positional feedback via the SPI interface.
As the interface is SPI, the display requires at least 5 pins when connected as a display only, and 6 when the touch screen is used.
This display is a great option compared to the ILI9341 as the higher resolution and the quite large size of the screen enables the creation of nicer GUI pages with a better touchscreen interaction.
In addition it shares the same connector pinout with the ILI9341 modules so can then be used on PCBs already designed for the ILI9341.
The SPI max speed for these displays is 40 Mhz.
Additionally these displays also include a reader that can be used to connect an SDCARD to the module.

TFT DISPLAY ST7735
A TFT Display based on chipset ST7735 can be connected to the module using the SPI interface.
These displays are available on Ebay in different sizes and resolutions and are very cheap.
Because there are many variants of this display, Annex32 supports 8 different ST7735 settings in the config menu. You should try all of them until you find the one that matches your display.
The model shown below is a 0.96” with a resolution of 160 x 80 pixels with 65K colors.

As the interface is SPI, the display requires at least 5 pins.
The backlight signal is not mandatory (the LED pin can be put to +3.3V for max intensity).

TFT DISPLAY ST7796
A TFT Display based on chipset ST7796 can be connected to the module using the SPI interface.
These displays are available on Ebay with a size of 4.0” and are quite cheap.
The resolution of the display is 480 x 320 pixels with 65K colors.
They can also include a touchscreen controller to receive positional feedback via the SPI interface.
As the interface is SPI, the display requires at least 5 pins when connected as a display only, and 6 when the touch screen is used.
This display is a great option compared to the ILI9341 as the higher resolution and the quite large size of the screen enables the creation of nicer GUI pages with a better touchscreen interaction.
In addition it shares the same connector pinout with the ILI9341 modules so can then be used on PCBs already designed for the ILI9341 and is very fast as it can be used at 80Mhz.
Additionally these displays also include a reader that can be used to connect an SDCARD to the module.

These displays have a little jumper zone (J1) that must be solder-bridged if powering the module from 3.3V else it will be configured to work at 5v.

These displays have a design fault, a diode is fitted inline with the TFT_CS line, this allows the CS line to be pulled low but only parasitic currents pull it high (aided slightly by diode capacitance on a rising
edge). Since CS tends to stick low the SDO line never tristates and the touch controller driver is too weak to overcome the TFT drive output. This diode must be removed and replaced with a link and so it
can tristates the SDO output as it should (see image below)

TFT DISPLAY ST7789
A TFT Display based on chipset ST7789 can be connected to the module using the SPI interface.
These displays are available on Ebay in different sizes and resolutions and are very cheap.
Because there are many variants of this display, Annex32 supports 5 different ST7789 settings in the config menu. You should try all of them until you find the one that matches your display.
The supported resolutions are :
240 x 240, 135 x 240, 240 x 280, 172 x 320 and 170 x 320.

As the interface is SPI, the display requires at least 5 pins.
The backlight signal is not mandatory (the LED pin can be put to +3.3V or left open for max intensity).

The model shown below is a 1.3” with a resolution of 240x 240 pixels with 65K colors.
The particularity of this display is that it does not have the CS signal so it is always active.
This means that it cannot share the SPI bus with other devices (such as the SD Card).
For motivated people, there is an instructable that explains how add the CS signal
https://www.instructables.com/Adding-CS-Pin-to-13-LCD/

TBD - schematics

OLED DISPLAY SSD1351 RGB
A OLED Color Display based on chipset SSD1351 can be connected to the module using the SPI interface.
These modules have a very sharp image and high brightness but are not very cheap.

As the interface is SPI, the display requires at least 5 pins.
The backlight signal is not present and is not required.

The model shown below is a 1.5” with a resolution of 128 x 128 pixels with 65K colors.

TBD - schematics

TFT DISPLAY GC9A01
A TFT Display based on chipset GC9A01 can be connected to the module using the SPI interface.
These are easily available as a 1.28” round displays with a resolution of 240 x 240.

As the interface is SPI, the display requires at least 5 pins.
The backlight signal is not mandatory (the LED pin can be put to +3.3V or left open for max intensity).

TBD - schematics

TouchScreen
The touchscreen functionality allows detecting the position of the point pressed on the screen.
Both resistive and capacitive controllers are supported.

Support is included for the following touchscreen controllers:
   - XPT2046 (using the SPI bus)
   - GT911 (using the I2C bus)
   - FT5X06 (using the I2C bus)

The touchscreen controller can be selected via the web configuration page.

For the XPT2046 controller using the SPI bus, its pins are shared with those of the TFT display.
Therefore, only the chip select (named TOUCH in the config page) pin for the touch controller needs to be defined (with some exceptions for specific modules that are handled differently).
For controllers using the I2C bus, the corresponding I2C pins must be specified in the configuration page.

TouchScreen - Resistive
The touchscreen functionality permits to get the position of the point pressed on the screen.
The support is based on the chip XPT2046 that is connected using the bus SPI.
It is associated with the event OnTouch and the functions TOUCH.X , TOUCH.Y and TOUCH.Z.
The touchscreen must be calibrated before first use, and also if TFT.init orientation is changed.
This can be done with the command TOUCH.CALIB
The user will be asked to click on the 4 crosses for the calibration.
The calibration result will be stored permanently inside the module and will not be required to do anymore.

There are 2 commands to read the touchscreen :
TOUCH.READ -> read the touchscreen position calibrated
TOUCH.RAW -> read the touchscreen without calibration

There are 4 additional commands to setup / customise the touchscreen :
TOUCH.RESET -> reset the specific H/W setup for the module ESP32-2432S
TOUCH.THRESHOLD value -> set the threshold sensitivity value (default 350)
TOUCH.AVERAGE value -> set the average value (default 50)
TOUCH.DELAY value -> set the delay value (default 30)
Note: these values are stored permanently inside the module and will not be required to do anymore

There are 3 functions :
TOUCH.X -> returns the X position
TOUCH.Y -> returns the Y position
TOUCH.Z -> returns the touched status (if 1 means touched)

Example:
OnTouch touchme
wait

touchme:
  touch.read 'Read the calibrated position
  print "touched", touch.x, touch.y, touch.z
return

TouchScreen - Capacitive
The touchscreen functionality permits to get the position of the point pressed on the screen.
The support is based on the chip GT911 that is connected using the bus I2C.
It is associated with the event OnTouch and the functions TOUCH.X , TOUCH.Y and TOUCH.Z.

Before use the touchscreen, the following commands are required:

OPTION.TOUCH 1 'Select the capacitive controller
I2C.SETUP 19, 20 'Set the pins for the I2C bus
'initialise the capacitive touch; the optional rotation can be from 0 to 3
TOUCH.INIT [rotation]
The commands to read the touchscreen is:
TOUCH.READ -> read the touchscreen position calibrated

There are 3 functions :
TOUCH.X -> returns the X position
TOUCH.Y -> returns the Y position
TOUCH.Z -> returns the touched status (if 1 means touched)

Example:
OPTION.TOUCH 1 'Select the capacitive controller
I2C.SETUP 19, 20 'Set the pins for the I2C bus
touch.init 'initialise the capacitive touch
OnTouch touchme
wait

touchme:
  touch.read 'Read the calibrated position
  print "touched", touch.x, touch.y, touch.z
return

TFT FONTS
Several text fonts are available to be used for the TFT.

The commands are :
TFT.TEXT.FONT font_number
TFT.TEXT.SIZE font_size
TFT.LOADFONT "filename" [, 1 | 2 | 3 | 4 | 10 | 11 | 12 | 13]
TFT.PRINT expression [[,; ]expression] ...
TFT.TEXT.DRAW "text", x, y [font]
TFT.TEXT.ALIGN alignment
TFT.TEXT.PADDING width

There are actually 8 fonts installed as shown in the pictures below as shown on the TFT at 320x240.

The fonts 6 to 8 have only a limited set of characters as shown in the pictures.
The font 3 and 5 are the same as the font1 but just increased in size.

The size of the characters can be controlled for any font using the command TFT.TEXT.SIZE font_size.
This is essentially a multiplying coefficient that is applied to the font.

For example the font 7 with TFT.TEXT.SIZE 2 will be drawn as below

It is important to note that, except for the font 1, the 3 and 5, the character spacing is not fixed as the fonts are not monospace but proportional.

In addition to these fonts available by default, it is possible to load dynamically up to 4 new fonts from file.
These will be loaded into the RAM and available as font 10,11, 12 and 13.

The fonts available are essentially all the freefonts available in the Adafruit_GFX library format simply converted in binary ready to be loaded into Annex.
The list is very long (~50) and many others can be also included after conversion.
A dedicated web site is available for the conversion directly in the right format:
https://www.cicciocb.com/FontConverter/

To load a new font the command is :
TFT.LOADFONT “filename” [,slot]
Where ‘slot ‘ can be 1 (default), 2, 3 or 4 (they can also be from 10 to 13 for the same result)
For example, to load the font “Orbitron_Light_32” and the font “Yellowtail_32” :
TFT.LOADFONT “/fonts/Orbitron_Light_32.bin”, 1
TFT.LOADFONT “/fonts/Yellowtail_32.bin”, 1

The result will be :

The text can be printed with or without a background (in transparent mode), useful to superimpose the text over an image.

This is controlled using the command TFT.TEXT.COLOR text_color [, background_color]
If the background_color is not specified, the text will be printed without background.
NOTE : the freefonts loaded from file will always be “transparent” independently of the text color setting.

The text can be printed using 2 commands :
TFT.PRINT expression [[,; ]expression] …

and
TFT.TEXT.DRAW "text", x, y [font]

TFT.PRINT works in the same way as the serial print command, including all the options, and prints the text at the position previously defined by the command TFT.TEXT.POS x, y
As soon as the text is printed, the position is automatically advanced on the next line or held on the same line if the ; is attached at the end of the command.
It also has the advantage to wrap the text automatically on the next line as soon as it goes out of the screen.

However, this command is not very flexible and is not adapted for text that changes dynamically.

On the other hand, the command TFT.TEXT.DRAW is much more flexible as it enables a strict control on the text to be drawn.
It rely on 2 other commands :
TFT.TEXT.ALIGN alignment
This command defines the alignment of the text to be drawn, in relationship with the coordinates of the point defined in the command TFT.TEXT.DRAW
The table below shows all the possible alignments

VALUE    KEYWORD    ALIGNMENT
0    ALIGN_TOP_LEFT    Top left
1    ALIGN_TOP_MID    Middle of top
2    ALIGN_TOP_RIGHT    Top right
3    ALIGN_MID_LEFT    Middle of left side
4    ALIGN_MID_MID    Center
5    ALIGN_MID_RIGHT    Middle of the right side
6    ALIGN_BOT_LEFT    Bottom left
7    ALIGN_BOT_MID    Middle of bottom
8    ALIGN_BOT_RIGHT    Bottom right

TFT.TEXT.PADDING width
This command defines the minimal width of the text to be drawn, useful to overprint and erase old text or numbers.

TFT.TEXT.DRAW "text", x, y [,font]
This command draws a text at the position defined by x and y using the optional font defined or the font defined with the command TFT.TEXT.FONT.
The text is drawn using the alignment defined with the command TFT.TEXT.ALIGN

QR CODES
TFT.QRCODE "message", x, y, width [,version]
This command draws a text message on the TFT as QR CODE that can be read using a mobile phone simply taking a picture of the image shown on the display.
