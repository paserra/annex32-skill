<!-- Annex32 manuale 2.99.29, sezione "CAN BUS" (testo verbatim, immagini omesse) -->

CAN BUS
A Controller Area Network (CAN bus) is a robust vehicle bus standard designed to allow microcontrollers and devices to communicate with each other's applications without a host computer. It is a
message-based protocol, designed originally for multiplex electrical wiring within automobiles to save on copper, but can also be used in many other contexts.

The Annex32 implements the support for standard CAN 2.0A (11-bit identifier) and CAN 2.0B (29-bit identifier).

To interface with an external CAN BUS, the ESP32 requires the use of a CAN transceiver like the TJA1050, the MCP2551 or the SN65HVD230.

For example this module is based on the chip TJA1050 and can be bought for around 1€ on the internet.

Annex32 supports the transmission and reception of CAN BUS frames.
The bus can be initialised in NORMAL mode, NO ACK mode and LISTEN ONLY mode
The following BUS speeds are supported 25, 50, 100, 125, 250, 500, 800, 1000 (Kbits / sec).

CAN.SETUP
To use the CAN BUS, it must be initialised before using the function CAN.SETUP :
ret = CAN.SETUP(speed, pin_tx, pin_rx, [can_mode [, filter_code, filter_mask]])
where :
speed    is the bus speed in Kbit/sec and can be 25, 50, 100, 125, 250, 800, 1000
pin_tx    is the pin of the ESP32 used for the TX signal (connected to the transceiver)
pin_rx    is the pin of the ESP32 used for the RX signal (connected to the transceiver)
can_mode    can be 0 (NORMAL), 1 (NO ACK) or 2 (LISTEN ONLY). Optional, defaults to 0 (NORMAL)
filter_code    is the reception filter code. Optional, defaults to &h00000000 (32 bits)
filter_mask    is the reception filter mask. Optional, defaults to &hFFFFFFFF (32 bits)

The function returns 0 if OK or another value in case of error

can_mode represents how the ESP32 interfaces with the BUS

 can_mode    DESCRIPTION

  NORMAL    Normal operating mode where CAN controller can send/receive/acknowledge messages

  NO ACK    Transmission does not require acknowledgment. Use this mode for self testing

   LISTEN    The CAN controller will not influence the bus (No transmissions or acknowledgments) but
    ONLY    can receive messages

filter_code and filter_mask can be used to filter messages of a particular ID.

Example:
ret = CAN.SETUP(500, 4, 5, 1) 'Set the bus at 500Kb/sec in NO ACK mode using the pins 4 and 5

CAN.INIT
Alternatively, the CAN BUS can be initialised using the function CAN.INIT; this function has the same functionality such as the CAN.SETUP but gives more control on the BUS timing (for advanced users)
:
ret = CAN.INIT(pin_tx, pin_rx, can_mode, brp, tset_1, tseg_2, sjw, triple_sampling, [filter_code, filter_mask])
where :
pin_tx    is the pin of the ESP32 used for the TX signal (connected to the transceiver)
pin_rx    is the pin of the ESP32 used for the RX signal (connected to the transceiver)
can_mode    can be 0 (NORMAL), 1 (NO ACK) or 2 (LISTEN ONLY)
brp    is the Baudrate prescaler (i.e., APB clock divider) can be any even number from 2 to 128
tset_1    is the Timing segment 1 (Number of time quanta, between 1 to 16)
tset_2    is the Timing segment 2 (Number of time quanta, 1 to 8)
sjw    is the Synchronization Jump Width (Max time quanta jump for synchronize from 1 to 4)
triple_samp    can be 1 to enable the triple sampling when the CAN controller samples a bit
filter_code    is the reception filter code. Optional, defaults to &h00000000 (32 bits)
filter_mask    is the reception filter mask. Optional, defaults to &hFFFFFFFF (32 bits)

The function returns 0 if OK or another value in case of error

Example:
PRINT CAN.INIT(4, 5, 2, 8, 15, 4, 3, 0) 'Set the bus at 500Kb/sec in LISTEN ONLY mode using the pins 4 and 5

CAN.STOP
The function CAN.STOP permits to stop the driver disconnecting it from the BUS :
ret = CAN.STOP
The function returns 0 if OK or another value in case of error

CAN.WRITE
The function CAN.WRITE permits to write a message on the BUS; the message can be composed from 0 to 8 bytes.
ret = CAN.WRITE( id, can_flags [,b0 [,b1 [,b2 [,b3 [,b4 [,b5 [,b6 [,b7 ]]]]]]]])
where :
id    is the ID of the message to be sent; must be 11 bits or 29 bits for extended messages
can_flags    is used to indicate the type of message transmitted/received.
b0 ... b7    message bytes. Any combination from 0 to 8 bytes can be specified

The function returns 0 if OK or 1 of message not sent correctly

can_flags represents the type of message transmitted/received.

can_flags    DESCRIPTION

      0    No message flags (Standard Frame Format)

      1    Extended Frame Format (29bit ID)

      2    Message is a Remote Transmit Request

      4    Transmit as a Single Shot Transmission

      8    Transmit as a Self Reception Request

     16    Message's Data length code is larger than 8. This will break compliance with CAN2.0B

Example:
PRINT CAN.WRITE( &h12345678, 1, 10, 20, 30) 'Send an extended message with ID &h12345678 composed of 3 bytes (10, 20, 30)

CAN.WRITE_IOBUFF
The message can also be sent using the IOBUFFERS with the function CAN.WRITE_IOBUFF :
ret = CAN.WRITE_IOBUFF(bufnum)

The function returns 0 if OK or 1 of message not sent correctly

The iobuffer must be set before and must contains from 5 to 13 bytes structured as below :

  IOBUFFER BYTE    DESCRIPTION

            0    Message ID Byte 0 (Most significant byte)

            1    Message ID Byte 1

            2    Message ID Byte 2

            3    Message ID Byte 3 (Least significant byte)

           4    Can_flags defined as the previous table

        5 to 12    Message bytes ( can span from 5 to 12 for message bytes 0 to 8)

ONCANBUS
Another event, ONCANBUS , has been included to determine when a CAN message has been received.
ONCANBUS canbus_received

Inside this event, it is possible to read and analyse the content of the message received.
When this event occurs, the following functions are available :

CAN.IDENT
The function CAN.IDENT that returns the ID of the message received
Example:
id = CAN.IDENT

CAN.FLAGS
The function CAN.FLAGS that returns the flags of the message received
Example:
flags = CAN.FLAGS

CAN.LEN
The function CAN.LEN that returns the length of the message received (the content bytes)
Example:
ret = CAN.LEN

CAN.BYTE
The content of the message can then be read byte per byte using the function CAN.BYTE :
ret = CAN.BYTE(num)
Returns the content of the byte num from the message received (the content bytes from 0 to 7)

CAN.READ_IOBUFF
The message can also be received using the IOBUFFERS with the function CAN.READ_IOBUFF :
ret = CAN.READ_IOBUFF(bufnum)
Returns the number of bytes received (the content)

This function “copies” the content of the received buffer into the buffer bufnum without any impact on the function CAN.BYTE.

Example:
'CANBUS example
'init the canbus
'print can.setup(500, 26, 5, 1) ' speed, pin_tx, pin_rx
' speed can be 25, 50, 100, 125, 250, 500 or 800 Kbits/sec

'can.setup can also have other optional arguments
'print can.setup(500, 4, 5, 0, &h00000000, &hffffffff) ' speed, pin_tx,
pin_rx, mode, filter_code, filter_mask
' the mode can be 0:normal, 1:no_ack_tx, 2:listen_only

print can.init(26, 5, 1, 8, 15, 4, 3, 1, &h0, &hffffffff) ' pin_tx, pin_rx,
mode, brp, tset_1, tseg_2, sjw, triple_sampling, filter_code, filter_mask

'prepare an iobuffer containing an iobuffer to be sent
iobuff.dim(0, 13) = &h12, &h34, &h56, &h78, 0     , &h33, &h44, &h55, &h66,
&h77, &h88, &h99, &haa
'    id    id     id   id   flag   b0    b1    b2    b3
b4    b5    b6    b7

'defines the place where jumps when receiving CAN messages
ONCANBUS canbussi

for z = 0 to 1000
  ' the message can be sent using iobuffers
  'print can.write_iobuff(0)

  'or directly using the command write
  print "tx "; can.write( z, 0,    0, 1,2,3,4,5,6,7,8)
  '    id flag    bytes 0 - 7
  pause 1000
next z

print "end sending"

wait

'can message reception routine
canbussi:
'the message can be extracted using these functions
print "canbussi "; hex$(can.ident); " "; can.flags; " "; can.len; " bytes ";

'the content can be read byte per byte
for k = 0 to 7
  print can.byte(k),
next k
print

'or the message can be routed into an iobuffer and extracted byte per byte
'print can.read_iobuff(1)
'print iobuff.len(1)
'print iobuff.read(1, 0), iobuff.read(1, 1), iobuff.read(1, 2),
iobuff.read(1, 3), iobuff.read(1, 4)
return

CANBUS BUFFERS
In addition to the previous functions,Annex implements the support for up-to 32 (from 0 to 31) dedicated reception buffers that can be read at any pace individually.
Each buffer has its own filter and mask and it can be polled without requiring the use of the interrupt.
The filter / mask defined in the CAN.SETUP function will act as a global filter and will be applicable to all the buffers.

When a new data arrives, it will be filtered and stored in the corresponding buffer.
If an existing data is already present, it will not be overridden (the new one will be discarded), the reason is to avoid any change of data during the processing phase.
To accept to receive new data, the buffer must be released with the command CAN.BUF_CLEAR(buf_num)

These are several additional functions :

CAN..BUF_FILTER
ret = CAN.BUF_FILTER(buf_no, code [,mask]) 'set the filter

example
ret = CAN.BUF_FILTER(0, &h1234) 'defines the ID &h1234 for the buffer 0

ret = CAN.BUF_FILTER(0, &h1234, &hf) 'defines the ID &h1234 for the buffer 0    with a mask of &hf .In this case the addresses accepted will be from
&h1230 to &h123f (last 4 bits at 1)

CAN.BUF_IDENT
ret = CAN.BUF_IDENT(buf_no) 'returns the ident

CAN.BUF_LEN
ret = CAN.BUF_LEN(buf_no) 'returns the length of the data received in the buffer

CAN.BUF_FLAGS
ret = CAN.BUF_FLAGS(buf_no) 'returns the flags

CAN.BUF_BYTE
ret = CAN.BUF_BYTE(buf_no, byte_pos) 'returns the byte

CAN.BUF_CLEAR
ret = CAN.BUF_CLEAR(buf_no) 'clear the buffer and returns 0

The CAN.BUF_LEN can be used to determine if new data has arrived and, when the processing of the data is terminated, the buffer can be released using CAN.BUF_CLEAR

Example:
'init the canbus

'can.setup can also have other optional arguments
print can.setup(500, 26, 5, 0, &h00000000, &hffffffff) ' speed, pin_tx,
pin_rx, mode, filter_code, filter_mask
' the mode can be 0:normal, 1:no_ack_tx, 2:listen_only

print can.BUF_FILTER(0, &h123)
print can.BUF_FILTER(1, &h456)
print can.BUF_FILTER(2, &h789)

for z = 0 to 10000000
  if (can.BUF_LEN(0)) then
    print hex$(can.BUF_IDENT(0)), can.BUF_FLAGS(0), can.BUF_LEN(0),
can.BUF_BYTE(0, 0), can.BUF_clear(0)
  end if
  if (can.BUF_LEN(1)) then
    print hex$(can.BUF_IDENT(1)), can.BUF_FLAGS(1), can.BUF_LEN(1),
can.BUF_BYTE(1, 0), can.BUF_clear(1)
  end if
  if (can.BUF_LEN(2)) then
    print hex$(can.BUF_IDENT(2)), can.BUF_FLAGS(2), can.BUF_LEN(2),
can.BUF_BYTE(2, 0), can.BUF_clear(2)
  end if
next z

wait
