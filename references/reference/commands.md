<!-- Annex32 manuale 2.99.29, sezione "COMMANDS:" (testo verbatim, immagini omesse) -->

COMMANDS:

Same function of the command REFRESH but with an automatic interval.
AUTOREFRESH interval    Define the variables refresh interval in milliseconds.
This should never be lower than 300ms due to performance reasons.
NOTE: It must be run after the command CLS as it is managed into the
javascript.

Loads another .bas program and runs it immediately.
BAS.LOAD filename$    Returns 0 if the successful or -1 if the file was not found
Example:
Print BAS.LOAD "/test.bas"

Set the content of the CPU RTC internal memory.
BAS.RTCMEM$ = val$    This memory maintains the content between reset, so it is useful in association
with the SLEEP command when the module goes in low power mode.
The content of this memory is lost in case of power OFF.
This memory is limited at 7680 bytes, and can be read with the corresponding
command val$ = BAS.RCTMEM$

Clear the html content of the page to all the clients connected by Websockets.
CLS
Check the chapter about html objects for more details
See also the commands HTML, JSCALL, JSCRIPT, JSEXTERNAL, CSS and
WLOG

Send a CSS style code to the page to all the clients connected by Websockets.
CSS style_code$
Check the chapter about html objects for more details
See also the commands HTML, JSCALL, JSCRIPT, JSEXTERNAL, CLS and
WLOG

Permit to execute any basic command defined into ‘cmd$’.
COMMAND cmd$    It acts as a macro command like the immediate window
Example :
COMMAND ("print sin(PI/2)") ‘will print 1

Reset the counter to 0 (count and period).
COUNTER.RESET cnt    ‘cnt” defines the counter and can be 1 or 2

Setup a counter in association with a pin.
COUNTER.SETUP cnt,    There are 2 counters that can count the number of pulses or the period between
pin [,mode]    pulses.
‘cnt” defines the counter and can be 1 or 2
‘pin’ defines the pin and can be any valid pin number
‘mode’ defines the when the pulses are taken into account :

MODE    EDGE

1    On the RISING edge

2    On the FALLING edge

3    On CHANGE

If not specified, the mode is 3 (on change)

Define an external css file to be used in the page of all the clients connected by
CSSEXTERNAL file$    Websockets.

Check the chapter about html objects for more details
See also the commands CLS, HTML, JSCALL, JSCRIPT, CSS and WLOG

Stores numerical and string constants to be accessed by READ.
DATA const1 [,const2] ...   String constant must be between double quotes "
Expressions can be used for the numerical constants (ex. PI * 2)

Decrements the variable "var" by 1 or, if specified, by the value in "decrement".
DECR var [, decrement]    This functionally is equivalent to var = var - decrement but executes more
efficiently.

Set the parameters for Temperature / Humidity sensor DHT11, DHT21 or DHT22
DHT.SETUP pin, model    The syntax is DHT.SETUP pin, model
The pin number is any available pin of the device;
The model can be 11, 21 or 22 (for DHT11, DHT21 or DHT22)
See also the functions DHT.TEMP, DHT.HUM and DHT.HEATINDEX

Setup the parameters for an SMTP server to be used to send e-mails.
EMAIL.SETUP server$,    This command must be executed before using the command EMAIL or
port, user_name$,    EMAILASYNC.
password$ [, debug]    An SMTP account like <mail.smtp2go.com> is required.
NEW : The command uses an SSL connection, so it should work with any SMTP
service provider; the port should be 465
‘server$’ is the url of the service provider (ex. mail.smtp2go.com)
‘Port’ is the port required (ex. 465)
‘user_name$’ is the login name of the SMTP account
‘password$’ is the password of the SMTP account
All the parameters are required.
The last optional parameter ‘debug’ if set to 1, enables a debug mode useful to
catch connection problems.
Example :
EMAIL.SETUP "mail.smtp2go.com", 465, "my_login", "my_pass"

Send an e-mail in async mode; this means that the request is managed in the
EMAILASYNC from$, to$,    background and the program will continue to run without interruptions.
subject$, message$    ‘from$’ is the email address of the sender (ex: from_me@yahoo.com)
‘to$’’ is the email address of the receiver (ex: to_you@yahoo.com)
‘subject$’ is the subject of the message
‘message$’ is the content of the message
The sender and receiver must be a valid email addresses.
Example :
EMAILASYNC ("from_me@yahoo.com", "to_you@gmail.com", "Important
message " + date$, "The memory available is " + str$(ramfree) )

Convert the file defined ‘source$’ into the file defined in ‘dest$’.
FILE.FROMBASE64    The source file can be in any format but must be encoded in base64 format.
source$, dest$    Useful for wokwi to store any file in text format

Save the content of ‘content$’ in the file ‘filename$’.
FILE.SAVE filename$,    The file can be read back using the function FILE.READ$(filename$).
content$    File size is only limited by available disk space (FFAT or external SD card)

Convert the file defined ‘source$’ into the file defined in ‘dest$’.
FILE.TOBASE64 source$,    The source file can be in any format and will be encoded in base64 format.
dest$

Initialise the FUSION IMU / AHRS algorithm
FUSION.INIT

Execute the MADGWICK 6 DOF algo
FUSION.MADGWICK ax,    The input parameters are the following :
ay, az, gx, gy, gz
PARAM    MEANING    UNITY

ax    Acceleration on x axis    g*

ay    Acceleration on y axis    g*

az    Acceleration on z axis    g*

gx    Gyro on x axis    °/sec

gy    Gyro on y axis    °/sec

gz    Gyro on z axis    °/sec
(*) the unit is not really important but must be consistent between the group
This algo utilise the variables FUSION.BETA and FUSION.ZETA

Execute the MADGWICK 9 DOF algo
FUSION.MADGWICK ax,    The input parameters are the following :
ay, az, gx, gy, gz, mx, my,
mz
PARAM    MEANING    UNITY

ax    Acceleration on x axis    g*

ay    Acceleration on y axis    g*

az    Acceleration on z axis    g*

gx    Gyro on x axis    °/sec

gy    Gyro on y axis    °/sec

gz    Gyro on z axis    °/sec

mx    Magnetometer on x axis    milligauss *

my    Magnetometer on y axis    milligauss *

mz    Magnetometer on z axis    milligauss *
(*) the unit is not really important but must be consistent between the group
This algo utilise the variable FUSION.BETA

Execute the MAHONY 9 DOF algo
FUSION.MAHONY ax, ay,    The input parameters are the following :
az, gx, gy, gz, mx, my, mz
PARAM    MEANING    UNITY

ax    Acceleration on x axis    g*

ay    Acceleration on y axis    g*

az    Acceleration on z axis    g*

gx    Gyro on x axis    °/sec

gy    Gyro on y axis    °/sec

gz    Gyro on z axis    °/sec

mx    Magnetometer on x axis    milligauss *

my    Magnetometer on y axis    milligauss *

mz    Magnetometer on z axis    milligauss *

(*) the unit is not really important but must be consistent between the group
This algo utilise the variables FUSION.KP and FUSION.KI

Set the BETA parameter. This is used for the MADGWICK algo 6 DOF and 9
FUSION.BETA =    DOF.

Set the ZETA parameter. This is used for the MADGWICK algo 6 DOF.
FUSION.ZETA =

Set the KI parameter. This is used for the MAHONY algo 9 DOF.
FUSION.KI =

Set the KP parameter. This is used for the MAHONY algo 9 DOF.
FUSION.KP =

Send html content to the page of all the clients connected by Websockets.
HTML code$
Check the chapter about html objects for more details
See also the commands CLS, JSCALL, JSCRIPT, JSEXTERNAL, CSS and
WLOG

Initiate the Wire library and join the I2C bus as a master. The ‘sda_pin’ and
I2C.SETUP sda_pin,    ‘scl_pin’ define the pins to be used as SDA and SCL signals.
scl_pin [,freq ]    The frequency (up-to 4 Mhz) can be defined using the parameters ‘freq’ in hertz
Example:
I2C.SETUP 21, 22 ‘ define the pin 21 as SDA and the pin 22 as SCL

Begin a transmission to the I2C slave device with the given address.
I2C.BEGIN address    Subsequently, queue bytes for transmission with the I2C.WRITE command and
transmit them by calling I2C.END command.
‘address’ defines the 7-bit address of the device to transmit to
Example:
I2C.BEGIN &h57 ‘ begins the transmission on the address hex 57

Ends a transmission to a slave device that was begun by I2C.BEGIN and
I2C.END    transmits the bytes that were queued by I2C.WRITE.
Example:
I2C.END

It can also returns a value indicating the status of the transmission:
0:success
1:data too long to fit in transmit buffer
2:received NACK on transmit of address
3:received NACK on transmit of data
4:other error

Example:
stat = I2C.END

Used by the master to request bytes from a slave device. The bytes may then be
I2C.REQFROM address,    retrieved with the I2C.LEN and I2C.READ functions.
length
‘address’ defines the 7-bit address of the device to request bytes from
‘Length’ defines the number of bytes to request
Example:
I2C.REQFROM &h57, 8 ‘ requests for 8 bytes from the address hex 57

Read a series of bytes from a slave device using a given device register
I2C.READREGARRAY    address.
i2c_address, register,     The result is copied into an array given as argument.
nb_of_bytes, Array()    Each received byte will be placed into an element of the array (starting from 0).
The array must be defined before the command with enough space to receive
the bytes.
Example :
Dim MyArray(10) : i2c_addr = &h60 : register = 33 : length = 7
I2C.ReadRegArray i2c_addr , register, length , MyArray()
Will read 7 bytes from the register address 33 on the device with i2c address
&h60.
The result will be placed into MyArray where MyArray(0) will contain the 1st
received byte, MyArray(1) the 2nd, …..

For clarification, this command is equivalent to the following program:

i2c.begin i2c_addr
i2c.write register
i2c.end
i2c.reqfrom i2c_addr, length
for i = 0 to length - 1
MyArray(i) = i2c.read
next i
i2c.end

Writes queues bytes for transmission from a master to slave device (in-between
I2C.WRITE value    calls to I2C.BEGIN and I2C.END).

‘value’ represents a value to send as a single byte
Example:
I2X.WRITE &h55

Write a byte to a slave device using a given device register address.
I2C.WRITEREGBYTE    ‘i2c_address’ define the I2C slave address
i2c_address,register,    ‘register’ defines the device register
value    ‘value’ defines the value to be written into the device
Example:
i2c_addr = &h60 : register = 33 : value = 55
I2C.WriteRegByte i2c_addr , register, value
Will write 55 in the register address 33 on the device with i2c address &h60.

For clarification, this command is equivalent to the following program:

i2c.begin i2c_addr
I2c.write register
i2c.write value
i2c.end

Write a series of bytes to a slave device using a given device register address.
I2C.WRITEREGARRAY    The values to be written are taken from an array given as argument.
i2c_address, register,     Each byte must be placed into an element of the array (starting from 0).
nb_of_bytes, Array()    The array must be defined before the command and set with the desired byte
sequence to be sent
Example :
Dim MyArray(10) : MyArray(0) = 12 : MyArray(1) = 34 : MyArray(2) = 56
i2c_addr = &h60 : register = 33 : length = 3
I2C.WriteRegArray i2c_addr , register, length , MyArray()
Will write 3 bytes to the register address 33 on the device with i2c address &h60.
The sequence 12, 34, 56 will be written to the device

For clarification, this command is equivalent to the following program:

i2c.begin i2c_addr
i2c.write register
for i = 0 to length - 1
i2c.write MyArray(i)
next i
i2c.end

Increments the variable "var" by 1 or, if specified, by the value in "increment".
INCR var [, increment]     This functionally is equivalent to var = var + increment but executes more
efficiently.

Define the time (in milliseconds) that the INPUT command will wait for an input
INPUT.TIMEOUT timeout    from the serial port (console). After this time the INPUT will return an empty
value.
INPUT.TIMEOUT 0 removes the timeout

Allows input from the console to a variable.
INPUT["prompt$";]    The input command will prompt with a question mark (?).
variable    If the "prompt string$" is specified it will be printed before the question mark.
During the input command the execution of the program will be stopped waiting
for an input from the serial port. This can be an issue as the program can get
stuck.
The command INPUT.TIMEOUT will permit to interrupt the command after a
given timeout duration to prevent it waiting for input indefinitely.

Specifies a branch label for the interrupt to jump to when the designated input
INTERRUPT pin_no, {OFF pin signal changes. The optional 'mode' parameter allows you to specify the
| label} [, mode]    trigger condition for the interrupt: rising edge, falling edge, or any change in
signal. The 'OFF' keyword can be used to remove the interrupt associated with
the specified input pin.
Parameters:

- pin_no: The input pin number for which the interrupt is being defined. It must be
an integer value ranging from 0 to 39.
- label: The branch label to which the program will jump when the designated
input pin signal changes. It must be a valid label in the program's context.
- OFF: Use this keyword to remove the interrupt associated with the specified
input pin.
- mode (optional): An integer parameter specifying the trigger condition for the
interrupt. It can take one of the following values:
  - 1, RISING: Rising edge trigger
  - 2, FALLING: Falling edge trigger
  - 3, CHANGE: Any change in signal trigger (default if 'mode' parameter is
omitted)

Initialise the IR receiver and the IR transmitter
IR.INIT pin_rx | OFF [,     ‘pin_rx’ is the pin where the IR receiver is connected
pin_tx]    ‘pin_tx’ is the pin where the IR led is connected

If ‘pin_rx’ is OFF, the receiver is disabled
If ‘pin_tx’ is not defined, the transmitter is disabled
Example :
IR.INIT 14, 12 ‘define the pin 14 for the receiver and the pin 12 for the
transmitter

Send a code via the IR transmitter
IR.SEND type, code$, bits   ‘type’ is the type of RC (3 = NEC, ...)
‘code$’ is the code in hexadecimal format
‘bits’ is the number of bits (32, ...)

Send javascript content to the page of all the clients connected by Websockets.
JSCALL javaCode$
Check the chapter about html objects for more details
See also the commands CLS, HTML, JSCRIPT, JSEXTERNAL, CSS and WLOG

Execute a javascript content in the page of all the clients connected by
JSCRIPT script$    Websockets.

Check the chapter about html objects for more details
See also the commands CLS, HTML, JSCALL, JSEXTERNAL, CSS and WLOG

Define an external javascript file to be used in the page of all the clients
JSEXTERNAL file$    connected by Websockets.

Check the chapter about html objects for more details
See also the commands CLS, HTML, JSCALL, JSCRIPT, CSS and WLOG

Initialize a LCD display connected using I2C to the module.
LCD.INIT address, cols,     ‘address’ is the I2C slave address of the LCD display
rows    ‘cols’ is the number of columns of the LCD display
‘rows’ is the number of rows of the LCD display

Before using it, the I2C bus must be initialised with the command I2C.SETUP

Example:
I2C.SETUP 21, 22 ‘init the I2C on pins 21 and 22
LCD.INIT 63, 20, 4 ‘init the LCD at I2C address 63 with 20 columns and 4 rows
LCD.PRINT 1,1 "HELLO WORLD"

Clear the content of the LCD display connected using I2C to the module
LCD.CLS

Print a text on the LCD.
LCD.PRINT x, y, text$    ‘x’ and ‘y’ define the position where ‘text$’ will be printed

Defines local variables inside user named subroutines.
LOCAL var1 [,var2], ...     Using this command inside the subroutines, permits to create variables that exist
only during the routine; they will vanish at the end of the routine. This will permit
also to avoid to unintentionally modify variables that have the same name which
were already used elsewhere in the code.
See the paragraph "Scope of the variables" for more details.
Example:
LOCAL I, A$

Setup a 8 digit 7-segments display based on the chip MAX7219.
MAXDISPLAY.SETUP    The display must be connected using the SPI bus plus a CS_pin.
CS_pin    ‘CS_pin’ defines the pin used for the CS signal
Example:
MAXDISPLAY.SETUP 15

Print a message on the 8 digit 7-segments MAX7219 display.
MAXDISPLAY.PRINT    All ASCII characters can be used but will be shown within the limitation of the 7
msg$ [,‘brightness]    segments of the display.
‘msg$’ defines the message to be printed
‘brightness” defines the luminosity of the display from 0 (blank) to 15 (max)
By default the luminosity is at 15

Set Up a DotMatrix chain display based on the chip MAX7219.
MAXSCROLL.SETUP    The chain can be composed by one or more modules in daisy chain.
nb_devices, CS_pin    The display must be connected using the SPI bus plus a CS_pin.
‘Nb_devices’ defines how many modules are connected
‘CS_pin’ defines the pin used for the CS signal
Example for a 4 digit module available on ebay :
MAXSCROLL.SETUP 4, 15 ‘ 4 digits, CS on pin 15

Print a message on the DotMatrix Display.
MAXSCROLL.PRINT    The message will be shown using the command MAXSCROLL.SCROLL
msg$    ‘msg$’ defines the message to be shown

Define the message that will be shown on the DotMatrix Display as soon as the
MAXSCROLL.NEXT msg$    message set with the command MAXSCROLL.PRINT is terminated.
Permit to maintain a continuity on the message shown.
‘msg$’ defines the message that will be printed

Set a new message without resetting the message at the initial position.
MAXSCROLL.TEXT msg$    Useful to modify the message while it’s already scrolling.
‘msg$’ defines the new message to be shown

Show in a given position the message defined with the command
MAXSCROLL.SHOW pos    MAXSCROLL.PRINT or the command MAXSCROLL.NEXT
[, brightness]    ‘Pos’ define the position of the message (in pixels)
‘brightness” defines the luminosity of the display from 0 (blank) to 15 (max)
The position 1 if the rightmost line of the display and increasing this value will
move the text more on the left. Decrementing (negative numbers) this value will
move the text more on the right.

Execute a single pixel scroll from the right to left of the message set on the
MAXSCROLL.SCROLL    DotMatrix display. In order to maintain a continuity of the scrolling, this command
[brightness]    must be called on a timed interval (using a timer)
‘brightness” defines the luminosity of the display from 0 (blank) to 15 (max)

Execute a single pixel scroll oscillating the message set on the DotMatrix
MAXSCROLL.OSCILLATE display. In order to maintain a continuity of the scrolling, this command must be
[brightness]    called on a timed interval (using a timer)
‘brightness” defines the luminosity of the display from 0 (blank) to 15 (max)

Set, in a stripline, the led at position 'led_pos' with the color R,G,B.
NEO.PIXEL led_pos, R,    The optional argument 'disable' (if = 1) is useful for updating several pixels
G, B [, disable]    together; it will write the new value into memory, but it will not be displayed until
the next non-‘disable’ write causes all ‘disabled’ pixels to display their updated
values at the same time.

Set, in a stripline, the led at position 'led_pos' with the color ‘COLOR’.
NEO.PIXEL led_pos,    The content of ‘COLOR’ is a merged color value; it can be generated using the
COLOR [, disable]    function NEO.RGB().
The optional argument 'disable' (if = 1) will permit to write in the memory without
refreshing the strip; this is useful to show several leds at the same time

The NEOPIXEL are led strips based on the WS2812 Leds
NEO.SETUP pin [,nb_led]    define the pin to be used for the NEO PIXEL commands
‘Pin’ define the pin number to be used
Optionally it is possible to define the number of leds presents in the string.
By default the strip contains 512 leds.
NOTE: it is recommended to define the number of leds to have a faster refresh,
in particular for small strips.

Set, in a stripline, the leds from the position 'led_start_pos' to 'led_end_pos' with
NEO.STRIP    the color R,G,B.
led_start_pos,    The optional argument 'disable' (if = 1) will permit to write in the memory without
led_end_pos, R, G, B [,    refreshing the strip; this is useful to show several leds at the same time
disable]

Set, in a stripline, the leds from the position 'led_start_pos' to 'led_end_pos' with
NEO.STRIP    the color ‘COLOR’
led_start_pos,    The content of ‘COLOR’ is a merged color value; it can be generated using the
led_end_pos, COLOR [,    function NEO.RGB().
disable]    The optional argument 'disable' (if = 1) will permit to write in the memory without
refreshing the strip; this is useful to show several leds at the same time

Set Up a NeoMatrix chain display based on WS2812 dot matrix led modules.
NEOSCROLL.SETUP    The chain can be composed by one or more modules in daisy chain.
nb_devices, pin    The display must be connected using a single pin
[,serpentine]    ‘Nb_devices’ defines how many modules are connected
‘pin’ defines the pin used for the signal
‘Serpentine’ defines if the display is arranged as a serpentine; can be 0 (normal)
or 1 (serpentine). By default is 0.
Example for a 4 digit module available on ebay :
NEOSCROLL.SETUP 4, 15 ‘ 4 digits, using the pin 15

Print a message on the NeoMatrix Display.
NEOSCROLL.PRINT    The message will be shown using the command NEOSCROLL.SCROLL
msg$    ‘msg$’ defines the message to be shown

Define the message that will be shown on the NeoMatrix Display as soon as the
NEOSCROLL.NEXT msg$    message set with the command NEOSCROLL.PRINT is terminated.
Permit to maintains a continuity on the message shown.
‘msg$’ defines the message that will be printed

Defines the colors associated with the character to be shown on the NeoMatrix
NEOSCROLL.COLORS    display. The logic of the colors is described in the specific NeoMatrix chapter
col$

Defines the colors of the message defined with the command
NEOSCROLL.    NEOSCROLL.NEXT
NEXTCOLORS col$

Show in a given position the message defined with the command
NEOSCROLL.SHOW pos    NEOSCROLL.PRINT or the command NEOSCROLL.NEXT
[, brightness]    ‘Pos’ define the position of the message (in pixels)
‘brightness” defines the luminosity of the display from 0 (blank) to 255 (max)
The position 1 if the rightmost line of the display and increasing this value will
move the text more on the left. Decrementing (negative numbers) this value will
move the text more on the right.

Set a new message without resetting the message at the initial position.
NEOSCROLL.TEXT msg$    Useful to modify the message while it’s already scrolling.
‘msg$’ defines the new message to be shown

Execute a single pixel scroll from the right to left of the message set on the
NEOSCROLL.SCROLL    DotMatrix display. In order to maintain a continuity of the scrolling, this command
[‘brightness]    must be called on a timed interval (using a timer)
‘brightness” defines the luminosity of the display from 0 (blank) to 255 (max)

Execute a single pixel scroll oscillating the message set on the DotMatrix
NEOSCROLL.OSCILLATE display. In order to maintain a continuity of the scrolling, this command must be
[‘brightness]    called on a timed interval (using a timer)
‘brightness” defines the luminosity of the display from 0 (blank) to 255 (max)

Clear the content of the OLED display connected using I2C to the module
OLED.CLS

Initialise an OLED display connected using I2C to the module.
OLED.INIT orientation    ‘orientation’ is a number that can be 0 or 1 specifying the orientation:
[,model]
0   Landscape

1   Landscape reversed

By default the OLED SSD1306 is enabled but specifying ‘model’ as 1 the display
SSH1106 will be enabled.

The OLED predefined I2C address is 60 (3c in hex).
Before using it, the I2C bus must be initialised with the command I2C.SETUP

Example :
I2C.SETUP 21, 22 ' set I2C port on pins 21 and 22
OLED.INIT 1 ‘ init OLED at landscape reversed

In case of the display SH1106, the command is
OLED.INIT 1, 1 'init OLED at landscape reversed, SSH1106

Defines how the image is sent on the OLED after each drawing command.
OLED.REFRESH fmt    If ‘fmt’ = 1, the image is automatically refreshed after each drawing command.
If ‘fmt’ = 0, the image must be manually refreshed with OLED.REFRESH 0
This method provides a double buffer permitting to draw several objects on the
screen avoiding flickering.

Set the color used by the OLED drawing commands.
OLED.COLOR color    The color is defined as above:

0    Black

1    White

2    Reverse

Draw a pixel at the position x, y on the OLED display
OLED.PIXEL x, y

Draw a line between the point (x1,y1) and the point (x2,y2) on the OLED display
OLED.LINE x1, y1, x2, y2

Draw a rectangle at the point (x,y) with the specified width, height on the OLED.
OLED.RECT x,y, width,    Specifying 1 for the argument fill, the rectangle will be filled.
height [,fill]

Draw a circle at the point (x,y) with the specified radius on the OLED display.
OLED.CIRCLE x, y, radius   Specifying 1 for the argument fill, the circle will be filled.
[, fill]

Set the font used by the OLED.PRINT command.
OLED.FONT font_num    The font_num is defined as above (by default the font 1 is selected)

1   Arial MT 10    Width : 10px    Height:13px

2   Arial MT 16    Width : 16px    Height:19px

3   Arial MT 24    Width : 24px    Height:28px

Print a text on the OLED display.
OLED.PRINT x, y, text$     ‘x’ and ‘y’ define the position where ‘text$’ will be printed.
[background]    An optional ‘background’ parameter permit to specify the background color.

Shows an image in XBM format from the internal disk on the OLED display.
OLED.IMAGE x, y, image$    ‘X’ and ‘y’ define the position where the image will be shown
‘image$’ is the name of the file containing the image

Shows an image in BMP format from the internal disk on the OLED display.
OLED.BMP x, y, image$    ‘X’ and ‘y’ define the position where the image will be shown
‘image$’ is the name of the file containing the image

This controls the action taken if an error occurs while running a program and
ONERROR ABORT or    applies to all errors including syntax errors.
ONERROR IGNORE or    ONERROR ABORT will display the error message and abort the program. This
ONERROR SKIP [nn] or    is the normal behaviour and is the default when a program starts running.
ONERROR CLEAR or    ONERROR IGNORE will cause any error to be ignored.
ONERROR GOTO label    ONERROR SKIP will ignore an error in a number of commands (specified by the
number 'nn') executed following this command. 'nn' is optional, the default if not
specified is one.
After the number of commands has completed (with an error or not) the
behaviour will revert to ONERROR ABORT.
If an error occurs and is ignored/skipped the read only variable BAS.ERRNUM
will be set to non zero and BAS.ERRMSG$ will be set to the error message that
would normally be generated. These are reset to zero and an empty string by
ONERROR CLEAR. They are also cleared when the program is run and when
ONERROR IGNORE and ONERROR SKIP are used. ONERROR IGNORE can
make it very difficult to debug a program so it is strongly recommended that only
ONERROR SKIP be used.
In addition the command ONERROR GOTO label permits to define a routine that
can manage the error; issuing RETURN inside this routine, will return to the line
following the error.

Define the label where the program will jump when an error occurs during the
ONESPNOWERROR    transmission of an ESP-NOW message.
[label | OFF]    This happen, in particular, when the receiver device has not received the
message

Define the label where the program will jump when an ESP-NOW message is
ONESPNOWMSG [label |    received
OFF]

Define a label where the program will jump when the APDS9960 sensor detects
ONGESTURE [label |    a gesture. To disable ONGESTURE OFF
OFF]

Define a label where the program will jump when an html object present in the
ONHTMLCHANGE [label |    output html page changes its value. The code must be terminated with
OFF]    ‘RETURN’.
To disable ONHTMLCHANGE OFF

Define a label where the program will jump when a reload of the output html
ONHTMLRELOAD [label |    page is requested or a new client connects to this page. The code must be
OFF]    terminated with ‘RETURN’. To disable ONHTMLRELOAD OFF

Define a label where the program will jump when an IR code is received by the
ONINFRARED label    Infrared receiver. The script branch must be terminated with ‘RETURN’.
To disable ONINFRARED OFF

Define a label where the program will jump when an MQTT message is received
ONMQTT label    The script branch must be terminated with ‘RETURN’.
To disable ONMQTT OFF

Define a label where the program will jump when an RFID device is detected
ONRFID label    The script branch must be terminated with ‘RETURN’.
To disable ONRFID OFF

Define a label where the program will jump when a message is received on the
ONSERIAL [label | OFF]     serial port (console). The code must be terminated with ‘RETURN’.
To disable ONSERIAL OFF

Define a label where the program will jump when a message is received on the
ONSERIAL2 [label | OFF]    serial port #2. The code must be terminated with ‘RETURN’
To disable ONSERIAL2 OFF

Define a label where the program will jump when the TFT screen is touched. The
ONTOUCH [label | OFF]    code must be terminated with ‘RETURN’
To disable ONTOUCH OFF.
Useful in combination with the functions TOUCH.X and TOUCH.Y

Define a label where the program will jump when a UDP message is received.
ONUDP [label | OFF]    The code must be terminated with ‘RETURN’.
To disable ONUDP OFF

Define a label where the program will jump when a URL AJAX GET request is
ONURLMESSAGE [label |    received. This is typically when the url http://local_ip/msg?param=value is
OFF]    accessed. For more detail refers to the dedicated paragraph..
To disable ONURLMESSAGE OFF.
Useful in combination with URLMSGRETURN and URLMSGGET$
More information here

Define a label where the program will jump when a WGETASYNC message is
ONWGETASYNC [label |     received. The code must be terminated with ‘RETURN’.
OFF]    To disable ONWGETASYNC OFF

Define CPU speed in Mhz of the module.
OPTION.CPUFREQ    The value can be 80, 160 or 240. The default value is 240Mhz.
80|160|240    Setting the speed at 80Mhz, will divide by 3 the speed of the module but lower
the power requirement of the module by around 5mA

Define the RAM available lower limit. If during the execution of the program this
OPTION.LOWRAM value    limit is reached, the program automatically stops with an OUT OF MEMORY
error message. By default the value is defined at 10000.
As it introduces a little overhead, it can be disabled setting this option at 0
(however this is not recommended).

Pause the module for ‘delay’ milliseconds.
PAUSE delay    During the pause, all the activities are not suspended (it is non-blocking).
This means that all interrupts will continue to be managed.

Setup a PWM / SERVO drive module based on the chip PCA 9685.
PCA9685.SETUP addr    This module must be connected using the bus I2C.
‘Add’ defines the I2C address of the chip (normally 64)
Example:
PCA9685.SETUP 64 ‘ set the module at the I2C address 64 (40 in hexadecimal)

Set the PWM frequency of the PWM / Servo module PCA 9685
PCA9685.SETFREQ freq     ‘Freq’ defines the frequency of the PWM signal
The value can be from 24 Hz to 1526 Hz.
To drive servos, the frequency must be 50 Hz
Example:
PCA9685.SETFREQ 50 ‘ set the PWM frequency at 50 Hz

Set the PWM signal on one of the 16 outputs of the PCA9685 module.
PCA9685.PWM pin, value   ‘Pin’ can be from 0 to 15
‘Value’ can be from 0 to 4095.
Example:
PCA9685.PWM 0, 2048 ‘ put the output 0 at 50% duty cycle

Initialise the PID controller with the Kp, Ki, and Kd parameters.
PID1.INIT Kp, Ki, Kd     As there are 4 PID controllers, the prefix can be PID1, PID2, PID3 or PID4.

Set the output limits of the given PID controller.
PID1.LIMITS min, max     If not defined the limits are defined as 0 to 255.
As there are 4 PID controllers, the prefix can be PID1, PID2, PID3 or PID4.

Set the sampling period for the given PID controller.
PID1.PERIOD msec    If not defined the default value is 100 msec.
As there are 4 PID controllers, the prefix can be PID1, PID2, PID3 or PID4.

Modify the PID parameters for the given PID controller.
PID1.PARAMS Kp, Ki, Kd   As there are 4 PID controllers, the prefix can be PID1, PID2, PID3 or PID4.

Set the working mode of the given PID controller.
PID1.SETMODE mode    If ‘mode’ is set to 0, the controller will be stopped and the output value will be
frozen.
By default the ‘mode’ is set to 1.
As there are 4 PID controllers, the prefix can be PID1, PID2, PID3 or PID4.

Set the value of any external I/O pin.
PIN(pin_number) = val    The pin_number refers to GPIO and can be from 0 ... 5 or 12 ...33
The val can be 0 or 1 to set the pin to LOW or HIGH
Before being used, the pin must be set as OUTPUT with the command
PIN.MODE

The function PIN.DAC pin, value can be used to set the output voltage on
PIN.DAC pin_number,    the pin 25 or 26 (only these pins are available for analog output)
value    The output voltage is approximately 0V @ value=0 and 3.3V @ value=255

Set any pin to digital mode as input or output.
PIN.MODE pin_number,     The ‘pin_number’ can be from 0 to 39.
mode [,PULLUP |    The ‘mode can’ be INPUT or OUTPUT or SPECIAL
PULLDOWN ]    The optional parameter PULLUP permits to add a weak pullup resistor on the
pin.
The optional parameter PULLDOWN permits to add a weak pulldown resistor on
the pin.
The mode SPECIAL can be used to restore the normal functionality to any pin.
For example, if the pin GPIO1 (normally assigned to the TX functionality) has
been defined as input (with the command PIN.MODE 1, INPUT), its normal
functionality can be restored with the command
PIN.MODE 1, SPECIAL

Play mp3 files stored in the internal disk or from the SD card.
PLAY.MP3 mp3$    The sound is played in the background, even if the program is stopped, until the
end of the record or executing the command PLAY.STOP.
Example:
PLAY.MP3 “/mp3/music.mp3”

Play an mp3 streaming web radio.
PLAY.STREAM stream$    The sound is played in the background, even if the program is stopped, until the
[,buffer]    execution of the command PLAY.STOP.
The optional argument ’buffer’ defines the size of the memory block allocated as
an input buffer. Its value is 20000 by default and can be increased up to the free
RAM available..
Example:
PLAY.STREAM "http://91.121.159.124:8000/eko-des-garrigues-128k.mp3"

Set the destination output for the sound player commands.
PLAY.SETUP dest [,buffer]    If ‘dest’ is 0 is the output will be sent to the GPIO25 and 26 ( and the internal
[,mono]    speaker for the M5stack)
If ‘dest’ is 1 is the output will be sent to the external DAC
If ‘dest’ is 2 is the output will be sent to the GPIO25 and 26 ( and the internal
speaker for the M5stack) but using the PDM mode
The optional argument ’buffer’ defines the size of the memory block allocated as
an output buffer.
Its value is 8 by default and can be increased up to 64.
Increasing the size of the buffer will permit to reduce some glitches that may
occur in case of strong WiFi activity.
The optional argument ‘mono’, if set to 1, set the output in mono mode (useful
for single channel speaker)
If the command PLAY.SETUP is run without arguments, the sound is sent by
default to the internal speaker.

Example:
PLAY.SETUP 1 ‘ define the output to the external DAC

Speaks a vocal message using the internal SAM speech synthesizer.
PLAY.SPEAK message$ [,    The message must be composed of english words and limited to 255 characters.
phonetic]    It can optionally talk using phonemes; in this case ‘phonetic’ must be 1.
Example :
PLAY.SPEAK “The quick brown fox jumps over the lazy dog”

Stop the playing of sound
PLAY.STOP

Speaks a vocal message using the voice synthesis available in google translate.
PLAY.VOICE "message",
"language" [, "filename"] [,
action]

Defines the output volume.
PLAY.VOLUME volume    It can be from 0 to 100 but greater than 100 values are accepted if the sound file
was recorded with low volume
Example:
PLAY.VOLUME 50 ‘ set the sound at 50%

Play wav files stored in the internal disk or from the SD card.
PLAY.WAV    The sound is played in the background, even if the program is stopped, until the
end of the record or executing the command PLAY.STOP.
Example:
PLAYWAV “/wav/music.wav”

Outputs text to the serial port (console)
PRINT expression[[,;    Multiple expressions can be used and must be separated by either a:
]expression] ...    - Comma (,) which will output the tab character
- Semicolon(;) which will not output anything (it is just used to separate
expressions).
A semicolon (;) at the end of the expression list will suppress the automatic
output of a carriage return/ newline at the end of a print statement.
Integers (whole numbers) are printed without a decimal point while fractions are
printed with the decimal point and the significant decimal digits. Large floating
point numbers are printed in scientific number format.

Outputs text to the serial port #2.
PRINT2 expression [[,;    Multiple expressions can be used and must be separated by either a:
]expression] ...    - Comma (,) which will output the tab character
- Semicolon(;) which will not output anything (it is just used to separate
expressions).
A semicolon (;) at the end of the expression list will suppress the automatic
output of a carriage return/ newline at the end of a print statement.
Integers (whole numbers) are printed without a decimal point while fractions are
printed with the decimal point and the significant decimal digits. Large floating
point numbers are printed in scientific number format.

Attach a PWM channel to a given output pin.
PWM.SETUP pin, chan,    ‘pin’ can be any output pin
default, [,freq] [,resol]    ‘chan’ can be from 0 to 15.
‘default is the initial pwm value set to the output
‘freq’ is the pwm frequency; by default is 10KHz
‘resol’ is the resolution; by default is 8bits

Frequency limits depend on resolution.
For duty resolution of 8 bits, the maximal frequency is 312.5 kHz.
The available duty levels are (2^bit_num)-1, where bit_num can be 1-15.
The maximal frequency is 80000000 / 2^bit_num
NOTE for the M5stack:
The channel 0 is dedicated to the internal speaker (pin 25)
The channel 7 is dedicated to the TFT backlight (pin 32)
See the PWM chapter for more details

Detach the pin from the PWM output.
PWM.SETUP pin, OFF

Set a given value to the PWM channel.
PWM.OUT chan, value    The channel is associated to a given pin with the command PWM.SETUP
‘chan’ can be from 0 to 15
‘value’ can be from 0 to the max defined by the resolution (by default 0 to 255)

Reads values from DATA statements and assigns these values to the named
READ var1 [,var2] ...    variables. Variable types in a READ statement must match the data types in
DATA statements as they are read.
See also DATA and RESTORE.

Reboots the module (software reset)
REBOOT

Refresh (sync) the variables in the basic code with the corresponding variables
REFRESH    in the input html page (one shot)

Resets the line and position counters for the READ statement at the beginning
RESTORE [label]    or a specific position defined by ‘label’

Set the RTC module (DS1307 or DS3231) with the supplied date / time
RTC.SETTIME Year,    ‘Year’ can be from 0 (for 2000) to 99 (for 2099)
Month, Day, Hours,    ‘Month’ can be from 1 (january) to 12 (december)
Minutes, Seconds    ‘Day’ can be from 1 to 31
‘Hours’ can be from 0 to 23
‘Minutes’ can be from 0 to 59

‘Seconds’ can be from 0 to 59
See also RTC.DATE$ and RTC.TIME$

Send one or more bytes to the serial port (console).
SERIAL.BYTE ch1 [,ch2] .    The bytes can be one or more separated by a comma.
..    The values can be any value from 0 to 255.
Example :
SERIAL.BYTE &h10, &h00, &h12, &h09

Send one or more byte to the serial port #2.
SERIAL2.BYTE ch1 [,ch2]    The bytes can be one or more separated by a comma.
...    The values can be any value from 0 to 255.
Example :
SERIAL2.BYTE &h10, &h00, &h12, &h09

Set the speed for the Serial Port (console)
SERIAL.MODE baudrate    The format is fixed to 8 bits No parity 1 bit stop.
[, bits, parity, stop]    ‘baudrate’ defines the speed (can be any allowed value)
‘bits’ can be from 5 to 8
‘parity’ {0 = none : 1 = odd, 2 = even)
‘stop’ can be 1 or 2

Set the speed and the pins for the serial port #2
SERIAL2.MODE    It is possible to specify any pin for the TX and RX signals.
baudrate, pin_tx, pin rx [,   The format is fixed to 8 bits No parity 1 bit stop.
bits, parity, stop] [,    ‘baudrate’ defines the speed (can be any allowed value)
TXbuffer, RXbuffer]    ‘pin_tx’ defines the pin for the TX signal
‘pin_rx’ defines the pin for the RX signal.
‘bits’ can be from 5 to 8
‘parity’ {0 = none : 1 = odd, 2 = even)
‘stop’ can be 1 or 2
‘TXbuffer’ defines the size of the TX buffer (default is 256)
‘RXbuffer’ defines the size of the RX buffer (default is 256)

Set the internal timekeeper with the supplied date / time
SETTIME Year, Month,    ‘Year’ can be from 70 (for 1970) to 38 (for 2038); values >100 are accepted so
Day, Hours, Minutes,    2017 can be specified as 17 or 117.
Seconds    ‘Month’ can be from 1 (january) to 12 (december)
‘Day’ can be from 1 to 31
‘Hours’ can be from 0 to 23
‘Minutes’ can be from 0 to 59
‘Seconds’ can be from 0 to 59

Put the ESP in deep sleep (low energy) for 'value' seconds.
SLEEP value [,pin, level]     At the end of the period, the unit will reboot and reload the default basic
program.
Optionally, it is possible to wake up the module using an external signal sent on
an input pin
In this case the pin and the level must be specified in addition to the time value.
Only RTC IO can be used as a source for external wake up.
They are pins: 0,2,4,12-15,25-27,32-39.
Level is 1 for wakeup on High and 0 for wakeup on Low

Send a WebSocket message only to a specific client.
SOCKET client, msg$    This command should not be used as It will probably be removed in the future
‘client’ is the number of the client
‘msg$’ is the message to be sent

Defines the ‘pin’ used as CS for the SPI functions.
SPI.CSPIN pin [, polarity]    Because the ESP32 uses multitasking, the CS pin is managed directly by Annex
The optional parameter ‘polarity’ defines if the CS signal must be active low (0
= default) or active high (1).
This command will set the pin automatically as output.

Initialise the SPI port with the speed (bits/sec)
SPI.SETUP speed    The speed can be max 80000000 (80MHz for CPU running at 160MHz)
[,data_mode [, bit_order]]    The optional parameters are:
data_mode : can be 0 (default) 1, 2 or 3.
bit_order : can be 0 (lsb_first) or 1 (msb_first - default)

Stops the SPI bus activity and restore the control on the SPI I/O pins (18 - 19 -
SPI.STOP    23).
After this command these pins can be used again as standard GPIO

Initialize an ST7920 display connected using SPI to the module.
ST7920.INIT CS_pin    ‘CS_pin’ defines the pin used for the CS signal
This command initialise automatically the SPI bus at 1 Mhz (max frequency
allowed by the display)

Example :

ST7920.INIT 15 ‘ init the ST7920 with the CS at pin 16

Clear the content of the ST7920 display connected using SPI to the module
ST7920.CLS

Defines how the image is sent on the ST7920 after each drawing command.
ST7920.REFRESH fmt    If ‘fmt’ = 1, the image is automatically refreshed after each drawing command.
If ‘fmt’ = 0, the image must be manually refreshed with ST7920.REFRESH 0
This method provides a double buffer permitting to draw several objects on the
screen avoiding flickering.

Set the color used by the ST7920 drawing commands.
ST7920.COLOR color    The color is defined as above:

0    Black

1    White

2    Reverse

Draw a pixel at the position x, y on the ST7920 display
ST7920.PIXEL x, y

Draw a line between the point (x1,y1) and the point (x2,y2) on the ST7920
ST7920.LINE x1, y1, x2,    display
y2

Draw a rectangle at the point (x,y) with the specified width, height on the
ST7920.RECT x,y, width,    ST7920.
height [,fill]    Specifying 1 for the argument fill, the rectangle will be filled.

Draw a circle at the point (x,y) with the specified radius on the ST7920 display.
ST7920.CIRCLE x, y,    Specifying 1 for the argument fill, the circle will be filled.
radius [, fill]

Set the font used by the ST7920.PRINT command.
ST7920.FONT font_num    The font_num is defined as above (by default the font 1 is selected)

1    Arial MT 10    Width : 10px    Height:13px

2    Arial MT 16    Width : 16px    Height:19px

3    Arial MT 24    Width : 24px    Height:28px

Print a text on the ST7920 display.
ST7920.PRINT x, y, text$     ‘x’ and ‘y’ define the position where ‘text$’ will be printed.
[background]    An optional ‘background’ parameter permits to specify the background color.

Shows an image in XBM format from the internal disk on the ST7920 display.
ST7920.IMAGE x, y,    ‘X’ and ‘y’ define the position where the image will be shown
image$    ‘image$’ is the name of the file containing the image

Shows an image in BMP format from the internal disk on the ST7920 display.
ST7920.BMP x, y, image$    ‘X’ and ‘y’ define the position where the image will be shown
‘image$’ is the name of the file containing the image

Print a message on the display TM1637.
TM1637.PRINT msg$ [,    All ASCII characters can be used but will be shown within the limitation of the 7
brightness ]    segments of the display. The decimal point and the colon (:) are automatically
managed if the display support them.
‘msg$’ defines the message to be shown
‘brightness” defines the luminosity of the display from 0 (blank) to 7 (max)
By default the luminosity is at 7

Defines the pins to be used for the display TM1637.
TM1637.SETUP data_pin,    ‘data_pin’ defines the pin allocated for the signal DIO of the display
clock_pin [, bit_delay] [,   ‘clock_pin” defines the pin allocated for the signal CLK of the display
display_type]    ‘bit_delay’ permit to add a delay when the display module is provided with
capacitors on the input pin. Its value is 5 by default and should be defined at 100
in this case.
‘display_type’ must be 1 if a “6 digits” display is connected

Print a message on the display TM1638. The message can be up to 8 chars.
TM1638.PRINT msg$ [,    All ASCII characters can be used but will be shown within the limitation of the 7
brightness ]]    segments of the display.
‘msg$’ defines the message to be printed
‘brightness” defines the luminosity of the display from 0 (blank) to 15 (max)
By default the luminosity is at 15

Defines the pins to be used for the display TM1638.
TM1638.SETUP data_pin,    ‘data_pin’ defines the pin allocated for the signal DIO of the display
clock_pin, strobe_pin    ‘clock_pin” defines the pin allocated for the signal CLK of the display
‘strobe_pin” defines the pin allocated for the signal STB of the display

Controls the 8 leds installed on the module TM1638.
TM1638.LEDS val    ‘Val’ is an 8-bits value where each bit is associated with a led.
Example :
TM1638.LEDS 1 ‘ illuminated the led 1

Display a bitmap file on the TFT display.
TFT.BMP filename$, [x, y     The file must be present on the local disk before use.
[, back_color] ]    The file format must be ".bmp" with 24 or 32 bits.
The image can be of any size but is limited to 320 x 240 (resolution of the
display).
The position (x, y) is optional; if specified, the image will be drawn from that
point.
The back color is useful for 32bit images when a transparent color is defined; in
this case the transparency will be replaced by the ‘back_color’.
Defining a back_color at -1, the transparency will be maintained, useful to put
icons on the top of an image.
‘filename$’ is the name of the bmp file
‘x’ is the horizontal position of the image
‘y’ is the vertical position of the image
‘back_color’ (optional) is the background color (-1 by default)
Example
TFT.BMP "/icon1.bmp", 50, 50

Set the TFT backlight intensity.
TFT.BRIGHTNESS val    ‘val’ can be from 0 (dark) to 255 (max)
Example:
TFT.BRIGHTNESS 128 ‘ set the luminosity at 50%

Trace a circle at the point (x,y) with the specified radius.
TFT.CIRCLE x, y,    Specifying 1 for the argument fill, the circle will be filled.
radius,color [, fill]    Example
A filled circle at 20,20 radius 18, with a reddish color
TFT.CIRCLE 20,20,18,TFT.RGB(255,10,10),1

Fill the whole screen with a given color.
TFT.FILL color    ‘color’ is the color; as it must be a 16 bit color (RGB565), its value can be from 0
to 65535.
The color can be obtained specifying the R,G,B components with the function
TFT.RGB.
Example:
TFT.FILL 0 ‘ fill the screen with black (equivalent of CLS)

Display a BMP or JPG file on the TFT display.
TFT.IMAGE filename$, [x,     The file must be present on the local disk before use.
y [, back_color] ]    The file format must be ".bmp" with 24 or 32 bits or “.jpg”
The image can be of any size but is limited to 320 x 240 (resolution of the
display).
The position (x, y) is optional; if specified the image will be drawn from that point.
The back color is useful for 32bit images when a transparent color is defined; in
this case the transparency will be replaced by the ‘back_color’.
Defining a back_color at -1, the transparency will be maintained, useful to put
icons on the top of an image.
‘filename$’ is the name of the image file
‘x’ is the horizontal position of the image
‘y’ is the vertical position of the image
‘back_color’ (optional) is the background color (-1 by default)
Example
TFT.IMAGE "/icon1.bmp", 50, 50
TFT.IMAGE “/roses.jpg”, 64, 64

Initialize a TFT ILI9431 display connected to the module.
TFT.INIT orientation    ‘orientation’ is a number between 0 and 3 specifying the orientation:

0    Portrait

1    Landscape

2    Portrait reversed

3    Landscape reversed

Example :
TFT.INIT 1    ‘ Landscape
Check the chapter about the TFT display for more details

Display a JPG file on the TFT display.
TFT.JPG filename$, [x, y [,   The file must be present on the local disk before use.
scale] ]    The file format must be “.jpg”
The image can be of any size but is limited to 320 x 240 (resolution of the
display).
The position (x, y) is optional; if specified the image will be drawn from that point.

‘filename$’ is the name of the jpg file
‘x’ is the horizontal position of the image
‘y’ is the vertical position of the image
‘scale’(optional) enable to scale the image (see next table)

scale    Scaling effect
0    1:1
1    1:2
2    1:4
3    1:8

Example
TFT.JPG “/roses.jpg”, 64, 64

Trace a line on the TFT between the point (x1,y1) and the point (x2,y2) with the
TFT.LINE x1, y1, x2, y2,    color ‘col’
col    Example:
TFT.LINE 50, 50, 150, 150, TFT.RGB(255, 0, 0)

Draw a pixel at the position x, y with the color ‘col’
TFT.PIXEL x, y, col    TFT.PIXEL 50, 50, red

Draw a text on the TFT display.
TFT.PRINT expression [[,;     Multiple expressions can be used and must be separated by either a:
]expression] ...    - Comma (,) which will output the tab character
- Semicolon(;) which will not output anything (it is just used to separate
expressions).
A semicolon (;) at the end of the expression list will suppress the automatic
output of a carriage return/newline at the end of a print statement.
Integers (whole numbers) are printed without a decimal point while fractions are
printed with the decimal point and the significant decimal digits. Large floating
point numbers are printed in scientific number format.

Trace a rectangle at the point (x,y) with the specified width, height and color.
TFT.RECT x, y, width,    Specifying 1 for the argument fill, the rectangle will be filled.
height, color [ [,fill] ,     Specifying a value for ‘round_radius’, the rectangle will be rounded at the
[round_radius] ]    corners with the value specified.
Example:
TFT.RECT 100, 50, 50, 50, TFT.RGB(255, 128, 0)

Sets the SPI frequency for the TFT. The default value is typically 40MHz
TFT.SETFREQ freq    (40,000,000), but it can vary depending on the specific TFT model being used.
Increasing the speed to 80MHz can enhance display performance, but this may
not be compatible with all TFT displays. For instance, it may not work with the
M5Stack.

Set the color and the background of the text that will be printed with the
TFT.TEXT.COLOR color    command TFT.PRINT
[,backcolor]    ‘color’ define the color of the text
‘backcolor’ (optional) defines the background of the text
If ‘backcolor’ is not defined, the background will be black

Position the text cursor at the point (x, y).
TFT.TEXT.POS x, y    The text will be printed at that position with the command TFT.PRINT

Set the size of the text that will be printed with the command TFT.PRINT
TFT.TEXT.SIZE size    The ‘size’ can be from 1 to 8.

Starts a timer causing the program to periodically jump to the defined label.
TIMER0 interval, label    The RETURN at the end of the timer branch causes program control to return to
where it was before being interrupted by TIMER0.
‘Interval’ defines the periodicity (milliseconds)
‘Label’ defines the place where the timer will jump regularly.
Setting the interval to 0 will disable it.
Note: The Timer0 has a higher priority than Timer1.
Example
TIMER0 1000, cycle -> jumps to ‘cycle’ at each second

Starts a timer causing the program to periodically jump to the defined label.
TIMER1 interval, label    The RETURN at the end of the timer branch causes program control to return to
where it was before being interrupted by TIMER1.
‘Interval’ defines the periodicity (milliseconds)
‘Label’ defines the place where the timer will jump regularly.
Setting the interval to 0 will disable it.
Example
TIMER1 1000, cycle -> jumps to ‘cycle’ at each second

Start the calibration of the touch screen. The user will be asked to click on 4
TOUCH.CALIB    crosses.
The calibration values will be stored inside the module and stay in effect even
after restarts.

Start the UDP Server.
UDP.BEGIN port    ‘port’ is the udp port to be open (numerical).
All the messages received on this port can be read with the function
UDP.READ$

Send an UDP message back to the original transmitter.
UDP.REPLY msg$ [,port]     Permits to answer directly without specifying the IP and port.
It is optionally possible to specify the remote port with the argument ’port’

Stop the UDP server.
UDP.STOP

Send a UDP message to the client defined with the IP address ‘ip’ and the port
UDP.WRITE ip, port, msg$   ‘port". The message ‘msg$" must be a String.
UDP.Begin must be used to initialise the UDP port before using UDP.write

Returns a message to the client that sent the URL AJAX GET request.
URLMSGRETURN msg$    Is an async request, so it can work in parallel with other tasks.
[,content_type$]    When the program is not running, any request will receive the message
"STOPPED".
The message can be optionally composed of an hex string in the format of 2 hex
char per byte (ex: “3a552b23”) associated with a content type string (ex:
"image/gif").
For more detail refers to the dedicated paragraph..
Useful in combination with ONURLMESSAGE and URLMSGGET$
More information here

Stops the execution of the program while waiting for events.
WAIT    Useful when using "event driven" code (timers, interrupts, triggered events, ..)

Start a GET server request in async mode
WGETASYNC server$,    ‘server$’ is the server url request
port [,header]    ‘port’ is the port number; if port=443, the connection will be done using SSL
(secure).
‘header’, if =1, will include the header in the answer (useful for debug)
The program will continue and the answer will be received in background.
As soon as the answer is completed, the program will jump to the label defined
with the command ONWGETASYNC.
To get the result, use the function WGETRESULT$.
Example :
ONWGETASYNC answer_done
WGETASYNC("www.fakeresponse.com/api/?sleep=5", 80)
For i = 0 to 10000
‘ a kind of sleep just to demonstrate that the code continues to run
Print i
Next i
Wait
answer_done:
Print WGETRESULT$
Return

Start a GET server request in async mode
WGETASYNC url$, port    url$’ is the web server url request
[,header]    If ‘url$’ starts with https:// the connection will be done using SSL (secure).
‘header’, if =1, will include the header in the answer (useful for debug)
The program will continue and the answer will be received in background.
As soon as the answer is completed, the program will jump to the label defined
with the command ONWGETASYNC.
To get the result, use the function WGETRESULT$.
Example :
ONWGETASYNC answer_done
WGETASYNC("http://www.fakeresponse.com/api/?sleep=5")
For i = 0 to 10000
‘ a kind of sleep just to demonstrate that the code continues to run
Print i
Next i
Wait
answer_done:
Print WGETRESULT$
Return

Put the module in AP-Mode using the given SSID and Password.
WIFI.APMODE SSID$,    Optionally it is possible to define the Radio Channel, the IP and the MASK
password$ [, channel] [,   address
IP$ , MASK$]    IMPORTANT : the password must be at least 9 characters

Wake Up the WiFi from the sleep mode triggered with the command
WIFI.AWAKE    WIFI.SLEEP

Connect the module to a WiFi network using the given SSID and password.
WIFI.CONNECT SSID$,    Using the optional parameter BSSID$ will start the connection to a specific WiFi
password$ [, BSSID$] [,    access point.
IP$ , MASK$ [,    It is possible to gather the connection status using the function WIFI.STATUS
GATEWAY$]]    The IP address configuration set in the config page will be used for the new
connection; this may cause the module to fall outside the WIFI network IP range.
This can be avoided leaving the IP address blank in the config page relying on
DHCP to assign them.
Optionally it is possible to define the IP, the MASK and the GATEWAY using the
optional string parameters.

Set the output power of WiFi
WIFI.POWER pow    ‘pow’ defines the value in dBm
The range is between 0 and 20.5

Starts to scan WiFi networks available.
WIFI.SCAN    Must be used in association with WIFI.NETWORKS

Put the WiFi in sleep mode.
WIFI.SLEEP    The module will be placed in “modem-sleep” mode.
This mode turns the WiFi OFF but the module will continue to work.
In this mode the power requirement is lowered to around 25mA.
Important: this will work only if the module is in AP mode with static IP address
or in STA mode

Send text content to the debug page.
WLOG [text$ | num]
Check the chapter about html objects for more details
See also the commands CLS, HTML, JSCRIPT, JSEXTERNAL, CSS and
JSCALL

Delete a parameter from a string containing a series of parameters. If the
WORD.DELPARAM    parameter exists, it will be removed, otherwise the string will not be modified.
setting$, parameter$,    The parameters are stored as below :
[,separator$]    param1=value1
param2=value2
…….
paramx=valuex
‘setting$’ defines the string containing the set of parameters

‘parameter$’ defines the parameters to be deleted.
‘separator$’ is an optional parameter specifying a different separator character.
Example, assuming that a$ is empty :
WORD.SETPARAM a$, "light", "on"
WORD.SETPARAM a$, "temp", "10"
WORD.SETPARAM a$, "pump", "off"
A$ will contain :
light=on
temp=10
pump=off

Using the following line:
WORD.DELPARAM a$, "temp"
A$ will contain :
light=on
pump=off
By default the separator is the character ‘=’.
Useful in combination with WORD.GETPARAM$, WORD.SETPARAM and
FILE.SAVE

Put a parameter into a string containing a series of parameters. If the same
WORD.SETPARAM    parameter already exists, its value will be replaced with the new one.
setting$, parameter$,   The parameters are stored as below :
value$ [,separator$]    param1=value1
param2=value2
…….
paramx=valuex
‘setting$’ defines the string containing the set of parameters
‘parameter$’ defines the parameters to be set.
‘value$’ defines the value to be set.
‘separator$’ is an optional parameter specifying a different separator character.
Example, assuming that a$ is empty :
WORD.SETPARAM a$, "light", "on"
WORD.SETPARAM a$, "temp", "10"
WORD.SETPARAM a$, "pump", "off"
A$ will contain :
light=on
temp=10
pump=off

Using the following line:
WORD.SETPARAM a$, "temp", "20"
A$ will contain :
light=on
temp=20
pump=off

By default the separator is the character ‘=’.
Useful in combination with WORD.GETPARAM$, WORD.DELPARAM and
FILE.SAVE
