<!-- Annex32 manuale 2.99.29, sezione "HOW the interpreter works with the HTML code and Objects :" (testo verbatim, immagini omesse) -->

HOW the interpreter works with the HTML code and Objects :
When a client connects to the module using its IP address, the module will redirect automatically to the url ‘/output?menu’, which sends an empty html page present on the module.
That page contains a bunch of javascript code permitting to interface the page with the module using javascript.

This page will automatically open a websocket connection with the module; the "squared led" indicates if the connection was successful (green) or not (red).
A mechanism of ping - pong has been implemented into the javascript in order to hold the connection alive all the time. If the connection is lost, the page will try to reconnect automatically without any
manual action.
The button "reconnect" permits to force the reconnection if the automatic reconnection fails.

As soon as the connection is done with the module, the html page is ready to send and receive messages to / from the module.
Initially the page is empty but its content can be easily filled.

To send HTML code to the page, the command HTML is used.
The syntax is : HTML HTML code.
For example the line
HTML "Hello, world <br>This is my first html content<br>"

Will give this result :

Continuing with the HTML command, the content can be improved :
HTML "Textbox: <input type='text'><br>"

Continuing again:
HTML "Button: <button type='button'>Click Here</button>"

All the html code can be combined and sent with just one HTML command; this is much faster:

a$ = "Hello, world <br>This is my first html content<br>"
a$ = a$ + "Textbox: <input type='text'><br>"
a$ = a$ + "Button: <button type='button'>Click Here</button>"
HTML a$

To clear the content of the page, the command is:    CLS

Now we can try another example
CLS
a$ = "Now style me, please<br>"
a$ = a$ + "Button1: <button id='but1' type='button'>ON</button> "
a$ = a$ + "Button2: <button id='but2' type='button'>OFF</button>"
HTML a$

Now we will try to style the buttons using css.
This can be done using command CSS CSSID$()

For example the line
CSS CSSID$("but1", "background-color: red;")
Will give this result :

Combining with the style for the other button:

a$ = a$ + cssid$("but1", "background-color: red;")
a$ = a$ + cssid$("but2", "background-color: green;")
CSS a$

A set of functions is included to simplify the creation of HTML pages as we will see later, so no need to worry if you are not familiar with writing HTML code.

Now we will mention an important ‘event’ that can be used to automatically fill the content of the page each time a client connects to the module : OnHtmlReload.
This ‘event’ defines a place where the program will jump to as soon as a Websocket connection request is accepted.
Let’s clarify with an example :

OnHtmlReload Fill_Page    ‘will jump to Fill_Page when the page is reloaded
gosub Fill_Page 'load the page for the first time
Wait    ‘pause waiting for the event
Fill_Page:   ‘place where the page begins to be created
CLS
a$ = "Now style me, please<br>"
a$ = a$ + "Button1: <button id='but1' type='button'>ON</button> "
a$ = a$ + "Button2: <button id='but2' type='button'>OFF</button>"
HTML a$
a$ = cssid$("but1", "background-color: red;")
a$ = a$ + cssid$("but2", "background-color: green;")
HTML a$
RETURN

The result will be:

Now try to play with the button "Reconnect"; you’ll see that, at each time the page reconnects to the module, the HTML content is built and sent again. This ensures that each time a client connects to the
module it will receive the correct content. At the same time, if other clients are already connected, the content of all the pages will be refreshed simultaneously. This ensures a synchronized content between
all the clients.

HTML Objects
As said previously, in order to simplify the creation of HTML pages there are several functions available which can generate the html code automatically.

Let’s start with the button. A button is an object that is used to trigger an action each time it is pressed on the web page.

The function is BUTTON$.
Let’s explain with an example:

CLS
HTML BUTTON$("Button1", jump1)

Wait    'pause waiting for the event

Jump1:
PRINT "Clicked on Button1"
Return

The result will be:

Try clicking on the button then checking the result in the terminal console; the message "Clicked on Button1" will be shown at each click.

To style the button, we need to modify the syntax of the BUTTON$ command slightly; in fact we need to add another parameter to give the button an ID:

 CLS
 HTML BUTTON$("Button1", jump1, "but1")    ' "but1" is the ID

 Wait    'pause waiting for the event

 Jump1:
 PRINT "Clicked on Button1"
 CSS cssid$("but1", "background-color: red;") 'the same ID is used here
 Return

Clicking on the button now will change its color to red

Now we can now introduce the LED object. The LED object is a circle that can be filled in red or green depending on the content of a variable. The function is LED$
As usual, let’s start with an example:

CLS
led = 1    ‘this is the variable associated with the LED. With 0 the led is
red, with 1 the led is green
HTML LED$(led)

The result will be:

Let’s also add a button :

 CLS
 led = 0
 a$ = BUTTON$("Button1", jump1, "but1")    ' "but1" is the ID
 a$ = a$ + LED$(led)
 HTML a$

 Wait    'pause waiting for the event

 Jump1:
 PRINT "Clicked on Button1"
 led = 1 - led ' invert the variable
 REFRESH ' refresh (update) the variables between the code and the html
 Return

The result will be:

Clicking on the button will toggle the led between red and green colors.

The command REFRESH permits to update (synchronize) the variables in the code with the corresponding objects variables on the web page. It should be run each time a variable is modified.
As a simpler alternative, the command AUTOREFRESH will regularly sync the variables.
The command must be run with the desired refresh timing.
Example
AutoRefresh 500 will refresh the variables each 500 milliseconds.
The interval should not be less than 300 milliseconds (otherwise the module will be too busy).

The example :

CLS
led = 0
a$ = BUTTON$("Button1", jump1, "but1")    ' "but1" is the ID
a$ = a$ + LED$(led)
HTML a$
AutoRefresh 300   'sync each 300 milliseconds
Wait    'pause waiting for the event

Jump1:
PRINT "Clicked on Button1"
led = 1 - led ' invert the variable

Return

The result will be the same as the previous example.

Now it’s time to introduce another object; the TEXTBOX with the corresponding function TEXTBOX$.
The TEXTBOX will display a ‘text box’ on the web page which is linked with a variable. When the variable is modified in the code, the TEXTBOX content will be updated on the web page, and vice-versa.
This lets us introduce another ‘event’, the OnHtmlChange command.
This ‘event’ defines a branch for the program to jump to whenever a variable is modified inside the web page.
As usual, let’s start with an example:

CLS
text$ = "Change me, please"
HTML TEXTBOX$(text$)
OnHtmlChange Jump1 'will jump to Jump1 when a variable changes on the web page
Wait    'pause waiting for the event

Jump1:
Print text$ 'print the content of the variable inside the terminal console
Return

Try now to change the content of the textbox and press "Enter" on the keyboard.
Let’s see the result in the terminal console:

With the concepts already learned you’ll be able to use the other objects using the similar logic.
Refer to the pages below to understand the syntax of each object.
