<!-- Annex32 manuale 2.99.29, sezione "TIMERS" (testo verbatim, immagini omesse) -->

TIMERS
A timer is an "object" that permits the execution of a particular action at regular intervals.
When the given time expires, the normal execution of the program is interrupted while control is passed to the "timer interrupt routine" until after the execution of the return command.
Then the program continues from the point where it was interrupted.
Let’s explain with an example :

timer0 1000, mytimer
wait

mytimer:
  wlog "mytimer " + time$
return

Annex WI-Fi Basic implements 2 timers, Timer0 and Timer1.
The Timer0 has a higher priority against Timer1.

EVENTS
Many of the actions are not executed directly by basic commands but can be executed as asynchronous events. An "event" is simply an action that can be executed when something happens. For
example, pin change interrupts are asynchronous events which can happen at any time without user control.

In order to manage the events, a list of commands "ONxxxx" is provided. These commands define the place where the normal execution of the program will branch to when the event occurs.
So, when the "event" happens, the basic interpreter interrupts the normal execution of the code and "jumps" to the location defined by the corresponding command "ONxxx". As soon as the code associated
with the "event" is terminated with the command "return", the basic interpreter continues from the previous interrupted location.

Button Event
This is a special event that happens every time a BUTTON$ object is clicked in the HTML pages.
When this happens, a special variable HtmlEventButton$ is created containing the name of the button that was clicked.
This is useful to determine the button within a group of buttons.
Let’s see an example:

CLS
HTML Button$("ON", buttonEvent) + " " + Button$("OFF", buttonEvent)
wait

buttonEvent:

print "You clicked on "; HtmlEventButton$
return

OnHtmlChange Event
This event is triggered when an object present in the HTML output page changes its value.
It is useful to make actions when something changes in the HTML Pages.
When this event happens, a special variable HtmlEventVar$ is created containing the name of the variable that changed its value.
This is useful to determine the object that generated the event.
Let’s see an example :

CLS
text$ = "Change me, please"
HTML TEXTBOX$(text$)
OnHtmlChange Jump1 'will jump to Jump1 when a variable changes on the web page
Wait    'pause waiting for the event

Jump1:
Print text$ 'print the content of the variable inside the terminal console
Return

Note that the special variable HtmlEventVar$ is only created when the OnHtmlChange event populates it due to a html object change, therefore it will cause an error if tested for before an object is
changed unless specifically defined beforehand, eg: HtmlEventVar$ = “”

OnHtmlReloadEvent
This event is triggered when a Websocket connection request is accepted.
This can be used to automatically fill the content of the WEB page each time a client connects to the module.
Let’s see an example :

CLS
OnHtmlReload Fill_Page   'will jump to Fill_Page when the page is reloaded
gosub Fill_Page 'load the page for the first time
Wait    'pause waiting for the event
Fill_Page:   'place where the page begins to be created
CLS
a$ = "Now style me, please<br>"
a$ = a$ + "Button1: <button id='but1' type='button'>ON</button> "
a$ = a$ + "Button2: <button id='but2' type='button'>OFF</button>"
HTML a$
a$ = cssid$("but1", "background-color: red;")
a$ = a$ + cssid$("but2", "background-color: green;")
HTML a$
Return

OnInfrared Event
This event is triggered when a code is received by the infrared receiver.
Refer to chapter INFRARED INTERFACE for more details.

OnSerial Event
This event is triggered when a message is received on the serial port.
Example:

print "Ram Available "; ramfree
onserial rec1
wait

rec1:
'print serial.input$
print serial.chr$;
return

OnSerial2 Event
This event is triggered when a message is received on the serial port #2.
Example

serial2.mode 9600, 2, 5 ' set serial port #2 to 9600 pin 2 TX, pin 5 RX
print2 "Ram Available "; ramfree
onserial2 rec2
wait

rec2:
print serial2.input$
return

OnTouch Event
This event is triggered when the TFT screen is touched.
Refer to the chapter TouchScreen for more details.

OnUDP Event
This event is triggered when a UDP message is received.
Example:

udp.begin 5001    'set the UDP commmunication using port 5001
onudp goudp

'Write several messages to the port
for i = 0 to 100
   udp.write "192.168.1.44", 5001, "Hello " + str$(i)
next i
wait

goudp:
v$ = udp.read$ 'receive the UDP data
print v$
return

OnWgetAsync Event
This event is triggered when a WgetAsync message is received.

This is associated with the command WGETASYNC. The goal of the WGETASYNC command is to start a html get request without the module having to wait for the answer. Because the response is async, this
command specifies the location where the program should branch to when a message is received.

Example:

ONWGETASYNC answer_done
WGETASYNC("www.fakeresponse.com/api/?sleep=5", 80)
For i = 0 to 10000
  ' a kind of sleep just to demonstrate that the code continue to run
  Print i
Next i
Wait
answer_done:
Print WGETRESULT$
Return

OnUrlMessage Event
This event is triggered as soon as a web client requests for a web page with the url composed with http://local_ip/msg?param=value. This kind of request is typically called an AJAX request as it permits
to exchange in both directions between the client (the web browser) and the server (the ESP module).

In fact, in the url request, the client can send parameters in the form of couples of "param=value" separated by the character "&". For example, if the client wants to send 2 parameters, it can send the
following request :
http://local_ip/msg?param1=value1&param2=value2.

As soon as this message is received by the ESP module, the event OnUrlMessage is triggered; this means that the program will continue from the location defined by the command OnUrlMessage.
As soon as the message is received, the parameters sent by the client can be got with the function UrlMsgGet$ and a message can be sent back to the client with the command UrlMsgReturn.
Let’s see an example :

onUrlMessage urlAjax
wait

urlAjax:
wlog "message received " + UrlMsgGet$("a") + " " + UrlMsgGet$("b")
UrlMsgReturn "Message sent back " + time$
print UrlMsgGet$("b"), ramfree
return

Now using another web browser window, let’s type the following url :
http://esp_local_ip/msg?a=10&b=20
As you can see in the following picture, the message is received by the ESP module

At the same time, the client receives the message sent back from the ESP module

If the program is stopped, the module will answer with the message "STOPPED"

Now, let’s see a more complete example :
cls
' this is the default value for pwm out
R = 512
G = 512
B = 512
'Setup the pwm channels
PWM.SETUP 12, 1, R, 10000, 10
PWM.SETUP 15, 2, G, 10000, 10
PWM.SETUP 13, 3, B, 10000, 10
'Set the default values
PWM.OUT 1, R
PWM.OUT 2, G
PWM.OUT 3, B

' these are the sliders
a$ = ""
a$ = a$ + |R <input type="range" id="dimmer_R" oninput="setPWM()"
onclick="setPWM()" min="0" max="1023" value="| & str$(R) & |"/><br>|
a$ = a$ + |G <input type="range" id="dimmer_G" oninput="setPWM()"
onclick="setPWM()" min="0" max="1023" value="| & str$(G) & |"/><br>|
a$ = a$ + |B <input type="range" id="dimmer_B" oninput="setPWM()"
onclick="setPWM()" min="0" max="1023" value="| & str$(B) & |"/><br>|
a$ = a$ + |<input type='text' id="txbox" value='---'>|
html a$
'this is the javascript "AJAX" code
fun$ =    |function setPWM() {|
fun$ = fun$ & |r=_$("dimmer_R").value;|
fun$ = fun$ & |g=_$("dimmer_G").value;|
fun$ = fun$ & |b=_$("dimmer_B").value;|
fun$ = fun$ & |var xmlHttp = new XMLHttpRequest();|
fun$ = fun$ & |xmlHttp.open("GET", "msg?r=" + r +"&g=" + g +"&b=" + b, false);|
fun$ = fun$ & |xmlHttp.send(null);|
fun$ = fun$ & |r = xmlHttp.responseText;|
fun$ = fun$ & |_$("txbox").value = r;|
fun$ = fun$ & |return r;}|

' this is where the javascript code is inserted into the html
jscript fun$

'this is where the prog will jump on slider change
onUrlMessage message
wait

message:
print UrlMsgGet$()

PWM.OUT 1, val(UrlMsgGet$("r"))
PWM.OUT 2, val(UrlMsgGet$("g"))
PWM.OUT 3, val(UrlMsgGet$("b"))
UrlMsgReturn UrlMsgGet$()
return

Open the input page in another window and run the program

Using an external RGB led, you’ll be able to directly control its color.

You’ll see how the exchanges can be fast using AJAX exchanges. This program uses javascript embedded into the code. The javascript works with the function XMLHttpRequest.

A good reference for this function is here AJAX - Send a Request To a Server

OnEspNowMsg Event
This event is triggered when a ESP-NOW message is received.
Example:

 espnow.begin ' init the ESP-NOW
 onEspNowMsg message ' set the place where jump in case of message reception
 wait

 message:
 print "Message Received!"
 return

OnEspNowError Event
This event is triggered when a ESP-NOW transmission error occurs.
This happens, in particular, when the receiver device has not received the message.

 espnow.begin ' init the ESP-NOW
 espnow.add_peer "60:01:94:51:D0:7D" ' set the MAC address of the receiver
 onEspNowError status ' set the place where jump in case of TX error
 espnow.write "TX message" ' send the message
 wait

 status:
 print "TX error on "; espnow.error$    ' print the error
 return

OnMQTT Event
This event is generated when a MQTT message is received or an MQTT event happens
Example:

....
 onmqtt mqtt_msg

 wait
 ' receive messages from the server
 mqtt_msg:
 print "TOPIC : "; mqtt.topic$
 print "MESSAGE: "; mqtt.message$
 return

OnPlay Event
This event is generated when a “metadata” is decoded when playing mp3 or streaming a web radio.
