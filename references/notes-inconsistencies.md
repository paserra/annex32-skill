# Internal inconsistencies in manual 2.99.29 (checked against the text)
When two places in the manual disagree, do not pick one silently: write a comment in the code and ask for a test on the real module.

1. **PWM.OUT**. The chapter "Hardware interfaces / PWM" (hardware/02-pwm-servo.md) uses `PWM.OUT pin, value` (e.g. `PWM.OUT 5, 1000` = pin 5). The command summary (reference/commands.md) gives `PWM.OUT chan, value` with "chan from 0 to 15" and a default maximum value of 255. The servo examples use the pin number (`PWM.OUT 17, 307`).
2. **NEOSCROLL.SETUP**. The chapter (hardware/neoscroll-ws2812-matrix.md) describes `NEOSCROLL.SETUP nb_devices, nb_lines, pin [,layout] [,width, height, orientation]`; the command summary gives the older form `NEOSCROLL.SETUP nb_devices, pin [,serpentine]`.
3. **PWM.TONE** is described in the PWM chapter but is missing from the command summary.
4. Examples contain typographic apostrophes (‘ ’) and spaces added by the page layout: in real code the comment mark is `'` and hexadecimal constants are written `&hFF`. Always check quote characters before proposing code.
5. In the summary tables (reference/commands.md) the left column is the syntax and the right column is the description; extraction put them on the same line separated by spaces.
6. The manual's images (wiring diagrams, screenshots, ESP-NOW topologies) are not included: for physical connections, point to the manual.
