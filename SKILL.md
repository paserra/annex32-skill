\---

name: annex32-basic
description: Write, fix, explain and review programs in Annex32 BASIC (Annex32 WI-FI RDS by ciccioCB, manual 2.99.29) for ESP32, ESP32-S2/S3/C3 and M5Stack. Always use when Annex, Annex32, Annex RDS, .bas scripts for ESP32, or commands such as PIN.MODE, WIFI.CONNECT, ONHTMLCHANGE, BUTTON$, TFT., LVGL., NEO., NEOSCROLL., MQTT., ESPNOW., IOBUFF. appear. Also use to choose supported hardware, sensors or displays and to translate Arduino/MicroPython code into Annex.
---

# Annex32 BASIC (manual 2.99.29)

## Core rule: never guess

1. Before writing any line of code, in Windows operating System, look the command up: `findstr /s /n /i "NAME.COMMAND" references\*.md` (see `references/INDEX.md`), open the file and read the **whole** block (Description, Arguments, Return, examples). In other OSes You can use: `grep -n "NAME.COMMAND" references\*`
2. Use only syntax that appears in `references/`. If a command is not there, say so: do not infer it from Arduino, MicroPython, Visual Basic or Annex for ESP8266.
3. If parameters or allowed values are not in the text, do not invent them: ask the user or state the assumption.
4. If the manual is inconsistent (`references/notes-inconsistencies.md`), flag it with a comment in the code.
5. Firmware varies by module (ESP32, S2, S3, C3, ANNEXCAM, E-PAPER, M5Stack): when a function is restricted (e.g. "ESP32-S3 only") respect the constraint and warn the user.

## Writing rules

* Line: `\[label:] command \[arg1 \[,arg2 ...]]`. Several commands separated by `:` are discouraged.
* `GOSUB` and user SUB calls: alone on the line.
* Jumps only to labels (never line numbers). Labels end with `:` at definition, no `:` in references. A label cannot be named like a command.
* String variables end with `$`; names are not case-sensitive, file and folder names are.
* Events and timers: register the handler (`ONxxx`, `TIMER0`), then `WAIT`; the handler ends with `RETURN`.
* Constants: `\&h` hexadecimal, `\&b` binary, `\&o` octal. Comment: `'` or `REM`.
* String functions return values and belong in expressions; commands do not.

## Which file to open

|Need|File in `references/`|
|-|-|
|Overview, interpreter, labels|language/01-introduction-interpreter.md|
|Variables, constants, arrays, scope|language/02-variables-arrays-scope.md|
|Operators, IF, loops, SELECT, DATA, SUB|language/03-operators-keywords-control-flow.md|
|Error handling|language/04-error-handling.md|
|PEEK/POKE, CONVERT., BAS., OPTION.|language/05-peek-poke-conversions-constants-options.md|
|Web page, HTML, BUTTON$/LED$/... objects|system/01-web-html-objects.md|
|Timers, events, AJAX (ONURLMESSAGE)|system/02-timers-events.md|
|WiFi, autorun, sleep, date/time|system/03-wifi-autorun-sleep-time.md|
|Files, SD, file download|system/04-file-system.md|
|IOBUFF (binary buffers, CRC, base64)|system/05-io-buffers.md|
|Email|libraries/email.md|
|HTTP (WGET/WPOST), FTP, W5500 Ethernet|libraries/ethernet-ftp-http-wget.md|
|MQTT client and broker|libraries/mqtt.md|
|ESP-NOW|libraries/espnow.md|
|Bluetooth LE|libraries/ble.md|
|Telegram, LoRa, Modbus|libraries/telegram.md, lora.md, modbus.md|
|Regex|libraries/regex.md|
|PID|libraries/pid.md|
|Audio: player, speech, mixer, tones|libraries/audio-player-speech-synthesis.md, audio-mixer-tones.md|
|TFT (controllers, touch, fonts, QR)|libraries/tft-controllers-touch-fonts-qr.md|
|TFT graphics (LovyanGFX, sprites)|libraries/lovyangfx-tft.md|
|Legacy TFT GUI|libraries/legacy-gui-tft.md|
|LVGL|libraries/lvgl-1-...md (widgets), lvgl-2-...md (properties/styles), lvgl-3-...md (enum tables)|
|GPIO, pull, interrupts, ADC, touch|hardware/01-gpio-pin-interrupt-adc.md|
|PWM and servo|hardware/02-pwm-servo.md|
|I2S, speaker, SPDIF|hardware/03-i2s-speaker-spdif.md|
|I2C (PCF8574, ADS1115, MCP23017)|hardware/04-i2c.md|
|SPI (74HC595, MCP23S17)|hardware/05-spi.md|
|CAN|hardware/06-can.md|
|RMT|hardware/07-rmt.md|
|Counters, rotary encoder|hardware/08-counters-encoder.md|
|LCD, OLED, ST7920|hardware/display-lcd-oled-st7920.md|
|TM1637, TM1638, MAX7219|hardware/display-tm1637-tm1638-max7219.md|
|NeoPixel, NeoScroll, HUB75|hardware/neopixel-strips.md, neoscroll-ws2812-matrix.md, hub75-dmamatrix.md|
|RTC, PCA9685, SD, VS1053|hardware/rtc-pca9685.md, sd-card.md, vs1053.md|
|Infrared, VGA, USB HID|hardware/infrared.md, vga-usb-hid.md|
|Environmental sensors (DHT, DS18B20, BME, CCS811, APDS9960...)|hardware/environmental-sensors.md|
|RFID, fingerprint|hardware/rfid-fingerprint.md|
|VL53L0X, HX711, SI5351, stepper|hardware/vl53l0x-hx711-si5351-stepper.md|
|IMU (MPU, fusion)|hardware/imu-mpu-fusion.md|
|SI4732 radio, M5Tough, camera, e-paper|hardware/si4732-radio.md, m5tough.md, annexcam.md, epaper.md|
|Quick summary of functions/commands/keywords|reference/numeric-functions.md, string-functions.md, commands.md, basic-keywords.md|

## Recommended workflow

1. Identify the hardware and module (classic ESP32, S3...). If unknown, ask.
2. Find the commands with grep, read the blocks.
3. Write the program with this structure: setup → event registration → `WAIT` → handlers ending in `RETURN`.
4. Review the code line by line against the syntax you read; list assumptions and doubts.

