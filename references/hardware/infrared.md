<!-- Annex32 manuale 2.99.29, sezione "INFRARED INTERFACE" (testo verbatim, immagini omesse) -->

INFRARED INTERFACE
An infrared receiver can be connected to the module permitting to decode messages received from RC remote controllers.
It is also possible to connect an IR led permitting to generate RC codes from the module.

This picture shows a kit containing an IR receiver, an IR LED and a controller available on ebay at around 1€.

The following drawing shows an example of connection using the pins GPIO12 and GPIO13:

Details of wiring for the VS1838B

There are several commands associated with the IR functions :
IR.INIT, IR.GET$, IR.SEND and ONINFRARED.

In order to use the Infrared functions, the first command to use is IR.INIT.
This command defines the pins to be used for the IR receiver and the IR transmitter.
As per the wiring given above, the command must be:
IR.INIT 13, 12

The command ONINFRARED defines the label where the program will jump when a code is received by the Infrared receiver. Then, using the function IR.GET$ it will be possible to retrieve the code of the
message received:
Example

IR.INIT 13, 12
ONINFRARED irReceived
Wait

irReceived:
PRINT IR.GET$
RETURN

The transmission can be done using the command IR.SEND:
The format is IR.SEND format, code$, bits

Example for a NEC code:
IR.SEND 3, "20DF40BF", 32

The following formats are supported for the reception and the transmission :
VALUE    FORMAT
-1    UNKNOWN

0    UNUSED

1    RC5

2    RC6

3    NEC

4    SONY

5    PANASONIC

6    JVC

7    SAMSUNG

This is an example working with the RC controller shown in the picture above.
It shows the status of the button 1 to 8 pressed on the web page and can control 8 leds wired to a PCF8574 using the I2C bus :

oninfrared irReceived
onHtmlReload mypage
l1 = 0: l2 = 0: l3=0: l4=0: l5=0: l6=0: l7=0: l8=0
ir.init 13
i2c.setup 21, 22
l = 0
PCF8574_write l

gosub mypage
wait

irReceived:
print ir.get$, ir.get$(1), ir.get$(2), val("&h" + ir.get$(3)), ir.get$(4),
ir.get$(5)
code_type = val(ir.get$(1))
address = val(ir.get$(2))
cmd = val("&h" + ir.get$(3))
' if NEC CODE
if code_type = 3 then
  ' if RC address is 0
  if address = 0 then
     if cmd = 22 then l = l xor 1
     if cmd = 25 then l = l xor 2
     if cmd = 13 then l = l xor 4
     if cmd = 12 then l = l xor 8
     if cmd = 24 then l = l xor 16
     if cmd = 94 then l = l xor 32
     if cmd = 8 then l = l xor 64
     if cmd = 28 then l = l xor 128
     PCF8574_write l
     setleds l
  end if
end if
return

mypage:
cls

a$ = ""
a$ = a$ + |<h1> TEST OF IR REMOTE CONTROLLER COUPLED<br>|
a$ = a$ + | WITH AN I2C PCF8574 AND 8 LEDS</h1>|
a$ = a$ + led$(l1) + led$(l2) + led$(l3) + led$(l4) + led$(l5) + led$(l6) +
led$(l7) + led$(l8)
html a$
return

sub setleds(x)
  ' set the status for the leds
  l1 = (x and 1)
  l2 = (x and 2)
  l3 = (x and 4)
  l4 = (x and 8)
  l5 = (x and 16)
  l6 = (x and 32)
  l7 = (x and 64)
  l8 = (x and 128)
  refresh
end sub

sub PCF8574_write(x)
  i2c.begin 32 'PCF8574
  i2c.write x
     i2c.end
end sub
