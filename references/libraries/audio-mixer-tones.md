<!-- Annex32 manuale 2.99.29, sezione "New AUDIO Engine" (testo verbatim, immagini omesse) -->

New AUDIO Engine
This feature introduces a completely redesigned audio engine capable of playing multiple audio sources simultaneously.
It includes a multi-channel mixer, programmable tone generator, and high-quality sound output options for the enhanced dual core CPU such as the ESP32-S3 and ESP32-P4.

The new engine provides flexible hybrid playback: digital files (MP3, WAV, MOD) and synthesized tones can now be mixed together in real time.

Supported Audio Formats
   -   MP3 files – compressed audio with efficient decoding
   -   WAV files – raw PCM sound playback
   -   MOD files – tracker-style music playback
   -   Programmatically generated tones – real-time synthesized waveform generation

Each source can be routed through the mixer to any of the four available audio channels.

Audio Mixer Capabilities
The new mixer manages up to four simultaneous audio channels, allowing flexible routing and volume control.

Feature    Description

Channels    Up to 4 independent sources (0–3)

Per-channel volume control    Volume can be changed dynamically during playback

Master volume control    Controls final mixed output

Input sources    MOD, MP3, WAV, or Tone generator

Preload feature    Preload up to 10 files in memory for instant playback

Stop control    Stop one or all channels via a single command

Sample Rate Requirement (Important)
All sources mixed together must share the same sample rate.

If one file (for example, a MOD or WAV) uses a different sampling frequency, the resulting audio will be distorted or the mixer may fail.

Ensure all sound files and tone generators use the same sample rate (for example, 22050 Hz or 44100 Hz) for proper synchronization.

Output Configuration
Set up the desired output mode:

PLAY.MIXER.SETUP output [, nb_buffers=8] [, mono=0]

Output Modes
    -   0 : PDM Output (ESP32-S3 only) – high-quality audio directly from the I2S DOUT pin; a small speaker can be connected directly with no external DAC
    -   1 : I2S Output – standard stereo DAC or amplifier configuration

Playback Commands

PLAY.MIXER.MP3 filename$ [, channel=-1] [, volume=100] [, nil] [, nil] [, usepreload=1]

PLAY.MIXER.WAV filename$ [, channel=-1] [, volume=100] [, nil] [, nil] [, usepreload=1]

PLAY.MIXER.MOD filename$ [, channel=-1] [, volume=100] [, samplerate] [, bufsize] [, usepreload=1]

channel can be a value from 0 to 3
If channel = -1, the mixer automatically selects the next free channel.

Stop Playback

PLAY.MIXER.STOP [channel=-1]

channel can be a value from 0 to 3
If no argument or -1, all channels are stopped.

Tone Generator
The tone generator acts as a dedicated source feeding into the mixer and supports up to five simultaneous voices per channel.

Each voice can use a different waveform and frequency but shares the same base volume.

Tone Generator Features
    -   Up to 5 concurrent tones (voices) per generator
    -   Fully digital synthesis using lookup tables
    -   Configurable generator sample rate
    -   Each voice can have a configurable frequency, duration and waveform
    -   Global tone volume adjustable at generator or mixer level
    -   Sinus, Square, Sawtooth or Triangle selectable waveform for each voice
    -   All tones share the same sample rate as the mixer

Tone channel setup

PLAY.MIXER.TONE channel [, volume=100] [, samplerate=22050]
Sets the tone generator on a given channel, with a given volume and sample rate

Play Tones

PLAY.TONE channel, freq(Hz), duration(ms) [, voice=-1] [, wave_type=0]
Play a tone with the given parameters

Waveform Types
Value    Type

0    Sine (table-based)

1    Square

2    Sawtooth

3    Triangle

4    Sine (sinf() computed, higher CPU usage – may be deprecated)

Tones Frequency Range
Sample Rate (Hz)    Approx. Max Frequency (Hz)

22050    ~10,000

44100    ~20,000

48000    ~24,000

The generator’s amplitude and frequency are computed digitally from discrete values and sinusoidal lookup tables.

Volume Adjustment

PLAY.MIXER.VOLUME channel , volume
Sets the volume for the specified channel

PLAY.MIXER.VOLUME volume
Sets a global volume for the mixer output

Notes
    -   Mixer channel volume can be changed dynamically during playback
    -   Tone volumes share the same level for all the voices

Combining Tones and Mixer Sources
The tone generator can feed any of the four mixer channels.

With four active tone generators, it is technically possible to achieve:

Up to 20 simultaneous tones (4 channels × 5 voices each).

A typical usage could be:
    - An underground music Theme using a MOD file
    - 2 sound effects using WAV files
    - 1 sound effect using up-to 5 tones

All sources must use the same sample rate to keep them synchronized.

Preloading
Preload audio files in memory to minimize startup delay and file disk activity:

PLAY.MIXER.PRELOAD filename$
Preloads a file in a RAM slot, ready to be played

PLAY.MIXER.PRELOAD_CLEAR [slot]
Clear the corresponding RAM slot
If called without arguments, preload_clear removes all preloaded files.

Notes
   -    Preloading files consume RAM memory; consider this when preloading big wav or mp3 files
   -    There are 10 RAM slots, automatically handled by these functions

FInal Summary
Feature    Specification

Max audio channels    4

Max tone voices    5 per tone generator

Max total tones    Up to 20 (using 4 generators at the same time)

Formats supported    MP3, WAV, MOD, Tones

Dynamic volume    Yes (per mixer channel)

Tone waveform types    Sine, Square, Saw, Triangle, Sine (native)

Output types    I2S and PDM

Max preload slots    10

Sample rate requirement    All mixed sources must share the same sampling frequency

Example 1 – Play Background Music and a Tone

' Initialize the audio mixer using PDM output
PLAY.MIXER.SETUP 0
' Sets the pin 14 as PDM output
OPTION.I2S -1, -1, 14

' Start an MP3 background track on channel 0 (must be at 22050Hz sample rate)
PLAY.MIXER.MP3 "/music.mp3", 0, 80

' Set up a tone generator on channel 1
PLAY.MIXER.TONE 1, 70, 22050 ' volume at 70%, 22050 sample rate

' Play a sine tone at 440Hz (A4 note)
PLAY.TONE 1, 440, 1000

Example 2 – Mixing Multiple Channels

' Configure for I2S audio output using I2S DAC
PLAY.MIXER.SETUP 1

' Play simultaneous audio sources
PLAY.MIXER.WAV "/effect.wav", 0, 100 ' must be at 44100 Hz sample rate
PLAY.MIXER.MOD "/song.mod", 1, 80, 1024, 44100 ' 1024 buffer, 44100 sample rate
PLAY.MIXER.TONE 2, 70, 44100 ' volume at 70%, 44100 sample rate

' Add two tones simultaneously on channel 2
PLAY.TONE 2, 523.25, 500, 0, 0   ' C5
PLAY.TONE 2, 659.25, 500, 1, 1   ' E5

Example 3 – Dynamic Volume Adjustment

' Fade out channel 0 while playing music
FOR v = 100 TO 0 STEP -10
    PLAY.MIXER.VOLUME 0, v
    PAUSE 200
NEXT

' Stop all channels
PLAY.MIXER.STOP

Example 4 – Preloading Audio

' Preload and play files
PLAY.MIXER.PRELOAD "/effect.wav"
PLAY.MIXER.PRELOAD "/song.mod"

' Play preloaded files instantly

PLAY.MIXER.WAV "/effect.wav", 0, 100
PLAY.MIXER.MOD "/song.mod", 1, 80

Combining multiple sound sources and synthesized tones allows the creation of layered sound effects, interactive feedback, and seamless background music for applications such as games.
