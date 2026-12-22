<!-- Annex32 manuale 2.99.29, sezione "ESP-NOW" (testo verbatim, immagini omesse) -->

ESP-NOW
ESP-NOW is a fast, connectionless communication technology featuring short packet transmission.
ESP-NOW is ideal for smart lights, remote control devices, sensors and other applications.

This is a special protocol developed by Espressif that enables the ESP8266 / ESP32 modules to communicate between themselves easily without any specific network connection (i.e. no router).

The modules (peers) can inter-communicate even if they are not connected on a common network, the unique requirement is to share the same Wifi radio channel.

Practically, each peer of the ESP-NOW network can send a message to any other peer(s) directly and very fast without establishing a network link before. After sending, it will be able to know if the message
has been received
In the same way, it can also receive a message from any other peer.

The ESP-NOW is very fast and simple to put in place but there are the following limitations :
   - The max number of peers is 20
   - The transmitted message size can be max 250 characters
   - For the ESP32 it does not work in STA mode (only in AP+STA mode) when used in combination with the ESP8266 (works OK between ESP32 only)

The ESP-NOW network does not use TCP/IP, so uses the peers MAC addresses to communicate instead of IP addresses.

As Annex is very versatile, a network module can use its wifi interface for ESP-NOW and for standard routed IP WiFi networking, so it can communicate with both types of network modules, allowing it to
function as a kind of “Gateway” between ESP-NOW and routed WiFi.
Each module (peer) holds a list of ‘receivers” containing the MAC addresses of all the peers that will receive a message when using the command EspNow.Write(msg$)

Functions and commands available :

             FUNCTIONS / COMMANDS    DESCRIPTION

starts the ESP-NOW communications
EspNow.Begin

stops the ESP-NOW communications
EspNow.Stop

add a peer (module) to the ‘receiver’ list
EspNow.Add_Peer(MAC_add$    [,interface] where interface is 0 = AUTO (default), 1=STA, 2=AP
[,channel])    and channel is any valid channel numbers or 0 =
current channel (default)

delete a peer (module) from the ‘receiver’ list
EspNow.Del_Peer

write a message to the peers defined in the list
EspNow.Write(msg$)

write a message to a specific peer defined by its
EspNow.Write(msg$, MAC_add$)    MAC address

All these functions return a value; a non-zero value indicates that an error has occurred.
If the returned value is not required, the functions can be used as commands without reading into a variable.
Example :
Ret = EspNow.Write(msg$)    used as function
EspNow.Write msg$    used as command (without brackets)

 STRING FUNCTIONS    DESCRIPTION

Read the message received
EspNow.READ$

Read the MAC address of the emitter of the message received
ESPNow.REMOTE$

Read the MAC address of the device(s) that didn’t received the message
ESPNow.ERROR$
All these functions return a string value

           EVENTS    DESCRIPTION

Trigger an event each time a message is received
OnEspNowMsg label

Trigger an event each time that a transmission error occurs.
OnEspNowError    This happen, in particular, when the receiver device has not received the
label    message

These pictures shows some 3 typical ESP-NOW communication models:

Let’s see an example with 3 modules with 2 acting like sensors and the 3rd as receiver.
The sensor modules will send a message each second to the receiver.
The receiver will print these messages in the console.

Code for the SENSOR1 module
 'ESP-NOW sensor1 example
 RECEIVER_MAC$ = "60:01:94:51:D0:7D" ' MAC address of the receiver
 print "init " ; espnow.begin ' should print 0 if all OK
 espnow.add_peer RECEIVER_MAC$    ' set the address of the receiver
 onEspNowError status ' set the place where jump in case of TX error
 timer0 1000, sendMessage ' trigger a message at each second
 wait

 sendMessage:
 espnow.write "Sensor 1 : " + str$(rnd(1000)) ' send the message
 return

 status:
 print "TX error on "; espnow.error$    ' print the error
 return

Code for the SENSOR2 module
 'ESP-NOW sensor2 example
 RECEIVER_MAC$ = "60:01:94:51:D0:7D" ' MAC address of the receiver
 print "init " ; espnow.begin ' should print 0 if all OK
 espnow.add_peer RECEIVER_MAC$    ' set the address of the receiver
 onEspNowError status ' set the place where jump in case of TX error
 timer0 1000, sendMessage ' trigger a message at each second
 wait

 sendMessage:
 espnow.write "Sensor 2 : " + str$(rnd(1000)) ' send the message
 return

 status:
 print "TX error on "; espnow.error$    ' print the error
 return

Code for the RECEIVER module
 'ESP-NOW receiver example
 print "init " ; espnow.begin ' should print 0 if all OK
 onEspNowMsg message ' set the place where jump in case of message reception
 wait

 message:
 print "RX:"; espnow.read$; " from "; espnow.remote$ ' print the message
 return

Let’s see another example always with 2 sensors and one receiver.
In this case the receiver will retransmit back to the sensor 1 the message received.
This means that the sensor 1 will receive the message coming from the sensor 2 and also its own message.
The sensor 1 and the receiver will print the messages received in the console

Code for the SENSOR1 module
 'ESP-NOW sensor example
 RECEIVER_MAC$ = "60:01:94:51:D0:7D"
 print "init " ; espnow.begin ' should print 0 if all OK
 espnow.add_peer RECEIVER_MAC$    ' set the address of the receiver
 onEspNowMsg message ' set the place where jump in case of message reception
 onEspNowError status ' set the place where jump in case of TX error
 timer0 1000, sendMessage ' trigger a message at each second
 wait

 sendMessage:
 espnow.write "Sensor 1 : " + str$(rnd(1000)) ' send the message
 return

 message:
 print "RX:"; espnow.read$; " from "; espnow.remote$ ' print message
 return

 status:
 print "TX error on "; espnow.error$    ' print the error
 return

Code for the SENSOR2 module
 'ESP-NOW sensor2 example
 RECEIVER_MAC$ = "60:01:94:51:D0:7D" ' MAC address of the receiver
 print "init " ; espnow.begin ' should print 0 if all OK
 espnow.add_peer RECEIVER_MAC$    ' set the address of the receiver
 onEspNowError status ' set the place where jump in case of TX error
 timer0 1000, sendMessage ' trigger a message at each second
 wait

 sendMessage:
 espnow.write "Sensor 2 : " + str$(rnd(1000)) ' send the message
 return

 status:
 print "TX error on "; espnow.error$    ' print the error
 return

Code for the RECEIVER module
 'ESP-NOW receiver example #2
 SENSOR1_MAC$ = "68:C6:3A:C3:06:DB"
 print "init " ; espnow.begin ' should print 0 if all OK
 espnow.add_peer SENSOR1_MAC$    ' set the address of the sensor 1
 onEspNowMsg message ' set the place where jump in case of message reception
 wait

 message:
 msg$ = espnow.read$
 rem$ = espnow.remote$
 print "RX:"; msg$; " from "; rem$
 ret = espnow.write( msg$ + " Transferred from " + rem$ ) ' transfer the
 message received
 return

 status:
 print "TX error on "; espnow.error$ ' print the message
 return

Let’s see now another example where a sensor will send a message to 2 receivers :

Code for the SENSOR module
 'ESP-NOW sensor example
 RECEIVER1_MAC$ = "60:01:94:51:D0:7D"
 RECEIVER2_MAC$ = "68:C6:3A:C3:06:DB"
 print "init " ; espnow.begin ' should print 0 if all OK
 espnow.add_peer RECEIVER1_MAC$    ' set the address of the receiver 1
 espnow.add_peer RECEIVER2_MAC$    ' set the address of the receiver 2
 onEspNowError status ' set the place where jump in case of TX error
 timer0 1000, sendMessage ' trigger a message at each second
 wait

 sendMessage:
 espnow.write "Sensor : " + str$(rnd(1000)) ' send the message
 return

 status:
 print "TX error on "; espnow.error$    'print the error
 return

Code for the RECEIVER 1 module
 'ESP-NOW receiver example
 print "init " ; espnow.begin ' should print 0 if all OK
 onEspNowMsg message ' set the place where jump in case of message reception
 wait

 message:
 print "RX:"; espnow.read$; " from "; espnow.remote$ ' print the message
 return

Code for the RECEIVER 2 module
 'ESP-NOW receiver example
 print "init " ; espnow.begin ' should print 0 if all OK
 onEspNowMsg message ' set the place where jump in case of message reception
 wait

 message:
 print "RX:"; espnow.read$; " from "; espnow.remote$ ' print the message
 return

—--------------
