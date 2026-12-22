<!-- Annex32 manuale 2.99.29, sezione "ANNEXCAM" (testo verbatim, immagini omesse) -->

ANNEXCAM
The AnnexCam is a special version of Annex32 specially developed for camera support.
It is essentially the same firmware as the Annex32 except that many drivers have been removed to gain space and memory.
The main reason is because the camera itself uses practically all the ESP32 pins available leaving very few pins for the I/O.
The ESP32-CAM module and the M5Camera model B are supported.
These modules include an OV2640 camera and an additional PSRAM for big size pictures.

The actual implementation allows you to use this module to take snapshots or use it as a web camera while running basic scripts in parallel.

For the ESP32-CAM, AnnexCam follows the pinout of the SDCARD that is wired differently compared to the M5stack..

AnnexCAM supports the SDCARD for the ESP32-CAM using the SPI mode wiring.
This permits to free 2 pins, the GPIO4 and the GPIO12 that can be used as general I/O.
As the pin GPIO4 is already connected to the “Flash” led, the unique I/O pin available is the GPIO12.
In addition, the GPIO1 and GPIO3 (serial TX and RX) can also be used as general I/O pins.

The M5CAMERA do not supports the SDCARD and exposes only 2 pins (GPIO4 and GPIO13) via the GROVE connector. Only the model B is actually supported.

Functionalities enabled in the ANNEXCAM version

FUNCTIONALITY    ENABLED

TFT display    ❌
QRCODE    ❌
ESPNOW    ✅
PID    ❌
ETHERNET    ❌
CONVERT    ✅
MQTT    ✅

OLED    ❌
APDS9960    ❌
BME280    ✅
INFRARED    ❌
PLAY (WAV, MP3, VOICE)    ❌
NEOPIXEL    ❌
VL53L0X    ❌
RFID    ❌
FREQUENCY METER    ❌
IOBUFFER    ✅
WDT    ✅
MPU9250    ❌
MPU6886    ❌
MPU6050    ❌
FUSION ALGO    ❌
BNO055    ❌
PCA9685    ❌
TM1637 AND TM1638    ❌
MAXDISPLAY    ❌
BLUETOOTH    ❌
CCS811    ✅
HDC1080    ✅
TELEGRAM    ✅

Camera Functions / commands
The AnnexCam version introduce the following functions:

Ret = CAMERA.SETUP(framesize)
Initialise and set the initial resolution of the camera.
The parameter can be a number from 0 to 10 as described in the table below.
Returns 0 in case of error otherwise 1
Example :
Print CAMERA.SETUP(7) ' init the camera at 800 x 600
Note:
This command is not required anymore as the camera initialises automatically at the reboot.

Ret = CAMERA.PICTURE(filename$)
Get a picture from the camera and save it locally using the filename provided.
It works on both SDcard and internal FFAT space within the limits of the free space available.
Returns 0 in case of error otherwise 1
Example :
Print CAMERA.PICTURE("/image.jpg") ' save the picture in the file image.jpg

Ret = CAMERA.STOP()
Stops the camera driver
Returns 0 in case of error otherwise 1

Ret = CAMERA.GETVALUE(param$)
Returns the value of the parameter as defined in the table below:
Example :
Print CAMERA.GETVALUE("hmirror") ' get the hmirror parameter

Ret = CAMERA.PARAMS(param$, value)
Set the parameter as defined in the table below :
Returns 1 in case of error otherwise 0
Example :
Print CAMERA.PARAMS("vflip", 1) ' set the vflip parameter to 1

The parameter param$ can be :

  PARAMETER    DESCRIPTION

framesize    Resolution of the image as per table below

0    96 x 96

1    160 x 120

2    176 x 144

3    192 x 128

4    240 x 176

5    240 x 240

6    320 x 240

7    400 x 296

8    480 x 320

9    640 x 480

10    800 x 600

11    1024 x 768

12    1280 x 720

13    1280 x 1024

14    1600 x 1200

quality    Quality of the image from 10 to 63 (0 = max quality) (default 10)

brightness    Brightness of the image from -2 to 2 (default 0)

contrast    Contrast of the image from -2 to 2 (default 0)

saturation    Saturation (color) of the image from -2 to 2 (default 0)

vflip    Flip vertically the image is 1 (default 0)

hmirror    Mirror horizontally the image if 1 (default 0)

flash    Turns on/off the bright white led connected on the module (default 0)

detection    Enables the face detection algo (0=disable, 1=enable)

recognition    Enables the face recognition algo (0=disable, 1=enable)

enroll    Enroll the face detected by the camera and store it in the RAM (0=disable, 1=enable)

savefaces    Save the faces enrolled from the RAM to the disk (FFAT or SDCARD) (must be 1 to
save)

readfaces    Read the faces enrolled from the disk (FFAT or SDCARD) to the RAM (must be 1 to
read)

special_effect //0 - 6

colorbar    1= enabled / 0= disabled

wb_mode    //0 - 4

awb    TBD

awb_gain    TBD

aec    TBD

aec2    TBD

ae_level    //-2 - 2

aec_value    //0 - 1200

agc    TBD

agc_gain    //0 - 30

gaincancelling //0 - 6

bpc    TBD

wpc    TBD

raw_gma    TBD

lenc    TBD

dcw    TBD

Using AnnexCam in output page

Using the url http://module_ip/picture will show directly the image in the browser.
Refreshing the web page (using F5, for example) will refresh the image.

To use the camera in the output page, the following html line is required :
HTML |<img id='camera'>|

Alternatively, the following line can be used to have an image that resize automatically
HTML |<img id='camera' src="picture" style=width:100%;height:auto;">|

Then a javascript command is required to start the video
JSCALL |set_pictimer(30);|    ' try to refresh each 30 msec

Example:

 ' set the resolution at 640 x 480
 if camera.setup(7) = 0 then "Camera Error" : end

 cls
 html |<img id='camera' src="picture" style=width:100%;height:auto;">|
 jscall |set_pictimer(30);|

A slightly more complete example :
 rate = 30 ' rate between each picture sample (msec)

 pause 100
 ' set the max resolution in terms of memory
 if camera.setup(10) = 0 then end

 print camera.params("vflip", 1)
 print camera.params("hmirror", 1)

 'set at 800x600
 print camera.params("framesize", 7)

 pause 100

 onHtmlReload setpage
 gosub setpage
 wait

 setpage:
 cls
 a$ = ""
 a$ = a$ + |<h2>AnnexCAM Demo mini</h2> |
 a$ = a$ + |<img id='camera' src="picture" style=width:100%;height:auto;">|
 html a$

 jscall "set_pictimer(" + str$(rate) + ");"
 return

To save a picture on the disk :
 ' set the resolution at 800 x 600
 if camera.setup(7) = 0 then "Camera Error" : end

 Print CAMERA.PICTURE("/image.jpg")

The image can then be downloaded / seen using the file manager page.

New feature
Starting from version 1.9, it is also possible to stream the video of the camera in MJPEG format.
In this case the url is: http://module_ip/stream.

In this case the following line can be used to have an image that resize automatically
HTML |<img src="stream" style=width:100%;height:auto;">|

Control of the camera using URL
The camera parameters can be modified using the following URL:
http://module_ip/cam_setpar?param=value

Where param can be any parameter from the table below

Example:
http://192.168.1.66/cam_setpar?brightness=2
The value returned can be -1 if the parameter is unknown, 1 in case of error or 0 if all was OK

The parameters can be read using the following url:
http://module_ip/cam_status
The value returned will be a string like this
framesize=4 quality=10 brightness=0 contrast=0 saturation=0 vflip=1 hmirror=1 colorbar=0 special_effect=0 flash=0
Where all the parameters are separated by the newline character

    PARAMETER    DESCRIPTION

framesize    Resolution of the image as per table below

0    96 x 96

1    160 x 120

2    176 x 144

3    240 x 176

4    240 x 240

5    320 x 240

6    400 x 296

7    480 x 320

8    640 x 480

9    800 x 600

10    1024 x 768

11    1280 x 720

12    1280 x 1024

13    1600 x 1200

quality    Quality of the image from 10 to 63 (10 = max quality)

brightness    Brightness of the image from -2 to 2 (default 0)

contrast    Contrast of the image from -2 to 2 (default 0)

saturation    Saturation (color) of the image from -2 to 2 (default 0)

vflip    Flip vertically the image is 1 (default 0)

hmirror    Mirror horizontally the image if 1 (default 0)

flash    Turns on/off the bright white led connected on the module

special_effect    TBD

colorbar    TBD

Face Recognition
AnnexCAM includes the support for face recognition.
This is basically based on 2 parts :
   1) Face detection
   2) Face recognition

The face detection enables the detection of faces whilst the face recognition compares the face detected against a list of previously stored faces.
This is very CPU time and resources consuming so it works only with resolutions of 320x240 and below.

The detection / recognition can be controlled using the following URL:
http://module_ip/cam_setpar?param=value

PARAMETER    DESCRIPTION

detection    Enables the face detection algo (0=disable, 1=enable)

recognition    Enables the face recognition algo (0=disable, 1=enable)

enroll    Enroll the face detected by the camera and store it in the RAM (0=disable, 1=enable)

savafaces    Save the faces enrolled from the RAM to the disk (FFAT or SDCARD) (must be 1 to save)

readfaces    Read the faces enrolled from the disk (FFAT or SDCARD) to the RAM (must be 1 to read)

The faces enrolled are stored in the file named “/face.fh”.
This file can then be backuped and transferred to another module.

If the face detection is enabled, as soon as the camera detect a face, AnnexCAM will include a special parameters in the header of the image transferred :
Detected:x1, y1, x2, y2
Where (x1, y1) and (x2, y2) are the coordinates (in pixels) that describe the corners of the box surrounding the face detected

If the face recognition is enabled, as soon as the camera recognise a face, AnnexCAM will include a special parameters in the header of the image transferred :
Recognition:Match ID:xx
Where xx is a number that identify the subject identified
Or
Recognition:No Match
If the face has not been recognised

This information can be extracted from the browser side using javascript.

Image / video reception from Annex
Annex includes the feature to receive the image from another module with AnnexCAM and show them on the TFT display.
This can be done using the function
Ret$ = TFT.CAMERA$(url$ [,x ,y] [,scale])
where
url$ is the address of the camera
x and y represent the position where the image will be shown on the display
scale is a number that enable to scale down the image, useful to display an image with higher resolution than the display

‘scale’(optional) enable to scale the image (see next table)

scale    Scaling effect
0    1:1
1    1:2
2    1:4
3    1:8

For example, to receive a simple stream of images ( a video) from the camera with IP 192.168.1.13:
while 1
   a$ = tft.camera$("http://192.168.1.13/picture")
wend

This function returns a string value that represents the header of the answer coming from the camera.
The header contains very interesting information such as the detection or the recognition of a face.

This is a typical content
HTTP/1.1 200 OK
Content-Length: 7229
Content-Type: image/jpeg
Access-Control-Allow-Origin: *
Access-Control-Allow-Headers: Content-Type,Authorization
Access-Control-Expose-Headers: Detected, Recognition, Resolution
Resolution: 320x240
Detected: 57.469482,0.000000,190.526123,186.304199
Recognition: No Match
Connection: close
Accept-Ranges: none

The highlighted part contains the coordinates of the detected face and eventually if the face has been detected compared to a list of stored profiles

This more complete example shows how to manage the value returned by TFT.CAMERA$.
It also shows how include the login and password for camera with restricted access
timer0 1000, count
tft.init 1
tft.fill tft.color(red)
tft.brightness 255
a$= ""
c = 0 : z = 0
while 1
  'Read from the camera using the given login:password
  a$ = tft.camera$("http://mylogin:mypassword@192.168.1.13/picture")
  'Check inside the answer is a face has been detected / recognised
  p = instr(a$, "Detected:")
  if p <> 0 then

     d$ = mid$(a$, p + 9)
     x1 = val(word$(d$, 1, ",")) : y1 = val(word$(d$, 2, ","))
     x2 = val(word$(d$, 3, ",")) : y2 = val(word$(d$, 4, ","))
     r = instr(a$, "Recognition:")
    if r = 0 then
       tft.rect x1, y1, x2-x1, y2-y1, 65504 '(yellow)
    else
       if instr(d$, "No Match") <> 0 then
         tft.rect x1, y1, x2-x1, y2-y1, 63488 '(red)
       else
         tft.rect x1, y1, x2-x1, y2-y1, 2016 '(green)
       end if
    end if
  end if
wend
end

count:
print "frames / sec ", z-c, ramfree
c = z
return
