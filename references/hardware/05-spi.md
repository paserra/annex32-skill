<!-- Annex32 manuale 2.99.29, sezione "SPI BUS" (testo verbatim, immagini omesse) -->

SPI BUS
The SPI bus allows the module to connect to SPI devices.

The Serial Peripheral Interface bus (SPI) is a synchronous serial communication interface used for short distance communication between devices.
SPI devices communicate in full duplex mode using a master-slave architecture where the ESP32 is the master. The ESP32 generates the frame for reading and writing.
Multiple slave devices are supported through selection with individual chip select (CS) lines.
The SPI bus utilise four logic signals:

SIGNAL DESCRIPTION    I/O PIN

SCLK    Serial Clock (output from the ESP32)    GPIO18

MISO    Master Input Slave Output (data input to the ESP32)   GPIO19

MOSI    Master Output Slave Input (data output from the    GPIO23
           ESP32)

CS    Chip Select (often active low, output from the    Any output pin, controlled
           ESP32)    automatically

Because these pins are allocated by default, they may not not be available, by default, to be used as generic GPIO pins.
For that the command SPI.STOP enable to recover the control on these I/O pins

CS pin
As many devices can be connected in parallel, sharing the same SCLK, MISO and MOSI signals, each device is controlled individually using an individual CS signal.
As Annex32 implements multitasking, in order to guarantee that the CS signal is generated in phase with the data to be transferred, the CS pin is managed automatically.
The command SPI.CSPIN pin [, polarity] permits the pin associated with the device to be controlled. Additionally, it permits to define the polarity as 0 = active low (default) and 1 = active high.

SPI Mode: Polarity and Clock Phase
The SPI interface defines no protocol for data exchange, limiting overhead and allowing for high speed data streaming. Clock polarity (CPOL) and clock phase (CPHA) can be specified as ‘0’ or ‘1’ to form
four unique modes to provide flexibility in communication between master and slave as shown below :

If CPOL and CPHA are both ‘0’ (defined as Mode 0) data is sampled at the leading rising edge of the clock. Mode 0 is by far the most common mode for SPI bus slave communication.
If CPOL is ‘1’ and CPHA is ‘0’ (Mode 2), data is sampled at the leading falling edge of the clock. Likewise, CPOL = ‘0’ and CPHA = ‘1’ (Mode 1) results in data sampled on the trailing falling edge and CPOL
= ‘1’ with CPHA = ‘1’ (Mode 3) results in data sampled on the trailing rising edge.
The table below summarizes the available modes.

Mode    CPOL    CPHA

0    0    0
1    0    1
2    1    0
3    1    1

The data can also be sent MSB first or LSB first.
This is defined as bit order and is MSB first by default

Even if the chip is able to achieve 80Mhz, the maximum realistic SPI speed is 40Mhz.

The commands available are :
SPI.SETUP speed [,data_mode [, bit_order]]
SPI.CSPIN pin [, polarity]
The functions available are :
ret = SPI.BYTE(byte)
a$ = SPI.STRING$(data$, len)

a$ = SPI.HEX$(datahex$, len)

As said previously, because the ESP32 uses multitasking, it is impossible to warrant the exclusive use of the SPI bus during the execution of the script (it could be used by the SD card or the TFT, for
example).
For this reason, the CS pin is managed internally by Annex directly by the SPI functions.
This is defined with the command SPI.CSPIN pin [, polarity]
The optional parameter polarity defines if the CS signal must be active low (0 = default) or active high (1).
This command will set the pin automatically as output.

The SPI bus can also be used with the IO Buffers ( look at the dedicated chapter)

Look at the examples below for more details:

74HC595 Module
This is an example of connection of a module with 74HC595 bought on Ebay at less than 2€

This drawing shows how this module must be connected to the ESP8266.
It provides 8 digital outputs.

This is an example of code that "drives" this module:

'Write from 0 to 255 on the module
'Each pin will blink at different frequency

spi.setup 100000 ' set the SPI port at 100KHz
SPI.CSPIN 15, 1 ' defines the pin 15 as CS active high
for i = 0 to 255
  r = spi.byte(i)
next i

end

MCP23S17 Module
This is another example for connecting an SPI module, an MCP23S17 bought on Ebay at less than 2€.
This module provides 16 GPIO pins that can be used as digital inputs or outputs.

As this device is quite simple to interface, it can be directly driven using a “driver” written in basic.
This is an example using the SPI pins and the GPIO15 as CS signal

' MCP23S17 Driver for Annex
' datasheet http://ww1.microchip.com/downloads/en/DeviceDoc/20001952C.pdf

spi.setup 1000000

'MCP23S17 SPI address
MCP23S17_ADDR = &h40 ' assumes A2, A1, A0 to GND
'MCP23S17 internal registers
IODIRA   = 0 : IODIRB    = 1 : IPOLA  = 2 : IPOLB   = 3
GPINTENA = 4 : GPINTENB = 5 : DEFVALA = 6 : DEFVALB = 7
INTCONA = 8 : INTCONB = 9 : IOCONA = 10 : IOCONB = 11
GPPUA    = 12 : GPPUB   = 13 : INTFA  = 14 : INTFB  = 15
INTCAPA = 16 : INTCAPB = 17 : GPIOA   = 18 : GPIOB  = 19
OLATA    = 20 : OLATB   = 21

MCP23S17_WRITE IOCONA, &h08 ' init MCP23S17 with bit HAEN
MCP23S17_WRITE IODIRA, &h00 ' all PORT A pins as output
MCP23S17_WRITE IODIRB, &hff ' all PORT B pins as input
MCP23S17_WRITE GPPUB , &hff ' all PORT B pins as pullup

v = 0
for i = 0 to 255
 for z = 0 to 255
   MCP23S17_WRITE GPIOA, z ' pulse all GPIOA pins
   MCP23S17_READ GPIOB, v ' read all GPIOB pins
   print v
 next z
next i
End

' function for read / write the MCP23S17
sub MCP23S17_WRITE(register, value)
 SPI.CSPIN 15
 a = SPI.byte(MCP23S17_ADDR)
 a = SPI.byte(register)
 a = SPI.byte(value)
end sub

sub MCP23S17_READ(register, value)
 local a
 SPI.CSPIN 15
 a = SPI.byte(MCP23S17_ADDR or 1)
 a = SPI.byte(register)
 value = SPI.byte(0)
end sub
