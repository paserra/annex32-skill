<!-- Annex32 manuale 2.99.29, sezione "SOUND PLAYER" (testo verbatim, immagini omesse) -->

SOUND PLAYER
Annex provides the functionality to play WAV and MP3 sound directly from disk (FATFS or SD card).
The mp3 streaming from the web is also supported permitting to play Web Radios.
As the ESP-32 is equipped with a dual core CPU, this activity is done in parallel and does not impact the overall performance of Annex-32.
The sound output can be sent to the internal speaker (in particular for the m5stack) or to an external I2S DAC.
Look at the previous chapters for more details on the sound output.

To play sounds, the command available is PLAY.xxx

Before using this command, the sound output must be set as below :

PLAY.SETUP dest [,buffer], [mono]
If ‘dest’ is 0 is the output will be sent to the GPIO25 and 26 ( and the internal speaker for the M5stack)
If ‘dest’ is 1 is the output will be sent to the external DAC
If ‘dest’ is 2 is the output will be sent to the GPIO25 and 26 ( and the internal speaker for the M5stack) but using the PDM mode
The optional argument ’buffer’ defines the size of the memory block allocated as an output buffer.
Its value is 8 by default and can be increased up to 64.
Increasing the size of the buffer will permit to reduce some glitches that may occur in case of strong WiFi activity.
The optional argument ‘mono’, if set to 1, set the output in mono mode (useful for single channel speaker)
If the command PLAY.SETUP is run without arguments, the sound is sent by default to the internal speaker.

To play mp3 files, the command is :

PLAY.MP3 mp3file$
Example

PLAY.MP3 "/mp3/MyMusic.mp3"

To play wav files, the command is:

PLAY.WAV wavfile$
Example
PLAY.WAV "/wav/MySound.wav"

The position (the time) of the sound played can be controlled using the command

PLAY.SEEK pos
using a value from 0 (beginning) to 100 (end).
Example
PLAY.SEEK 50 position the sound at the middle of its length (50%)
PLAY.SEEK 0 rewind the sound

The function

PLAY.POS
returns the current position of the file from 0 (beginning) to 100 (end)
Example:
print PLAY.POS

It is also possible to play mp3 streaming web radios with the command

PLAY.STREAM streaming_url$ [,buffer] [,disable_id3] [,use_http10] [,show_buffer] [,preload_time]
Example:
PLAY.STREAM "http://91.121.159.124:8000/eko-des-garrigues-128k.mp3"

To avoid glitches, the stream is buffered locally using a buffer of 20 Kbytes.
This can eventually be increased to improve the performance of the streaming, in particular with ESP32 modules that include the PSRAM.
Example:
PLAY.STREAM "http://audio4.nemostream.tv:8011/autodj", 50000

To avoid glitches, the stream is preloaded in the buffer for 4 seconds or until it reaches the 80% of the allocated size; the optional argument ‘preload_time’ can be used to modify this time.
It is important to note that streams using https:, require more memory and more CPU power to process the encrypted data. In this case, it is recommended to use modules with PSRAM and set a big buffer
size ( at least 150000, for example).

The optional argument ‘disable_id3’ disables the parsing of the metadata included in the stream. This is particularly useful for high rate streams that uses massively the cpu (generating a lot of glitches)

The optional argument ‘use_http10’ is useful for streams that still uses the HTTP 1.0 protocol
Example:
PLAY.STREAM "http://icecast.radiofrance.fr/franceinter-lofi.mp3", 50000,,1

The optional argument ‘show_buffer’ will show how the buffer is managed and can be useful for debug

The sound is always played in the background, even if the program is stopped, until the end of the file (or forever for the web radios).

As the sound is played in the background, the function

PLAY.ISPLAYING
returns the following values :

VALUE    DESCRIPTION

0    The sound is stopped

1    The mp3 file is playing

2    The wav file is playing

To stop playing, the command is :

PLAY.STOP

The volume can be changed with the command:

PLAY.VOLUME vol
‘vol’ is by default 100 and represents the full volume (100%).
In case of sound files recorded with low volume, it is also possible to specify a value greater than 100.
Take into account that the output audio will saturate if the value is too high.

Example
PLAY.VOLUME 50 ‘set the sound at 50% of normal volume.

A new feature has been included that enables the creation of a VU meter for the left and right channels.
The functions

PLAY.VU_L
and

PLAY_VU_R
return the average value of the sound currently playing for the left and right channel.
These functions return a value between 0 and 32767.
This value is computed with the average of the last 1024 samples of the sound currently playing.
This can be eventually changed using the function

PLAY.VU_AVERAGE value
It must be noted that this value must be converted in logarithmic scale before being used as a vu meter.

Metadata Decoding from Mp3 and streaming
Annex includes another functionality that automatically extracts the metadata information from the media playing.
The metadatas are information that are included inside the stream of data and contain useful information such as the title of the song, the artist, the name of the radio station, etc.
These are usually named ICY for the web radios and ID3 for the mp3 files.
As this information is “async” because it can arrive at any time during the listening, another event has been included for this purpose.
The name of this event is

ONPLAY label
and it simply jumps at the label specified as soon as a play event occurs.

Is then possible to read the information received using the function

play.message$
This function returns a message in the form of metaname=value
Example Artist=Police and Title=Roxanne

The following “metadata” information are implemented

Name    DESCRIPTION    Group

Title    The title of the song currently played    mp3

Artist    The mp3 file is playing    mp3

SiteName    Name of the web radio    Web radio

Genre    Genre of the web radio    Web radio

StreamTitle    The title of the song currently played    Web radio

Bitrate    Bitrate (in Kbs) of the web radio    Web radio

Another “special” metadata is also included that is raised when the mp3 song is over.
In this case play.message$ returns Status=end
This is useful to indicate to switch to the next song when using Annex as an mp3 file player.

SPEECH SYNTHESIS with vintage C64 SAM speaker
Annex integrates SAM, a port of the reverse-engineered speech synthesizer Software Automatic Mouth (SAM)
Sam is a very small Text-To-Speech (TTS) program written in C, that runs on most popular platforms. It is an adaptation to C of the speech software SAM (Software Automatic Mouth) for the Commodore
C64 published in the year 1982 by Don't Ask Software (now SoftVoice, Inc.). It includes a Text-To-Phoneme converter called reciter and a Phoneme-To-Speech routine for the final output. It is so small that it
also works on embedded computers.
The sound output and the volume follow the same rules defined in the previous chapter

To use it, the command is:

PLAY.SPEAK “message” [, phonetic]
Example
PLAY.SPEAK “The quick brown fox jumps over the lazy dog”

Using an optional parameter “phonetic” to 1, it is possible to use the synthesys in phonetic mode

This table lists the phonemes available:

VOWELS    VOICED CONSONANTS
IY    f(ee)t    R    red
IH    p(i)n    L    allow
EH    beg    W    away
AE    Sam    W    whale
AA    pot    Y    you
AH    b(u)dget    M    Sam
AO    t(al)k    N    man
OH    cone    NX    so(ng)
UH    book    B    bad
UX    l(oo)t    D    dog
ER    bird    G    again
AX    gall(o)n    J    judge
IX    dig(i)t    Z    zoo
ZH    plea(s)ure
DIPHTHONGS    V    seven
EY    m(a)de    DH    (th)en
AY    h(igh)
OY    boy
AW    h(ow)    UNVOICED CONSONANTS
OW    slow    S    Sam
UW    crew    Sh    fish
F    fish
TH    thin
SPECIAL PHONEMES    P    poke
UL    sett(le) (=AXL)    T    talk
UM    astron(omy) (=AXM)    K    cake
UN    functi(on) (=AXN)    CH    speech
Q    kitt-en (glottal stop)    /H    a(h)ead

The complete documentation of the original SAM can be found here :
http://www.retrobits.net/atari/sam.shtml

SPEECH SYNTHESIS using google translate
Annex32 implements a feature permitting speech texts using the voice synthesis available in google translate.
Obviously this feature requires the module to be connected to the internet.
The command is

PLAY.VOICE "message", "language" [, "filename"] [, action]
Example:
PLAY.VOICE "Hello World with Annex 32", "en" 'speech this text in english

The voice sound (in mp3 format) is first downloaded locally to the local disk then is played using the internal MP3 player. By default the sound is saved as /_voice.mp3 but the name can be changed using
the optional parameter "filename".
This permits to “reuse” these saved “speech” files at a later time, simply playing them like regular mp3 files.
This is particularly useful because the voice download process is not immediate (it takes a few seconds).

The last optional parameter (action) can be used to modify the default behaviour as defined below :

   VALUE    DESCRIPTION
     0    Stop a sound in progress and speech
 1 (default)    Waits for the end of the sound in progress and then speech
         2    Simply save the sound as file on the disk

The message should be limited to less than 200 characters.
The language should be any valid google language code:

PLAY.VOICE "Hello World with Annex 32", "en" 'standard English British
PLAY.VOICE "Hello World with Annex 32", "en-US" ' US (American) English
PLAY.VOICE "Benvenuti in Annex 32", "it" ' Italian
PLAY.VOICE "Bonjour avec Annex 32", "fr" ' French
PLAY.VOICE "Bonjour avec Annex 32", "fr-CA" ' French Canadian

The complete list of google “language codes” can be found here :
https://cloud.google.com/text-to-speech/docs/voices

SPEECH SYNTHESIS using voiceRSS free service
Annex32 implements a feature permitting speech texts using the voice synthesis using the free service provided by voiceRSS (http://www.voicerss.org).
Before using this service it is necessary to register and get your API key.
The command is

PLAY.voiceRSS "message", "language", "key" [, "filename"] [, action]
Example:
key$ = "7c39b2b5d21b4bd4bd23782a15384512"
PLAY.voiceRSS "Hello World with Annex 32","en-gb", key$ 'standard English British

The voice sound (in mp3 format) is first downloaded locally to the local disk then is played using the internal MP3 player. By default the sound is saved as /_voice.mp3 but the name can be changed using
the optional parameter "filename".
This permits to “reuse” these saved “speech” files at a later time, simply playing them like regular mp3 files.
This is particularly useful because the voice download process is not immediate (it takes a few seconds).

The last optional parameter (action) can be used to modify the default behaviour as defined below :

   VALUE    DESCRIPTION
     0    Stop a sound in progress and speech
 1 (default)    Waits for the end of the sound in progress and then speech
       2    Simply save the sound as file on the disk

The language should be any valid language code defined in the API here http://www.voicerss.org/api/
key$ = "7c39b2b5d21b4bd4bd23782a15384512"
PLAY.voiceRSS "Hello World with Annex 32", "en-gb", key$'standard English British
PLAY.voiceRSS "Hello World with Annex 32", "en-us", key$ ' US (American) English
PLAY.voiceRSS "Benvenuti in Annex 32", "it-it", key$ ' Italian
PLAY.voiceRSS "Bonjour avec Annex 32", "fr-fr", key$ ' French
PLAY.voiceRSS "Bonjour avec Annex 32", "fr-ca", key$ ' French Canadian

Other parameters (such as the voice, the sample rate, the speed, ..) can be passed inside the language field (see below for the sample rate).
PLAY.voiceRSS "Hello World with Annex 8", "en-gb&f=8khz_16bit_mono", key$

By default the mp3 file is requested with 22khz_16bit_mono resolution.

check this page for more information about all the other optional parameters
http://www.voicerss.org/api/
