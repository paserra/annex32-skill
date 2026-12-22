<!-- Annex32 manuale 2.99.29, sezione "FUNCTIONS:" (testo verbatim, immagini omesse) -->

FUNCTIONS:
The functions are divided into 2 groups :
   - Numerical functions (Double precision / integer)
   - String functions
The string functions are always terminated by a ‘$’ (dollar) sign.

NUMERICAL FUNCTIONS

Returns the absolute value of the argument 'number'
ABS(number)

Returns the arccosine value of the argument 'number' in radians
ACOS(number)

Returns the external voltage applied to the ADC pin defined as a digital value ranging
ADC(pin)    from 0 (0v) to 4095.
Input voltage range is 0 ... 3.3V.

Initialise a APDS9960 sensor connected using I2C to the module.
APDS9960.SETUP (mode)    ‘mode’ determine the sensing modality as per the table below :

MODE    SENSING MODALITY

1     Gesture Detection

2     Ambient Light and RGB Color Sensing

3     Proximity Sensing

Before using it, the I2C bus must be initialised with the command I2C.SETUP
This function returns 1 if the APDS9960 sensor is found, otherwise it returns 0

Returns the last gesture detected by the APDS9960 sensor.
APDS9960.READGESTURE    The APDS9960 sensor must be set in “Gesture Detection” mode before using this
function ( APDS9960.SETUP(1) )
The returned value is :
VALUE    GESTURE
0    NONE

1   LEFT
2   RIGHT
3    UP
4   DOWN
5   NEAR
6   FAR

Returns the ambient luminosity detected by the APDS9960 sensor.
APDS9960.AMBIENT    The APDS9960 sensor must be set in “Ambient Light and RGB Color Sensing” mode
before using this function ( APDS9960.SETUP(2) )
The range of the returned value is from 0 to 65535

Returns the red light intensity detected by the APDS9960 sensor.
APDS9960.RED    The APDS9960 sensor must be set in “Ambient Light and RGB Color Sensing” mode
before using this function ( APDS9960.SETUP(2) )
The range of the returned value is from 0 to 65535

Returns the green light intensity detected by the APDS9960 sensor.
APDS9960.GREEN    The APDS9960 sensor must be set in “Ambient Light and RGB Color Sensing” mode
before using this function ( APDS9960.SETUP(2) )
The range of the returned value is from 0 to 65535

Returns the blue light intensity detected by the APDS9960 sensor.
APDS9960.BLUE    The APDS9960 sensor must be set in “Ambient Light and RGB Color Sensing” mode
before using this function ( APDS9960.SETUP(2) )
The range of the returned value is from 0 to 65535

Returns the distance information detected by the APDS9960 sensor.
APDS9960.PROXIMITY    The APDS9960 sensor must be set in “Proximity Sensing” mode before using this
function ( APDS9960.SETUP(3) )
The range of the returned value is from 0 to 255

Set the gain of the gesture sensing provided by the APDS9960 sensor.
APDS9960.GESTUREGAIN (gain)    ‘gain’ can be one of the following values:

GAIN    MEANING
0    1x
1    2x
2    4x
3    8x

This function returns 1 if the function was successful, otherwise it returns 0

Set the inensity of the LED used during the gesture sensing provided by the
APDS9960.GESTURELED (intensity)   APDS9960 sensor.
‘intensity’ can be one of the following values:

INTENSITY    MEANING
0    100 mA
1    50 mA
2    25 mA
3    12.5 mA

This function returns 1 if the function was successful, otherwise it returns 0

Returns the ASCII code of the first char in ‘string$’
ASC(string$)

Returns the arcsine value of the argument 'number' in radians
ASIN(number)

Returns the arctangent of the argument 'number' in radians
ATAN(number)

Returns the angle whose tangent is the quotient of two specified numbers.
ATAN2(x, y)

Returns the version of the Basic in numerical format
BAS.VER    Example:
Print BAS.VER
1.25

Returns the line number where the error happened. Value of 0 means no error.
BAS.ERRLINE    It is reset to 0 with the command ONERROR CLEAR, or by running the program, or
with the command ONERROR IGNORE, or ONERROR SKIP.

Returns a number where non zero means that there was an error.
BAS.ERRNUM    It is reset to 0 with the command ONERROR CLEAR, or by running the program, or
with the command ONERROR IGNORE, or ONERROR SKIP.

Initialise a BME280 sensor connected using I2C to the module.
BME280.SETUP(address)    ‘address’ defines the I2C address of the sensor. The value can be &h76 or &h77.
Before using it, the I2C bus must be initialised with the command I2C.SETUP
Returns 1 if the BME280 sensor has been found, otherwise returns 0

Returns the current altitude using the baro pressure from the sensor BME280.
BME280.ALT(qnh)    The sea level pressure (in HectoPascal) must be given as a reference argument.
The unit of the value returned is Meters (m)

Returns the Humidity parameter from the sensor BME280.
BME280.HUM    The unit of the value returned is ‘%’
If the value returned is always 0, the sensor is probably a BMP280.

Returns the Barometric Pressure parameter from the sensor BME280.
BME280.QFE    The unit of the value returned is HectoPascal ‘Hpa’

Returns the sea level pressure using the baro pressure from the sensor BME280.
BME280.QNH(altitude)    The current altitude (in meters) must be given as a reference argument.
The unit of the value returned is HectoPascal ‘Hpa’

Returns the Temperature parameter from the sensor BME280.
BME280.TEMP    The unit of the value returned is ‘%’

Initialise a BNO055 connected using I2C to the module.
BNO055.SETUP( address)    ‘address’ defines the I2C address of the sensor. The value can be &h28 or &h29.
Before using it, the I2C bus must be initialised with the command I2C.SETUP
Returns 1 if the BNO055 sensor has been found, otherwise returns 0

Returns the Heading angle information from the sensor BNO055.
BNO055.HEADING    The unit of the value returned is ‘degrees’

Returns the Pitch angle information from the sensor BNO055.
BNO055.PITCH    The unit of the value returned is ‘degrees’

Returns the Roll angle information from the sensor BNO055.
BNO055.ROLL    The unit of the value returned is ‘degrees’

Returns different type of information from the sensor BNO055.
BNO055.VECTOR ( param, axis)    Refer to the table below for the details of the information returned.

Example:
Print “Gyro infos x,y “, BNO055.VECTOR(3,1), BNO055.VECTOR(3,2)

PARAM    AXIS    PARAMETER    UNITS
1    Accelerometer X axis
1    2    Accelerometer Y axis    m/sec2
3    Accelerometer Z axis
1    Magnetometer X axis
2    2    Magnetometer Y axis    micro tesla
3    Magnetometer Z axis
1    Gyroscope X axis
3    2    Gyroscope Y axis    deg / sec
3    Gyroscope Z axis
1    Linear Accelerometer X axis
4    2    Linear Accelerometer Y axis    m/sec2
3    Linear Accelerometer Z axis
1    Gravity Data X axis
5    2    Gravity Data Y axis    m/sec2
3    Gravity Data Z axis
1    Euler Angle Heading
6 or any other value    2    Euler Angle Roll    deg
3    Euler Angle Pitch

Returns the calibration status of the BNO055 sensor.
BNO055.CALIB [(param)]    Used without any argument, it will return the global calibration status ( 1 = calibrated,
0 = not calibrated).
Refer to the table below when the function is called with an argument

PARAM    PARAMETER

1     System Status

2     Gyroscopes Status

3     Accelerometers Status

4     Magnetometers Status

none    Global Status (returns 1 if all are OK)
Example:
Print “Is Calibrated“, BNO055.CALIB

Round numbers with fractional portions up or down to the next whole number or
CINT(number)    integer.
For example :
- 15.46 will round to 15
- 15.57 will round to 16
- -83.45 will round to -83
- -83.55 will round to -84
See also INT() and FIX().

Converts from °C to °F
CONVERT.DEGC_TO_F(degC)

Converts from °F to °C
CONVERT.F_TO_DEGC(degF)

Converts from float number to IEEE754 binary format
CONVERT.TO_IEEE754(num)

Converts from IEEE754 binary format to float number
CONVERT.FROM_IEEE754(ieee754_bin)

Re-maps a number from one range to another. That is, a value of fromLow would
CONVERT.MAP(number, fromLow,    get mapped to toLow, a value of fromHigh to toHigh, values in-between to values
fromHigh, toLow, toHigh)    in-between, etc.

Converts a byte to BCD format
CONVERT.TO_BCD(number)

Convert to a byte from BCD format
CONVERT.FROM_BCD(number)

Returns the cosine of the argument 'number' in radians.
COS(number)

Returns the number of pulses recorded by the counter.
COUNTER.COUNT (cnt)    ‘cnt’ identifies the counter, which can be 1 or 2
It is associated with the commands COUNTER.SETUP, COUNTER.RESET

Returns the period of time between 2 successive pulses recorded by the counter.
COUNTER.PERIOD (cnt)    The value returned is expressed in uS (micro seconds).
‘cnt’ identifies the counter, which can be 1 or 2
It is associated with the commands COUNTER.SETUP, COUNTER.RESET

Converts a date in format dd/mm/yy into UNIX FORMAT.
DATEUNIX(date$)    See also TIMEUNIX, and the complementary UNIXDATE$ and UNIXTIME$

Returns the temperature of the DHT sensor set with "DHT.SETUP"
DHT.TEMP    The syntax is temp = DHT.TEMP
Returns the temperature in °C

Returns the humidity of the DHT sensor set with "DHT.SETUP"
DHT.HUM    The syntax is hum = DHT.HUM
Returns the humidity in %

Returns the heat index of the DHT sensor set with "DHT.SETUP"
DHT.HEATINDEX    The syntax is heat = DHT.HEATINDEX
Returns the heatindex in °C

Using a HC-SR04 ultrasonic sensor, this function returns the distance in cm to a
DISTANCE(pin_trig, pin_echo)    target. The range is approximately from 3 cm to 3 meters.
‘pin_trig’ and ‘pin_echo’ define the pins where the HC-SR04 module is connected.

Send an e-mail and return the status of the sending.
EMAIL from$, to$, subject$, message$   The program will stop the execution until the message is sent or an error occurs.
The result will be 1 if OK or 0 if a problem happend.
‘from$’ is the email address of the sender (ex: from_me@yahoo.com)
‘to$’’ is the email address of the receiver (ex: to_you@yahoo.com)
‘subject$’ is the subject of the message
‘message$’ is the content of the message
The sender and receiver must both be valid email addresses.
Example :
r = EMAIL ("from_me@yahoo.com", "to_you@gmail.com", "Important message " +
date$, "The memory available is " + str$(ramfree) )

Add a peer (module) to the ‘receiver’ list.
ESPNOW.ADD_PEER(MAC_add$    The peer is specified by its MAC address
[,interface] [,channel])    ‘interface’ can be 0 = AUTO (default), 1=STA, 2=AP
‘channel’ can be any valid channel numbers or 0 = current channel (default)
Returns 0 if OK or another number in case of error

Starts the ESP-NOW communications.
ESPNOW.BEGIN    Returns 0 if OK or another number in case of error

Delete a peer (module) from the ‘receiver’ list.
ESPNOW.DEL_PEER(MAC_add$)    The peer is specified by its MAC address (MAC_add$)
Returns 0 if OK or another number in case of error

Stops the ESP-NOW communications.
ESPNOW.STOP    Returns 0 if OK or another number in case of error

write a message to the peers defined in the list
ESPNOW.WRITE( msg$)    The message ‘msg$’ must be less than 250 characters.
Returns 0 if OK or another number in case of error

write a message to a specific peer defined by its MAC address (MAC_add$)
ESPNOW.WRITE( msg$,MAC_add$)    The message ‘msg$’ must be less than 250 characters.
Returns 0 if OK or another number in case of error

Returns the exponential value of 'number'.
EXP(number)

Truncate a number to a whole number by eliminating the decimal point and all
FIX(number)    characters to the right of the decimal point.
For example :
- 7.11 will return 7
- 7.85 will return 7
- -2.11 will return -2
- -2.75 will return -2
The major difference between FIX and INT is that FIX provides a true integer function
(ie, does not return the next lower number for negative numbers as INT() does).
See also INT() and CINT() .

Delete the file specified by ‘filename$’.
FILE.DELETE(filename$)    Returns 1 if the delete was successful, otherwise returns 0

Returns 1 if the file ‘filename$’ exists, otherwise returns 0
FILE.EXISTS(filename$)

Returns the size of the file (in bytes) if the file exist, otherwise returns -1
FILE.SIZE(filename$)

Returns the free disk memory available (number of bytes)
FLASHFREE

Returns the angles (in degrees) calculated by the FUSION algorithm.
FUSION.ANGLE(axis)    The returned value is :
AXIS    RETURNED INFORMATION
1    PITCH
2    ROLL
3    YAW

Returns the position at which 'pattern$’ is located into ‘string$’, starting from
INSTR([start], string$, pattern$)    (optional) start.
‘start’ can also be a negative number. In this case the pattern will be searched from
the end of the string.
The function returns 0 if pattern$ is not found

Returns the number of bytes available for retrieval with I2C.READ. This should be
I2C.LEN    called on a master device after a call to I2C.REQFROM.
Example:
Len = I2C.LEN

Reads a byte that was transmitted from a slave device to a master after a call to
I2C.READ    I2C.REQFROM.
Example:
b = I2C.READ

Read a byte from a slave device using a given device register address.
I2C.READREGBYTE (i2c_address,    ‘i2c_address’ define the I2C slave address
register)    ‘register’ defines the device register

Example:
i2c_addr = &h60 : register = 33
value = I2C.ReadRegByte i2c_addr , register
Will read the value of the register address 33 on the device with i2c address &h60.

For clarification, this command is equivalent to the following program:
i2c.begin i2c_addr
I2c.write register
i2c.end
i2c.reqfrom i2c_addr, 1
value = i2c.read
I2c.end

TBD : the syntax must be conformed to the other functions (using parentheses)

Ends a transmission to a slave device that was begun by I2C.BEGIN and transmits
I2C.END    the bytes that were queued by I2C.WRITE.
It returns a value indicating the status of the transmission:
0:success
1:data too long to fit in transmit buffer
2:received NACK on transmit of address
3:received NACK on transmit of data
4:other error

Example:
stat = I2C.END

Truncate an expression to the next whole number less than or equal to the argument.
INT(number)    For example :
- 7.11 will return 7
- 7.85 will return 7
- -2.11 will return -3
- -2.75 will return -3
The FIX() function provides a true integer function.
See also FIX() and CINT() .

Returns the length of the string ‘string$’
LEN(string$)

Returns the natural logarithm of the argument 'number'
LOG(number)

Returns the number of milliseconds elapsed since the start-up of the module
MILLIS

Setup the MQTT communications.
MQTT.Setup(server$ [,debug])    Server$ is the MQTT server url
‘debug’, if set to 1, enable some useful debug messages
Returns 258 at the first initialisation and then 0

Set the SSL certificates.
MQTT.Certif(cert_pem$    ‘cert_pem$’ is used for the main server authorisation
[,client_cert_pem$] [,client_key_pem$])   ‘client_cert_pem’ and ‘client_key_pem$’ are used for a more complex authorisation
scheme (for advanced users)
When setting the certificates, the PSK will be removed

Set the PSK as an alternative to certificate verification.
MQTT.PSK(psk_hint_key$)    When setting this PSK all the certificates will be removed

Set the last will and testament (LWT) message in the specified topic
MQTT.LWT(topic$, message$ [,Qos,    Qos can be 0, 1 or 2; if not defined defaults to 0
[,retain])    ‘retain’, if set to 1, the message is retained
Returns 0 if OK

Connect to the server using the provided login and password.
MQTT.Connect(login$, pass$ [,id$])    Optionally ID$ permits to define an arbitrary ID
Returns 0 if OK

Connect to the server without identification
MQTT.Connect("", "" [,id$])    Optionally ID$ permits to define an arbitrary ID
Returns 0 if OK

Disconnects from the MQTT server
MQTT.Disconnect[()]    Returns 0 if OK

Publish a string message in the specified topic
MQTT.Publish(topic$, message$ [,Qos]    Qos can be 0, 1 or 2; if not defined defaults to 0
[,retain])    ‘retain’, if set to 1, the message is retained
Returns the msg_id of the message sent

Subscribes to messages published to the specified topic.
MQTT.Subscribe(topic$ [,Qos])    Qos can be 0, 1 or 2; if not defined defaults to 0
Returns 0 if OK

Unsubscribes from the specified topic
MQTT.UnSubscribe(topic$)    Returns 0 if OK

Returns the current connection status.
MQTT.Connected[()]    Returns 1 if connected or 0 if disconnected

Returns the current status. It can be:
MQTT.Status[()]    MQTT_STATE_INIT = 0
MQTT_STATE_DISCONNECTED = 1
MQTT_STATE_CONNECTED = 2
MQTT_STATE_WAIT_RECONNECT = 3

Gets, in a stripline, the 32bit merged color value of the led at position 'led_pos'
NEO.GETPIXEL(pos)

Returns the 3 supplied R,G,B colours merged into a single 32bit RGB color value,
NEO.RGB(R, G, B)    useful for the NEO.PIXEL function and web page colors

Returns the value 3.1415925….
PI

Returns the computed value of the given PID controller.
PID1.COMPUTE( current_value,    The ‘target_value’ is desired output value while ‘current_value’ is the value coming
target_value)    from the sensor.
This function must be called regularly in a loop
As there are 4 PID controllers, the prefix can be PID1, PID2, PID3 or PID4.

Returns the value of any external I/O pin.
PIN(pin_number)    The pin_number refers to GPIO and can be from 0 ... 5 or 12 ...15
The value returned is 0 if the pin is LOW and 1 if the pin is HIGH

Returns the touch value for the pin ‘pin_number’.
PIN.TOUCH(pin_number)    ‘Pin_number’ can be 0, 2, 4, 12, 13, 14, 15, 27 32, 33.
The value returned is around 70 when not touched and around 15 when touched.

The ping function can be used to test the ability of the ESP32 to reach a specified
PING(host$)    destination computer. The ping command is usually used as a simple way to verify
that a computer can communicate over the network with another computer or
network device.
‘host$’ is the remote address to ping. Can be also an IP address.

Returns 1 if the remote host is reachable, otherwise returns 0 if unreachable
Example:
Print PING("www.google.com")
Print PING("192.168.1.1")
Important:
This is a script-only function which doesn’t work in ‘immediate’ mode.

Return the number x raised to the power of y
POW(x, y)

Returns available heap memory in bytes. If no parameter is provided, it returns the
RAMFREE[(mode)]
total free heap (internal RAM + SPIRAM when available).

Optional parameter mode selects a specific memory query:
-     1: Free internal RAM only (MALLOC_CAP_INTERNAL)
-     2: Free external SPIRAM only (MALLOC_CAP_SPIRAM)
-     3: Minimum ever free heap (low watermark, 8-bit capable)
-     4: Largest contiguous free block (8-bit capable)
-     5: Dumps detailed heap information to the console (no value returned, returns
0)
Notes:
-    Mode 3 helps detect peak memory usage.
-    Mode 4 is useful to evaluate fragmentation.
-    Mode 5 temporarily disables watchdogs to allow a full heap dump.

Setup the RFID module.
RFID.SETUP(CS_pin, RST_pin)   The module must be connected using the SPI BUS (see wiring in the RFID chapter)
‘CS_pin’ is the pin where the CS signal is connected
‘RST_pin’ is the pin where the RST signal is connected.
The RST signal can be left unconnected; in this case the value of -1 must be set.
This function returns a value following the table below :

VALUE    REASON
0    Failed
18    Counterfeit chip
136    Clone
144    Version 0.0
145    Version 1.0
146    Version 2.0
255    Failed

Set the gain (sensitivity) of the RFID module .
RFID.SETGAIN(gain)    By default the gain is 4 and can range from 0 (minimum) to 7 (maximum)

Define another password if the card doesn’t use the default FFFFFFFFFFFF
RFID.SETKEY(key$)

Reset the RFID reader.
RFID.RESET    This is particularly useful when reading using a wrong KEY as this function reset the
module and enables it to retry again with another KEY.

Awake the reader.
RFID.AWAKE    This is particularly useful when reading using a wrong KEY as this function awake the
module and enables it to retry again with another KEY.

Write the NUID for “UID changeable card”
RFID.SETNUID(NUID$)    See the RFID chapter for more details

Write a block of 16 bytes to the RFID card
RFID.WRITE(block, data$)    ‘block’ is the number of the block (from 0 to 63 for MIFARE 1K)
Data is a string like “010102030405060708090A0B”
The function returns the following error values:
MESSAGE    REASON
0    No error
Error during the authorisation phase.
1
Probably the password is not valid
Error during the writing phase.
2    Probably trying to write into a read only block or the content to be
written is not valid

Returns a random number in the range from 0 to ‘number' -1
RND(number)    If ‘number’ is equal to 1, the result will be a value less than 1 but greater than or
equal to zero.
If ‘number’ is a negative number, it will be used as seed by the pseudo-random
number generator algorithm. This will force a deterministic sequence.
If used without arguments (i.e. RND() ), it will return a value from the true random
generator with a random number in the range from 0 to 1.

Returns the number of chars available in the receive buffer of the serial port
SERIAL.LEN

Returns the number of chars available in the receive buffer of the serial port #2
SERIAL2.LEN

Returns the sign of the argument 'number', +1 for positive numbers, 0 for 0, and -1
SGN(number)    for negative numbers.

Returns the sine of the argument 'number' in radians.
SIN(number)

Write and receive a byte on the SPI bus.
SPI.BYTE(byte)    Send the content of ‘byte’ and returns the byte received
Example:
r = SPI.BYTE(&haa)

Return the square root of the argument ‘number’
SQR(number)

Returns the tangent of the argument 'number' in radians.
TAN(number)

Returns a 16 bit number representing the RGB565 conversion of a color specified
TFT.RGB(r,g,b)    with 8 bit resolution.
‘r’ is the red component; must be in the range 0 to 255
‘g’ is the green component; must be in the range 0 to 255
‘b’ is the blue component; must be in the range 0 to 255

Example :
TFT.FILL TFT.RGB(0,255,0) ‘ fill the screen with a full green color

Converts a time in format hh:mm:ss into UNIX FORMAT.
TIMEUNIX(time$)    See also DATEUNIX, and the complementary UNIXTIME$ and UNIXDATE$

Returns the state of the 8 buttons installed on the module TM1638.
TM1638.BUTTONS    It returns an 8-bit value where each bit is associated with a button
Example :
Print TM1638.BUTTONS ‘print 1 if the button 1 is pressed

Returns the X position of the touched position on the TFT screen.
TOUCH.X    Useful in combination with the function TOUCH.Y and the command ONTOUCH

Returns the X position of the touched position on the TFT screen.
TOUCH.Y    Useful in combination with the function TOUCH.X and the command ONTOUCH

Returns the supplied string converted into a numeric value.
VAL(string$)    Example :
a$ = “12.34”
b = val(a$)
The same function can also be used to convert from HEX :
a$ = "&hFF01"
b = val(a$)

Returns the current radio channel used for the WIFI communication.
WIFI.CHANNEL    Can be a number from 1 to 13

Return the current mode of the WIFI connection.
WIFI.MODE    The returned value is:

VALUE    MEANING

0    The WIFI is in sleep mode

1    The WIFI is in STATION mode

2    The WIFI is in AP mode

3    The WIFI in AP+STA mode

Returns the number of networks found after the command WIFI.SCAN.
WIFI.NETWORKS ( network$ )    The returned value is :
-2 if the scan is not started
-1 if the scan is not terminated
or the number of networks found (can be 0 if none)
The variable ‘network$’ will contain the list of any networks found.
‘network$’ will contain a line for each network with the SSID, the BSSID and the RSSI
separated by comma (,).

Example :
WIFI.SCAN
While WIFI.NETWORKS(A$) = -1
Wend
Print a$

The result will be (for example) :
Vodaphone, 00:50:56:C0:00:08, -50
Orange, 00:50:56:C0:32:07, -70
Xxxx, 00:50:56:C0:86:CA,-78

Returns the intensity of the WIFI signal received when connected in STA mode.
WIFI.RSSI    The unit of the value received is in db from 0 (zero) to -120 (minus 120). The closer
the value to 0 (zero), the stronger the signal will be. An RSSI of -55 (minus 55) is a
stronger signal than -70 (minus 70).

Returns the status of the WIFI connection.
WIFI.STATUS    The returned value is :
VALUE    MEANING
0    IDLE
1    NO SSID AVAILABLE
2    SCAN COMPLETED
3    CONNECTED
4    CONNECTION FAILED
5    CONNECTION LOST
6    DISCONNECTED
255    OFF

This function returns the number of words in the specified string.
WORD.COUNT( string$ [,delimiter$])    The string delimiter is optional; when it is not used, the space character is the
delimiter.
Example :
a$ = "abc def ghi ijk"
Print WORD.COUNT(a$) ‘ will print 4
b$ = "the-!-quick-!-brown-!-fox-!-jumps-!-over"
Print WORD.COUNT(b$ "-!-") ‘ will print 6
See also WORD$, WORD.DELETE$ and WORD.FIND.

This function returns the word position in the string.
WORD.FIND( string$, find$ [,delimiter$])   The string delimiter is optional; when it is not used, the space character is the
delimiter.
If the word is not found, the result is 0.
Example :
a$ = "abc def ghi ijk"
Print WORD.FIND(a$, "ghi") ‘ will print 3
b$ = "the-!-quick-!-brown-!-fox-!-jumps-!-over"
Print WORD.FIND(b$, "fox", "-!-") ‘ will print 4
See also WORD$, WORD.DELETE$ and WORD.COUNT.
