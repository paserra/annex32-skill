<!-- Annex32 manuale 2.99.29, sezione "RTC module" (testo verbatim, immagini omesse) -->

RTC module
A module based on chipset DS1307 or DS3231 can be connected to the module using the I2C interface.
These modules are very cheap and available on Ebay at less than 2€ (check if battery is included).
This picture shows a DS3231 module which is very compact and already contains two 4.7K I2C pullups :

The connection is very simple, just 2 pins for the I2C and the power supply are required.

Available Instructions:
RTC.DATE$[(format)]
RTC.TIME$
RTC.SETTIME Year, Month, Day, Hours, Minutes, Seconds

The use of the RTC module is very simple.
First the I2C must be initialised with the command I2C.SETUP.
Then the date and the time can be read with the string functions RTC.TIME$ and RTC.DATE$.

This time and date can be manually set using the command RTC.SETTIME.
The Syntax is :
RTC.SETTIME Year, Month, Day, Hours, Minutes, Seconds

Example
Set the date to 02 September 2017 at 13:58:12

RTC.SETTIME 17, 9, 2, 13, 58, 12

Example

I2C.SETUP 21, 22 ' set I2C port on pins 21 and 22
Print "The date is " + RTC.DATE$
Print "The time is " + RTC.TIME$

PCA9685 (PWM / Servo) Module
A PWM / Servo module based on chipset PCA9685 can be connected to the module using the I2C interface.
These modules are very cheap and available on Ebay at less than 2€.
This picture shows a PCA9685 module that makes available up to 16 PWM / Servo outputs.
The PCA9685 is an I²C-bus controlled 16-channel controller optimized for Red/Green/Blue/Amber (RGBA) color backlighting applications. It operates at a programmable frequency from a typical of 24 Hz to
1526 Hz. All outputs share the same PWM frequency.
The duty cycle for each output is adjustable from 0 % to 100 % with 12-bit resolution (4096 steps).
It can also be used to control servo actuators, simply specifying the PWM frequency at 50 Hz.

This module must be connected using I2C and, because it already contains two 10K I2C pullups, no external resistors are required.

Available Instructions:
PCA9685.SETUP address
PCA9685.SETFREQ freq
PCA9685.PWM pin, value

In order to use the module, it must be first set with the command PCA9685.SETUP address
Then the PWM frequency can be set with the command PCA9685.SETFREQ freq
FInally, the outputs can be driven with the command PCA9685.PWM pin, value

This is an example that drives 2 servos connected on outputs 0 and 1.
PCA9685.SETUP &H40, 55
PCA9685.SETFREQ 50
PCA9685.PWM 0, 150
PCA9685.PWM 1, 100

DX = 1
DY = 1
MINX = 100 : MAXX = 500
MINY = 150 : MAXY = 300
X = MINX : Y = MINY

WHILE 1
  PCA9685.PWM 0, Y
  PCA9685.PWM 1, X
  PAUSE 30
  PRINT Y, DY, MAXY
  X = X + DX
  Y = Y + DY
  IF (X < MINX) OR (X > MAXX) THEN DX = - DX
  IF (Y < MINY) OR (Y > MAXY) THEN DY = - DY
WEND
END
