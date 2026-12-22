<!-- Annex32 manuale 2.99.29, sezione "Introduction:" (testo verbatim, immagini omesse) -->

Introduction:
Annex32 WI-Fi RDS (Rapid Development Suite) is a version of the "BASIC" language developed to run on low cost ESP-32 WIFI devices. Annex32 is specifically for the ESP32 range of devices, whose
implemented features can vary greatly.

To offer some standardisation, Annex32 caters in particular to M5stack devices, which include a micro-SD card slot, TFT display, speaker, 3 user buttons plus a reset button, and a lipo battery, all self-
contained in a plastic case offering expansion pin access and designed to accept ‘stackable’ expansion modules.

All drivers needed for the M5stack features are already included in the Annex32 firmware, and pre-configured for the M5stack so that features such as TFT display and SDcard work by default.
Similar functionality could be built using alternative TFT display and SD card reader etc, if preferred.
Please refer to the original M5Stack schematics for more details.

However, M5stack and its hardware features merely offer a convenient standardised feature set, they are not mandatory - Annex32 works with any ESP32 devices, with or without hardware expansion
modules.
Obviously appropriate hardware is needed for any required features - eg: an OLED display could be used, but scripts written for TFT displays will need modifying for the different display.

Annex32 can use the internal flash disk space, or an external SD card.
The internal and the external (SDcard) space are mutually exclusive and cannot be accessed at the same time.
By default Annex32 will use the SD, if available, otherwise it will use the internal flash disk space (FATFS).
Both use the same type file system (FAT32), enabling the use of long file names and directories.
Depending on the module flash memory size (4, 8 or 16MB), the internal disk space can be from ~1MB to 13MB.
Using the ESP32 partition scheme it is possible to freely define this space, but modifying it will wipe out all existing files already stored.

Annex32 Wi-Fi RDS takes from the original concept of Annex WI-FI RDS for ESP8266 from which it shares essentially the IDE interface and the same command syntax as much as possible.
It should be straightforward switching to Annex32 if coming from Annex, and the same programs should run without (or with minimum) modifications (eg: pin numbers).
Annex32 Wi-Fi RDS benefits from the powerful H/W architecture of the ESP32 using both cores and the RAM memory available. In addition, for modules equipped with PSRAM memory extension, Annex32
can make available to the users this additional RAM space (up to 4MBytes).

Functionalities:
   - Includes an internal IDE so can be programmed directly using your web browser (even from your phone/tablet) without any additional utility.
   - Syntax highlighting with context-sensitive Help
   - A programmable web server which includes a file server
   - Supports OTA (over the air) update.
   - Support async events (interrupts, timers, web access, UDP, ….)
   - Breakpoints, immediate execution of commands, display of variables, single step.
   - A basic interpreter with floating point variables (double precision) and string variables, multi-dimensional arrays (float and string), user defined subroutines.
   - Access to any available I/O pin for input/output, PWM and Servo.
   - Errors Handling .
   - Support TCP (HTTP) GET and POST for communications
   - Support for UDP for communications.
   - Support for sending Emails using SMTP SSL servers
   - Support for AJAX communications (GET, POST, PUT) Synchronous and Asynchronous
   - Support for ESP-NOW communications
   - Support for MQTT communications
   - Support for MODBUS communications
   - Support for FTP communications
   - Support for Bluetooth Low Energy (BLE) communications
   - Support for Telegram communications
   - Support for RJ45 wired ethernet using W5500 module
   - Accompanying utility suite includes Flasher, File Manager, HTML Converter, Backup/Restore to bin or zip, integrated Serial Port Monitor, OTA (over the air) update server and UDP Console.
   - IMU / AHRS Fusion algorithms 6 DOF and 9 DOF (Madgwick and Mahony)
   - Play MP3 or WAV sound files or streaming using a speaker or an external I2S DAC
   - Text to Speech using a speaker or an external I2S DAC
   - Support for regular expressions (regex)

   The following devices are supported directly with dedicated commands / functions :
   - DHT11, DHT21 or DHT22 Temperature / Humidity Sensors
   - DS18B20 Temperature sensor
   - LCD HD44780 with I2C interface module (1, 2 or 4 lines with 16 or 20 chars per line)
   - LCD Display based on chipset ST7920 with 128x64 pixels monochrome
   - OLED Display based on chipset SSD1306 or SH1106 with 128x64 pixels monochrome
   - TFT Display at 16 bits colors based on the following chipset:
           - ILI9341 with 320x240 pixels
           - ILI9163 with several resolutions
           - ST7735 with several resolutions
           - ST7796 with 480x320 pixels
           - ILI9481 with 480x320 pixels
           - ILI9486 with 480x320 pixels
           - ILI9488 with 480x320 pixels
           - ILI7789 with several resolutions
           - SSD1351 with 128x128 pixels
           - GC9A01 with 240x240 pixels
   - TM1637 4 and 6 digits 7-segments display
   - TM1638 8 digits 7-segments display including 8 leds and 8 buttons
   - MAX7219 8 digits 7-segments display
   - MAX7219 8x8 dot matrix display modules
   - Neopixel WS2812 led strips
   - Neopixel WS2812 8x8 dot matrix display
   - PCA9685 PWM/SERVO module
   - Infrared interface with many RC protocols (transmission and reception)
   - RTC module (DS1307 or DS3231)
   - HC-SR04 ultrasonic sensor for distance measurement
   - BNO055 Absolute Orientation Sensor
   - MPU9250 / MPU6500 IMU units
   - MPU6886 IMU unit
   - BME280 Combined humidity and pressure sensor
   - BME680 Combined gas, pressure, temperature & humidity sensor / Air Quality Sensor
   - HDC1080 High Accuracy Digital Humidity Sensor with Temperature Sensor
   - CCS811 Air Quality Sensor
   - APDS9960 Digital Proximity, Ambient Light, RGB and Gesture Sensor
   - W5500 RJ45 wired Ethernet interface
   - VL53L0X TOF (Time Of Flight) Distance Sensor
   - RFID MFRC522 cards reader
   - HX711 - Weight Measurement Module
   - SI5351 Clock Generator Module
   - Any compatible I2S DAC
   - Lora SX127x modules
   - STEP Motors
   - VGA output for ESP32–S3
   - RGB TFT output for ESP32-S3

   Many ESP32 modules / units are supported and can be configured using the “CONFIG” menu:
   - Almost all the ESP32 modules including ESP32 devkit, ESP32 wemos mini, ESP32 lolin lite, ...
   - M5Stack
   - M5 Atom
   - M5 Atom matrix
   - M5 Atom Echo
   - ESP32-CAM
   - M5CAMERA
   - ODROID GO
   - M5Tough
   - WIFI LORA 32
   - ESP32-2432S028 (module with a 240x320 2.8” TFT with resistive touchscreen)
   - ESP32-3248S035R (module with 320x480 3.5” TFT with resistive touchscreen)
   - ESP32-3248S035C (module with 320x480 3.5” TFT with capacitive touchscreen)

In addition to the ESP32, Annex now extends its support to other family members, including the ESP32-C3, ESP32-S2, and ESP32-S3. This support encompasses both direct USB connection and variants
    with USB to serial chip. For all of these modules, Annex offers compatibility across different versions, considering the specific type of flash memory installed, including DIO, QIO, and OPI, as well as the
    presence of PSRAM, with* options for QIO and OPI configurations. As a result of this diverse range of variants, Annex provides distinct firmware releases tailored to each particular configuration. This
    ensures optimal performance and seamless integration across the ESP32 series.

The following modules equipped with ESP32-S3 are also supported and can be configured using the “CONFIG” menu:
   - ESP32-4848S040 (module with a 480x480 4” RGB TFT with capacitive touchscreen)
   - ESP32-8048S070C (module with a 800x480 7” RGB TFT with capacitive touchscreen)
   - ESP32-8048S043C (module with a 800x480 4.3” RGB TFT with capacitive touchscreen)
   - Waveshare ESP32-S3-TOUCH-LCD-4.3 (module with a 800x480 4.3” RGB TFT with capacitive touchscreen)
   - Waveshare ESP32-S3-TOUCH-LCD-7 (module with a 800x480 7” RGB TFT with capacitive touchscreen)
   - ESP32-S3-GEEK (USB plug-in module with a 1.41 “ 240 x 135 IPS LCD screen & 16Mb PSRAM)

Interpreter:
The basic interpreter works by reading a script file saved to the esp local disk filing system.
This is the default mode if no external SDcard(s) are connected to the ESP32. In addition, Annex32 can use an external SD card as file system permitting up to 16Gbytes or 32Gbytes of disk space.

During the startup, if an external SDcard is detected it will be automatically connected and used as the default file system, in which case the internal filing system will not be used.

Because the ESP32 contains a good quantity of RAM, the user script is copied from the disk into a dedicated area in the RAM memory where it is executed, together with the list of the program lines, the
branch labels and the list of the user defined subroutines.

This uses more RAM compared to other approaches, but allows faster program execution.
Another performance consideration is that the ESP32 must be capable of executing several activities in the background (web server, file server, etc..) so needs sufficient free memory for running such tasks,
and those parallel tasks will obviously have an impact on script performance.

So performance-wise, the interpreter is not particularly fast, but it should be fast enough for most tasks you may require. In particular it is around 2 times faster than Annex for ESP8266, considering that
many tasks can run in parallel without any appreciable performance impact (such as playing music in the background).

Basic program lines :
A typical script line should comply with the following syntax :
[label:] command [argument1 [,argument2 …..]]

Script lines may contain several commands on the same line if separated by the colon character ":".
[label:] command1 [argument1 [,argument2 …..]]: command2 [argument1 [,argument2 …..]]
It must be noted that use of several commands on the same line is not recommended and will cause program errors if the line contains GOSUB or user defined subroutine calls.

All program jumps (eg: GOTO, GOSUB) are referenced by their branch label names - line numbers are not referenced in scripts, they are merely available in the editor as a programming convenience if
wished, and for error references.

NOTE : The gosub and the call to user defined subroutines must be used alone on the script line.

Branch labels
Branch labels should not be named the same as a command name, and must follow the same format as variables (see below).
A branch label definition must begin the line, and a colon (":") must terminate the label definition.
Any references to the defined label (GOTOs and GOSUBs etc) do not use a colon.
Example :

 b = 10
 a = 20 : c = 30
 GOSUB LABEL1
 END
 LABEL1:
 print "Label1"
 RETURN
