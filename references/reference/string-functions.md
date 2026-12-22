<!-- Annex32 manuale 2.99.29, sezione "STRING FUNCTIONS" (testo verbatim, immagini omesse) -->

STRING FUNCTIONS
Return a string representing the error message that would have normally been
BAS.ERRMSG$    displayed on the console. It is reset to “No Error” by: running the program, or with the
command ONERROR CLEAR, or ONERROR IGNORE, or ONERROR SKIP.

Returns the name of the current basic file
BAS.FILENAME$

Transfer a file stored locally on an FTP server.
BAS.FTP$( host$, login$,    Returns an explicit text message as the result of the operation.
password$, file$, folder$)    host$ is the address of the FTP server
login$ is the login of the account on the FTP server
password$ is the password of the account on the FTP server
file$ is the file that will be sent
folder$ is the folder where the file will be sent

Returns the password used for the STATION wifi connection.
BAS.PASSWORD$

Returns the content of the CPU RTC internal memory.
BAS.RTCMEM$    This memory maintains the contents between resets, so it is useful in association
with the SLEEP command when the module goes in low power mode.
This memory is limited at 7680 bytes and can be set with the corresponding
command BAS.RCTMEM$ = “xxx”.
The content of this memory is lost in case of power OFF.

Returns the login used for the STATION wifi connection.
BAS.SSID$

Returns the version of the Basic in string format
BAS.VER$    Example:
Print BAS.VER$
Annex WI-Fi Basic 1.36 beta

Returns the Binary representation of the argument ‘number’.
BIN$(number)    The number is converted to integer before the conversion.

Returns a string containing the html representation of a button.
BUTTON$(name$, label [,    ‘name$’ represent the text shown in the button,
id] )    ‘label’ is the GOSUB label where it will branch to when clicked,
‘id’ is an optional argument that can be used to define the ID of the object (useful to
style it with CSS).
The function called when clicking on the button must always terminate with the
RETURN command
Check the chapter about html objects for more details

Returns a string containing the html representation of a checkbox.
CHECKBOX$( variable    ‘variable’ is the variable associated with the checkbox; changing the value of the
[,id])    variable in the basic code will change also the value in the html and vice-versa (0 =
unchecked, 1 = checked).
The variable must be Numerical.
‘id’ is an optional argument and can be used to define the ID of the object (useful to
style it with CSS).
When the value is changed by the user, the event ‘onHtmlChange’ is triggered.
Check the chapter about html objects for more details

Returns a string containing the ASCII character with the code ‘number’
CHR$(number)    Example: z$ = CHR$(64)
now z$ contains the "@" character
number must be between 0-255

Returns a string containing the css representation of style defined for a given object.
CSSID$(object_id,    ‘object_id’ represents the ID of the object to be styled.
object_style)    ‘object _style’ represents the property to be given to the object.
Check the chapter about html objects for more details

Returns the actual date with the format dd/mm/yy
DATE$[(format)]    The time takes into account the Time Zone parameter defined into the "Config" page.
If ‘format’ is specified, the format can be :
format = 1 => American format M/D/Y
format = 2 => Canadian format Y/M/D

Returns the MAC address of the device(s) that didn’t received the message
ESPNOW.ERROR$

Returns the message received from the ESP-NOW peer
ESPNOW.READ$

Returns the MAC address of the emitter of the message received
ESPNOW.REMOTE$

Will search for files and return the names of entries found.
FILE.DIR$[(path$)]    'path$' represents the directory name.
'path$' can include wildcards characters as ‘*’, ‘.’ and ‘?’
The function will return the first entry found.
To retrieve subsequent entries use the function with no arguments. ie, DIR$.
The return of an empty string indicates that there are no more entries to retrieve.
Example, to get all the files present in the directory /html :
d$ = FILE.DIR$("/html")
While D$ <> ""
Print d$
d$ = FILE.DIR$
Wend
Valid wildcard expressions are :
d$ = FILE.DIR$(“/html/ex*.html”) ‘ returns all the files starting with the “ex”
d$ = FILE.DIR$(“/html/list.*”) ‘ returns all the files named list.xxx

Returns the content of the file ‘filename$’.
FILE.READ$(filename$,    Specifying 'line_num', only the corresponding line is read from the file.
[line_num] | [start, length])   If start and length options are specified, the file is read from the ‘start’ position for
‘length’ characters, otherwise the complete file is read in one go.
The line number starts from 1.
If the line is not existing (reached the end of file), the function will return “_EOF_” to
indicate the end of the file.

Returns the Hexadecimal representation of the argument ‘number’
HEX$(number)    The number is converted to integer before the conversion.

returns the name of the button that generates the jump.
HtmlEventButton$    Useful to manage several buttons in the same function

Returns the name of the variable changed during the event onHtmlChange.
HtmlEventVar$    Useful to determine the object that changed its value

Returns a string containing the html representation of an image.
IMAGE$(path [,id])    ‘Path’ represents the url of the image; it can be local or from the internet.
‘id’ is an optional argument and can be used to define the ID of the object (useful to
style it with CSS)
Check the chapter about html objects for more details

Returns a string containing the html representation of an image that can be clicked
IMAGEBUTTON$(path,    as a button.
label [,id])    ‘Path’ represents the url of the image; it can be local or from the internet.
‘label’ is the GOSUB label where it will branch to when clicked,
‘id’ is an optional argument and can be used to define the ID of the object (useful to
style it with CSS)
The function called when clicking on the image must always terminate with the
RETURN command
Check the chapter about html objects for more details

Returns the local IP address, the Subnet mask and the Gateway address separated
IP$    by space.
Example:
Print IP$ ‘print the complete address separated by single space
192.168.1.45 255.255.255.0 192.168.1.1
Print WORD$(IP$,1) ‘ will print only the IP
192.168.1.45

Returns the code received by the IR receiver.
IR.GET$[ (param) ]    In function of the param value, the function returns :

PARAM    RETURNED VALUE

0 or missing     Hexadecimal code

1    Decode type

2    Address

3    Command

4    Bits

5    Repeat

Must be used in association with the command IR.INIT and ONINFRARED
Example
IR.GET$ ‘ will print the HEX code received

Will parse a json string for a named data element within it.
JSON$(string$, field$)    If the element is found, its value is returned in String format, else the text "not found".
The key can have the following syntax :
"Key.subkey.innerkey….." .
Array can also be included such as "weather[5].description"

Returns ‘string$’ converted to lowercase characters
LCASE$(string$)

Returns a string containing the html representation of a led.
LED$(variable [,id])    ‘variable’ represents the variable associated with the led; changing the value of the
variable in the basic code will change the led from red (0) to green ( any value not
equal to 0).
The variable must be Numerical.
‘id’ is an optional argument and can be used to define the ID of the object (useful to
style it with CSS)
Check the chapter about html objects for more details

Returns the leftmost ‘num’ characters of ‘string$’
LEFT$(string$, num)

Returns a string containing the html representation of a listbox / combobox.
LISTBOX$(variable$,    ‘variable$’ represent the variable associated with the listbox;
"option1, option2, option3,   changing the value of the variable in the basic code will change also the value in the
..." [, height] [,id])    html and vice-versa. The variable must be type String.
‘option1’, ‘option2’, …. represent the content of the listbox.
‘height’ is an optional parameter and defines the height of the listbox; if not specified,
the object will be a combobox
‘id’ is an optional argument used to define the ID of the object (useful to style it with
CSS).
When the value is changed by the user, the event ‘onHtmlChange’ is triggered.
Check the chapter about html objects for more details

Returns the active MAC address. It consists of 6 hex bytes separated by colons.
MAC$[ (id) ]    It must be noted that the MAC address can be different if the module is connected in
Station mode or in AP mode.
Example:
Print MAC$
62:01:94:5E:37:8D

Optionally it is possible to select the address to be shown using the argument ‘id’
Example :
Print MAC$(0) ‘ print the Station mode address
60:01:94:5E:37:8D
Print MAC$(1) ‘ print the AP mode address
62:01:94:5E:37:8D

Returns a string containing the html representation of a meter.
METER$(variable, min,    ‘variable’ represents the variable associated with the slider; changing the value of the
max [,id])    variable in the basic code will change the value in the html.
The variable must be Numerical.
‘min’ and max represent the minimum and maximum value of the meter.
‘id’ is an optional argument which can be used to define the ID of the object (useful to
style it with CSS)
Check the chapter about html objects for more details

Returns a substring of ‘string$’ starting from ‘start’ with a length of ‘num’ characters. If
MID$(string$, start [,num])   ‘num’ is not defined, the result will continue until the end of the line
Start must be integer starting at 1
example:
z$="Hello World"
wlog mid$(z$,4,5) ‘will print "lo Wo"

Returns the MQTT message received
MQTT.Message$

Returns the MQTT topic received or the event name.
MQTT.Topic$    The event can be:

Value    Event

_BEFORE_CONNECT_ Raised before the connection is done. Useful to
determine if the module is trying to (re)connect

_CONNECTED_    Raised when the connection is done

_DISCONNECTED_    Raised when the connection is lost

_ERROR_    Raised in case of error

Returns the Octal representation of the argument ‘number’
OCT$(number)    The number is converted to integer before the conversion.

Returns a string containing the html representation of a password textbox..
PASSWORD$(variable [,    ‘variable’ represents the variable associated with the textbox; changing the value of
id] )    the variable in the basic code will change also the value in the html and vice-versa.
The variable can be Numerical or String.
‘id’ is an optional argument which can be used to define the ID of the object (useful to
style it with CSS)
Check the chapter about html objects for more details

Returns a substring of ‘expression$’ where any instances of the text inside ‘find$’ is
REPLACE$(expression$,    replaced with ‘replacewith$’
find$, replacewith$)

Returns the NUID of the RFID card detected
RFID.NUID$

Returns the type (model) of the RFID card detected
RFID.TYPE$    It can return any of the following values:
TYPE
PICC compliant with ISO/IEC 14443-4
PICC compliant with ISO/IEC 18092 (NFC)
MIFARE Mini, 320 bytes
MIFARE 1KB
MIFARE 4KB
MIFARE Ultralight or Ultralight C
MIFARE Plus
MIFARE DESFire
MIFARE TNP3XXX
SAK indicates UID is not complete.
Unknown type

Reads a block of 16 bytes from the RFID card.
 RFID.READ$(block    ‘block’ is the number of the block (from 0 to 63 for MIFARE 1K)
[,key_b])    ‘key_b’ if not present or 0 the card will be read using the KEY A
If ‘key_b” is equal to 1, the card will be read using the KEY B
The result will be a string like “010102030405060708090A0B0C0D0E0F”
or a message indicating that an error is occurred :

MESSAGE    REASON
Error during the authorisation phase.
Auth Failed
Probably the password is not valid
Error during the reading phase.
Read Failed
Probably the card has been moved too far from the reader

Returns the rightmost ‘num’ characters of ‘string$’
RIGHT$(string$, num)

Returns the RTC module date with the format dd/mm/yy
RTC.DATE$[(format)]    The module can be DS1307 or DS3231
If ‘format’ is specified, the format can be :
format = 1 => American format M/D/Y
format = 2 => Canadian format Y/M/D
See also the RTC.SETTIME and RTC.TIME$
NOTE : If no RTC is connected, (or is not connected correctly) then will return
"165/165/165"

Returns the RTC module time with the format hh:mm:ss.
RTC.TIME$    The module can be DS1307 or DS3231
See also the RTC.SETTIME and RTC.DATE$
NOTE : If no RTC is connected, (or is not connected correctly) then will return
"45:165:165"

Returns the first character present in the input buffer of the serial port
SERIAL.CHR$    Useful in association with the command ONSERIAL

Returns all the characters present in the input buffer of the serial port.
SERIAL.INPUT$    Useful in association with the command ONSERIAL

Returns the first character present in the input buffer of the serial port #2
SERIAL2.CHR$    Useful in association with the command ONSERIAL

Returns all the characters present in the input buffer of the serial port #2
SERIAL2.INPUT$    Useful in association with the command ONSERIAL2

Returns a string containing the html representation of a slider.
SLIDER$(variable, min,   ‘variable’ represents the variable associated with the slider; changing the value of the
max [,step] [,id])    variable in the basic code will change also the value in the html and vice-versa. The
variable must be Numerical.
‘Min’ and max represent the minimum and maximum value of the slider.
The optional argument ‘step’ represents the minimal increment (by default the value
is 1).

‘id’ is an optional argument which can be used to define the ID of the object (useful to
style it with CSS).
When the value is changed by the user, the event ‘onHtmlChange’ is triggered.
Check the chapter about html objects for more details

Returns a string consisting of the specified number of spaces.
SPACE$(number)

Write and receive a string on the SPI bus.
SPI.STRING$(data$, len)    Write the content of ‘len’ characters of the string ‘data$’
Example:
a$ = SPI.STRING("hello", 5)

Write and receive an HEX string on the SPI bus.
SPI.HEX$(datahex$, len)    The string is a sequence of hex characters (2 for each byte)
Write the content of ‘len’ characters of the string ‘data$’
Example:
a$ = SPI.HEX("A0B1C2D3E4F5", 6) ‘ send 6 bytes (sequence of A0, B1, C2, D3, E4,
F5) and receive the result in a$

Returns the argument ‘‘number’ converted to string format.
STR$ (number [,format$
[,toint]])    The optional ‘format$’ permits to define how the number is printed.
The format is based on ‘C’ printf command.
The additional ",1" is required for the number types marked “Integer” in the table
below.
Example :
a = 12.34567890
Print STR$(a, "%7.4f") ‘ will print 12.3456
Print STR$(a, "%8.5f") ‘ will print 12.34567

a = 255
Print STR$(a, "%04x", 1) ‘ will print 00FF ‘HEX
Print STR$(a, "%04o", 1) ‘ will print 0377 ‘OCT

The formats available are :

FORMAT    DESCRIPTION    TYPE

c    Char    Integer

d    Signed Integer    Integer

e    Exponential    Float

f    Floating Point    Float

g    Use shorter of the two formats    Float
f or e

o    Octal    Integer

p    Pointer (8 digits hex)    Integer

P    Pointer without 0x    Integer

u    Unsigned Integer    Integer

x    Hexadecimal (lower case letters)    Integer

X    Hexadecimal (upper case letters)    Integer

The format must observe the following rule :

%[integer_with][.][precision][format]

For example to specify a floating number composed of 4 digits before the decimal
point and 3 digit after the point you must write : %4.3f

Example for several formats

Format    Number    Result

14.33    14.3
%2.1f
28.128    28.1

15    15.000
%4.3f
4152.3751    4152.375

128    1.2800e+02
%1.4e
12852    1.2852e+02

%04f    12    0012

%4x    255    ff

%04X    255    00FF

Returns a string ‘num’ chars long composed of the char ‘char$’ - char$ can also be a
STRING$(num, char$)    string of chars, eg: "<BR>" or "&nbsp;"

Returns information from the DS18B20 temperature sensor
TEMPR$(pin_number [,ID])
The syntax is a$ = TEMPR$(pin_number [, ID])

The ‘pin number’ is any available pin of the device; it can change between calls
permitting to use several pins at the same time.
The ID can be a number, a String, or not specified:
- If is a number (say 'n'), the result will be the temperature (in °C) of the nth device
connected on that pin
- If is a string, it must contains the Hex address of the device requested; this address
can be recovered using the command without this argument
- If not specified, the result will be the address list of the devices connected on the
pin (blocks of 8 bytes separated by ',')
Example using 2 DS18B20 are connected on the pin 12 :
Print TEMPR$(12,1) ‘ will print 20.5
Print TEMPR$(12,2) ‘ will print 22.3

Print TEMPR(12) ‘will print 28ff5bdb701604f0,28ff5bdb7016045

Print TEMPR(12,"28ff5bdb701604f0") ‘will print 20.5

The sensors can also be read in async mode:

Giving 0 as ID, starts the conversion on all the DS18B20 sensors connected without
waiting for the answer

For example
ret$ = TEMPR$(2, 0) ' starts an async read on the pin 2

The result will be the string "START"

Then, it will be possible to read the devices as below

ret1$ = TEMPR$(2, 1) 'read the 1st sensor on the pin 2
ret2$ = TEMPR$(2, 2) 'read the 2nd sensor on the pin 2

In this case, if the value is not yet available (during the conversion time) the result will
be "WAIT' that will be replaced by the good value at the end of the conversion.

To restart another conversion, the same command must be executed
ret$ = TEMPR$(2, 0) ' starts an async read on the pin 2

Returns a string containing the html representation of a textarea.
TEXTAREA$(variable [, id]    ‘variable’ represent the variable associated with the textarea;
)    changing the value of the variable in the basic code will change also the value in the
html and vice-versa. The variable can be Numerical or String.
‘id’ is an optional argument and can be used to define the ID of the object (useful to
style it with CSS).
‘Variable’ can have several lines separated by the character chr$(13).
When the value is changed by the user, the event ‘onHtmlChange’ is not triggered
automatically but only when the focus is lost (for example when another html element
is selected).
Check the chapter about html objects for more details

Returns a string containing the html representation of a textbox.
TEXTBOX$(variable [, id] )   ‘variable’ represent the variable associated with the textbox;
changing the value of the variable in the basic code will change also the value in the
html and vice-versa. The variable can be Numerical or String.
‘id’ is an optional argument which can be used to define the ID of the object (useful to
style it with CSS).
When the value is changed by the user, the event ‘onHtmlChange’ is triggered.
Check the chapter about html objects for more details

Returns ‘string$’ with the leading and trailing spaces removed
TRIM$(string$)

Returns the actual time with the format hh:mm:ss.
TIME$    The time takes into account the Time Zone parameter defined into the "Config" page.

Returns ‘string$’ converted to uppercase characters
UCASE$(string$)

Returns the UDP message received, or an empty string if no message received.
UDP.READ$    Useful in association with the command ONUDP

Returns the IP address and the port of the sender of the message received. The
UDP.REMOTE$    format is IP:port (example 192.168.1.88:5541).
Useful in association with the command ONUDP

Returns a date with the format dd/mm/yy extract from ‘value’ given in UNIX format.
UNIXDATE$(value    The value can be Numerical or String.
[,format])    This is useful to extract the date from the JSON string given by OpenWeatherApi
if ‘format’ is specified, the format can be :
format = 1 => American format M/D/Y
format = 2 => Canadian format Y/M/D
See also the complementary DATEUNIX()

Returns a time with the format hh:mm:ss extract from ‘value’ given in UNIX format.
UNIXTIME$(value)    The value can be Numerical or String.
This is useful to extract the time from the JSON string given by OpenWeatherApi
See also the complementary TIMEUNIX()

Get the message received from the URL AJAX GET request.
URLMSGGET$ ([arg$])    Returns the value of the url argument defined in arg$.
If arg$ is missing, all the arguments are returned (useful for debugging).
Useful in combination with ONURLMESSAGE and URLMSGRETURN
Example : if a remote client makes the following url request :
http://esp_local_ip/msg?red=10&green=20&blue=30
Print URLMSGGET$("red") ‘ will return 10
Print URLMSGGET$("green") ‘ will return 20
Print URLMSGGET$("blue") ‘ will return 30
Print URLMSGGET$() ‘ will return red=10&green=20&blue=30
More information here

Returns the result of a GET server request.
WGET$( http_server$, port    ‘http_server$’ is the server url request
[,header] )    ‘port’ is the port number; if port=443, the connection will be done using SSL (secure).
‘Header’, if =1, will include the header in the answer (useful for debug)
The program will stop waiting for the answer.
Example :
print WGET$("www.fakeresponse.com/api/?sleep=5", 80)
In this case the program will stop 5 seconds waiting for the answer of the server.
See the command WGETASYNC to avoid this limitation.

Returns the result of a GET server request.
WGET$( url$, [,header] )     url$’ is the web server url request
if ‘url$’ starts with https:// , the connection will be done using SSL (secure).
‘Header’, if =1, will include the header in the answer (useful for debug)
The program will stop waiting for the answer.
Example :
print WGET$("https://jsonplaceholder.typicode.com/comments?id=1&id=4")
In this case the program will stop waiting for the answer of the server.
See the command WGETASYNC to avoid this limitation.

Return the message received asynchronously from the command WGETASYNC
WGETRESULT$

This function returns the nth word in the string, where n=1 or greater.
WORD$(string$, position    The string delimiter is optional; when it is not used, the space character is the
[,delimiter$])    delimiter.
Example :
a$ = "abc def ghi ijk"
Print WORD$(a$, 3) ‘ will print ghi

b$ = "the-!-quick-!-brown-!-fox"
Print WORD$(b$, 2, "-!-") ‘ will print quick
See also WORD.COUNT, WORD.FIND and WORD.DELETE$

This function returns a string where the nth word has been deleted.
WORD.DELETE$(string$,    The string delimiter is optional; when it is not used, the space character is the
position [delimiter$])     delimiter.
Example :
a$ = "abc def ghi ijk"
Print WORD.DELETE$(a$, 3) ‘ will print abc def ijlk
b$ = "the-!-quick-!-brown-!-fox"
Print WORD.DELETE$(b$, 2, "-!-") ‘ will print the-!-brown-!-fox
See also WORD, WORD.COUNT and WORD.FIND.

Returns the substring included between lead$ and trail$.
WORD.EXTRACT$(string$, Example
lead$, trail$)    a$ = “https://www.google.com/test”
Print WORD.EXTRACT$(a$, “https://”, “/test”) ‘ will print www.google.com

Get a parameter from a string containing a series of parameters stored as below:
WORD.GETPARAM$(    param1=value1
setting$, parameter$    param2=value2
[,separator$])    …….
paramx=valuex
‘setting$’ defines the string containing the set of parameters
‘parameter$’ defines the parameters to be got.
‘separator$’ is an optional parameter specifying a different separator character.
Example, assuming that setting$ contains the parameters :
print WORD.GETPARAM$(setting$, "param2")‘will print value2

By default the separator is the character ‘=’.
Useful in combination with WORD.SETPARAM and FILE.READ$

Returns the result of a POST server request.
WPOST$(server$, body$,     ‘http_server$’ is the server url request
port [,header])    ‘body$’ is the field that will be sent in the request
‘port’ is the port number; if port=443, the connection will be done using SSL (secure).
‘Header’, if =1, will include the header in the answer (useful for debug)
The program will stop while waiting for the answer.
Example :
print WPOST$("ptsv2.com/t/annextest/post", "name=Annex&version=1.39", 80)

Returns the result of a POST server request.
WPOST$(url$, body$,    ‘url$’ is the web server url request
[,header])    ‘body$’ is the field that will be sent in the request
If ‘url$’ starts with https:// the connection will be done using SSL (secure).
‘Header’, if =1, will include the header in the answer (useful for debug)
The program will stop while waiting for the answer.
Example :
print WPOST$("https://ptsv2.com/t/annextest/post", "name=Annex&version=1.39")
