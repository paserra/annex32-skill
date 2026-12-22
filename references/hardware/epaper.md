<!-- Annex32 manuale 2.99.29, sezione "ANNEXEPAPER for LILYGO T5 4.7” E-paper module" (testo verbatim, immagini omesse) -->

ANNEXEPAPER for LILYGO T5 4.7” E-paper module
The AnnexEpaper is a special version of Annex32 specially developed for this module.
It is essentially the same firmware as the Annex32 except that this version fully supports the e-paper display including the optional touchscreen and many drivers have been removed to gain space and
memory.
The main reason is because the e-paper display itself uses practically all the ESP32 pins available leaving very few pins for the I/O.
This module includes an EPD4.7” e-paper display, a 16Mbytes Flash chip and an additional PSRAM for big size pictures.

EPAPER.SETUP rotation ' rotation from 0 to 3
Setup the display with the correct orientation
The orientation cannot be changed without restarting the device (will be fixed)

EPAPER.ON
Turns the display ON

EPAPER.OFF
Turns the display OFF

EPAPER.CLS
Clear the display and the buffer memory

EPAPER.CLEAR
Clear the the buffer memory but not the display itself
Useful to refresh the image on the display

EPAPER.REFRESH mode [,temperature] ' temperature by default it 25°C
Refreshes the image on the display; the mode must be defined

EPAPER.PIXEL x, y, color

EPAPER.LINE x1, y1, x2, y2, color

EPAPER.RECT x, y, w, h, color [,fill]

EPAPER.CIRCLE x, y, r, color [,fill]

EPAPER.TEXT.ALIGN align
Defines the text alignment
1   EPD_DRAW_BACKGROUND

2   EPD_DRAW_ALIGN_LEFT

4    EPD_DRAW_ALIGN_RIGHT

8    EPD_DRAW_ALIGN_CENTER

EPAPER.TEXT.COLOR color
Defines the text color from 0 (black) to 15 (white)

EPAPER.TEXT.FONT font
Set the font to be displayed
0    FiraSans 12

1    Verdana 20

10    Loaded Font 1

11    Loaded Font 2

12    Loaded Font 3

EPAPER.TEXT.DRAW "string", x, y

EPAPER.LOADFONT "/fontfile.fnt" [, fontnum]
Loads a font from file; the fontnum can be 1(default), 2 or 3

EPAPER.BMP "/bmpfile.bmp", x, y [, reverse]
Draws a bmp file on the display; it must be in B/W 8 bits format
If reverse=1 the color will be reversed (negative image)

EPAPER.QRCODE "message", x, y, width [,version]
This command draws a text message on the display as QR CODE that can be read using a mobile phone simply taking a picture of the image shown on the display.
By default the version is 6

EPAPER.SAVE "/bmpfile.bmp", x, y [, reverse]
Save the image shown on the display in a bmp 8 bits format.

If the adapted touchscreen is available, the following functions are available as in the normal ESP32 version
TOUCH.READ, TOUCH.X, TOUCH.Y, TOUCH.Z

Additionally, the command TOUCH.SLEEP sleeps the touch screen controller to reduce power

GRAPHIC GUI for E-PAPER
The AnnexEpaper version includes all the GUI objects as defined in the GRAPHIC GUI for TFT chapter (except for the RAMP object) using the same syntax but with the colors adapted to the
monochromatic display.
The following images show some screenshots taken directly from the display itself (using the command EPAPER.SAVE) with some demo programs.

Example 1
Bluetooth.delete ' free the RAM used by the bluetooth
epaper.setup 0
epaper.cls
print touch.setup
gui.init 50
gui.textline(200, 10, 550, 60, "Touch E-Paper 4.7 Demo", 1)

t1 = gui.textline( 20, 100, 200, 50, "Top Left", 0, 0, 15, 0, ALIGN_TOP_LEFT)
t2 = gui.textline(380, 100, 200, 50, "Top Mid", 0, 0, 15, 0, ALIGN_TOP_MID)
t3 = gui.textline(740, 100, 200, 50, "Top Right", 0, 0, 15, 0,
ALIGN_TOP_RIGHT)

t4 = gui.textline( 20, 180, 200, 50, "Mid Left", 0, 0, 15, 0, ALIGN_MID_LEFT)
t5 = gui.textline(380, 180, 200, 50, "Mid Mid", 0, 0, 15, 0, ALIGN_MID_MID)
t6 = gui.textline(740, 180, 200, 50, "Mid Right", 0, 0, 15, 0,
ALIGN_MID_RIGHT)

t7 = gui.textline( 20, 260, 200, 50, "Bot Left", 0, 0, 15, 0, ALIGN_BOT_LEFT)
t8 = gui.textline(380, 260, 200, 50, "Bot Mid", 0, 0, 15, 0, ALIGN_BOT_MID)
t9 = gui.textline(740, 260, 200, 50, "Bot Right", 0, 0, 15, 0,
ALIGN_BOT_RIGHT)

ta = gui.textline( 20, 340, 300, 60, "Mid Left", 1, 0, 15, 0, ALIGN_MID_LEFT)
tb = gui.textline(330, 340, 300, 60, "Mid Mid", 1, 0, 15, 0, ALIGN_MID_MID)
tc = gui.textline(640, 340, 300, 60, "Mid Right", 1, 0, 15, 0,
ALIGN_MID_RIGHT)

td = gui.textline( 20, 420, 300, 60, "Top Left", 1, 15, 0, 0, ALIGN_TOP_LEFT)
te = gui.textline(330, 420, 300, 60, "Mid Mid", 1, 15, 0, 0, ALIGN_MID_MID)
tf = gui.textline(640, 420, 300, 60, "Top Right", 1, 15, 0, 0,
ALIGN_TOP_RIGHT)

gui.textline(150, 500, 700, 35, "Demo of text alignements")

gui.autorefresh 100, 1
wait

Example 2
Bluetooth.delete ' free the RAM used by the bluetooth

epaper.setup 0
epapercls
print touch.setup
gui.init 50

gui.textline(200, 10, 550, 60, "Touch E-Paper 4.7 Demo", 1)

gui.textline(20, 120, 200, 50, "Squared", 1 )
gui.textline(320, 90, 1, 30, "Option 1", 0, 0, 15, 15)
gui.textline(520, 90, 1, 30, "Option 2", 0, 0, 15, 15)
gui.textline(720, 90, 1, 30, "Option 3", 0, 0, 15, 15)
c1 = gui.checkbox(300, 120, 50, 50, 0, squared)
c2 = gui.checkbox(500, 120, 50, 50, 0, squared)
c3 = gui.checkbox(700, 120, 50, 50, 0, squared)

gui.textline(20, 220, 200, 50, "Crossed", 1 )
gui.textline(320, 220, 1, 30, "Option 4", 0, 0, 15, 15)
gui.textline(520, 220, 1, 30, "Option 5", 0, 0, 15, 15)
gui.textline(720, 220, 1, 30, "Option 6", 0, 0, 15, 15)
c4 = gui.checkbox(300, 250, 50, 50, 0, crossed)
c5 = gui.checkbox(500, 250, 50, 50, 0, crossed)
c6 = gui.checkbox(700, 250, 50, 50, 0, crossed)

gui.textline(20, 350, 200, 50, "Radio", 1 )
gui.textline(320, 350, 1, 30, "Option 7", 0, 0, 15, 15)
gui.textline(520, 350, 1, 30, "Option 8", 0, 0, 15, 15)
gui.textline(720, 350, 1, 30, "Option 9", 0, 0, 15, 15)
c7 = gui.checkbox(300, 380, 50, 50, 1, radio, 1)
c8 = gui.checkbox(500, 380, 50, 50, 0, radio, 1)
c9 = gui.checkbox(700, 380, 50, 50, 0, radio, 1)

gui.textline(150, 500, 700, 35, "Demo of Button Image Groups")

gui.autorefresh 100, 1

wait

Functionalities enabled in the E-PAPER version

FUNCTIONALITY    ENABLED

TFT display    ❌
QRCODE    ✅
ESPNOW    ✅
PID    ❌
ETHERNET    ❌
CONVERT    ✅
MQTT    ✅
OLED    ❌
APDS9960    ✅
BME280    ✅
INFRARED    ✅
PLAY (WAV, MP3, VOICE)    ❌
NEOPIXEL    ✅
VL53L0X    ✅
RFID    ❌
FREQUENCY METER    ❌
IOBUFFER    ✅
WDT    ✅
MPU9250    ✅
MPU6886    ✅
MPU6050    ✅
FUSION ALGO    ✅
BNO055    ✅
PCA9685    ✅
TM1637 AND TM1638    ✅
MAXDISPLAY    ❌
BLUETOOTH    ✅
CCS811    ✅
HDC1080    ✅
TELEGRAM    ✅
