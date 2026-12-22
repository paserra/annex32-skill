<!-- Annex32 manuale 2.99.29, sezione "TELEGRAM (messenger) support" (testo verbatim, immagini omesse) -->

TELEGRAM (messenger) support
Annex implements the direct support for the TELEGRAM messenger

Using these commands/functions it is possible to:

   -   Send full text messages
   -   Send html styled text messages
   -   Get user Ident
   -   Get text messages
   -   Get text messages async
   -   Send Images

For more information please refer to the official telegram API
https://core.telegram.org/bots/api

The commands are :
Set the Telegram Token ID
TELEGRAM.SetToken "token"

Set the operating mode
TELEGRAM.SetMode 0 'set the basic https communications (this is the default)
TELEGRAM.SetMode 1 'set the https communication using a certificate (internal)

Set the max time that the commands will wait for an answer from the telegram server
TELEGRAM.SetWait 10 ‘ set the max time at 10 seconds (the default is 10 seconds)

Receive incoming messages update in json format but in async mode.
It uses the same event ONWGETASYNC used by the command WGETASYNC
TELEGRAM.getUpdatesAsync

The functions are :

A simple method for testing your bot's auth token. Returns basic information about the bot in form of a User object.
ret$ = TELEGRAM.getMe$

Send a text message. If the optional html is 1, the text can be formatted using some html tags
ret$ = TELEGRAM.sendMessage$( chat_id, "message" [, html] )
More informations here https://core.telegram.org/bots/api#html-style

Receive incoming messages update in json format
ret$ = TELEGRAM.getUpdates$

Send an image; the image can be in jpeg, bmp, gif or png format
ret$ = TELEGRAM.sendImage$( chat_id, image_path$)

Example of basic commands

telegram.settoken "1234567890:ABCDEFGHIJKLMNOPQRSTUVWXYZabcdef"
telegram.setwait 10
telegram.setmode 0

wlog telegram.getMe$ 'get the user’s informations
wlog telegram.getUpdates$ 'get the new messages

'Send a message to the chat_id 1234567890
wlog telegram.sendmessage$(1234567890, "Hello, world! " + str$(rnd(1000)))

'Send pictures from the disk to the chat_id 1234567890
wlog telegram.sendimage$(1234567890, "/images/sam.png")
wlog telegram.sendimage$(1234567890, "/images/poisson.bmp")

'Prepare an HTML formatted message
nl$ = chr$(10)
b$ = ||
b$ = b$ + |<b>bold</b>, <strong>bold</strong>| + nl$
b$ = b$ + |<i>italic</i>, <em>italic</em>| + nl$
b$ = b$ + |<u>underline</u>, <ins>underline</ins>| + nl$
b$ = b$ + |<s>strikethrough</s>, <strike>strikethrough</strike>,
<del>strikethrough</del>| + nl$
b$ = b$ + |<b>bold <i>italic bold <s>italic bold strikethrough</s>
<u>underline italic bold</u></i> bold</b>| + nl$
b$ = b$ + |<a href='http://www.example.com/'>inline URL</a>| + nl$
b$ = b$ + |<a href='tg://user?id=123456789'>inline mention of a user</a>| +
nl$
b$ = b$ + |<code>inline fixed-width code</code>| + nl$
b$ = b$ + |<pre>pre-formatted fixed-width code block</pre>| + nl$
b$ = b$ + |<pre><code class='language-python'>pre-formatted fixed-width code
block written in the Python programming language</code></pre>|

'Send the message in HTML format
wlog telegram.sendmessage$(1234567890, b$, 1)

end

Example of echo bot (reply the command received)
telegram.settoken "1234567890:ABCDEFGHIJKLMNOPQRSTUVWXYZabcdef"
telegram.setwait 10
telegram.setmode 0

onwgetasync asynco
'Get the update each 5 seconds
timer0 5000, getmessages
wait

getmessages:
telegram.GetUpdatesAsync
return

'Receive the messages
asynco:
r$ = WGETRESULT$
wlog r$
text$ = json$(r$, "text")
if (text$ <> "not found") then
  c$ = json$(r$, "chat.id")   'get the chat_id
  wlog telegram.sendmessage$(val(c$), "echo : " + text$)
end if
return
