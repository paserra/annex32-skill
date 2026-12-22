<!-- Annex32 manuale 2.99.29, sezione "NeoPixel WS2812B led strips" (testo verbatim, immagini omesse) -->

NeoPixel WS2812B led strips
It is possible to connect NeoPixel led strips based on WS2812B Leds.
These strips are generally available in a linear form but also as a circular array.

The wiring is very simple as only one output pin is required for the ESP32.

The strips must be supplied at 5V with a dedicated power-supply.
As each led could require up-to 60mA, the power supply must be sized in consequence.

The strip is considered as a sequence of leds where each one has a position and can have a different color.
From a logical point of view, even the circular array is seen as a linear strip with a start and end position.
Then the following commands are available :

        FUNCTIONS / COMMANDS    DESCRIPTION

Setup the led strip.
NEO.SETUP pin, [nb_led]    The first argument defines the GPIO pin used and the 2nd
argument defines the number of leds of the strip

NEO.STRIP led_start_pos,    Set the leds from the position led_start_pos to the position
led_end_pos, R, G, B [, disable]    led_end_pos with the color defined by R, G and B. The
optional argument [, disable] if set to 1, permits to
write new led values into memory without refreshing the strip.

NEO.STRIP led_start_pos,    Set the leds from the position led_start_pos to the position
led_end_pos, COLOR [, disable]    led_end_pos with the color defined by COLOR. The
optional argument [, disable] if set to 1, permits to
write new led values into memory without refreshing the strip.

NEO.PIXEL led_pos, R, G, B [,    Set the led at the position led_pos with the color defined by
disable]    R, G and B. The optional argument [, disable] if set to
1, permits to write new led values into memory without
refreshing the strip.

NEO.PIXEL led_pos, COLOR [,    Set the led at the position led_pos with the color defined by
disable]    COLOR. The optional argument [, disable] if set to 1,
permits to write new led values into memory without
refreshing the strip.

NEO.RGB(R, G, B)    Returns a combined color containing the R, G and B
components

NEO.GETPIXEL(led_pos)    Returns the combined color of the pixel at the position
led_pos

NEO.ROTATELEFT num_steps,    Rotate left the leds of num_steps from the position
[led_end_pos, led_end_pos,    led_start_pos to the position led_end_pos. The optional
disable]    argument [, disable] if set to 1, permits to write new
led values into memory without refreshing the strip.

NEO.ROTATERIGHT num_steps,    Rotate right the leds of num_steps from the position
[led_end_pos, led_end_pos,    led_start_pos to the position led_end_pos. The optional
disable]    argument [, disable] if set to 1, permits to write new
led values into memory without refreshing the strip.

NEO.SHIFTLEFT num_steps,    Shift left the leds of num_steps from the position
[led_end_pos, led_end_pos,    led_start_pos to the position led_end_pos. The optional
disable]    argument [, disable] if set to 1, permits to write new
led values into memory without refreshing the strip.

NEO.SHIFTRIGHT num_steps,    Shift right the leds of num_steps from the position
[led_end_pos, led_end_pos,    led_start_pos to the position led_end_pos. The optional
disable]    argument [, disable] if set to 1, permits to write new
led values into memory without refreshing the strip.

NEO.REFRESH    Refresh the strip from the internal buffer memory

NEO.DIM(COLOR , Gain)    Returns a color with a given gain.
If gain is 1, returns the original color
If gain is below 1, returns a darker color
If gain is greater than 1, returns a brighter color

NEO.LIGHTEN(COLOR , Gain)    Returns a color blended toward white
Gain can go from 0 (original COLOR) to 1 (white)

NEO.DARKEN(COLOR , Gain)    Returns a color blended toward black
Gain can go from 0 (original COLOR) to 1 (black)

NEO.LINEARBLEND(COLOR1, COLOR2,    Returns a color blended toward COLOR1 and COLOR2,
progress)    Gain can go from 0 (COLOR1) to 1 (COLOR2)

NEO.BILINEARBLEND(    Returns a color blended toward 4 colors by the amount
defined by 2 variables, x and y.
Upper_Left_COLOR,
With x=0 and y=0 returns Upper_Left_COLOR
Upper_Right_COLOR,
With x=1 and y=0 returns Lower_Left_COLOR
Lower_Left_COLOR,
With x=0 and y=1 returns Upper_Right_COLOR
Lower_Right_COLOR, x, y)
With x=1 and y=1 returns Lower_Right_COLOR

The first command, NEO.SETUP pin, [nb_led], defines the pin to be used as output and the size (in pîxels) of the led strip.
For example NEO.SETUP 2, 60 defines a strip containing 60 leds (or a ring with 60 leds) connected on the pin GPIO02.
This creates a local memory buffer of the strip line permitting the manipulation of the colors in the background.

Then, the leds of the strips can be addressed taking into account that the first led has the position 0 and the last has the position (nb_led - 1).
For example, using the declaration NEO.SETUP 2, 60, the last led has the position 59.

The leds can then be addressed individually using the command NEO.PIXEL or as a block using the command NEO.STRIP.

For example, NEO.PIXEL 10, 255, 0, 0 sets the led at the position 10 with the color RED and the command NEO.STRIP 20, 30, 0, 0, 255 sets the leds at positions 20 through 30 with the
color BLUE

The colors can be specified as a sequence of 3 numbers from 0 to 255 representing the intensity for the Red, Green and Blue components, or as a single 24bit number where the 3 colors are merged
together as one.

The function NEO.RGB(R, G, B) permits to generate this merged color.

For example, these 3 commands produce the same effect :
NEO.STRIP 0, 10, 0, 255, 0
NEO.STRIP 0, 10, NEO.RGB(0, 255, 0)
NEO.STRIP 0, 10, 65280

The optional argument [, disable] if set to 1, permits to write new led values into memory without refreshing the strip. This is useful to manipulate several leds, refreshing the complete line only when
required.

For example, with the following program, all the leds will be refreshed one by one at 100ms interval :
NEO.SETUP 2, 60
FOR z = 0 TO 59
  NEO.PIXEL z, 128
  PAUSE 100
NEXT z

But, with the following program, all the leds will be updated in a single shot at the end (after 6 seconds) :
NEO.SETUP 2, 60
FOR z = 0 TO 59
  NEO.PIXEL z, 128, 1
  PAUSE 100
NEXT z
NEO.REFRESH
