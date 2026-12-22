<!-- Annex32 manuale 2.99.29, sezione "NeoPixel based WS2812b Dot Matrix DIsplay" (testo verbatim, immagini omesse) -->

NeoPixel based WS2812b Dot Matrix DIsplay
It is also possible to connect Dot Matrix modules based on WS2812B Leds.
These modules contain 64 WS2812B leds organised in an 8x8 matrix.
Several modules can be chained in order to compose a large display.

They can also be spanned in several chained lines to compose taller displays.
The wiring is very simple as only one output pin is required for the ESP32.
The modules must be supplied at 5V with a dedicated power-supply.

It must be taken into account that these 8x8 modules can require a lot of current, in particular if all the leds are at max intensity.
As each led could require up-to 60mA, the power supply must be sized accordingly.
From a practical point of view, the displays will probably never show all the pixels at the same time, so we can consider at least 2 amps per display (so 20 amps for 10 displays).

The displays available on the market can be arranged differently using a “normal” or a “serpentine” layout.
Several configurations are supported; use the LAYOUT number below each image below in the NEOSCROLL.SETUP command

LAYOUT 0 and 1

LAYOUT 2 and 3

LAYOUT 4 and 5

The actual implementation is based on a “canvas” where it is possible to draw any content using pixels, texts, images and then scroll it horizontally or vertically as desired.
This gives a great flexibility as the message can be composed of any combination of elements (Text + images, for example) and changed dynamically during the scrolling process.
This could be considered as a kind of TFT display with the resolution determined by the number of leds present.
For the same reason, the colors (65K) and the fonts are managed in the same way as for the TFT (more details inside the TFT chapter).

All the actions on the display (write text, drawing bmp, …) are done internally into a memory space reserved for that scope. The result will be transferred on the display itself only when using the command
NEOSCROLL.SHOW or the commands NEOSCROLL.SCROLL / NEOSCROLL.OSCILLATE.
The advantage of this approach is that an image containing several elements can be prepared in the background and transferred to the display only when it has been completed.
Available Instructions are:

     FUNCTIONS / COMMANDS    DESCRIPTION

Setup the Neoscroll display.
NEOSCROLL.SETUP nb_devices,    The first argument defines the number of devices connected
nb_lines, pin [,layout]    eventually spanned on several lines; for the layouts 2 and 3, this
[,width, height,    represents the number of leds for each line
orientation]    The 2nd argument defines the number of lines composed by the
modules; for the layouts 2 and 3 this represents the number of lines
of pixels (and not modules) using the schematic shown above, the
number is 1.
The 3rd argument defines the pin used for the input signal; using
the schematic shown above the pin is 2 (GPIO2).
The 4th argument defines the layout of the display itself arranged
following the layout shown in the pictures above.
The optional 5th and 6th arguments define the size of the ‘canvas’
that will be created.
If not specified, the canvas will have the same size as the display
(in pixels).
The optional 7th argument, if set to 1, will reverse the image
upside-down.

Remove the driver from the memory in the eventuality that is not
NEOSCROLL.DELETE    required anymore.

Fill the display with a given color; by default the complete canvas is
NEOSCROLL.FILL color, [x, y,    filled with this color but only a specific area can be defined giving
width, height]    the other parameters.

Set the position where the text will be drawn. By default the
NEOSCROLL.TEXT.POS x, y    position is set at the bottom left of the display to comply with the
Adafruit GFX font format that use the lower position of the font as
reference.

Set the font that must be used; by default there is a font #1 that is
NEOSCROLL.TEXT.FONT font    5x7 proportional. The font 10 to 13 can be used loading them with
the TFT.LOADFONT command

Transfer the content of the internal memory space to the display
NEOSCROLL.SHOW x, y    itself so that the image will be refreshed.
‘x’ and ‘y’ represent the offset of the initial position to be shown.

Set the brightness of the text to draw; can be different for each text
NEOSCROLL.TEXT.BRIGHTNESS    drawn.
brightness    Its value can be from 0 to 255 and defaults to 255

Set the brightness of the entire image; the effect will be visible only
NEOSCROLL.BRIGHTNESS    at the next screen redraw.
brightness    Its value can be from 0 to 255 and defaults to 128

Print a text on the canvas at the current cursor position using the
NEOSCROLL.PRINT text$,    current font..
color$    The ‘text$’ itself is coupled to the ‘color$’ information where each
character defines the color of each character of the text. The logic
is based on a one-to-one correspondence between the text string
and the color string.

If the color string is shorter than the text or is missing the color will
be the last color used.

B    TFT_BLUE

b    TFT_NAVY

C    TFT_CYA;

c    TFT_DARKCYAN

G    TFT_GREEN

g    TFT_DARKGREEN

K    TFT_BLACK

k    TFT_DARKGREY

M    TFT_MAGENTA

m    TFT_MAROON

R    TFT_RED

r    TFT_DARKRED

Y    TFT_YELLOW

y    TFT_GREENYELLOW

O    TFT_ORANGE

o    TFT_OLIVE

P    TFT_PURPLE

p    TFT_PINK

W    TFT_WHITE

w    TFT_LIGHTGREY

S    TFT_SILVER

Load a BMP color image in memory. Portions of this image can be
NEOSCROLL.SPRITESHEET image$    extracted and copied into the canvas afterwards

NEOSCROLL.SPRITE x, y,    Copy a portion of the SPRITESHEET image into the canvas using
width, height, x_in_bmp,    the parameters given
y_in_bmp

Defines the limits of the scrolling area. By defaults these are
NEOSCROLL.LIMITS [x1,] [x2],    automatically set at the size of the canvas but can be modified
[y1], [y2]    dynamically to scroll only a given portion of the canvas.

Can be used to sync the LIMITS after a printing / drawing
NEOSCROLL.SYNC    command.

Set the scrolling mode as below
NEOSCROLL.MODE mode
0    Horizontal from right to left

1    Vertical from bottom to top

2    Horizontal from left to right

3    Vertical from top to bottom

NEOSCROLL.SCROLL    Scroll the image using the current MODE and within the current
LIMITS.c
NEOSCROLL.SCROLL    If used as a function, it returns a value of 1 when the animation is
over (limit reached); this is useful to determine when the message
must be changed

NEOSCROLL.OSCILLATE    Oscillate the image using the current MODE and within the current
LIMITS.c
NEOSCROLL.OSCILLATE    If used as a function, it returns a value of 1 when the animation is
over (limit reached); this is useful to determine when the message
must be changed

Returns the current X position
NEOSCROLL.X

Returns the current Y position
NEOSCROLL.Y

To use it, the first command required is the setup of the display.
This can be done with the command
NEOSCROLL.SETUP nb_devices, nb_lines, pin [,serpentine] [,width, height]
The first argument defines the number of 8x8 modules connected; using the schematic shown above, the number is 4.
The 2nd argument defines the number of lines composed by the 8x8 modules; using the schematic shown above, the number is 1.
The 3rd argument defines the pin used for the input signal; using the schematic shown above the pin is 2 (GPIO2).
The 4th argument defines if the display itself is arranged in a linear way or as a serpentine.
If it is 0 (default) the normal layout is selected, if it is 1, the serpentine layout is chosen.
The optional 5th and 6th arguments define the size of the ‘canvas’ that will be created.
If not specified, the canvas will have the same size of the display (in pixels).

In our case the command must be :
NEOSCROLL.SETUP 4, 1, 2, 0 '4 displays, 1 row, pin 2, no serpentine

The text can then be set on the display with the following command
NEOSCROLL.PRINT text$, color$

This command will print a text at the actual cursor position (the left lower corner of the display, by default).
The cursor will be automatically moved at the end of this text so, a successive print, will be attached at the end

For example,
NEOSCROLL.PRINT "Hello" , "RGBYM" 'will print Hello with different colors
NEOSCROLL.PRINT "Friend", "B" 'will print Friend in Blue after Hello

The command NEOSCROLL.SHOW x, y will permit displaying the text in a given position.
Negative and positive values are possible
The position 0,0 corresponds to the left lower corner.
Specifying, for example 1,0 the the text shown will be shifted of 1 pixel at the left

The last set of commands is composed of
NEOSCROLL.SCROLL
NEOSCROLL.OSCILLATE
The first will permit to scroll the text from the right to the left and, when the text will be completely scrolled out, it will restart again with the same text

The 2nd will permit to scroll the text from the right to the left and, when the text will be completely scrolled out, it will be scrolled back in the opposite direction until it will reach the initial position, then the
process will restart again.

These 2 commands can optionally be used as functions; in this case the returned value will be always 0 except when the animation is terminated (one of the limits reached); this can be used to determine
the right moment for changing the scrolling message.

As the message requires a continuous scrolling, these commands must be called on a timed interval (using a timer).

Let us show a basic example
'Set 4 WS2812B displays with GPIO2 as input
neoscroll.setup 16, 2, 5, 0
neoscroll.fill 0
neoscroll.show 0, 0
neoscroll.print "Hello World", "R"
neoscroll.show 0,0

This is another example using the OSCILLATE command and vertical scroll:

'Set 8 WS2812B displays with GPIO2 as input
data "Hello World!", "rgbyMrgbyMrgbyM", 1
data "How are you?", "gyMrgbyM", 10
data "Annex&Neopixels", "byMvkwbrgbyM", 11
data "Feel so good!", "yMrgbyMrgbyM", 1

dim msg$(10)
dim col$(10)
dim myfont(10)
for z = 0 to 3
  read msg$(z), col$(z), myfont(z)
next z
seq = 0
nb_messages = z
wlog ramfree
neoscroll.setup 8, 1, 5, 0, 128, 128

for z = 0 to nb_messages -1
neoscroll.text.pos 0, z * 10 + 7
neoscroll.print msg$(z) + chr$(10), col$(z)
next z

neoscroll.mode 1'vertical
neoscroll.sync
neoscroll.limits 0,0, -7, 39
pause 100

timer0 100, scrolla
timer1 900, mytime
wait

scrolla:
a = neoscroll.oscillate
Return

mytime:
neoscroll.text.pos 0, 47
neoscroll.fill 0, 0, 40, 63, 47
neoscroll.print TIME$, "b"
return

This is another example with horizontal scroll and several fonts

'Set 16 WS2812B displays on 2 rows with GPIO2 as input
data "Good Morning", "rgbyMrgbyMrgbyM", 1
data "How are you?", "rgbyMrgbyM", 10
data "ANNEX AND NEOPIXELS", "rgbyMvkwbrgbyM", 11
data "WORKS VERY WELL TOGETHER", "rgbyMrgbyMrgMrgMrgMrgbyM", 1

dim msg$(10)
dim col$(10)
dim myfont(10)
for z = 0 to 3
  read msg$(z), col$(z), myfont(z)
next z
seq = 0
nb_messages = z
wlog ramfree
neoscroll.setup 16, 2, 2, 0, 512, 32
neoscroll.show 0, 0
tft.loadfont "/fonts/T3_16_Bold10pt7b.bin", 1

tft.loadfont "/fonts/FreeSerifBold12pt7b.bin", 2
neoscroll.spritesheet "/bmp16x16/danger.bmp"
set_message
neoscroll.sprite neoscroll.x, 0, 16, 16, 0, 0
neoscroll.sync

neoscroll.mode 0'horizontal

timer0 30, scrolla
wait

sub set_message
  neoscroll.fill 0
  neoscroll.text.pos 0, 15
  neoscroll.text.font myfont(seq)
  neoscroll.print msg$(seq), col$(seq)
  wlog "dim", neoscroll.x, neoscroll.y
  neoscroll.sprite neoscroll.x, 0, 16, 16, 0, 0
  neoscroll.sync
  seq = seq + 1
  if seq >= nb_messages then seq = 0
end sub

scrolla:
a = neoscroll.oscillate
if (a = 1) then set_message
return
