<!-- Annex32 manuale 2.99.29, sezione "LCD DISPLAY USING I2C" (testo verbatim, immagini omesse) -->

LCD DISPLAY USING I2C
An LCD display can be connected to the module using I2C interface.
These displays are very cheap and available on Ebay at less than 4€.
This picture shows an LCD with 4 lines at 20 characters per line.

In general these displays are based on the chip HD44780 and work with a parallel interface.
Because the number of pins available on the ESP module is very limited, there is an additional module (usually supplied with the display) which allows connection using the 2-wire I2C bus.

This picture shows the module (generally soldered in the back of the display) enabling the I2C connection.

These modules are based on the chip PCF8574 and have the following relationship between the display pins and the bits of the PCF8574:

PCF8574 BIT    LCD SIGNAL    PCF8574 BIT    LCD SIGNAL
BIT 0    RS    BIT 4    D4
BIT 1    RW    BIT 5    D5
BIT 2    E    BIT 6    D6
BIT 3    BACKLIGHT    BIT 7    D7

However, this mapping is managed directly into the ESP module so you don’t need to worry about it.
The only important information is the I2C address of the display which may change depending on the card.
The connection is very simple, just 2 pins for the I2C and the power supply are required.

An important point is that the display must be powered with 5V because it will not work at 3.3 V.

In order to use the LCD, there are 2 steps :
    - Initialise the I2C bus
    - Init the display
This can be done with the following commands :

I2C.SETUP 21, 22 ' set I2C port on pins 21 and 22
LCD.INIT 63, 20, 4 ‘ init an LCD at address 63 (3F in hex) with 20 characters per line and 4 lines

After these 2 lines, there are 2 additional commands available :

LCD.CLS ‘ clear the screen of the LCD
LCD.PRINT x, y, text$ ‘ print a text on the LCD at the position (x, y)

Example:
I2C.SETUP 21, 22 ' set I2C port on pins 21 and 22
'init an LCD at address 63 (3F in hex) with 20 characters per line and 4 lines
LCD.INIT 63, 20, 4
LCD.CLS ' clear the screen of the LCD
'print a message on the LCD at the first char of the first line
LCD.PRINT 1, 1, "HELLO WORLD"

In addition it is possible to control the backlight of the display using the functions
LCD.OFF    ' turns OFF the backlight of the LCD
LCD.ON    ' turns ON the backlight of the LCD

The LCD has the capability to hold 8 custom characters identified as the ASCII chars from 0 to 7.
The command LCD.CUSTOM char, array() enables to define these custom characters.

For example, to define the custom char 2 :
dim a(8) = 0, 0, 10, 21, 17, 10, 4, 0 'these are 8 bytes defining the 8 rows
LCD.CUSTOM 2, a() 'set the character 2
LCD.PRINT 1,1, CHR$(2) ' print the char

Finally the command LCD.WRITE char enables to print a single char;
It enables, in particular, to print the character 0 (that is ignored in LCD.PRINT).

For example, this program :
I2C.SETUP 4, 5 'set I2C port on pins 4 and 5
'init an LCD at address 63 (3F in hex) with 20 characters per line and 4 lines
LCD.INIT 63, 20, 4
LCD.CLS ' clear the screen of the LCD
'print a message on the LCD at the first char of the first line
LCD.PRINT 1, 1, "HELLO WORLD"
'Create 8 custom chars
dim a(8) = 0, 0, 10, 21, 17, 10, 4, 0 'Heart
LCD.CUSTOM 0, a()
dim a(8) = 0, 0, 10, 31, 31, 14, 4, 0 'Heart filled
LCD.CUSTOM 1, a()
dim a(8) = 0, 10, 0, 0, 17, 14, 0, 0 'smile
LCD.CUSTOM 2, a()
dim a(8) = 0, 10, 0, 0, 14, 17, 0, 0 'sad
LCD.CUSTOM 3, a()
dim a(8) = 0, 14, 17, 17, 17, 10, 10, 27 'omega
LCD.CUSTOM 4, a()
dim a(8) = 4, 14, 31, 4, 4, 4, 4, 4 'arrow up
LCD.CUSTOM 5, a()
dim a(8) = 4, 4, 4, 4, 4, 31, 14, 4 'arrow down
LCD.CUSTOM 6, a()
dim a(8) = 0, 4, 10, 17, 10, 4, 0, 0 'diamond
LCD.CUSTOM 7, a()

LCD.print 1 ,2, "" 'set the cursor on the 2nd line
'Print the 8 custom chars
for z = 0 to 7
  LCD.WRITE z
next z

Will give this result on the LCD:

The custom characters can be created online using this website https://maxpromer.github.io/LCD-Character-Creator/

For example, the char defined in the image, can be defined in annex as below :

dim a(8) = &h04, &h0E, &h1F, &h04, &h04, &h1F &h0E, &h04
LCD.CUSTOM 3, a()

OLED DISPLAY
An OLED display can be connected to the module using I2C interface.
These displays are very cheap and available on Ebay at less than 3€.
This picture shows an OLED with 128 x 64 pixels monochrome but the size is only 0.96".

This display is based on the chipset SSD1306

It is also possible to use a display based on the chipset SH1106.
The connection is very simple, just 2 pins for the I2C and the power supply are required.

In order to use the OLED, there are 2 steps :
    - Initialise the I2C bus
    - Init the display
This can be done with the following commands :

I2C.SETUP 21, 22 ' set I2C port on pins 21 and 22
OLED.INIT orientation 'init with a given orientation (0 = normal, 1 = upside-down)
In case of the display SH1106, the command is
OLED.INIT orientation, 1 'init with a given orientation (0 = normal, 1 = upside-down)

After these 2 lines, there are several commands available :
OLED.CLS, OLED.COLOR, OLED.FONT, OLED.PIXEL, OLED.LINE, OLED.RECT, OLED.CIRCLE, OLED.PRINT, OLED.IMAGE, OLED.BMP, OLED.REFRESH

The current implementation of the OLED is based on a double buffering; this permits drawing in background on the screen while the current image is still shown. This technique permits to avoid flickering
while drawing objects on the screen. The command OLED.REFRESH fmt allows users to choose between an automatic refresh (OLED.REFRESH 1) or a manual refresh (OLED.REFRESH 0). By default
the refresh is automatic.

When an automatic refresh is set, the image is immediately updated after each drawing command, whereas with the manual refresh, the image is refreshed only when an OLED.REFRESH command is
executed.

The OLED.COLOR col defines the color to be used by the different drawing commands. As the display is monochrome, only the color 0 (black) and 1(white) can be defined; an additional color 2 (reverse)
permits to draw objects in reverse to the existing color already present on the screen; useful to draw and clear the same object. By default the color is 1 (white).

The OLED.IMAGE x, y, image$ permits to draw an image on the screen from a file. The file format must be XBM, a kind of ‘C’ source code. This format is not really popular but it is supported by the
free tool Gimp.

The OLED.BMP x, y, image$ permits to draw an image on the screen from a file. The file format must be BMP b&w (2 colors).

The command OLED.FONT font_num permits to define the font to be used by the command OLED.PRINT.
There are 3 fonts available, ARIAL MT10, ARIAL MT16, ARIAL MT24.

Example:

I2C.SETUP 21, 22 ' set I2C port on pins 21 and 22
OLED.INIT 1 ' init the OLED upside-down
OLED.CLS ' clear the screen
OLED.FONT 2
OLED.COLOR 1
OLED.PRINT 10,10, "HELLO WORLD"

ST7920 LCD DISPLAY
An ST7920 LCD display can be connected to the module using SPI interface.
These displays are very cheap and available on Ebay at less than 5€.
This picture shows an ST7920 with 128 x 64 pixel monochrome.

Some cheap boards will have PSB connected to VDD (5v) This forces the parallel interface to be used. Before you connect your display check that pin 2 (VDD ,5v) and pin 15 (PSB) are not
connected. If they are you may need to cut a jumper. Otherwise you will short out your power supply, and the display will not work.

This display is provided with a parallel interface BUT it can be used with a SPI interface, so only 3 pins are required.

In order to use the display, it must be initialised.
This can be done with the following command:
ST7920.INIT CS_pin
As per the wiring above, the command is
ST7920.INIT 15

After these 2 lines, there are several commands available :
ST7920.CLS, ST7920.COLOR, ST7920.FONT, ST7920.PIXEL, ST7920.LINE, ST7920.RECT, ST7920.CIRCLE, ST7920.PRINT, ST7920.IMAGE, ST7920.BMP,ST7920.REFRESH

The current implementation of the ST7920 is based on a double buffering; this permits drawing in background on the screen while the current image is still shown. This technique permits to avoid flickering
while drawing objects on the screen. The command ST7920.REFRESH fmt allows users to choose between an automatic refresh (ST7920.REFRESH 1) or a manual refresh (ST7920.REFRESH 0). By
default the refresh is automatic.

When an automatic refresh is set, the image is immediately updated after each drawing command whereas, with the manual refresh, the image is refreshed only when an ST7920.REFRESH command is
executed.

The ST7920.COLOR col defines the color to be used by the different drawing commands. As the display is monochrome, only the color 0 (black) and 1(white) can be defined; an additional color 2
(reverse) permits to draw objects that reverse the existing color already present on the screen; useful to draw and clear the same object. By default the color is 1 (white).

The ST7920.IMAGE x, y, image$ permit to draw an image on the screen from a file. The file format must be XBM, a kind of ‘C’ source code. This format is not really popular but it is supported by the
free tool Gimp.

The ST7920.BMP x, y, image$ permits to draw an image on the screen from a file. The file format must be BMP b&w (2 colors).

The command ST7920.FONT font_num permits to define the font to be used by the command ST7920.PRINT.
There are 3 fonts available, ARIAL MT10, ARIAL MT16, ARIAL MT24.

Example:

ST7920.INIT 15 ' init the ST7920 with the CS at the pin 15
ST7920.CLS ' clear the screen
ST7920.FONT 2
ST7920.COLOR 1
ST7920.PRINT 10,10, "HELLO WORLD"
