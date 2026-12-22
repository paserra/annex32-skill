<!-- Annex32 manuale 2.99.29, sezione "COUNTERS" (testo verbatim, immagini omesse) -->

COUNTERS
This functionality exposes two counters that permit counting pulses from any input pin.
Additionally, each counter can also return the time occurred between consecutive pulses (period); this is useful as this will permit to determine the frequency of low frequency signals simply taking its
reciprocal
(f = 1 / period).
These counters are not based on H/W but are managed using processor interrupts, so the input frequency should be limited to around 10 Khz.
It is possible to define when the pulse is counted (on Rising Edge, on Falling Edge, on Change).
The “on Change” is particularly interesting when associated with low frequency measurement as it will permit to double the number of pulses.
Before using the counters, the input pin must be set as INPUT using the command PIN.MODE.
To start to use the counters, the following command is available:
COUNTER.SETUP cnt, pin [,mode]
where:
‘cnt’ defines which counter (1 or 2)
‘pin’ defines the input pin (can be any valid pin except GPIO16)
‘mode’ can be 1 (rising edge), 2 (falling edge) or 3 (change). If not specified, the mode change is enabled.

Example:
PIN.MODE 12, INPUT ‘defines the pin GPIO12 as INPUT
COUNTER.SETUP 1, 12, 1 ‘ Counter 1 using pin GPIO12, count on Rising Edge

The pulses counted can be read using the function COUNTER.COUNT(cnt).
The period between 2 consecutive pulses can be read using the function COUNTER.PERIOD(cnt).

Example:
print COUNTER.COUNT(1) ‘print the pulses counted from the counter 1
print COUNTER.PERIOD(1) ‘print the period from the counter 1

FInally the counters can be reset with the command COUNTER.RESET cnt

Example:
COUNTER.RESET 1 ‘ reset the counter 1

ROTARY ENCODER
The COUNTER functions provide support for rotary encoder hardware connected to ESP32 GPIO pins. These functions handle debouncing, quadrature decoding, and pulse counting for precise navigation
control.
Initialization
ENCODER.SETUP pin1, pin2 [,mode]
Description: Initializes the rotary encoder with the specified GPIO pins and optional decoding mode.
Arguments:
   -   pin1: First encoder pin (GPIO number, typically A phase).
   -   pin2: Second encoder pin (GPIO number, typically B phase).
   -   mode (optional): Decoding mode:
          - 0 = Single quadrant (basic decoding)

            -   1 = Half quadrant (x2 resolution)
            -   2 = Full quadrant (x4 resolution)

    -   Return: Always 0 (success).
        Notes: Call this once before using other encoder functions. Pins 18/19 example shown below.

Operations
ENCODER.COUNT
Description: Returns the current accumulated pulse count from encoder rotation.
Arguments: None.
    -   value: None.
    -   Return: Integer pulse count (positive for clockwise, negative for counter-clockwise).
        Notes: Count increases/decreases based on rotation direction and selected mode resolution.

ENCODER.RESET
Description: Resets the encoder pulse counter to zero.
Arguments:
    -   value: None.
    -   Return: Always 0 (success).

ENCODER.SETVALUE value
Description: Sets the encoder counter to an absolute value (useful for initialization or menu position sync).
Arguments:
    -   value: New absolute counter value.
    -   Return: Always 0 (success).

ENCODER.SETFILTER value
Description: Sets the encoder signal debouncing filter threshold.
Arguments:
    -   value: Filter threshold from 0 (no filtering) to 1023 (maximum filtering).
    -   Return: None.
        Notes: Higher values reduce bounce but may slow encoder response.

Example
This example initializes encoder on pins 19/18 and logs the pulse count every
   'Rotary encoder example    second.
   wlog encoder.setup 18, 19
   timer0 1000, count    Notes:
   wait    - Encoder direction: Clockwise rotation produces positive counts, counter-clockwise
produces negative.
   count:    - Higher mode values (1,2) increase sensitivity/resolution.
   t = millis    - Always call ENCODER.SETUP before other functions.
   wlog encoder.count    - Filter value balances responsiveness vs. noise rejection based on your encoder
   return    hardware quality.
