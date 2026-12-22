<!-- Annex32 manuale 2.99.29, sezione "WiFI CONNECTIONS" (testo verbatim, immagini omesse) -->

WiFI CONNECTIONS
At startup, the module will try to connect to the router using any parameters specified in the page “Config”.
If no parameters are specified in the “Config” page, or the connection is unsuccessful, it will default to AP (Access Point) mode with IP address 192.168.4.1 with the SSID composed of ESP(+ mac
address). If the connection is successful, the module will use the IP address defined in the “Config” page or, if no IP address is specified, the IP will be given automatically by the Router DHCP server. After
the module has connected to the router it will try to reconnect automatically if the connection is lost.

There are several commands / functions available to manage the WIFI.

The first function is WIFI.STATUS which permits to get the status of the connection.
print WIFI.STATUS ’ print 3 if connected, 6 if disconnected

The first useful command is WIFI.CONNECT SSID$, password$ [, BSSID$] [, IP$ , MASK$ [, GATEWAY$]]

This command allows you to connect to any WIFI network (STA mode) overriding the parameters defined into the’ “Config” page. This function is async so the connection is done in background, while the
program continues to run.
Is then possible to check the status of the connection using the function WIFI.STATUS
Example :
WIFI.CONNECT "HOMENET", "MyPassword"
print "connecting"
While WIFI.STATUS <> 3
  Print "."
  pause 500
wend

Using the optional parameter BSSID$, will enable the connection to a specific WiFi access point.
The BSSID represents the MAC address of the WiFi access point (the router) and it is defined as 6 bytes in hex format separated by colon, i.e. AA:BB:CC:12:34:56.

For stand alone configuration or for ESP-NOW applications, there is another command that puts the module in AP mode.
This command is WIFI.APMODE SSID$, password$ [, channel] [, IP$ , MASK$]
The result is immediate and the status can be checked using the function WIFI.MODE (see below).

The channel is optional and is 1 by default.
IMPORTANT : the password must be at least 9 characters

It is eventually possible to control the output power of the module with the command WIFI.POWER pow
WIFI.POWER 5 ’ set the output power at 5 dBm.

The module can also be put in WiFi sleep mode. This mode permits to turn off the WiFi reducing the power requirements of the module; this is very useful for battery oriented applications or for applications
where the WiFi is not required.
To put the module in “modem-sleep”, the command to execute is WIFI.SLEEP.
The module will stay in that mode until the execution of the command WIFI.AWAKE.

After this command, the module will reconnect automatically to the router (the command WIFI.CONNECT is not required).

Another function available is WIFI.CHANNEL that shows the current Radio Channel used by the WIFI.

Using the function WIFI.RSSI is it possible to get the intensity of the signal received (RSSI)

It is also possible to scan for the WiFi networks accessible around the module.
This can be done using the command WIFI.SCAN and the function WIFI.NETWORKS(network$).
Example :
WIFI.SCAN
While WIFI.NETWORKS(A$) < 0
Wend
Print a$
The result will be :
Vodaphone, 00:50:56:C0:00:08, -50, 5
Orange, 00:50:56:C0:32:07, -70, 5
Xxxx, 00:50:56:C0:86:CA,-78, 12

These information represent, in the order :
SSID, BSSID(mac address), RSSI(signal intensity), Channel Radio

The function WIFI.MODE returns the current mode of the WIFI connection as below:

VALUE    MEANING

0    The WIFI is in sleep mode

1    The WIFI is in STATION mode

2    The WIFI is in AP mode

3    The WIFI in AP+STA mode

The WIFI in AP+STA mode can be obtained by configuring the module in AP mode and then using the command WIFI.CONNECT in the program.

Using a “fake” SSID / password (example WIFI.CONNECT "A", "" ) can be used to switch the WIFI into the AP+STA mode. This can be useful for mixed ESP32 / ESP8266 ESP-NOW operations.

Another Wifi related command is OPTION.MAC mac$ that permits to modify the MAC address of the module.
This is very important for the ESP Now functionality.
Example :
OPTION.MAC "AA:BB:CC:DD:EE:FF"

In addition, the functions BAS.SSID$ and BAS.PASSWORD$ returns respectively the login and the password used for the STATION wifi connection.

PROGRAM AUTORUN
If a program is defined to run automatically (“Autorun File” in the config page), the WiFi connection process is slightly different. If the option “Fast boot” in the config page is selected, the program will be
executed immediately and the WiFi will be powered ON after a little delay ( 0.1 sec ).

If the command WIFI.SLEEP is executed during the very beginning of the program ( for example as the first line of the program) the WiFi will be simply disabled without using any power. This enhances the
use of the module in low power applications (i.e. on battery). The WiFi connection can then be restored later using the commands WIFI.CONNECT or WIFI.APMODE.

If the command WIFI.SLEEP is not executed at the beginning of the program, the WiFi connection will be established by default as described in the previous chapter (WiFI CONNECTIONS).

The function BAS.RESETREASON can be used at the beginning of the program to understand the reasons for the restart of the module enabling it to take the appropriate actions.
In addition, the function BAS.WAKEUPREASON can be used to determine the cause of the wakeup from sleep if the module was in deep sleep mode.

RECOVERY MODE
In case of any IP or Autorun problem preventing the module from being accessed, it is possible to temporarily bypass the IP settings of the module and disable the Autorun file by connecting the serial TX
and RX pins together (GPIO1 to GPIO3) during the startup phase (power up). This could happen if, for example, a wrong IP address has been set.

Doing this action when restarting the module will put it in AP mode with the IP address at 192.168.4.1, just like a module that has not been configured. A message “Recovery Mode” will be printed on the
console, but none of the existing files on the module will be modified, including the internal configuration parameters.

In this mode it will be possible to gain access to the module for changing such correct wrong IP parameters using the configuration page.When the TX/RX link is removed, the module can be rebooted to the
configured settings at the next restart.

SLEEP mode (low energy) and RTC memory
The module can be put into low energy mode to minimise as much as possible the power requirements.
This mode is called deep sleep and should reduce the power consumption to a few µA but this is a function of each ESP32 module as the power requirement includes the different components installed on
the module.
When the module is put into deep sleep all the module activities are stopped, all the memory content of the module is lost except for the RTC memory (this is a special memory block inside the module that
holds its content even if the module is reset, but not when the module is powered OFF).
At the end of the sleep period, the module restarts and reloads the program defined as autorun from the beginning (from the first line).

To put the module in deep sleep the following command is available :

SLEEP value [, pin, level]
This command puts the ESP32 in deep sleep (low energy) for 'value' seconds.
At the end of the period, the unit will reboot and reload the default basic program.
Example
' Sleeps for 600 seconds (10 minutes)
The period can go from 1 second to several years (1 year = 31,536,000 seconds)

Optionally, it is possible to wake up the module using an external signal sent on an input pin
In this case the pin and the level must be specified in addition to the time value.
Example
' Sleeps for 3600 seconds (1 Hour) or until the pin 32 goes to high
SLEEP 3600, 32, 1

Only RTC IO can be used as a source for external wake up.

Refer to the tables below for the details on the pins available:

 ESP32 “classic”
0 2 4 12    13    14    15    25    26    27    32    33     34    35    36    39

 ESP32-C3
0    1    3    3    4    5    6    7

 ESP32-S2 and ESP32-S3
0 1 2 3 4 5 6 7 8 9 10    11    12    13    14    15    16     17    18    19    20     21

Level is 1 for wakeup on High and 0 for wakeup on Low

Optionally, this command can be also used to wake up the module using the capacitive touch on an input pin.
In this case the command SLEEP maintains the same syntax but level defines the threshold value for the pin.
The tables below shows the list of the capacitive touch pins available:

ESP32 “classic”
GPIO Pins Available as Touch Input
0    2    4    12    13    14    15    27    32    33

ESP32-C3
This variant does not support capacitive touch inputs.

ESP32-S2 and ESP32-S3
GPIO Pins Available as Touch Input
1     2     3    4    5    6    7    8    9    10    11    12    13    14

Level must be > 1 to enable the touch (0 and 1 are reserved for the wake up on Low or Wake up on High).
Example
' Sleeps for 3600 seconds (1 Hour) or until the pin 15 is touched
SLEEP 3600, 15, 40 ' Threshold at 40

The RTC memory will survive after the wake up permitting to take trace of the actions done before the sleep.

This memory can be set as below :
BAS.RTCMEM$ = "data to be saved during deep sleep"

And can be read as below :
A$ = BAS.RTCMEM$

Note : the RTC memory can hold up to 7680 bytes

DATE - TIME timekeeper
The ESP module normally synchronises its date and time from either of two NTP time servers ("pool.ntp.org" and "time.nist.gov"). Optionally an alternative (eg: intranet) time server can be defined using the
[CONFIG] page. Using these servers the ESP doesn’t require any date/time setting (except the configuration of the Time Zone and DST done using the [CONFIG] page).

The timezone is defined as a string like CET-1CEST,M3.5.0,M10.5.0/3 that describes how the local time must be managed in terms of time shift and DST (summer / winter time).

A complete list of timezone strings can be found here : https://github.com/nayarsystems/posix_tz_db/blob/master/zones.csv

An internal timekeeper has been included if no time server is available, e.g. no available internet access.
This timekeeper starts from 01/01/1970 00:00:00 and counts the seconds since the power on of the module.
If internet connection becomes available later, the internal timekeeper will sync its time with the NTP servers.

The time can be sync with the NTP time server at any moment using the command OPTION.NTPSYNC.

This time and date can be manually set using the command SETTIME.
The Syntax is :   SETTIME year, month, day, hours, minutes, seconds

Example
Set the date to 02 September 2017 at 13:58:12

SETTIME 17, 9, 2, 13, 58, 12

The time and date can also be manually synchronised to the computer using the "Time Sync" button in the File Manager window of the computer utility ‘tool’ if it has a websocket
connection.

WARNING:
In both cases of manual setting, the time and date will default back to 1970 defaults at the next module restart, so will require setting again.

For more information about the Time Zones and DST, please consult the following page :
Time Zone and DST It is also possible to connect an RTC (DS1307 or DS3231) to the module.
See the chapter “RTC Module” for more details.

Unix Time functions
The following functions use the “Unix Time Stamp” format :
DATEUNIX(date$), TIMEUNIX(time$), UNIXDATE$(value [,format]), UNIXTIME$(value)

The “Unix Time Stamp” is a way to track time as a running total of seconds. This count starts at the Unix Epoch on January 1st, 1970 at UTC. Therefore, the unix time is merely the number
of seconds between a particular date and the Unix Epoch.In synthesis :
    - DATEUNIX("01/01/18") returns the number of seconds from 01/01/1970 to the specified date 01/01/2018 (1514764800)
    - TIMEUNIX("12:30:55") returns the number of second since midnight (45055)
    - UNIXDATE$("1532773308") returns 28/07/18
    - UNIXTIME$(1532773308) returns 10:21:48
