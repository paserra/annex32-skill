<!-- Annex32 manuale 2.99.29, sezione "SI4732 Receiver Support (ATS-MINI Radio Module)" (testo verbatim, immagini omesse) -->

SI4732 Receiver Support (ATS-MINI Radio Module)
The SI4732 commands provide complete control over the ATS-MINI radio module featuring the SI4732 DSP receiver chip integrated with ESP32-S3. This support enables FM/AM/LSB/USB reception with
RDS decoding and audio processing features.

Initialization Function
SI4732.RDS_BEGIN
Description: Initializes the SI4732 chip and RDS decoder; essential before radio operations.
Arguments: None.
Return: 1 if successful, 0 if chip initialization failed.
SI4732 Commands: Power-up sequence and basic configuration.
Notes: Must be called before other SI4732 functions; returns error status for diagnostics.

Volume Control
SI4732.SET_VOLUME vol
Description: Sets the audio output volume level of the SI4732 receiver.
Arguments:
   - vol: Volume level (typically 0-63 range).
Return: None.
SI4732 Commands: rx.setVolume()

Frequency Tuning
SI4732.SET_FREQUENCY freq
Description: Tunes the receiver to the specified frequency in the current band/mode.
Arguments:
   -   freq:
             -   Target frequency in Khz when in AM mode (or LSB / USB)
             -    Target frequency in 10Khz units when in FM mode.

Return: None.
SI4732 Commands: rx.setFrequency()
Notes: Frequency must be valid for the currently selected band/mode.
Band/Mode Selection

SI4732.SET_BFO bfo_freq
Description: Sets the Beat Frequency Oscillator (BFO) offset to fine-tune Single Sideband (SSB) signals. This command is specifically used for LSB and USB modes to achieve clear voice or data reception
.
Arguments:
   - bfo_freq:
             - Frequency offset in Hz (range from -16383 to +16383)
Return: None.
SI4732 Commands: rx.setSSBBfo()
Notes:
This command is only valid and functional when the receiver is in an SSB mode (LSB or USB) .
Adjusting the BFO allows the user to shift the carrier frequency slightly to clarify the audio of SSB transmissions .

SI4732.SET_FM
Description: Switches the receiver to FM band mode.
Arguments: None.
Return: None.
SI4732 Commands: rx.setFM()

SI4732.SET_AM
Description: Switches the receiver to AM band mode.
Arguments: None.
Return: None.
SI4732 Commands: rx.setAM()

SI4732.SET_LSB
Description: Sets AM reception to Lower Side Band mode.
Arguments: None.
Return: None.
SI4732 Commands: rx.setSSB(1)

SI4732.SET_USB
Description: Sets AM reception to Upper Side Band mode.
Arguments: None.
Return: None.
SI4732 Commands: rx.setSSB(2)

Tuning scan

SI4732.SET_LIMITS min_freq, max_freq, spacing
Description: Configures the frequency boundaries and channel spacing for automated seek operations. The command automatically applies the limits and optimal sensitivity thresholds based on whether
the receiver is currently in FM or AM mode .
Arguments:
    - min_freq: The lower frequency boundary for the seek operation .
    - max_freq: The upper frequency boundary for the seek operation .
    - spacing: The frequency step/interval between channels during the seek process
             - AM mode: Step in kHz (Default is 10) .
             - FM mode: Step in 10kHz units (e.g., 10 = 100 kHz spacing) .
Return: None.
SI4732 Commands: rx.setSeekFmLimits(), rx.setSeekFmSpacing(), rx.setSeekAmLimits(), rx.setSeekAmSpacing()
Notes:
   - For FM Seek, valid spacing values are typically 5 (50 kHz), 10 (100 kHz), and 20 (200 kHz) .
   - This command automatically optimizes seek sensitivity by lowering the default RSSI and SNR thresholds, allowing the receiver to stop on weaker stations .
   - Ensure you have selected the desired band (using SI4732.SET_FM or SI4732.SET_AM) before calling this command, as the internal logic branches based on the active mode .

SI4732.SEEK direction, wrap
Description: Starts an automatic seek process to find the next available station that meets the configured RSSI and SNR thresholds. This function is available for FM and AM modes but is not supported in
SSB mode .
Arguments:
   -   direction: Determines the search direction:
             - 1 = Seek Up (increasing frequency) .
             - 0 = Seek Down (decreasing frequency) .
   - wrap: Determines the behavior at band limits:
             - 1 = Wrap (start over from the opposite end of the band) .
             - 0 = Halt (stop searching when the band limit is reached) .
Return: None.
SI4732 Commands: rx.seekStation()
Notes:
   - Before calling this command, ensure you have set the desired search boundaries and sensitivity using SI4732.SET_LIMITS .
   - To stop an active seek operation manually, you can use the SI4732.GET_FREQUENCY(1) command .
   - This function will not perform any action if the receiver is currently in LSB or USB (SSB) modes .

Signal Processing
SI4732.SET_AVC avc
Description: Sets Automatic Volume Control (AVC) threshold for audio compression.
Arguments:
   - avc: AVC level from 12 to 90 in steps of 2.
Return: None.
SI4732 Commands: rx.setAvcAmMaxGain()

SI4732.SET_BANDWIDTH bw_index
Description: Selects the receiver bandwidth/filter for current mode.
Arguments:
   - bw_index: Bandwidth index (narrow/wide selection).
Return: None.
SI4732 Commands: rx.setFmBandwidth(), rx.setBandwidth(), rx.setSSBAudioBandwidth(), rx.setSSBSidebandCutoffFilter()

SI4732.SET_FMDEEMPHASIS country
Description: Configures FM de-emphasis time constant for regional standards.
Arguments:
   - country: 1 = EU (50µs), 2 = USA (75µs).
Return: None.
SI4732 Commands: rx.setFMDeEmphasis()
Audio Control

SI4732.SET_AUDIOMUTE val
Description: Mutes or unmutes the audio output.
Arguments:
   - val: 1 = mute, 0 = audio on.
Return: None.
SI4732 Commands: rx.setAudioMute()

SI4732.SET_SOFTMUTE attenuation
Description: Configures soft mute threshold to reduce noise on weak signals.
Arguments:
   - attenuation: Soft mute attenuation level.
Return: None.
SI4732 Commands: rx.setAmSoftMuteMaxAttenuation().
RDS Configuration
SI4732.RDS_INIT bleth_a, bleth_b, bleth_c, bleth_d
Description: Initializes the RDS decoder and sets the block error thresholds for storing data in the RDS FIFO. This function determines how strictly the receiver filters RDS groups based on detected bit
errors .
Arguments:
   -   bleth_a: Block Error Threshold for BLOCK A .
   -   bleth_b: Block Error Threshold for BLOCK B .
   -   bleth_c: Block Error Threshold for BLOCK C .
   -   bleth_d: Block Error Threshold for BLOCK D .
Threshold Values:
   - 0: No errors allowed .
   - 1: 1–2 bit errors detected and corrected .
   - 2: 3–5 bit errors detected and corrected .
   - 3: Uncorrectable; store group regardless of errors .
Return: None.
SI4732 Commands: rx.RdsInit(), rx.setRdsConfig()
Notes:
For a high-quality data stream where no uncorrected errors are permitted, use thresholds 2, 2, 2, 2 .
To receive all possible data regardless of signal quality, use thresholds 3, 3, 3, 3 .
Setting thresholds to 0, 0, 0, 0 will only store groups that are perfectly received with zero bit errors .

SSB Patch
SI4732.LOAD_PATCH
Description: Loads the USB firmware patch required for full SI4732 functionality including SSB/RDS.
Arguments: None.
Return: None.
SI4732 Commands: rx.loadPatch()

Status Functions
SI4732.GET_FREQUENCY [(cancel)]

Description: Returns the currently tuned frequency and optionally stops an active frequency seek operation.
Arguments: cancel (optional):
           - 1 → Stop the active seek phase immediately.
           - 0 → Do not stop the seek phase (default).
Return: Current frequency in kHz.
SI4732 Commands: rx.getFrequency()

SI4732.GET_RSSI
Description: Returns the Received Signal Strength Indicator.
Arguments: None.
Return: RSSI value in dBµV (0–127 dBμV).
SI4732 Commands: rx.getCurrentReceivedSignalQuality, rx.getCurrentRSSI()

SI4732.GET_SNR
Description: Returns the current Signal-to-Noise Ratio.
Arguments: None.
Return: SNR value in dB (0–127 dB).
SI4732 Commands: rx.getCurrentSNR()

SI4732.GET_STEREO
Description: Returns stereo detection status.
Arguments: None.
Return: 1 if stereo signal detected, 0 if mono.
SI4732 Commands: rx.getCurrentPilot()

RDS Data Functions
SI4732.RDS_PI
Description: Returns the RDS Program Identification code.
Arguments: None.
Return: 16-bit PI code.
SI4732 Commands: rx.getRdsPI()

SI4732.RDS_PROGRAMTYPE
Description: Returns the RDS Program Type identifier.
Arguments: None.

Return: Program type code (News, Pop Music, etc.).
SI4732 Commands: rx.getRdsProgramTypeX()

RDS String Functions
SI4732.RDS_STATION$
Description: Returns the RDS station name (PS - Program Service name).
Arguments: None.
Return: Station name string.
SI4732 Commands: rx.getRdsStatus(), rx.getRdsStationName()

SI4732.PROGRAM_INFO$
Description: Returns the RDS program information (RT - Radio Text).
Arguments: None.
Return: Program info/radio text string.
SI4732 Commands: rx.getRdsVersionCode() ? rx.getRdsText2B() : rx.getRdsText2A()

SI4732.RDS_TIME$
Description: Returns the RDS-synchronized time and date.
Arguments: None.
Return: Formatted time string from RDS CT (Clock Time).
SI4732 Commands: rx.getRdsTime()

AN332: Si47xx Programming Guide
