<!-- Annex32 manuale 2.99.29, sezione "VL53L0X TOF (Time Of Flight) Distance Sensor" (testo verbatim, immagini omesse) -->

VL53L0X TOF (Time Of Flight) Distance Sensor
The VL53L0X is a new generation Time-of-Flight (ToF) laser-ranging module providing accurate distance measurement whatever the target reflectances unlike conventional technologies. It can measure
absolute distances up to 2m, setting a new benchmark in ranging performance levels, opening the door to various new applications.
It must connected using I2C using the wiring as shown below :

To start to use, it must be initialised using the

VL53L0X.INIT function.
The syntax is:

Ret = VL53L0X.INIT

It returns 1 if the initialisation was successful or 0 if not OK.

Then, the following commands are available :

VL53L0X.SETRANGE range
Set the distance range (sensitivity); by default the value is 0 for a max range of 600 mm

VL53L0X.SETRANGE    Range (mm)

0 ( default)    ~ 600

1    ~ 2000

VL53L0X.SETACCURACY accuracy
Set the accuracy of the readout modifying the time required for the measurement.
By default the value is 0 for a Measurement time of 33 msec.

VL53L0X.SETACCURACY    Measurement time (msec)

0 ( default)    33

1    200

2    400

Finally it is possible to read the distance using the function

VL53L0X.DISTANCE
The value returned is the distance measured in millimeters.
If the measurement is not valid, for example if the distance is out of range, this function returns 8190.
This is a “blocking” function meaning that the program will stop during the time required for the measurement, i.e. 400 ms when using the accuracy at 2.

For this reason the alternative function

VL53L0X.DISTANCE_N
returns the same information but without blocking the execution of the code.
Obviously, the distance measured will be “refreshed” only at the rate defined with the function VL53L0X.SETACCURACY

Example:
' VL53L0X example program
print VL53L0X.init ' will print 1 if the device has been found
VL53L0X.SetAccuracy 2 ' set the refresh rate at 400 msec (max accuracy)
VL53L0X.SetRange 1 ' set the range at 2000 mm ( 2 meters )
for z = 1 to 100000
  print VL53L0X.Distance ' get the distance
next z

An additional “custom” function is also available for experienced users:

VL53L0X.CUSTOM signal_rate_limit, VcselPeriodPreRange, VcselPeriodFinalRange, MeasurementTimingBudget
Check the documentation of the driver for more information.

HX711 - Weight Measurement Module
The HX711 is a high-precision analog-to-digital converter (ADC) chip designed for weighing scale and industrial control applications. It is commonly used in load cells, which are transducers that convert
physical force into an electrical signal, and is capable of amplifying and digitising the low-level signals produced by these sensors.
The HX711 chip contains two differential analog inputs for the load cell signal, and provides a 24-bit digital output that can be read by a microcontroller or other digital device. It has programmable gain
amplifiers with a selectable gain of 128 or 64, allowing for greater sensitivity and resolution of the load cell readings.

You can buy for very cheap a kit composed of a “Load Cell” and an HX711 module as shown below:

The connection require only 2 wires for the Data and the Clock signal as below:

The current implementation use a single -very simple - function :

ret = HX711(data_pin, clk_pin [,resolution])

the optional parameter resolution can be:
0 -> Input A GAIN 128 (default)
1 -> Input A Gain 64
2 -> Input B Gain 32

Example:
' HX711 example program
' The offset and scale must be adapted in function of the load cell;
' You can start setting offset to 0 and the scale to 1 and then find
' your numbers using an object with "known" weight as reference
dat = 32
clk = 26
dim sample(30)
weight = 0
offset = 100671 ' must be adapted to the specific load cell
scale = 0.009663 ' must be adapter to the specific load cell
samples = 5 ' The average is done on 5 samples
gosub webpage
onHtmlReload webpage
while 1
  media = 0
  for r = 1 to samples
    sample(r)= HX711(dat,clk) ' input A GAIN 128 (default)
  next r
  'computes the average removing the lowest and the highest value
  max=sample(1)
  min=sample(1)
  sum=0
  for i= 1 to samples
    sum = sum + sample(i)
    if sample(i) > max then max=sample(i)
    if sample(i) < min then min=sample(i)
  next i
  avg = (sum - max - min) / (samples-2)
  w = avg - offset
  weight = fix(w * scale)
  wlog weight, avg

  'pause 500
wend
end

tare:
offset = avg
return

webpage:
cls
a$ = ""

a$ = a$ + CSSID$("wgt", "width:300px; font-size:150px; border:none; pointer-
events:none;")
a$ = a$ + CSSID$("bt", "width:300px; height:50px")
a$ = a$ + "weight (g): " + textbox$(weight, "wgt") + "<br>"
a$ = a$ + button$("Tare", tare, "bt") + "<br><br>"
a$ = a$ + "scale: " + textbox$(scale)

html a$
autorefresh 200
return

SI5351 Clock Generator Module
The Si5351 clock generator is an I2C controller clock generator. It uses the onboard precision clock to drive multiple PLL's and clock dividers using I2C instructions. By setting up the PLL and dividers you
can create precise and arbitrary frequencies.
There are three independent outputs, and each one can have a different frequency. Outputs are 3Vpp, either through a breadboard-friendly header or, for RF work, an optional SMA connector.
The outputs can go from 8Khz to 160Mhz and the output drive strength can go from 2 to 8 mA.
The chip contains 2 PLL:
           -   PLL 0 → Shared with the outputs 0 and 1
           -   PLL 1 → Dedicated to the output 2.

The connection is very simple, just 2 pins for the I2C bus and the power supply are required.
The module is already provided with on-board pull-up resistors, so external pull-up resistors are not required.

    FUNCTIONS / COMMANDS    DESCRIPTION

Initialise the module.
SI5351.INIT [capacitor    The optional parameter ‘capacitor’ can be as below
[,crystal]]    DESCRIPTION    VALUE

CAPACITOR 0 pF    0

CAPACITOR 6 pF    1

CAPACITOR 8 pF    2

CAPACITOR 10 pF    3

The optional parameter ‘crystal’ can be 25000000 or 27000000.

The default values are 8pF and 25MHz

Set the correction for the frequency calibration
SI5351.CALIB correction

Set the frequency for the output ‘out_nb’
SI5351.SETFREQ out_nb,    ‘frequency’ can go from 8000 to 160000000
frequency

Set the frequency manually for the output ‘out_nb’
SI5351.SETFREQ_MAN out_nb,    ‘frequency’ is the output frequency and
frequency, pll    ‘pll’ is the PLL frequency

Set the strength for the output ‘output’
SI5351.STRENGTH out_nb,    The parameter strength can be as below
strength    DESCRIPTION    VALUE

DRIVE 2MA    0

DRIVE 4MA    1

DRIVE 6MA    2

DRIVE 8MA    3

Set the phase for the output ‘out_nb’
SI5351.PHASE out_nb, phase

Reset the PLL ‘pll_nb’
SI5351.RESET_PLL pll_nb    ‘pll_nb’ can be 0 or 1

Enable / disable the output ‘out_nb’
SI5351.ENABLE out_nb,    If ‘enable’ = 1, the output is enabled
enable    If ‘enable’ = 0, the output is disabled

Enable / disable the output ‘out_nb’
SI5351.INVERT out_nb,    If ‘invert’ = 1, the output is inverted
invert    If ‘invert’ = 0, the output is normal

Load a file containing the parameters generated by the software
SI5351.LOAD filename$    “ClockBuilder Pro”

Example:
' SI5351 example program
SDA = 21
SCL = 22
I2C.SETUP SDA, SCL   'Pins as shown

si5351.init '3, 25000000
si5351.calib 212000 'set the correction to calibrate the frequency error

si5351.setfreq 0, 5000000 'set 5MHz on output 0
si5351.setfreq 2, 30000000 'set 30MHz on output 2

si5351.phase 0, 0
si5351.phase 1, 0
si5351.phase 2, 127
si5351.reset_pll 0
si5351.reset_pll 1

si5351.invert 0, 0 'do not invert out 0
si5351.invert 2, 0 'do not invert out 1

si5351.enable 0, 1 'enable out 0
si5351.enable 1, 0 'disable out 1
si5351.enable 2, 1 'enable out 2

si5351.strength 0, 1 'set 4mA on out 0
si5351.strength 2, 3 'set 8mA on out 2

counter.init 17 'set the internal H/W frequency counter on pin 17
while 1
  wlog counter.cpufreq 'read the frequency (up to ~40MHz max)
  pause 1000
wend

STEP MOTOR
  -   Based on the library https://github.com/gin66/FastAccelStepper
  -   Controls up to 3 motors
  -   allows up to 200000 generated steps per second
  -   Works in background (the pulses are automatically generated even if the program is stopped)
  -   ESP32 only

           FUNCTIONS / COMMANDS    DESCRIPTION

Setup the driver to use the step motor
STEPPER.SETUP stepper_id, pin_step,    stepper_id can be from 1 to 3 (0 to 2 ?)
pin_dir    pin_step and pin_dir can be any output capable pin
Default speed is 100Hz and default acceleration is 10
step/sec^2

Set the step motor speed and acceleration parameters
STEPPER.SETPARAM stepper_id, speed,    stepper_id can be from 1 to 3 (0 to 2 ?)
acceleration    speed is in pulses/sec (Hz)
acceleration is in step/sec^2

Set the current position of the motor (like a reset but at
STEPPER.SETPOSITION stepper_id,    a given position)
position    stepper_id can be from 1 to 3 (0 to 2 ?)
position is the desired position (in steps), and can be
positive or negative (is a 32 bits number)

Move the motor relatively to the current position (can
STEPPER.MOVE stepper_id, position    be positive / negative)
stepper_id can be from 1 to 3 (0 to 2 ?)
position is the desired position (in steps), and can be
positive or negative (is a 32 bits number)

Move the motor to the absolute position (can be
STEPPER.MOVETO stepper_id, position    positive / negative)
stepper_id can be from 1 to 3 (0 to 2 ?)
position is the desired position (in steps), and can be
positive or negative (is a 32 bits number)

stops the motor using the current deceleration
STEPPER.STOP stepper_id    stepper_id can be from 1 to 3 (0 to 2 ?)

stops the motor immediately (kind of abort)
STEPPER.FORCESTOP stepper_id    stepper_id can be from 1 to 3 (0 to 2 ?)

Run the motor in the Forward direction and continue
STEPPER.RUNFWD stepper_id    until STEPPER.STOP is executed.
The motor accelerate and reach the speed defined with
the parameters defined with STEPPER.SETPARAM

stepper_id can be from 1 to 3 (0 to 2 ?)

Run the motor in the Backward direction and continue
STEPPER.RUNBKD stepper_id    until STEPPER.STOP is executed.
The motor accelerate and reach the speed defined with
the parameters defined with STEPPER.SETPARAM

stepper_id can be from 1 to 3 (0 to 2 ?)

Returns he current position (change during the
STEPPER.GETPOSITION(stepper_id)    movement)
stepper_id can be from 1 to 3 (0 to 2 ?)

Returns the final target position (the one reached at the
STEPPER.GETTARGET(stepper_id)    process)
stepper_id can be from 1 to 3 (0 to 2 ?)
