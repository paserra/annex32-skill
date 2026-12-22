<!-- Annex32 manuale 2.99.29, sezione "MQTT Client" (testo verbatim, immagini omesse) -->

MQTT Client
MQTT stands for MQ Telemetry Transport. It is a publish/subscribe, extremely simple and lightweight messaging protocol, designed for constrained devices and low-bandwidth, high-latency or unreliable
networks. The design principles are to minimise network bandwidth and device resource requirements whilst also attempting to ensure reliability and some degree of assurance of delivery. These principles
also turn out to make the protocol ideal of the emerging “machine-to-machine” (M2M) or “Internet of Things” world of connected devices, and for mobile applications where bandwidth and battery power are
at a premium.

The current implementation supports the unencrypted (port 1883) or encrypted SSL connections (port 8883).
The url must specify the protocol and optionally the port.
Example:
 "mqtt://test.mosquitto.org" or "mqtt://test.mosquitto.org:1883" for unencrypted

 "mqtts://test.mosquitto.org" or "mqtts://test.mosquitto.org:8883" for encrypted

Annex implements the protocol with the following characteristics :
     - It can publish QoS 0, QoS 1 or QoS 2 messages.
     - It can subscribe at QoS 0, QoS 1 or QoS 2.
     - The maximum message size is 1024 characters
     - The keepalive interval is set to 120 seconds
     - The network timeout is set to 10 seconds
     - The client uses MQTT 3.1.1
If the MQTT connection with the remote server is lost, the module will retry to reconnect automatically.

When using SSL connections, it might be required to use certificates / private keys.

In general a CERTIFICATE is a text block like this :
-----BEGIN CERTIFICATE-----
MIIB9TCCAWACAQAwgbgxGTAXBgNVBAoMEFF1b1ZhZGlzIExpbWl0ZWQxHDAaBgNV
BAsME0RvY3VtZW50IERlcGFydG1lbnQxOTA3BgNVBAMMMFdoeSBhcmUgeW91IGRl
…
…
Awel8LzGx5uMOshezF/KfP67wJ93UW+N7zXY6AwPgoLj4Kjw+WtU684JL8Dtr9FX
ozakE+8p06BpxegR4BR3FMHf6p+0jQxUEAkAyb/mVgm66TyghDGC6/YkiKoZptXQ
98TwDIK/39WEB/V607As+KoYazQG8drorw==
-----END CERTIFICATE-----

And a PRIVATE KEY is a text block like this
-----BEGIN RSA PRIVATE KEY-----
MIIEpQIBAAKCAQEAz2ZbLZ45k/G0O+dKxshu3WaN+pfSZov6Q1tZ/Vsbjt7bS0Qk
LSTXrMP4OdiLBtC7ynqhkGL39ktFnFqRTx67XuyL0YmjyPX5e4DbveY/riGwK4MZ
…
…
JwQV3escd6MlQEAxvKFPH5+csDnDxXlJ9Mz+4DY7ElVJyhGiwyPrmigZ9Ph1FPc1
h8xSYmkCgYEAkbvPyMR/q5XQ4Cg2J8BPci3lw38Hhfb1Mr5mpDpRhocPRqWL2Vb0
4CxYKMT65wl1voa5wmsDukbUlrqBq6LPaIeCF2MqKLAahrSOI9O5U3r29wRYhxcD
49FDJGTr/0eTMl+/d8f08W/XmJC1YtF9edVIfpJejelQCElB4zSEgFU=
-----END RSA PRIVATE KEY-----

These certificates / Private keys can be stored into a string variable and given as arguments to the MQTT.certif function. The best is to store them into text files and get into a string variable using
FILE.READ$

The following table describes the functions available.

      FUNCTIONS / COMMANDS    DESCRIPTION

Setup the MQTT communications.
MQTT.Setup(server$ [,debug])    Server$ is the MQTT server url
‘debug’, if set to 1, enable some useful debug messages
This function clears all the existing certificates and PSK
Returns 258 at the first initialisation and then 0

Set the SSL certificates.
MQTT.Certif(cert_pem$    ‘cert_pem$’ is used for the main server authorisation
[,client_cert_pem$]    ‘client_cert_pem’ and ‘client_key_pem$’ are used for a more
[,client_key_pem$])    complex authorisation scheme (for advanced users)
When setting the certificates, the PSK will be removed

Set the PSK as an alternative to certificate verification.
MQTT.PSK(psk_hint_key$)    When setting this PSK all the certificates will be removed

Set the last will and testament (LWT) message in the specified
MQTT.LWT(topic$, message$    topic
[,Qos] [,retain])    Qos can be 0, 1 or 2; if not defined defaults to 0
‘retain’, if set to 1, the message is retained
Returns 0 if OK

Connect to the server using the provided login and password.
MQTT.Connect(login$, pass$    Optionally id$ permit to define an arbitrary ID
[,id$])    Returns 0 if OK

Connect to the server without identification
MQTT.Connect("", "" [,id$])    Optionally id$ permit to define an arbitrary ID
Returns 0 if OK

Disconnects from the MQTT server
MQTT.Disconnect[()]    Returns 0 if OK

Publish a string message in the specified topic
MQTT.Publish(topic$, message$    Qos can be 0, 1 or 2; if not defined defaults to 0
[,Qos] [,retain])    ‘retain’, if set to 1, the message is retained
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

OnMQTT label    Define a label where the program will jump when an MQTT
message is received

MQTT.Message$    Returns the MQTT message received

MQTT.Topic$    Returns the MQTT topic received or the event name.
The event can be:

Value    Event

_BEFORE_CONNECT_ Raised before the
connection is done. Useful
to determine if the module is
trying to (re)connect

_CONNECTED_    Raised when the connection
is done

_DISCONNECTED_    Raised when the connection
is lost

_ERROR_    Raised in case of error

This is an example based on the free MQTT test server “test.mosquitto.org”.
The program subscribes and sends messages to the same “/AnnexTest” topic.
It should print the same messages that are sent to the server.

 ' MQTT SSL test program
 ' Using mosquitto test server
 onmqtt mqtt_msg
 print mqtt.setup("mqtts://test.mosquitto.org", 1)
 print mqtt.connect("", "") ' No login / pass required
 print mqtt.subscribe("/AnnexTest") ' subscribe to the topic /AnnexTest

 for z = 1 to 10
   ' send messages to the topic /AnnexTest
   print mqtt.publish("/AnnexTest", "Annex"+str$(z))
   pause 100
 next z
 print ramfree
 wait
 ' receive messages from the server
 mqtt_msg:
 print "TOPIC : "; mqtt.topic$
 print "MESSAGE: "; mqtt.message$
 return

This is another example based on the free MQTT test server “test.mosquitto.org” or “mqtt.eclipseprojects.io”
It uses a certificate stored into an external file; it can be omitted removing the function mqtt.Certif
The program subscribes and sends several messages to several topics and receives them back.
This also shows how to use the event "_CONNECTED_" for starting the process.

 ' MQTT SSL test program
 ' Using mosquitto or eclipseprojects.io test server
 ' MQTT SSL DEMO
 a$ = file.read$("/mosquitto.pem") ' reads the certificate from file
 'a$ = file.read$("/eclipseprojects.pem") ' reads the certificate from file
 onmqtt mqtt_event
 print mqtt.setup("mqtts://test.mosquitto.org", 1) ' set debug
 'print mqtt.setup("mqtts://mqtt.eclipseprojects.io:8883")
 print mqtt.Certif(a$) ' set the certificate
 print mqtt.connect("", "")
 prev = ramfree
 wait

 mqtt_event:
 print "event mqtt", MQTT.Topic$, MQTT.Message$
 if (MQTT.Topic$ = "_CONNECTED_") then
    print "subscribe 0" , mqtt.subscribe("/AnnexTest/QOS0", 0)
    print "subscribe 1" , mqtt.subscribe("/AnnexTest/QOS1", 1)
    print "subscribe 2" , mqtt.subscribe("/AnnexTest/QOS2", 2)
    timer0 2000, publisher
 end if
 return

 publisher:
   r$ = str$(rnd(10000))
   print mqtt.publish("/AnnexTest/QOS0", "Test 0 " + r$, 0)
   print mqtt.publish("/AnnexTest/QOS1", "Test 1 " + r$, 1)
   print mqtt.publish("/AnnexTest/QOS2", "Test 2 " + r$, 2)
   rf = ramfree
   print "ramfree ", rf, rf - prev
   prev = rf
 return

This program is the same of the previous one but it uses a full authorisation using CA certificate, client certificate and client key stored into external files
 ' MQTT SSL test program
 ' Using mosquitto test server
 ' MQTT SSL DEMO using full certificates
 ca$ = file.read$("/mosquitto.org.crt") ' reads the certificate from file
 cert$ = file.read$("/client.crt") ' read the client certificate from file
 key$ = file.read$("/client.key") ' reads the key from file
 onmqtt mqtt_event
 print mqtt.setup("mqtts://test.mosquitto.org:8884", 1) ' set debug
 print mqtt.Certif(ca$, cert$, key$) ' set the certificates
 ca$ = "" : cert$ = "" : key$ = "" ' free these variables
 print mqtt.connect("", "")
 prev = ramfree(1)
 wait

 mqtt_event:
 print "event mqtt", MQTT.Topic$, MQTT.Message$
 if (MQTT.Topic$ = "_CONNECTED_") then
    print "subscribe 0" , mqtt.subscribe("/AnnexTest/QOS0", 0)
    print "subscribe 1" , mqtt.subscribe("/AnnexTest/QOS1", 1)
    print "subscribe 2" , mqtt.subscribe("/AnnexTest/QOS2", 2)
    timer0 2000, publisher
 end if
 return

 publisher:
   r$ = str$(rnd(10000))
   print mqtt.publish("/AnnexTest/QOS0", "Test 0 " + r$, 0)
   print mqtt.publish("/AnnexTest/QOS1", "Test 1 " + r$, 1)
   print mqtt.publish("/AnnexTest/QOS2", "Test 2 " + r$, 2)
   rf = ramfree(1)
   print "ramfree ", rf, rf - prev
   prev = rf
 return

MQTT Broker
An MQTT broker is a central component in MQTT-based communication systems, acting as an intermediary between devices that publish messages and those that subscribe to receive them. In the context
of Annex RDS for ESP32, the MQTT broker is a simplified, lightweight implementation designed to run directly on the microcontroller.
This embedded MQTT broker provides core MQTT functionalities within the constraints of the microcontroller's resources. It can handle up to 12 connected devices simultaneously, making it suitable for
small to medium-scale IoT applications. The broker manages client connections, handles message routing based on topics, and facilitates the publish/subscribe model of communication. Importantly, this
broker supports Quality of Service (QoS) levels 0 and 1, allowing for flexible message delivery guarantees depending on the application's needs.
A unique feature of this implementation is that the broker itself can participate in the communication as if it were a pre-connected client. This means the broker can both subscribe to topics and publish
messages, allowing it to listen for specific messages and respond or act upon them directly. This capability enables the ESP32 to not only mediate communication between other devices but also to be an
active participant in the IoT ecosystem it manages.
Key features of this lightweight broker include:
   -   Managing up to 12 simultaneous client connections
   -   Processing basic MQTT commands (CONNECT, PUBLISH, SUBSCRIBE, etc.)
   -   Routing messages between publishers and subscribers
   -   Maintaining a list of topics and subscriptions
   -   Implementing basic authentication
   -   Acting as a client to subscribe and publish messages
   -   Supporting QoS levels 0 and 1 for message delivery
   -   Supports the Last Will Testament messages
   -   Supports messages up to :
             - Client ID : 50 characters
             - Topic : 100 characters
             - Payload : 1024 characters
This lightweight broker enables ESP32 devices to act as central hubs in small-scale IoT networks, allowing for efficient, event-driven communication between multiple devices without the need for an
external broker. It's particularly useful in scenarios where low latency, local processing, or offline operation is required, with the added benefit of the broker being able to actively participate in the
communication flow. The support for QoS 0 and 1 ensures that users can choose between best-effort delivery and at-least-once delivery, depending on their specific application requirements.

MqttBroker.Setup(port, login$, password$ [, debug])

Set up the MQTT broker.
   - port: Integer. The port number for the MQTT broker (default is 1883).
   - login$: String. The login username for broker authentication. If it is an empty string (""), it will be ignored.
   - password$: String. The password for broker authentication. If it is an empty string (""), it will be ignored.
   - debug: Optional Boolean. Enable debug mode if set to 1.
      Returns: 0 on success, -1 on failure.

Example
result = MqttBroker.Setup(1883, "user", "pass", 1)

MqttBroker.Start(ramsize)
Starts the MQTT broker task.
   - ramsize: Integer. The stack size in bytes for the MQTT broker task.
      Returns: 0 on success, -1 if the task is already running.

Example
result = MqttBroker.Start(20000)

MqttBroker.Stop
Stops the MQTT broker task.
Returns: 0 (always successful).

Example
result = MqttBroker.Stop

MqttBroker.Restart
Restarts the MQTT broker.
Returns: 0 (always successful).

Example
result = MqttBroker.Restart

MqttBroker.Publish(topic, payload[, qos[, retain]])
Publishes a message to a specified topic.
   - topic$: String. The topic to publish to.
   - payload$: String. The message content.
   - qos: Optional Integer. Quality of Service level (0 or 1). Default is 0.
   - retain: Optional Boolean. Whether to retain the message. Default is 0.
      Returns: 0 (always successful).

Example
result = MqttBroker.Publish("sensors/temperature", "25.5", 1, 1)

MqttBroker.Subscribe(topic$)
Subscribes to a specified topic.
   - topic$: String. The topic to subscribe to.
   - The broker can manage up to 20 different topics.
Returns:
   - 0: Subscription successful.
   - 1: Topic already exists (already subscribed).
   -   -1: Cannot add more topics (maximum limit of 20 topics reached).

Example

result = MqttBroker.Subscribe("sensors/temperature")
IF result = 0 THEN
  PRINT "Successfully subscribed to topic"
ELSEIF result = 1 THEN
  PRINT "Already subscribed to this topic"
ELSEIF result = -1 THEN
  PRINT "Cannot subscribe: maximum number of topics reached"
ENDIF

Special Characters in Topics:
   - '/': Used as a topic level separator.
   - '#': Multi-level wildcard. Must be the last character in the topic string.
   - '+': Single-level wildcard. Can be used at any level in the topic string.
Examples of topic patterns:
   - "sensors/#": Subscribes to all topics under "sensors"
   - "sensors/+/temperature": Subscribes to temperature topics for all sensors
   - "home/+/room1/#": Subscribes to all messages for room1 in any house

MqttBroker.UnSubscribe(topic$)
Unsubscribes from a specified topic.
   - topic: String. The topic to unsubscribe from.
      Returns: 0 on success, -1 on failure.

Example

result = MqttBroker.UnSubscribe("sensors/temperature")

MqttBroker.ListTopics[(list$)]

Lists all subscribed topics by the server.
The list does not include the topics subscribed by the clients.
If the optional variable List$ is specified, it will contain the list of topics, separated by newlines (CHR$(10)).
Returns: Number of subscribed topics.

Example
topicCount = MqttBroker.ListTopics
Print topicCount
'or
topicCount = MqttBroker.ListTopics(topicList$)
Print topicList$

MqttBroker.ClearTopics
Clears all subscribed topics.
Returns: 0 (always successful).

Example
result = MqttBroker.ClearTopics

MqttBroker.ListClients[(list$)]
Lists all connected clients, including their IP address.
If the optional variable List$ is specified, it will contain the list of “client,ip” separated by newlines (CHR$(10)).
Returns: Number of connected clients.

Example

clientCount = MqttBroker.ListClients
Print clientCount
'or
clientCount = MqttBroker.ListClients(clientsList$)
Print clientsList$

OnMQTT Event Handler
The ONMQTT event handler allows you to respond to MQTT events, including incoming messages and connection status changes.
Syntax:
OnMQTT label
    -   label: The label where the program will jump when an MQTT event occurs.
Returns: Does not return a value.

Example
OnMQTT label

Event Information Variables
When an MQTT event occurs, you can access these special variables:
    - MQTT.Topic$: Contains the topic of the received message or the name of the event.
    - MQTT.Message$: Contains the payload of the received message or, for special events, the IP address of the client.
    - MQTT.Client$: Contains the ID of the client connected to the broker.

Special Event Topics
MQTT.Topic$ can contain these special values for non-message events:
    - "_CONNECTED_": Triggered when a connection is established
    - "_DISCONNECTED_": Triggered when the connection is lost
    - "_WRONG_LOGIN_": Triggered when the login credentials are incorrect
For these special events, MQTT.Message$ contains the IP address of the client.

Example Usage:
MyMqttHandler:
  PRINT "Client ID: "; MQTT.Client$
  IF MQTT.Topic$ = "sensors/temperature" THEN
    PRINT "Received temperature: "; MQTT.Message$
  ELSEIF MQTT.Topic$ = "_CONNECTED_" THEN
    PRINT "MQTT connection established for IP: "; MQTT.Message$
  ELSEIF MQTT.Topic$ = "_DISCONNECTED_" THEN
    PRINT "MQTT connection lost for IP: "; MQTT.Message$
  ELSEIF MQTT.Topic$ = "_WRONG_LOGIN_" THEN
    PRINT "Login failed for client IP: "; MQTT.Message$
  ENDIF
RETURN

Disabling ONMQTT
To disable the ONMQTT event handler:
Example
OnMQTT OFF

Notes:
   -   All string arguments should be enclosed in quotes.
   -   Optional arguments are shown in square brackets [ ].
   -   The MQTT broker must be set up and started before using other functions.
   -   Error handling: If a function fails, it may return a negative value or set an error state. Check the return value or system error state after calling these functions.
   -   Always end your OnMQTT handler with a RETURN statement.
   -   Use special characters carefully to efficiently manage your subscriptions and avoid unnecessary message traffic.

Minimalist example of mini MQTT server

' Setup broker on port 1883 with login/password and debug mode enabled
print MqttBroker.Setup 1883, "mylogin", "mypass", 1

' Start the MQTT broker with a stack size of 20000 bytes
print MqttBroker.Start 20000

Example of mini MQTT server tracking connection / disconnections

' Setup broker on port 1883 with login/password and debug mode enabled
print MqttBroker.Setup 1883, "mylogin", "mypass", 1

' Start the MQTT broker with a stack size of 20000 bytes
print MqttBroker.Start 20000

' Set up the MQTT event handler to jump to 'doMQTT' when an event occurs
onMQTT doMQTT

' Keep the program running indefinitely
wait

' MQTT event handler for processing incoming messages
doMQTT:
  ' Print the topic of the received message
  print "TOPIC === "; MQTT.Topic$

  ' Print the content of the received message
  print "MESSAGE = "; MQTT.Message$

  ' Print the ID of the client that sent the message
  print "CLIENT == "; mqtt.Client$

  ' Return from the event handler
return

Complete example of mini MQTT server

' Setup broker on port 1883 with login/password and debug mode enabled
print MqttBroker.Setup 1883, "mylogin", "mypass", 1

' Start the MQTT broker with a stack size of 20000 bytes
print MqttBroker.Start 20000

' Clear any existing topic subscriptions
print Mqttbroker.ClearTopics

' Subscribe to a simple topic
print Mqttbroker.Subscribe("/AnnexTest")

' Subscribe using a single-level wildcard for temperature topics from Tasmota
devices
print Mqttbroker.Subscribe("/tasmota/+/temperature")

' Subscribe using a multi-level wildcard for all messages in room1 of any home
print Mqttbroker.Subscribe("/home/+/room1/#")

' List all currently subscribed topics
print mqttbroker.ListTopics

' Set up the MQTT event handler to jump to 'doMQTT' when an event occurs
onMQTT doMQTT

' Keep the program running indefinitely
wait

' MQTT event handler for processing incoming messages
doMQTT:
  ' Print the topic of the received message
  print "TOPIC === "; MQTT.Topic$

  ' Print the content of the received message
  print "MESSAGE = "; MQTT.Message$

  ' Print the ID of the client that sent the message
  print "CLIENT == "; mqtt.Client$

  ' Return from the event handler
return
