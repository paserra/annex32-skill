<!-- Annex32 manuale 2.99.29, sezione "LORA" (testo verbatim, immagini omesse) -->

LORA
LoRa is a wireless modulation technique derived from Chirp Spread Spectrum (CSS) technology. It encodes information on radio waves using chirp pulses - similar to the way dolphins and bats
communicate!
LoRa modulated transmission is robust against disturbances and can be received across great distances.
LoRa is ideal for applications that transmit small chunks of data with low bit rates. Data can be transmitted at a longer range compared to technologies like WiFi, Bluetooth or ZigBee.
These features make LoRa well suited for sensors and actuators that operate in low power mode.
LoRa can be operated on the license free sub-gigahertz bands, for example, 915 MHz, 868 MHz, and 433 MHz.
A detailed description on LoRa can be found here

The WiFi LoRa 32 module is supported, which includes the SX127x Heltec Module.
This module includes the SX127x LoRa modules

As it has a specific configuration for the SPI bus, the Config Menu includes a dedicated choice

An SDCard can be connected on the module using the following pinout :

The OLED display present on the module is supported with the OLED.xxx functions already implemented.
As this OLED has an additional RST pin, the corresponding GPIO16 must be put to 1 before use.

 FUNCTIONS / COMMANDS    DESCRIPTION

Defines the pins to be used for the module SX127x.
LoRa.Setup ss, reset,    The SPI pins are the default pins defined for the module
dio0

Initialise the driver with the specified frequency.
LoRa.Begin(freq)    The frequency must be specified in Hz.
Returns 1 if OK or 0 in case of error.
Example
Print LoRa.Begin(886e6) ‘for 886 Mhz

Terminates the operations
LoRa.End

Start the sequence of sending a packet.
LoRa.BeginPacket    Returns 1 if OK or 0 in case of error.

Write a message into the lora packet
LoRa.Print    Returns the number of character written

Terminate the packet and send it
LoRa.EndPacket

Puts the radio in continuous receive mode
LoRa.Receive

Returns the RSSI of the received packet
LoRa.RSSI

Returns the estimated SNR of the received packet in dB
LoRa.SNR

Put the radio in idle (standby) mode.
LoRa.Idle

Put the radio in sleep mode.
LoRa.Sleep

Change the TX power of the radio.
LoRa.TXpower pow    Can be from 0 to 20 dBm
The default value is`14`

LoRa.SpreadFactor    Change the spreading factor of the radio.
factor    Supported values are between `6` and `12`
The default value is`11`

LoRa.SignalBandwidth    Change the signal bandwidth of the radio (in Hz)
band    Supported values are `7.8E3`, `10.4E3`, `15.6E3`, `20.8E3`, `31.25E3`,
`41.7E3`, `62.5E3`, `125E3`, and `250E3`.
The default value is`125E3`

LoRa.CodingRate rate    Change the coding rate of the radio.
Supported values are between `5` and `8`, these correspond to coding
rates of `4/5` and `4/8`. The coding rate numerator is fixed at `4`.
The default value is ‘5’

LoRa.PreambleLen len    Change the preamble length of the radio.
Supported values are between `6` and `65535`.
The default value is ‘8’

Change the sync word of the radio.
LoRa.SyncWord word    ‘Word’ is a byte value to use as the sync word
The default value is `&h34`

Enable or disable CRC usage
LoRa.EnableCRC enable    ‘enable’ can be 1 or 0 (enable / disable)
By default a CRC is not used.

Define a label where the program will jump when an LoRa message is
OnLora    received
The script branch must be terminated with ‘RETURN’.
To disable OnLora OFF

Returns the LoRa message received
LoRa.Message$

Examples

Simple transmitter program
 ' LoRa test program
 ' Using the WIFI LoRa 32 module
 ' Send a simple message to the receiver
 ' use the default values
 LoRa.Setup 18, 14, 26 ' SS, RESET, DIO0
 print LoRa.Begin(886e6) ' 886 MHz
 for pkt = 1 to 10000
   LoRa.BeginPacket
   LoRa.Print "SEND:" + str$(pkt)
   LoRa.EndPacket
   pause 1000
 next pkt

Simple receiver program
 ' LoRa test program
 ' Using the WIFI LoRa 32 module
 ' Receive a simple message from the sender
 ' and prints in the wlog console
 ' use the default values
 LoRa.Setup 18, 14, 26 ' SS, RESET, DIO0
 print LoRa.Begin(886e6) ' 886 MHz
 onLoRa receive

 LoRa.Receive
 wait

 receive:
 r$ = LoRa.Message$
 wlog r$, ramfree, LoRa.RSSI, LoRa.SNR
 return

More complex example using OLED with transmission and receptions
 ' LoRa test program
 ' Using the WIFI LoRa 32 module
 ' Send and receive messages to another module
 ' running the same code
 '''''''''''''''''''''''''
 ' set the RST pin of the OLED to 1
 pin.mode 16, output
 pin(16) = 1
 I2C.SETUP 4, 15 ' set I2C port on pins 4 and 15
 Oled.Init 2, 1 ' initialise the OLED
 Oled.Cls ' clear the screen
 Oled.Font 2
 Oled.Color 1
 Oled.Print 0, 10, "LORA XMT/RCV"

 pin.mode 25, output ' enable the internal white led

 LoRa.Setup 18, 14, 26 ' SS, RESET, DIO0
 print LoRa.Begin(886e6) ' 886 MHz
 LoRa.SpreadFactor 7
 LoRa.SignalBandwidth 125e3
 LoRa.SyncWord &h88 'default if &h34
 LoRa.TXpower 020
 onLoRa receive
 LoRa.Receive
 pkt = 0
 timer0 1000, send 'send a message each second
 wait

 receive:
 r$ = LoRa.Message$
 print r$, ramfree, LoRa.RSSI, LoRa.SNR
 Oled.Cls
 Oled.Font 2
 Oled.Print 0, 10, "LORA XMT/RCV"
 Oled.Font 1
 Oled.Print 0, 30, r$

 Oled.Print 0, 40, "RSSI: " + str$(LoRa.RSSI)
 Oled.Print 0, 50, "SNR: " + str$(LoRa.SNR)
 pin(25) = 1 ' blinks the internal white led
 Oled.Refresh 0
 pause 100
 pin(25) = 0
 return

 send:
   LoRa.BeginPacket
   LoRa.Print "SEND:" + str$(pkt) + " " + str$(LoRa.RSSI)
   LoRa.EndPacket
   pkt = pkt + 1
 return
