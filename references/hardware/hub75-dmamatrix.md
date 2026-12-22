<!-- Annex32 manuale 2.99.29, sezione "HUB75 Matrix Displays - DMAMATRIX" (testo verbatim, immagini omesse) -->

HUB75 Matrix Displays - DMAMATRIX
DMAMATRIX

  -    Only the 64x64 panels are actually supported
  -    The parameters specified with .INIT and .SETUP cannot be changed without resetting the module (this is a driver limitation limitation)
  -    Only ESP32-S3 has been tested and supported actually

      FUNCTIONS / COMMANDS    DESCRIPTION

Defines the pin to be used for the display.
DMAMATRIX.INIT R1, G1, B1,    The optional ‘freq_DMA’ can be defined (by default is 20000000 ->
R2, G2, B2, A, B, C, D, E,    20Mhz)
LAT, OE, CLK [,freq_DMA]    The optional ‘resolution’ from 2 to 8 bits can be defined (by default
[,resolution]    is 8); lower value consumes less RAM memory

Setup the Neoscroll display.
DMAMATRIX.SETUP nb_devices,    The first argument defines the number of devices connected
nb_lines [,layout] [,width,    eventually spanned on several lines; for the layouts 2 and 3, this
height, orientation]    represents the number of leds for each line
The 2nd argument defines the number of lines composed by the
modules; for the layouts 2 and 3 this represents the number of lines
of pixels (and not modules) using the schematic shown above, the
number is 1.
The 3th argument defines the layout of the display (not fully
implemented; actually if this is an odd number, it enables a
double buffer for the display itself; this speeds up the update
operation as only the modified pixels are transferred to the
DMA buffer memory).
The optional 4th and 5th arguments define the size of the ‘canvas’
that will be created.
If not specified, the canvas will have the same size as the display
(in pixels).
The optional 6th argument, if set to 1, will reverse the image
upside-down (not yet implemented).

IMPORTANT:
This command can be used only once in the code.

Calling it again with other parameters will not have any effects
if the module is not rebooted before

Remove the driver from the memory in the eventuality that is not
DMAMATRIX.DELETE    required anymore.
Do not work properly : the memory is released but a reset of
the module is required for restarting the image

Fill the display with a given color; by default the complete canvas is
DMAMATRIX.FILL color, [x, y, filled with this color but only a specific area can be defined giving
width, height]    the other parameters.

Set the position where the text will be drawn. By default the position
DMAMATRIX.TEXT.POS x, y    is set at the bottom left of the display to comply with the Adafruit
GFX font format that uses the lower position of the font as
reference.

Set the font that must be used; by default there is a font #1 that is
DMAMATRIX.TEXT.FONT font    5x7 proportional. The font 10 to 13 can be used loading them with
the TFT.LOADFONT command

Set the default text color to be used
DMAMATRIX.TEXT.COLOR color

Transfer the content of the internal memory space to the display
DMAMATRIX.SHOW [x, y]    itself so that the image will be refreshed.
‘x’ and ‘y’ represent the offset of the initial position to be shown; if
omitted both default to 0

Set the brightness of the text to draw; can be different for each text
DMAMATRIX.TEXT.BRIGHTNESS    drawn.
brightness    Its value can be from 0 to 255 and defaults to 255

Set the brightness of the entire image; the effect will be visible only
DMAMATRIX.BRIGHTNESS    at the next screen redraw.
brightness    Its value can be from 0 to 255 and defaults to 90

Print a text on the canvas at the current cursor position using the
DMAMATRIX.PRINT text$ [,    current font..
color$ | color]    The ‘text$’ itself is coupled to the ‘color$’ information where each
character defines the color of each character of the text. The logic is
based on a one-to-one correspondence between the text string and
the color string.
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
DMAMATRIX.SPRITESHEET image$ extracted and copied into the canvas afterwards

DMAMATRIX.SPRITE x, y,    Copy a portion of the SPRITESHEET image into the canvas using
width, height, x_in_bmp,    the parameters given
y_in_bmp

Defines the limits of the scrolling area. By default these are
DMAMATRIX.LIMITS [x1,] [x2], automatically set at the size of the canvas but can be modified
[y1], [y2]    dynamically to scroll only a given portion of the canvas.

Can be used to sync the LIMITS after a printing / drawing
DMAMATRIX.SYNC    command.

Set the scrolling mode as below
DMAMATRIX.MODE mode
0    Horizontal from right to left

1    Vertical from bottom to top

2    Horizontal from left to right

3    Vertical from top to bottom

DMAMATRIX.SCROLL    Scroll the image using the current MODE and within the current
LIMITS.c
DMAMATRIX.SCROLL    If used as a function, it returns a value of 1 when the animation is
over (limit reached); this is useful to determine when the message
must be changed

DMAMATRIX.OSCILLATE    Oscillate the image using the current MODE and within the current
LIMITS.c
DMAMATRIX.OSCILLATE    If used as a function, it returns a value of 1 when the animation is
over (limit reached); this is useful to determine when the message
must be changed

Draws a pixel
DMAMATRIX.PIXEL x, y, color

Draws a line
DMAMATRIX.LINE x1, y1, x2,
y1, color

Draws a circle
DMAMATRIX.CIRCLE x, y,    If ‘fill’ = 1 the circle will be filled
radius, color [,fill]

Draws a rectangle
DMAMATRIX.RECT x, y, w, h,    If ‘fill’ = 1 the rectangle will be filled
color [,fill]

Returns the current X position
DMAMATRIX.X

Returns the current Y position
DMAMATRIX.Y

Returns the current X position in the animation sequence
DMAMATRIX.POSX

Returns the current Y position in the animation sequence
DMAMATRIX.POSY

Plays an animated GIF image from disk.
DMAMATRIX.PLAYGIF gif$ [,x , The frames of the GIF image are shown immediately on the screen
y]    at the position x, y (or, if not defined, from 0,0).
Important : This is a blocking function

Load an animated GIF image in memory from disk.
DMAMATRIX.LOADGIF gif$ [,x , The frames of the GIF image can extracted and copied into the
y]    canvas afterwards starting from the position x, y (or, if not defined,
from 0,0)

Shows a frame of the GIF image.
DMAMATRIX.FRAMEGIF    By default the frame is shown directly; if the parameter
[do_not_show [,loop]]    ‘do_not_show” is 1, the frame is only loaded in the buffer.
If the parameter ‘loop’ is 1, the gif will loop (will repeat from the
beginning when the last frame is reached).
This function returns 0 if the last frame has been reached or the
number of ms to wait before the next frame to respect the GIF
framerate.
