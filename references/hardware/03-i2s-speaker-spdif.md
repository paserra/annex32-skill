<!-- Annex32 manuale 2.99.29, sezione "I2S BUS" (testo verbatim, immagini omesse) -->

I2S BUS
I²S (Inter-IC Sound), is an electrical serial bus interface standard used for connecting digital audio devices together. It is used to communicate PCM audio data between integrated circuits in an electronic
device.
The I²S bus separates clock and serial data signals, resulting in a lower jitter than is typical of communications systems that recover the clock from the data stream.
Despite the name similarity, I²S is unrelated to the bidirectional I²C (I2C) bus.

The bus consists of three lines:
Bit clock line
    - Typically called "bit clock (BCLK)". PIN GPIO5
Word clock line
    - Typically called "left-right clock (LRCLK)" or “Word Select (WSEL)”. PIN GPIO26
Data line
    - Typically called "serial data (SD)". Can also be called (SDIN, SDOUT or DATA). PIN GPIO2

The typical use of the I2S is to connect an external DAC to provide a High Quality stereo sound output.

Using the PLAY.xxx commands, it will be possible to play MP3 and WAV files directly from the disk.

Any generic I2S DAC can be used.
Annex32 has been successfully tested with the PC5102A and the UDA1334A

UDA1334A I2S DAC

PCM5102A I2S DAC

NOTE:
This module requires the following setting (solder joints)
Component side:
Next to the sck connection
Back side:
1 set to L
2 set to L
3 set to H
4 set to L

Important:
The module should be supplied with 5V (at 3.3V generally works but could have some issues)
In some cases, it is required to wire FMT to Gnd and Xmt to 3v3 to make it work.

It is now also possible to use the CODEC ES8388 using the command OPTION.ES8388

SPEAKER OUTPUT
The M5stack contains an internal speaker connected, via an audio amplifier, to the pin GPIO25.
This permits the generation of audio signals using the internal 8 bits DAC.
Using the PLAY.xxx commands, it will be possible to play MP3 and WAV files directly from the disk.

It is possible to connect an earphone directly on the output between the pin GPIO25 and the ground but the best is to connect a little audio amplifier.

NOTE: it is recommended to put a capacitor ( ~100nF) between the GPIO25 and the audio amplifier in order to remove the DC component from the audio signal.

SPDIF OUTPUT
It is also possible to generate the sound using a SPDIF output, in both cable or fiber optic format.
For that simple define the
PLAY.SETUP 3, [buff_size, mono]
The pin for the output is the one defined for the I2C_ Dout
