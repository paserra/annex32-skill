<!-- Annex32 manuale 2.99.29, sezione "MPU9250" (testo verbatim, immagini omesse) -->

MPU9250
The MPU-9250 is a 9-DOF System in Package (SiP) that combines two chips: the MPU-6500, which contains a 3-axis gyroscope as well as a 3-axis accelerometer, and the AK8963, which features a 3-axis
magnetometer.
It also contains a temperature sensor.

It must be connected using I2C wiring.
For that the I2C must be initialised before using the command
I2C.Setup 21,22, 400000 '400000 set the I2C to max speed

To start to use, it must be initialised using the MPU9250.SETUP function.
The syntax is:

Ret = MPU9250.SETUP(address)
‘Address’ can be &h68 or &h69 depending on the wiring of the MPU9250.
The address depends on the voltage applied to the pin AD0 :

LEVEL ON PIN AD0    ADDRESS (HEXADECIMAL)

GND or open    68

VCC    69

It returns 1 if the initialisation was successful, or 0 if not OK.

The chip temperature can then be read using the function
Ret = MPU9250.TEMP
Example:

Print MPU9250.TEMP

Then all the chip values can then be read using the function
Ret = MPU9250.VECTOR(array())
Using an array guarantees that all the data received will be synchronised with each other as read at the same time.
The function returns 1 if the action was successful; otherwise 0.
NOTE: The array must be defined before with the command DIM with a minimum size of 10
The variables are read in a one-shoot operation, as per the table below:

INDEX    PARAMETER    UNITS
0    Accelerometer X axis
1    Accelerometer Y axis    m/sec2
2    Accelerometer Z axis
3    Gyroscope X axis
4    Gyroscope Y axis    deg / sec
5    Gyroscope Z axis
6    Magnetometer X axis
7    Magnetometer Y axis    micro tesla
8    Magnetometer Z axis

Example:
I2C.Setup 21,22, 400000 '400000 set the I2C to max speed
if MPU9250.Setup(&h68) = 0 then print "MPU9250 not found" : end
Print "Temperature", MPU9250.TEMP ; "°C"
Dim vect(10) 'dimension the array
'read the values for all the axis
Ret = MPU9250.VECTOR(vect())
'Print all the values
Print "ax "; vect(0), "ay "; vect(1), "az "; vect(2)
Print "gx "; vect(3), "gy "; vect(4), "az "; vect(5)
Print "mx "; vect(6), "my "; vect(7), "mz "; vect(8)

It must be noted that, because of the different internal orientation of the MPU6500 part and the AK8963, the axis of the magnetometers are not aligned with the accelerometers and the gyros.
However, this has been taken into account so this function will always return the correct values.

The MPU9250 can be straightly connected with the IMU Fusion functions (see below) enabling it to compute, in a single operation, all the orientation angles (pitch, roll and yaw).

The Madgwick algorithm can be run using the following functions :
Ret = MPU9250.MADGWICK
This function reads all the values from the MPU9250 and processes them using the Madgwick algorithm.
The result can then be read using FUSION.PITCH, FUSION.ROLL and FUSION.YAW.

In the same way, the Mahony algorithm can be run using the following functions :
Ret = MPU9250.MAHONY
This function reads all the values from the MPU9250 and processes them using the Mahony algorithm.
The result can then be read using FUSION.PITCH, FUSION.ROLL and FUSION.YAW.

Note: The FUSION must be initialised before using the command FUSION.INIT
Example:
I2C.Setup 21,22, 400000 '400000 set the I2C to max speed

if MPU9250.Setup(&h68) = 0 then print "MPU9250 not found" : end
Print "Temperature", MPU9250.TEMP ; "°C"

FUSION.Init ' initialise the fusion algorithms
while 1 ' infinite loop
  a = MPU9250.Madgwick 'runs the Madgwick algo
  Print FUSION.Pitch, FUSION.Roll, FUSION.Yaw 'prints the result
wend

MPU6500 / MPU6050
The MPU-6500 is a 6-DOF MotionTracking device that combines a 3-axis gyroscope and a 3-axis accelerometer in a small package. It also contains a temperature sensor.

It must be connected using I2C wiring.
For that the I2C must be initialised before using the command
I2C.Setup 21,22, 400000 '400000 set the I2C to max speed

To start to use, it must be initialised using the MPU6500.SETUP function.
The syntax is:

Ret = MPU6500.SETUP(address)
‘Address’ can be &h68 or &h69 depending on the wiring of the MPU6500.
The address depends on the voltage applied to the pin AD0 :

LEVEL ON PIN AD0    ADDRESS (HEXADECIMAL)

GND or open    68

VCC    69

It returns 1 if the initialisation was successful or 0 if not OK.

The chip temperature can then be read using the function
Ret = MPU6500.TEMP
Example:
Print MPU6500.TEMP

Then all the chip values can then be read using the function
Ret = MPU6500.VECTOR(array())
Using an array guarantees that all the data received will be synchronised with each other as read at the same time.
The function returns 1 if the action was successful; otherwise 0.
NOTE: The array must be defined before with the command DIM with a minimum size of 10
The variables are read in a one-shoot operation, as per the table below:

INDEX    PARAMETER    UNITS
0    Accelerometer X axis
1    Accelerometer Y axis    m/sec2
2    Accelerometer Z axis
3    Gyroscope X axis
4    Gyroscope Y axis    deg / sec
5    Gyroscope Z axis

Example:
I2C.Setup 21,22, 400000 '400000 set the I2C to max speed
if MPU6500.Setup(&h68) = 0 then print "MPU6500 not found" : end
Print "Temperature", MPU6500.TEMP ; "°C"
Dim vect(10) 'dimension the array
'read the values for all the axis
Ret = MPU6500.VECTOR(vect())
'Print all the values
Print "ax "; vect(0), "ay "; vect(1), "az "; vect(2)
Print "gx "; vect(3), "gy "; vect(4), "az "; vect(5)

The MPU6886 can be straightly connected with the IMU Fusion functions (see below) enabling it to compute, in a single operation, all the orientation angles (pitch, roll and yaw).

The Madgwick algorithm can be run using the following functions :
Ret = MPU6500.MADGWICK
This function reads all the values from the MPU6500 and processes them using the Madgwick algorithm.
The result can then be read using FUSION.PITCH, FUSION.ROLL and FUSION.YAW.

In the same way, the Mahony algorithm can be run using the following functions :
Ret = MPU6500.MAHONY
This function reads all the values from the MPU6500 and processes them using the Mahony algorithm.
The result can then be read using FUSION.PITCH, FUSION.ROLL and FUSION.YAW.

Note: The FUSION must be initialised before using the command FUSION.INIT
Example:
I2C.Setup 21,22, 400000 '400000 set the I2C to max speed
if MPU6500.Setup(&h68) = 0 then print "MPU6500 not found" : end
Print "Temperature", MPU6500.TEMP ; "°C"

FUSION.Init ' initialise the fusion algorithms
while 1 ' infinite loop
  a = MPU6500.Madgwick 'runs the Madgwick algo
  Print FUSION.Pitch, FUSION.Roll, FUSION.Yaw 'prints the result
wend

Note: As this IMU does not contain a magnetometer, you will experience yaw drift over an extended period of time. This is unavoidable and a limitation of the technology.

MPU6886 (For M5 Atom)
The MPU-6886 is a 6-DOF MotionTracking device that combines a 3-axis gyroscope and a 3-axis accelerometer in a small package. It also contains a temperature sensor.
This is in particular installed inside the M5Stack Atom Matrix using an internal I2C bus (pin 21 and 25).

For this reason it is not required to initialise the I2C bus as it will be done automatically.

To start to use, it must be initialised using the MPU6886.SETUP function.
The syntax is:

Ret = MPU6886.SETUP
The address is set automatically to HEX 68 so it is not required
It returns 1 if the initialisation was successful or 0 if not OK.

The chip temperature can then be read using the function
Ret = MPU6886.TEMP
Example:
Print MPU6886.TEMP

Then all the chip values can be read using the function

Ret = MPU6886.VECTOR(array())
Using an array guarantees that all the data received will be synchronised with each other as read at the same time.
The function returns 1 if the action was successful; otherwise 0.
NOTE: The array must be defined before with the command DIM with a minimum size of 10
The variables are read in a one-shoot operation, as per the table below:

INDEX    PARAMETER    UNITS
0     Accelerometer X axis
1     Accelerometer Y axis    m/sec2
2     Accelerometer Z axis
3     Gyroscope X axis
4     Gyroscope Y axis    deg / sec
5     Gyroscope Z axis

Example:
if MPU6886.Setup = 0 then print "MPU6686 not found" : end
Print "Temperature", MPU6886.TEMP ; "°C"
Dim vect(10) 'dimension the array
'read the values for all the axis
Ret = MPU6886.VECTOR(vect())
'Print all the values
Print "ax "; vect(0), "ay "; vect(1), "az "; vect(2)
Print "gx "; vect(3), "gy "; vect(4), "az "; vect(5)

The MPU6886 can be straightly connected with the IMU Fusion functions (see below) enabling it to compute, in a single operation, all the orientation angles (pitch, roll and yaw).

The Madgwick algorithm can be run using the following function :
Ret = MPU6886.MADGWICK
This function reads all the values from the MPU6886 and processes them using the Madgwick algorithm.
The result can then be read using FUSION.PITCH, FUSION.ROLL and FUSION.YAW.

In the same way, the Mahony algorithm can be run using the following functions :
Ret = MPU6886.MAHONY
This function reads all the values from the MPU6886 and processes them using the Mahony algorithm.
The result can then be read using FUSION.PITCH, FUSION.ROLL and FUSION.YAW.

Note: The FUSION must be initialised before using the command FUSION.INIT
Example:
if MPU6886.Setup = 0 then print "MPU6686 not found" : end
Print "Temperature", MPU6886.TEMP ; "°C"

FUSION.Init ' initialise the fusion algorithms
while 1 ' infinite loop
  a = MPU6886.Madgwick 'runs the Madgwick algo
  Print FUSION.Pitch, FUSION.Roll, FUSION.Yaw 'prints the result
wend

Note: As this IMU does not contain a magnetometer, you will experience yaw drift over an extended period of time. This is unavoidable and a limitation of the technology.

IMU FUSION FUNCTIONS
Annex includes 2 fusion algorithms designed to provide pitch, roll and yaw orientation from data coming from IMUs like the MPU9250.
The 2 algorithms are Madgwick and Mahony.

Both are provided in 2 forms, with 6-DOF and 9-DOF..

To start, the algos must be initialised with the command
FUSION.INIT

Then the different algos can be called as below :

For the 6-DOF Madgwick:
FUSION.MADGWICK ax, ay, az, gx, gy, gz

For the 9-DOF Madgwick:
FUSION.MADGWICK ax, ay, az, gx, gy, gz, mx, my, mz

For the 6-DOF Mahony:
FUSION.MAHONY ax, ay, az, gx, gy, gz

For the 9-DOF Mahony:
FUSION.MAHONY ax, ay, az, gx, gy, gz, mx, my, mz

The angles can be read using the function FUSION.ANGLE(axis) following the table below:

AXIS     RETURNED INFORMATION    UNIT
1    PITCH    °
2    ROLL    °
3    YAW    °

In a simpler way, it is also possible to read the values using the functions :
Pitch = FUSION.PITCH
Roll = FUSION.ROLL
Yaw   = FUSION.YAW

The 2 algos can be tuned using the following coefficients :
For Madgwick :
FUSION.BETA = 0.6    ' default value 0.6
FUSION.ZETA = 0.6    ' default value 0.6 - only for 6-DOF algo

For Mahony:
FUSION.Kp = 2 ' proportional feedback default value 2
FUSION.Ki = 0 ' integral feedback default value 0

Example with the MPU9250 and a Madgwick algo:

 I2C.Setup 21,22, 400000 '400000 set the I2C to max speed

 'initialise the MPU9250 with address hex 68
 if MPU9250.Setup(&h68) = 0 then print "MPU9250 not found" : end
 FUSION.Init ' initialise the fusion algorithms
 FUSION.Beta = 0.6 'set beta parameter to 0.6
 Dim p(10) 'dimension the array
 while 1 ' infinite loop
    i = MPU9250.vector(p()) 'read the values for all the axis
    'note: the syros must be converted to RAD/sec
    FUSION.Madgwick p(0), p(1), p(2), (p(3) * PI/180), (p(4)* Pi/180), (p(5) *
 Pi/180), p(6), p(7), p(8)
    Print FUSION.Pitch, FUSION.Roll, FUSION.Yaw 'prints the result
 wend
