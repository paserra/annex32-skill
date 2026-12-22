<!-- Annex32 manuale 2.99.29, sezione "PID controllers" (testo verbatim, immagini omesse) -->

PID controllers
A proportional–integral–derivative controller (PID controller. or three-term controller) is a control loop feedback mechanism widely used in industrial control systems and a variety of other applications
requiring continuously modulated control. (ref wikipedia)
A PID controller continuously calculates an error value e(t) as the difference between a desired setpoint (SP) and a measured process variable (PV) and applies a correction based on proportional, integral,
and derivative terms (denoted P, I, and D respectively), hence the name.
In practical terms it automatically applies accurate and responsive correction to a control function.
An everyday example is the cruise control on a car, where ascending a hill would lower speed if only constant engine power is applied. The controller's PID algorithm restores the measured speed to the
desired speed with minimal delay and overshoot, by increasing the power output of the engine.
Annex implements 4 PID controllers that can be used simultaneously for any application.

The commands are :
PIDx.INIT Kp, Ki, Kd
PIDx.SETMODE mode
PIDx.LIMITS min, max
PIDx.PERIOD msec
PIDx.PARAMS Kp, Ki, Kd

The main function is:
Pid_Out = PIDx.COMPUTE(CURR_VALUE, TARGET_VALUE)

PIDx can be PID1, PID2, PID3 or PID4.

The first step is to initialise the PID controller.
This can be done with the command PIDx.INIT Kp, Ki, Kd :
Example:
PID1.INIT 50, 80, 1 'initialise the controller with Kp = 50, Ki = 80 and Kd = 1

Optionally the output limits can be set using the command PIDx.LIMITS min, max.
If not defined the output is limited between 0 and 255
Example:
PID1.LIMITS 0, 1023 ' limits the output between 0 and 1023

Then the sampling period can be defined using the command PIDx.PERIOD msec
If not defined the period is set at 100 msec
Example:
PIDx.PERIOD 50 ' define the period at 50 msec

Finally the main function output = PIDx.COMPUTE(input, setpoint)
Example:
Pid_Out = PID1.COMPUTE(CURR_VALUE, TARGET_VALUE)

This function must be called regularly in a loop; the best is to call it using a timer.

The command PIDx.SETMODE mode can be used to put the loop in manual mode with PIDx.SETMODE 0.
In this case the PID loop will be stopped and the output value will be frozen.
To restore the auto mode (default), the command is PIDx.SETMODE 1.

At any moment the PID parameters can be changed using the command PIDx.PARAMS Kp, Ki, Kd :
Example:
PID1.PARAMS 30, 80, 10 ' modify the PID parameters with Kp = 30, Ki = 80 and Kd = 10

The following example shows how to control the speed of a 3-wire 12V PC fan.
The PID utilises the counter to determine the fans speed controlling it using the PWM.

A little circuit is required to drive the positive side of the FAN.

CODE: pid1.bas

 ' PID Test program
 ' cicciocb 2019
 ' this example controls the speed of a 3-wire PC fan
 ' using the internal counter as input and the PWM as output

 PID1.INIT 1, 5, 0   'init the PID paramters
 PID1.LIMITS 0, 1023 'the PWM goes up to 1023

 pin.mode 12, input, pullup   'GPIO12 is the tach input. Pullup is ON
 counter.setup 1, 12, 3 ' count changes so the output is doubled
 cnt_p = 0 ' previous value of the counter
 target = 50 'the default target speed (hz)

 timer0 100, do_pid 'the PID is updated each 100msec
 onHtmlReload create_web_page
 gosub create_web_page
 wait

 create_web_page:
 cls
 a$ = "PID DEMO PROGRAM<br>"
 a$ = a$ + "SPEED (Hz) " + textbox$(target)
 html a$
 return

 do_pid:
 ' The frequency is computed at each cycle counting the pulses occurred
 ' As the cycle is executed each 100msec, the frequency computed
 ' is 1/10 of the real one
 cnt = counter.count(1)
 freq = cnt - cnt_p ' the frequency
 cnt_p = cnt

 'the frequency is doubled and divided by 10
 'so the real target is target *2 /10
 out = pid1.compute(freq, target *2 /10) 'compute the PID
 print "pulses ";freq, "freq "; freq *10/2, "pwm out ";out
 pwm(13) = out
 return
