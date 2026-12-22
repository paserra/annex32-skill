<!-- Annex32 manuale 2.99.29, sezione "Hardware interfaces:" (testo verbatim, immagini omesse) -->

Hardware interfaces:
The ESP32 contains several H/W interfaces that can be controlled by Annex32 WI-Fi using specific commands and functions.

PWM
This functionality permits to control the output duty cycle of any pin, acting like an analog output.
There are 16 channels available where each channel can be connected to any output pin.

To use it, the function must first be configured using the command PWM.SETUP and then the value can be set using the command PWM.OUT.

The frequency and the resolution can be defined individually for each channel.
The resolution can be from 1 to 15 bits.
The maximal frequency is 80000000 / 2^resolution

This table resumes the maximal frequency available in function of the resolutions and the associated range:

    RESOLUTION (BITS)    MAX FREQUENCY    VALUE RANGE
           1    40000000    0 ... 1
            2    20000000    0 ... 3
            3    10000000    0 ... 7
            4    5000000    0 .. 15
            5    2500000    0 .. 31
            6    1250000    0 … 63
            7    625000    0 … 127
            8    312500    0 … 255
            9    156250    0 … 511
           10    78125    0 … 1023
           11    39063    0 … 2047
           12    19531    0 … 4095
           13    9766    0 … 8191
           14    4883    0 … 16383
           15    2441    0 … 32767

All the output pins can be used for the PWM (the pins from GPIO0 to GPIO33).
As there are 16 channels, up to 16 individual output pins can be used.
If using the M5Stack, the channels 0 and 7 are already reserved and attached to the pins 25 and 32.
In this case the channels 0 and 7 must be avoided.

To setup an output pin as a PWM output the following command must be used :

PWM.SETUP pin, channel, default_value,    [,frequency] [,resolution]

For example, to define a PWM output at 5KHz with 12 bits of resolution on the pin GPIO5 the command is :
PWM.SETUP 5, 1, 2048, 5000, 12 ‘ pin 5, channel 1, output value at 2048 (50%), 5KHz, 12 bits
As the resolution is set at 12 bits, the range will be from 0 to 4095 (hence 2048 is 50%).

To define a PWM output at 10KHz with 8 bits on the pin GPIO22, the command is :
PWM.SETUP 22, 2, 128 ‘ pin 22, channel 2, value 128 ( 50%) , freq 10 KHz (default), resolution 8 bits (default)

As soon as the command PWM.SETUP is done, the PWM output can simply be changed with the command :

PWM.OUT pin, value

For example, the command
PWM.OUT 5, 1000
Set the PWM on pin 5 at 1000.

And the command
PWM.OUT 2, 10

Set the PWM on pin 22 to 10.

To disconnect the pin from the PWM output the command is :
PWM.SETUP pin, OFF.

For example the command
PWM.SETUP 5, OFF
Disconnect the pin 5 from the PWM

NOTE for the M5stack:
The channel 0 is dedicated to the internal speaker (pin 25)
The channel 7 is dedicated to the TFT backlight (pin 32)

SERVO
This functionality exposes the ability to control RC (hobby) servo motors.
There are no special commands dedicated as the servo can simply be used by setting a PWM pin with a 50Hz frequency.
For example, the following command :
PWM.SETUP 17, 1, 150, 50, 12
Defines the pin 17 with the pwm channel 1 with a default value of 150 (frequency at 50 Hz and resolution at 12 bits).

The output can then be set with the command
PWM.OUT 17, 307‘ set servo approximately to 90°

A typical servo motor expects to be updated every 20 ms with a pulse between 1 ms and 2 ms, or in other words, between a 5 and 10% duty cycle on a 50 Hz waveform. With a 1.5 ms pulse, the servo
motor will be at the natural 90 degree position. With a 1 ms pulse, the servo will be at the 0 degree position, and with a 2 ms pulse, the servo will be at 180 degrees. You can obtain the full range of motion
by updating the servo with any value in between.

Using a 12 bits resolution (max value = 4095 for 20 msec pulse (1/50 Hz)), the theoretical values should be :
 0° -> 1 msec -> 1/20 * 4096 = 205
90° -> 1.5 msec -> 1.5/20 * 4096 = 307
180° -> 2 msec -> 2/20 * 4096 = 409

Generating Tones
This section introduces the functionality of generating tones using the PWM.TONE command.
This command provides the means to create tones using the PWM.

Syntax
The PWM.TONE command follows a concise syntax:

PWM.TONE pin, frequency [, duration_ms]

   -   pin: Selects a specific pin for tone output.
   -   frequency: Specifies the frequency of the generated tone in Hertz (Hz).
   -   duration_ms: (Optional) Defines the duration of the tone in milliseconds (ms). If omitted, the tone will play indefinitely.

Practical Examples

Example 1: Single Tone
To generate a continuous tone at 1000 Hz on pin 5, use:

PWM.TONE 5, 1000
This command establishes a steady 1000 Hz tone on pin 5.

Example 2: Timed Tone
For a tone lasting 200 ms at 2000 Hz on pin 18, apply:

PWM.TONE 18, 2000, 200
Pin 18 will produce a tone at 2000 Hz for a duration of 200 milliseconds.

Example 3: Stopping a Tone
To halt an ongoing tone on pin 5, use the following command

PWM.TONE 5, 0

Prior to using PWM.TONE, ensure proper channel setup using the PWM.SETUP command, for example using PWM.SETUP 5, 1, 0. (pin 5, channel1, default output at 0)

Be mindful of the channel's frequency range and resolution limits.
