<!-- Annex32 manuale 2.99.29, sezione "Modbus" (testo verbatim, immagini omesse) -->

Modbus
Annex implements support for MODBUS TCP in client mode. The underlying library (eModbus) is built on an asynchronous model where all communication occurs in separate tasks, enabling Modbus
requests and responses to be non-blocking. Answer reception is handled asynchronously via an event (the WGETASYNC event). To maintain simplicity, only a select few commands have been implemented,
each with a simple syntax.

The command MODBUS.CONNECT is used to establish a connection to a Modbus device or server. It requires specifying the IP address of the device.
Optionally, you can also specify the port number to connect to. Additionally, you can configure timeout and idle timeout parameters to control how long the system waits for responses and when it considers
a connection idle. These settings help manage communication and resource usage efficiently.

The complete syntax is :
MODBUS.CONNECT IP$, [port] [,timeout] [,idleTimeout]
Where:
   - IP$: This parameter specifies the IP address of the device or server to which the Modbus connection will be established. It's a required parameter, as it defines the target for the connection.
   - port: This optional parameter specifies the port number to connect to on the target device. If not provided, it defaults to the standard Modbus TCP port (port 502). It allows for connecting to a specific
     port if the Modbus server is configured to listen on a non-standard port.
   - timeout: This optional parameter defines the maximum time the library will wait for a response after sending a request. If not provided, it uses a default timeout value of 2000ms (2sec). It ensures
     that the communication doesn't hang indefinitely waiting for a response from the server.
   - idleTimeout: This optional parameter sets the duration of inactivity allowed before considering the connection idle and potentially closing it. If not provided, the library uses a default idle timeout
     value of 60000ms (60sec). It helps in managing resources by closing connections that are inactive for a specified period.

To disconnect from the device or server, the command is
MODBUS.DISCONNECT
To note that the disconnection will happen automatically after an idleTimeout period of inactivity (by default 60 seconds)

The token concept
The token concept involves assigning a user-defined token value to each request. This token is associated with the request and is subsequently returned in the callback. The token remains unchanged
throughout the process, allowing users to easily correlate requests with their corresponding responses.

Consider an application with multiple ModbusClients, each interacting with different types of Modbus servers or with several async requests enqueued. If you wish to handle all responses with a single event
function, irrespective of the server origin, distinguishing between responses becomes essential.

By utilising the token assigned during request initiation, you can precisely identify and match responses to their respective requests, regardless of the server they originate from.

Requests
Annex implements a common MODBUS.REQUEST command to set up and enqueue a request.

MODBUS.REQUEST token, serverID, functionCode [,p1] [,p2] [,p3]
This command enables the sending of various kinds of requests depending on the number of arguments specified. The request is added to a queue of a maximum of 100 elements, and control is returned to
the program without blocking the execution. In async mode, the library will send the elements present in the queue depending on the capacity of the device or server.
The token argument is a 32-bit number provided at request time, which will be returned exactly as it is in the response.
The argument serverID must be an 8-bit number, while the argument functionCode must contain a value as defined in the table below :
FUNCTION CODE    VALUE

ANY_FUNCTION_CODE    &h00

READ_COIL    &h01

READ_DISCR_INPUT    &h02

READ_HOLD_REGISTER    &h03

READ_INPUT_REGISTER    &h04

WRITE_COIL    &h05

WRITE_HOLD_REGISTER    &h06

READ_EXCEPTION_SERIAL    &h07

DIAGNOSTICS_SERIAL    &h08

READ_COMM_CNT_SERIAL    &h0B

READ_COMM_LOG_SERIAL    &h0C

WRITE_MULT_COILS    &h0F

WRITE_MULT_REGISTERS    &h10

REPORT_SERVER_ID_SERIAL    &h11

READ_FILE_RECORD    &h14

WRITE_FILE_RECORD    &h15

MASK_WRITE_REGISTER    &h16

R_W_MULT_REGISTERS    &h17

READ_FIFO_QUEUE    &h18

ENCAPSULATED_INTERFACE    &h2B

USER_DEFINED_41    &h41

USER_DEFINED_42    &h42

USER_DEFINED_43    &h43

USER_DEFINED_44    &h44

USER_DEFINED_45    &h45

USER_DEFINED_46    &h46

USER_DEFINED_47    &h47

USER_DEFINED_48    &h48

USER_DEFINED_64    &h64

USER_DEFINED_65    &h65

USER_DEFINED_66    &h66

USER_DEFINED_67    &h67

USER_DEFINED_68    &h68

USER_DEFINED_69    &h69

USER_DEFINED_6A    &h6A

USER_DEFINED_6B    &h6B

USER_DEFINED_6C    &h6C

USER_DEFINED_6D    &h6D

USER_DEFINED_6E    &h6E

If you specify an invalid server ID or a Modbus standard function code taking a different number of parameters, an error message is sent to Serial and the message is not generated.

Parameters to known standard Modbus messages are checked for conformity.

Message with no parameter
MODBUS.REQUEST token, serverID, functionCode
This is usable to set up Modbus standard messages for the Modbus function codes requiring no additional parameter, as 0x07, 0x0B, 0x0C and 0x11.

Message with 1 parameter
MODBUS.REQUEST token, serverID, functionCode, p1
There is one standard Modbus message requiring exactly one 16 bit parameter: &h18, READ_FIFO_QUEUE. This format will help set it up correctly, but of course may be used for any other proprietary
function code with the same signature. Please note that in this case the p1 parameter will not be range-checked.

Message with 2 parameters
MODBUS.REQUEST token, serverID, functionCode, p1, p2
This format will be one of the most used throughout, as the most relevant Modbus messages have this signature (taking two 16 bit parameters).
These are the Function Codes &h01, &h02, &h03, &h04, &h05 and &h06.

Message with 3 parameters
MODBUS.REQUEST token, serverID, functionCode, p1, p2, p3
Modbus standard function code &h16 (MASK_WRITE_REGISTER) does take three 16 bit arguments.

Sending Custom Messages
In addition to the standard Modbus commands, there's also a provision for sending custom messages.

This is facilitated by another variant of this command, which allows for the transmission of raw messages in the form of a sequence of hex bytes directly onto the Modbus bus.

The exact syntax for sending a raw message is:
MODBUS.REQUEST token, raw_message$
Where
  - token is the token used for the request
  - raw_message$ is a string composed of a sequence of hex bytes, such as "01 03 00 FD 00 01". The spaces are optional and can be removed (i.e. “01 03 00 FD 00 01” or “010300FD0001” are
      equivalent). The CRC (Cyclic Redundancy Check) is automatically calculated.

This feature provides flexibility for implementing custom communication protocols or executing advanced operations that may not be covered by the standard Modbus commands.

Modbus RTU Support
Additionally, support is extended to Modbus RTU, a widely used variant of the Modbus protocol. Modbus RTU operates over serial communication, making it suitable for applications where wired
connections are preferred or where long-distance communication is required. It offers robustness and reliability, especially in industrial environments.
The command modbus.setupRTU is used to configure the RTU interface connection.
The syntax is as follows:

MODBUS.SetupRTU RX_pin, TX_pin, RE_DE_pin, ["BBBB,P,D,S"]
Where:

   -   RX_pin: The pin used for receiving data.
   -   TX_pin: The pin used for transmitting data.
   -   RE_DE_pin: The pin where the RE/DE wire of the attached RS485 adapter is connected
   -   BBBB: Defines the baud rate, which can be any valid serial speed (e.g., 9600, 19200, ..., 115200).
   -   P: Specifies the parity, which can be N (None), E (Even), or O (Odd).
   -   D: Indicates the number of data bits, which can be 7 or 8.
   -   S: Denotes the number of stop bits, which can be 1 or 2.
By default, the configuration is set to "9600,N,8,1".

Modbus RTU utilises RS485 for serial communication. While microcontrollers typically use UART for serial communication, an external RS485 adapter is necessary for Modbus RTU. These adapters
convert UART signals to the electrical specifications of RS485, enabling communication over extended distances and with multiple devices on the bus due to its differential signalling. RS485 adapters are
readily available and cost-effective.

Similar to Modbus TCP, Modbus RTU operates asynchronously. Reception of data also occurs asynchronously using the same event mechanism, ensuring a consistent approach to communication handling
across both protocols. Modbus RTU also leverages the same concept of tokens, where communication tasks are executed independently, promoting efficiency and reliability.

To send messages, the same logic of MODBUS.REQUEST is applied, except that the command is named
MODBUS.requestRTU ….. (see the details in the chapter above)
This ensures uniformity in the command structure while facilitating communication over Modbus RTU.

Reception of the data
The reception of the data happens inside a WGETASYNC event and the message can be retrieved inside the variable WGETRESULT$
The received message is composed of a sequence of hexadecimal bytes (2 hex chars) separated by spaces.
This is an example of received message, correspondent to the request MODBUS.REQUEST 1234, 1, 3, 5:
1234 01 03 02 00 01
Each message starts with the token used in the corresponding request (1234) followed by the message content (01 03 02 00 01).
The content always starts with the serverID (01), the functionCode (03) and the data (02 00 01).

Here's a received message corresponding to the request MODBUS.REQUEST 4567, 1, 6, 3, 1:
4567 01 06 00 03 00 01
As in the previous example, the message starts with the token used in the corresponding request (4567) followed by the serverID (01), the functionCode (06) and the data (00 03 00 01).

In case of error, the message content will be replaced with a detailed error message.
Here's a received error message
1234 Error response: E0 - Timeout

TCP Example:
'MODBUS TCP example - write and read in the HOLD_REGISTER 0
READ_HOLD_REGISTER = 3
WRITE_HOLD_REGISTER = 6
SERVER_ID = 1
onWgetAsync modbus_received 'set the event handler function
modbus.connect "192.168.1.130" 'address of the remote server
for z = 0 to 1000
  'write to the address 0
  modbus.request 1234, SERVER_ID, WRITE_HOLD_REGISTER, 0, z
  'read from the address 0
  modbus.request 4567, SERVER_ID, READ_HOLD_REGISTER, 0, 1
  pause 1000
next z
end

modbus_received:
r$ = WGETRESULT$
print r$
token$ = word$(r$, 1) 'extract the token (first word)
if (token$ ="4567") then ' if the token correspond to the read request
  if (word$(r$, 2) <> "Error") then 'if is not an error
      'assemble the 2 bytes in one 16 bits word
      value$ = "&h"+ word$(r$, 5) + word$(r$, 6)
     wlog val(value$) 'converts from hex to integer
  end if
endif
return

MODBUS RTU wiring
The pictures below show a typical RS485 adapter that can be used with the ESP32

The following schematic illustrates how to connect this adapter to the ESP32:

The picture below shows a typical device (AHT20 temperature / humidity sensor) that can be connected using the MODBUS RTU

This example shows how to read temperature and humidity data from the device shown above
'Example of MODBUS RTU with the sensor N434E01 AHT20
READ_INPUT_REGISTER = 4
SERVER_ID = 1
onWgetAsync modbus_received 'set the event handler function
modbus.setupRTU 2,5,26 ' by default is 9600,N,8,1
do
  modbus.requestRTU 1234, SERVER_ID, READ_INPUT_REGISTER, 0, 2
  pause 1000
loop
end

modbus_received:
r$ = WGETRESULT$
'wlog r$,ramfree(1)
token$ = word$(r$, 1) 'extract the token (first word)
if (token$ ="1234") then ' if the token correspond to the read request
  if (word$(r$, 2) <> "Error") then 'if is not an error
    'assemble the 2 bytes in one 16 bits word
    temp$ = "&h"+ word$(r$, 5) + word$(r$, 6)
    'assemble the 2 bytes in one 16 bits word
    hum$ = "&h"+ word$(r$, 7) + word$(r$, 8)
    wlog "Temp:"; val(temp$)/10 , "Hum:"; val(hum$)/10
  end if
endif
return
