<!-- Annex32 manuale 2.99.29, sezione "ULTRASONIC DISTANCE SENSOR HC-SR04" (testo verbatim, immagini omesse) -->

ULTRASONIC DISTANCE SENSOR HC-SR04
An Ultrasonic distance sensor HC-SR04 can be connected to the module.
This sensor permits to measure the distance from a target positioned in front in a range going from a minimum of 3 cm to a maximum of 3 meters.

For the connection, it requires 2 pins plus the power supply. (5 Volts).

The only function is DISTANCE(pin_trig, pin_echo) which returns the distance from the target in cm.

Example:

' Measure the distance from the target 2 times / second
print "DISTANCE MEASUREMENT"
for i = 0 to 1000
  print str$(DISTANCE(15,12), "%4f") + "cm"
  pause 500
next i
end

DHT xx Temperature / Humidity Sensors
A Temperature / Humidity sensor of the DHTxx family can be connected.
The picture below shows the ones that are currently supported.

These sensors requires a single wire connection like shown below:

To use them is very simple.
First initialise the sensor with the command DHT.SETUP pin, model
The pin can be any available pin of the device, and model can be 11, 21 or 22 (for DHT11, DHT21 or DHT22).
Assuming that we are using the DHT22 on the pin GPIO2, the command must be :

DHT.SETUP 2, 22

Then 3 functions are available :
DHT.TEMP
DHT.HUM
DHT.HEATINDEX

The first returns the value of the temperature in °C
The 2nd returns the value of the Humidity in %
The 3rd returns the value of the heat index in °C
.
Example

DHT.SETUP 2 ,22
Print "The Temperature is "; DHT.TEMP ; "°C"
Print "The Humidity is "; DHT.HUM ; "%"
Print "The Heat Index is "; DHT.HEATINDEX ; "°C"

DS18B20 Temperature Sensors
One or several DS18B20 Temperature sensors can be connected.
The picture below shows the ones that are currently supported.

These Dallas 1-wire sensors use a single wire connection as shown below, allowing multiple sensors to be connected in parallel on the same 1-wire bus from a single gpio pin.

There is just one function available :

TEMPR$(pin_number, [ID], [resolution])

This function will return the temperature or the ID of the device depending on the parameter ‘ID’ specified.
In the schematic above, to read the 3 temperatures, the example code is :
Print "The Temperature 1 is ";TEMPR$(2, 1) ; "°C"
Print "The Temperature 2 is ";TEMPR$(2, 2) ; "°C"
Print "The Temperature 3 is ";TEMPR$(2, 3) ; "°C"

The ‘pin number’ is any available pin of the device; it can change between calls permitting to use several pins at the same time.
The ID can be a number, a String, or not specified:
- If is a number (say 'n'), the result will be the temperature (in °C) of the nth device connected on that pin
- If is a string, it must contains the Hex address of the device requested; this address can be recovered using the command without this argument
- If not specified, the result will be the address list of the devices connected on the pin (blocks of 8 bytes separated by ',')

Example using 2 DS18B20 connected on the pin 12 :
Print TEMPR$(12, 1) ' will print 20.5
Print TEMPR$(12, 2) ' will print 22.3
Print TEMPR$(12) ' will print 28ff5bdb701604f0,28ff5bdb7016045
Print TEMPR$("28ff5bdb701604f0") ' will print 20.5

Additionally, the parameter ‘resolution’ can be provided (from 9 to 12 bits).
The resolution determine the minimal increment of temperature and also the conversion time (see table below)
BITS    Resolution °C    Conversion Time (msec)

   9    0.5    94

  10    0.25    188

  11    0.125    375

  12    0.0625    750
If the resolution is not specified, it defaults to 12 as before.
The sensors can also be read in async mode:

Giving 0 as ID, starts the conversion on all the DS18B20 sensors connected without waiting for the answer

For example
ret$ = TEMPR$(2, 0) ' starts an async read on the pin 2

The result will be the string "START"

Then, it will be possible to read the devices as below

ret1$ = TEMPR$(2, 1) 'read the 1st sensor on the pin 2
ret2$ = TEMPR$(2, 2) 'read the 2nd sensor on the pin 2

In this case, if the value is not yet available (during the conversion time) the result will be "WAIT' that will be replaced by the good value at the end of the conversion.

To restart another conversion, the same command must be executed
ret$ = TEMPR$(2, 0) ' starts an async read on the pin 2

BNO055 Absolute Orientation Sensor
A BNO055 Absolute Orientation Sensor can be connected to the module using I2C interface.
This sensor contains 3 accelerometers, 3 gyros and 3 magnetometers BUT also contains an integrated 32 bits controller running Bosch Sensortec sensor fusion software.
This permits unloading the module from all the calculations related to the implementation of a Fusion algorithm.

This component is quite expensive ( ~10 €) compared to the classic MPU6050, MPU9250, ... but the quality of the internal fusion algo permits to use it without any effort.
Before connecting it, the links S0 and S1 must be soldered with the ‘-’ position as shown in the picture, to enable I2C.

The connection is very simple, just 2 pins for the I2C bus and the power supply are required.
The module is already provided with on-board pull-up resistors, so external pull-up resistors are not required.

Available instructions are :
BNO055.SETUP(address)
BNO055.HEADING
BNO055.PITCH
BNO055.ROLL
BNO055.VECTOR ( param )
BNO055.CALIB [(param)]

The use of the BNO055 module is very simple.
First the I2C must be initialised with the command I2C.SETUP.
Then the module must be initialised with the function BNO055.SETUP(address).
‘address’ must be &h28 if the pin ‘I2C’ is connected to GND or &h29 if connected to VCC.
This function returns 1 if the module has been initialised properly otherwise it returns 0.
After the initialisation, the euler angles can be simply read using the corresponding functions BNO055.HEADING, BNO055.PITCH and BNO055.ROLL
Another useful function is BNO055.CALIB [(param)] which returns the calibration status of the BNO055 internal sensors.
If used without any parameters it returns 1 when all the internal sensors are calibrated, otherwise it returns 0.
The BNO055 is put in auto calibration mode so it will calibrate by itself in the background.
Refer to the following link for more information : BNO055 Calibration

Example
I2C.SETUP 21, 22 ' set I2C port on pins 21 and 22
if bno055.setup(&h28) = 0 then
  print "BNO module not found"
  end
end if

for z = 1 to 1000
  print "Pitch:", bno055.pitch
  print "Roll:", bno055.roll
  print "Heading:", bno055.heading
  print "Calibrated:", bno055.calib
  pause 100
next z

end

BME280 Combined humidity and pressure sensor
A BME280 Sensor can be connected to the module using the I2C interface.
The BME280 combines individual high linearity, high accuracy sensors for pressure, humidity and temperature.
The cheaper BMP280 could be used instead, but it doesn’t contain a humidity sensor.

The connection is very simple, just 2 pins for the I2C bus and the power supply are required.
The module is already provided with on-board pull-up resistors, so external pull-up resistors are not required.

Available instructions are :
BME280.SETUP(address)
BME280.ALT(qnh)
BME280.HUM
BME280.QFE
BME280.QNH(altitude)
BME280.TEMP

The use of the BME280 module is very simple.
First the I2C must be initialised with the command I2C.SETUP.
Then the module must be initialised with the function BME280.SETUP(address).
‘address’ must be &h76 if the pin ‘SDO’ is connected to GND or &h77 if connected to VCC.
This function returns 1 if the module has been initialised properly, otherwise it returns 0.
After the initialisation, the temperature, pressure and humidity can be simply read using the corresponding functions BME280.TEMP, BME280.QFE and BME280.HUM.
The function BME280.ALT(qnh) returns the altitude information but requires, as a parameter, the pressure at sea level.
At the opposite, the function BME280.QNH(altitude) returns the sea level pressure but requires, as a parameter, the current altitude.
Example
I2C.SETUP 21, 22    ' set I2C port on pins 21 and 22

if bme280.setup(&h76) = 0 then print "BME280 not found" : end

for z = 1 to 1000
  print "Temperature", bme280.temp
  print "Humidity", bme280.hum
  print "Pressure", bme280.qfe
  qnh = bme280.qnh(150) ' assume the altitude at 150 meters
  print "Qnh    ", qnh
  print "Altitude", bme280.alt(1019) ' assume a sea level pressure at 1019 Hpa
  pause 100
next z

BME680 Combined gas, pressure, temperature & humidity sensor
The BME680 is an integrated environmental sensor that combines gas, humidity, pressure, and temperature measurements. This sensor can be connected to the module using the I2C interface and now
utilises the BSEC (Bosch Sensortec Environmental Cluster) library for advanced features and improved accuracy.

The connection is very simple, just 2 pins for the I2C bus and the power supply are required.
The module is already provided with on-board pull-up resistors, so external pull-up resistors are not required.

The use of the BME680 module with the BSEC library is straightforward:
            1. Initialise the I2C bus using the I2C.SETUP command.
            2. Initialise the BME680 sensor with BME680.BEGIN(address):
            - Use &h76 if SDO is connected to GND
            - Use &h77 if SDO is connected to VCC or left floating
            - This function returns 0 if successful, otherwise it returns an error code
            3. Configure the sensor using BME680.SETUP(rate, filename):
            - Set the sampling rate and optionally load a BSEC configuration file
            4. After initialization, you can read various parameters:
            - Temperature: BME680.TEMP
            - Pressure: BME680.PRESS
            - Humidity: BME680.HUM
            - Gas resistance: BME680.GAS_RES
            - Indoor Air Quality (IAQ): BME680.IAQ
            - CO2 equivalent: BME680.CO2
            - Breath VOC equivalent: BME680.BREATH_VOC
            5. Use BME680.RUN() to update the sensor readings. It returns 1 if new data is available.
Additional functions like BME680.SAVE_STATE() and BME680.LOAD_STATE() are available for managing the sensor's state, and BME680.SET_OFFSET() for temperature calibration.
BSEC Configuration Files
These are files that contain pre-configured settings for the BSEC algorithm, optimised for different use cases. They are typically provided by Bosch Sensortec as text files containing CSV data.

Common configurations include:
  - Generic_18v_3s_4d
  - Generic_18v_300s_4d
  - Generic_18v_300s_28d
  - Generic_33v_3s_4d
  - Generic_33v_300s_4d
  - Generic_33v_300s_28d

The naming convention typically indicates:
     - Voltage (1.8V or 3.3V)
     - Sampling period (3s or 300s)
     - Run-in time (4 days or 28 days)
These configuration files are usually distributed with the BSEC library and can be downloaded from Bosch Sensortec's official resources. https://github.com/boschsensortec/BSEC-Arduino-
library/tree/master/src/config

    FUNCTIONS / COMMANDS    DESCRIPTION

Initialise the sensor connected using I2C. 'address'
must be &h76 if the pin 'SDO' is connected to GND or
BME680.BEGIN(address)    &h77 if connected to VCC. Returns 0 if the BME680
sensor has been found, otherwise returns an error
code

Configure the sensor and load BSEC configuration if
provided. 'rate' is the sampling rate in seconds,
'filename' is the path to a CSV file containing a BSEC
BME680.SETUP(rate,    configuration.
filename)    Typical rates are
0.0033333 for ULP
0.3333333 for LP (recommended)
1 for CONTINUOUS

BME680.SAVE_STATE(filename)   Save the current BSEC state to a file. 'filename' is the
path to save the state CSV file

BME680.LOAD_STATE(filename)   Load a previously saved BSEC state from a file.
'filename' is the path to the state CSV file to load

BME680.SET_OFFSET(offset)     Sets the temperature offset for more accurate
readings. 'offset' is the temperature offset in °C

BME680.RUN    Run the BSEC algorithm to update sensor readings.
Returns 1 if new data is available, 0 otherwise

BME680.TEMP    Returns the Temperature parameter from the sensor in
°C

BME680.RAW_TEMP    Returns the raw temperature reading

BME680.HUM    Returns the Humidity parameter from the sensor in %

BME680.RAW_HUM    Returns the raw humidity reading

BME680.PRESS    Returns the Barometric Pressure parameter from the
sensor in hPa

BME680.IAQ    Returns the Indoor Air Quality index

BME680.STATIC_IAQ    Returns the static Indoor Air Quality index

BME680.IAQ_ACCURACY    Returns the IAQ accuracy (0-3)

BME680.CO2    Returns the CO2 equivalent estimate in ppm

BME680.BREATH_VOC    Returns the breath VOC equivalent estimate in ppm

BME680.GAS    Returns the gas percentage

BME680.GAS_RES    Returns the gas resistance in Ohms

BME680.BME_STATUS    Returns the BME680 sensor status

BME680.BSEC_STATUS    Returns the BSEC library status

BME680.STAB_STATUS    Returns the sensor stabilisation status

BME680.RUN_STATUS    Returns the sensor run-in status

Example
I2C.SETUP 21, 22 ' set I2C port on pins 21 and 22
if BME680.Begin(&h77) <> 0 then print "BME680 not found" : end
r = BME680.Setup(0.333333, "/config/generic_33v_3s_4d/bsec_iaq.txt")
r = BME680.Set_Offset(4)   ' 4°C of offset for the Temperature
r = BME680.Load_State("/bsec_state.csv") ' load the saved state

z = 1
while 1
  if BME680.RUN = 1 then
    print "Temperature", BME680.TEMP
    print "Humidity", BME680.HUM
    print "Pressure", BME680.PRESS
    print "IAQ", BME680.IAQ
    print "CO2 Equivalent", BME680.CO2
    print "Breath VOC", BME680.BREATH_VOC
    print "Gas Resistance", BME680.GAS_RES
    ' Save state every 100 iterations
    if z mod 100 = 0 then
       ret = BME680.SAVE_STATE("/bsec_state.csv")
    endif
     z = z + 1
  endif
  pause 1000
wend

HDC1080 High Accuracy Digital Humidity Sensor with Temperature Sensor
The HDC1080 is a digital humidity sensor with integrated temperature sensor that provides excellent measurement accuracy at very low power. The HDC1080 operates over a wide supply range, and is a
low cost, low power alternative to competitive solutions in a wide range of common applications. The humidity and temperature sensors are factory calibrated.

The device can be connected to the ESP32 using the I2C interface.

The following functions are available :

HDC1080.SETUP(address)    ' the address is always &h40
Start the device using the given I2C address.
Returns 0 if OK or 1 in case of error

HDC1080.TEMP
Returns the temperature in °C

HDC1080.HUM
Returns the humidity in %

HDC1080.HEATUP(time)
Heat up the sensor for ‘time’ seconds
The heater helps in reducing the accumulated offset after long exposure at high humidity conditions.

Example
'HDC1080 simple demo
i2c.setup 21, 22
if hdc1080.Setup(&h40) = 1 then print "HDC1080 not found" : end
While 1
  print "Temperature "; hdc1080.temp, "Humidity "; hdc1080.hum
  pause 1000
wend

CCS811 Air Quality Sensor
The CCS811 is an ultra-low power digital gas sensor solution which integrates a metal oxide (MOX) gas sensor to detect a wide range of Volatile Organic Compounds (VOCs) for indoor air quality monitoring with a
microcontroller unit (MCU), which includes an Analog-to-Digital converter (ADC), and an I²C interface.

Annex32 includes the support for this device using the full implementation of the Sparkfun Library.
The device can be connected to the ESP32 using the I2C interface.

Generic CCS811 module    Module that combines a CCS811 with an HDC1080

Return Status codes:
Most of the functions returns 0 is the result is OK otherwise a number following this error table :
  Return Value    MEANING

        0    OK

        1    ID Error

        2    I2C Error

        3    INTERNAL ERROR

        4    UNKNOWN ERROR

        5    GENERIC ERROR

The following functions are available :

CCS811.SETUP(address) ' the address can be &h5A or &h5B

Start the device using the given I2C address.
Returns 0 if OK or a value following the status codes table

CCS811.READ
Updates the total volatile organic compounds (TVOC) in parts per billion (PPB) and the CO2 value.
Returns 0 if OK or a value following the status codes table

CCS811.CHECKSTATERROR
Checks to see if the error bit is set.
Returns 1 if an error is set otherwise 0

CCS811.AVAIL
Checks to see if data is available ( DATA_READY flag is set in the status register).
Return 1 if data is available otherwise 0

CCS811.APPVALID
Checks to see if a valid application firmware is loaded (APP_VALID flag is set in the status register).
Return 1 if application is valid otherwise 0

CCS811.GETERRORREG
Returns the status of the error register

CCS811.GETBASELINE
Returns the baseline value.
Used for telling the sensor what 'clean' air is.
You must put the sensor in clean air and record this value.

CCS811.SETBASELINE(baseline)
Set the baseline value taken from the function CCS811.GETBASELINE
Returns 0 if OK or a value following the status codes table

CCS811.INT_ENABLE
Enable the nINT signal
Returns 0 if OK or a value following the status codes table

CCS811.INT_DISABLE
Disable the nINT signal
Returns 0 if OK or a value following the status codes table

CCS811.SETDRIVEMODE(mode)
Set the operation mode of the device following the table below:
MODE    MEANING    EXPLANATION

  0    Idle    Measurements are disabled in this mode

  1    Read every 1     Constant power mode, IAQ measurement every second
sec

  2    Read every 10     Pulse heating mode IAQ measurement every 10 seconds
              sec

  3    Read every 60     Low power pulse heating mode IAQ measurement every 60 seconds
              sec

  4    Raw mode    Constant power mode, sensor measurement every 250ms.
In this mode the internal chip algo is not updated and the processing must
be done on the host system.

After each measurement interval, a new sample is processed by the internal chip algo and the function CCS811.AVAIL will return 1 indicating that the data is ready.
If the nINT signal is enabled, the CCS811 nINT pin will be set to 0 until the data will be read with CCS811.READ

SETENVDATA(humidity, temperature) 'humidity in %, temperature in °C
Given a temp and humidity, write this data to the CSS811 for better compensation
Returns 0 if OK or a value following the status codes table

CCS811.TVOC
Returns the TVOC computed value

CCS811.CO2
Returns the CO2 computed value

Example 1
'CCS811 simple demo
i2c.setup 21, 22
if ccs811.Setup(&h5a) <> 0 then print "CCS811 not found" : end
print ccs811.setdrivemode(1) 'update every second
While 1
  if ccs811.avail = 1 then
     a = ccs811.read
    print "CO2 "; ccs811.CO2, "TVOC "; ccs811.TVOC
  end if
Wend

Example 2
'CCS811 combined with a HDC1080 module demo
i2c.setup 21, 22
if ccs811.Setup(&h5a) <> 0 then print "CCS811 not found" : end
if hdc1080.Setup(&h40) <> 0 then print "HDC1080 not found" : end
print ccs811.setdrivemode(2) 'update every 10 seconds

While 1
  a = ccs811.setenvdata(hdc1080.hum, hdc1080.temp)
  print "Temperature "; hdc1080.temp, "Humidity "; hdc1080.hum
  if ccs811.avail = 1 then
     a = ccs811.read
    print "CO2 "; ccs811.CO2, "TVOC "; ccs811.TVOC
  end if
  pause 1000
wend

APDS9960 Digital Proximity, Ambient Light, RGB and Gesture Sensor
An APDS9960 Sensor can be connected to the module using the I2C interface.

The APDS-9960 device features advanced Gesture detection, Proximity detection, Digital Ambient Light Sense (ALS) and Color Sense (RGBC).
Gesture detection utilises four directional photodiodes to sense reflected IR energy (sourced by the integrated LED) to convert physical motion information (i.e. direction and distance) into digital information.

The connection is very simple, just 2 pins for the I2C bus and the power supply are required.
The module is already provided with on-board pull-up resistors, so external pull-up resistors are not required.

Available functions are :
APDS9960.SETUP(mode)
APDS9960.READGESTURE
APDS9960.AMBIENT
APDS9960.RED
APDS9960.GREEN
APDS9960.BLUE
APDS9960.PROXIMITY
APDS9960.GESTUREGAIN
APDS9960.GESTURELED

There is also an associated ONGESTURE event.
The use of the APDS9960 module is quite simple.

First the I2C must be initialised with the command I2C.SETUP.
Then the module must be initialised with the function APDS9960.SETUP(mode).
“mode” must be 1 for “GESTURE” mode.
As soon as a gesture is recognised, the event ONGESTURE is triggered, so it is then possible to get the recognised gesture with the function APDS9960.READGESTURE

Example
'APDS9960 GESTURE SENSOR DEMO
i2c.setup 21,22
'set the sensor in GESTURE mode
if apds9960.Setup(1) = 0 then print "APDS9960 not found" : end
'define the Gesture event
ongesture gesture
'Wait for the event
wait

gesture:
r = apds9960.ReadGesture
select case r
  case 1
    print "LEFT"
  case 2
    print "RIGHT"
  case 3
    print "UP"
  case 4
    print "DOWN"
  case 5
    print "NEAR"
  case 6
    print "FAR"
  case else
    print "none"
end select
return

The module can also be configured as an Ambient & RGB light sensor.
In this case “mode” must be 2 for “Ambient Light and RGB Color” mode.
Example
'APDS9960 LIGHT SENSOR DEMO
i2c.setup 21,22
'set the sensor in Ambient light and RGB Color mode
if apds9960.Setup(2) = 0 then print "APDS9960 not found" : end

for z = 1 to 10000
  print "Light:", apds9960.ambient, apds9960.red, apds9960.green,
apds9960.blue
  pause 100
next z
end

The module can, finally, be configured also as a Proximity sensor.
In this case “mode” must be 3 for “Proximity” mode.
Example
'APDS9960 PROXIMITY SENSOR DEMO
i2c.setup 21,22
'set the sensor in Proximity mode
if apds9960.Setup(3) = 0 then print "APDS9960 not found" : end

for z = 1 to 10000
  print "Distance:", apds9960.proximity
  pause 100
next z
end
