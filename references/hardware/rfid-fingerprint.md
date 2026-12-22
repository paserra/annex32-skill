<!-- Annex32 manuale 2.99.29, sezione "RFID MFRC522 RFID cards reader" (testo verbatim, immagini omesse) -->

RFID MFRC522 RFID cards reader
A RFID card/key reader module based on the chipset MFRC522 can be connected to the module using the SPI Interface. These modules are very cheap and available on Ebay at less than 2€.

These modules enable to read/write these kind of devices, also easily available and very cheap

These devices are based on a chip manufactured by NXP (MIFARE 1K) that contains 1KBytes of memory.
Each device has a 4 bytes identifier (NUID) that is unique and cannot be modified.
For this reason this NUID is normally used as a simple way to identify the device.
For more secured applications, personal data can be written on the device and secured using passwords.
For more information, there is a nice article on that subject here and the datasheet of the card here
Annex implements all the functions permitting reading and writing these devices.

The module must be connected using the SPI bus as below:

The pin RST can be eventually left unconnected or put to +3.3V.

To start using the module, it must be setup using the function RFID.SETUP(CS_pin, RST_pin)
Example:
ret = RFID.SETUP(15, 0)
Note: if the RST pin is left unconnected, it can be replaced by -1 in the function

This function returns a value following the table below :

    VALUE    REASON
       0    Failed
      18    Counterfeit chip
      136    Clone
      144    Version 0.0
      145    Version 1.0
      146    Version 2.0

      255    Failed

Then it is possible to set the gain (sensitivity) of the module with the function RFID.SETGAIN(gain)
By default the gain is 4 and can range from 0 (minimum) to 7 (maximum)
Example:
ret = RFID.SETGAIN(7)
This function returns the value set or another value in case of error.

Another event, ONRFID , has been included to determine when a device is detected.
All the actions related to the card (read / write), must be done inside this event
Example
ONRFID card_detected

When this event occurs, the following functions are available :
RFID.NUID$ that returns the NUID of the card detected (ex. CD788821)
Example:
nuid$ =    RFID.NUID$

RFID.TYPE$ that returns the type (model) of the card detected (typically MIFARE 1KB )

Example:
type$ =    RFID.TYPE$

It can return any of the following values:
TYPE
PICC compliant with ISO/IEC 14443-4
              PICC compliant with ISO/IEC 18092 (NFC)
MIFARE Mini, 320 bytes
MIFARE 1KB
MIFARE 4KB
MIFARE Ultralight or Ultralight C
MIFARE Plus
MIFARE DESFire
MIFARE TNP3XXX
SAK indicates UID is not complete.
Unknown type

Example:
'MRFC522 RFID CARD READER DEMO
print "Setup", hex$(rfid.setup(15, 0))
print "SetGain", rfid.setgain(7)
'define the RFID event
ONRFID card_detected
wait

card_detected:
print "card detected"
print "Type", rfid.type$
print "NUID", rfid.nuid$
return

In addition to the function described above, there are also other “advanced” functions.
These enable you to read and write blocks on the card.
Each block is 16 bytes long and the card (MIFARE 1K) contains 64 blocks.
The memory is organised into 16 sectors of 4 blocks each.

To note that :
  - The sector 0 is read only as it contains the NUID that cannot be changed
  - The sector 3, 7, 11, 15, 19, 23, 27, 31, 35, 39, 43, 47, 51, 55, 59, 63 have a special function and should not be written; in particular they contain the passwords.
  - Writing and reading to the card requires a password (6 bytes) that, by default, is set to FFFFFFFFFFFF; this must be known and cannot be extracted from the card.
  -
So the first “advanced” function is RFID.SETKEY that permit to define another password if the card doesn’t use the default FFFFFFFFFFFF
Example:
ret = RFID.SETKEY("A1B2C3D4E5F6")
The function returns 1 if OK or 0 in case of non valid password
Important : this function set the key that is valid for all the blocks of the same sector (i.e. the blocks 4 to 7).

Then, the function RFID.READ$(block [,key_b]) can be used to read a block of 16 bytes.
The result will be a string like “010102030405060708090A0B0C0D0E0F” or a message indicating that an error is occurred :

  MESSAGE    REASON
Error during the authorisation phase.
Auth Failed
Probably the password is not valid
Error during the reading phase.
Read Failed
Probably the card has been moved too far from the reader

Important: The KEY A is selected by default but the KEY B can be selected putting a ,1 extra argument in the function RFID.READ$ (example RFID.READ$(block, 1)

If the card stops responding or answers with an error, it is required to remove the card from the reader and then bring it closer.
To avoid this action, use the function RFID.RESET or the function RFID.AWAKE to reset the reader.
This is particularly useful when reading using a wrong KEY as these functions reset the module and enable it to retry again with another KEY.

Last function is RFID.WRITE(block, data$) that can be used to write a block of 16 bytes.
block must be a number from 0 to 63 and data$ a string like “010102030405060708090A0B0C0D0E0F”
The function returns the following error values:

MESSAGE    REASON
     0    No error
Error during the authorisation phase.
     1    Probably the password is not valid
     2    Error during the writing phase.

Probably trying to write into a read only block or the content to be
written is not valid

Writing NUID for UID changeable card (4 byte UID version)
In general, the standard MIFARE RFID modules have a unique NUID identifier that cannot be changed.
However, there exist some special “chinese” modules that enable the feature to set an arbitrary NUID.
For that, the special function RFID.SETNUID(NUID$) can be used for this purpose where NUID$ represents an 4 bytes hex code
Example:
ret = RFID.SETNUID("AABBCCDD")
The function returns 1 if OK or 0 in case of error

Important : this function works only for UID changeable cards

Fingerprint Sensor AS608
The AS608 fingerprint sensor module is an integrated optical fingerprint reader capable of capturing, processing, and storing fingerprint data directly within the device. It combines a high-resolution optical
imaging system with an internal DSP (Digital Signal Processor) to extract and compare fingerprint features automatically.

This compact module is widely available at very low cost (typically under 10 € on online marketplaces such as AliExpress or eBay) and can easily be integrated with Annex for embedded projects such as
access control systems, secure locks, or identification terminals.

The AS608 module communicates using a standard UART serial interface, allowing easy connection to any ESP32-based boards. Its internal flash memory can store up to 127 – 300 fingerprint templates,
depending on the model, and supports operations like enrolling, searching, deleting, or verifying fingerprints without requiring an external processor.

Each fingerprint template is internally assigned an index number, making it possible to identify users and manage the database programmatically. For improved flexibility, the module also provides functions
to adjust security levels, control the integrated LED, or upload raw fingerprint images for diagnostic or visualization purposes.

The AS608 is based on a chipset series manufactured by ZFM/NITGEN/ADH Technology, which follows the standard communication protocol defined in the Fingerprint Sensor Module User Manual.
All related functions for initialization, image capture, template generation, model management, searching, and related database operations are implemented within the FINGER module of Annex.

The wiring is quite simple: connect the power supply to V+ and GND, then connect the TX and RX pins to any available pins on the module. In the example provided in this chapter, pins 7 and 8 are used.

Introduction
The FINGER module provides a high-level interface to control the AS608 fingerprint sensor.
Each function returns an integer indicating the status of the operation.
Return Code    Meaning

0    Operation successful

≠0    Error or specific status code from the sensor

Most common return codes

Code    Hex Code    Description

0    0x00    Instruction executed successfully or operation completed.

1    0x01    Data packet reception error; transmission corrupted or incomplete.

2    0x02    No finger detected on the sensor.

3    0x03    Failed to capture fingerprint image.

8    0x08    Fingerprint comparison failed; fingerprints do not match.

9    0x09    No matching fingerprint found in the database.

10    0x0A    Feature merging failed while creating the fingerprint model.

23    0x17    Finger moved insufficiently or remained stationary between image captures.

Refer to the table attached at the end of the chapter for the full list of error codes.

Initializing the Fingerprint Sensor
FINGER.BEGIN(tx_pin, rx_pin[, baud])
Initializes serial communication with the fingerprint sensor.

Arguments
     -   tx_pin: Serial TX pin.
     -   rx_pin: Serial RX pin.
     -   baud: (optional) Baud rate between 9600 and 115200. Default is 57600 baud. The value must be a multiple of 9600.
Return values

   -   0 – Sensor detected and initialized.
   -   1 – Sensor not found or not responding.
Example
WLOG FINGER.BEGIN(7, 8)
WLOG FINGER.BEGIN(7, 8, 115200)

Clearing the Database
FINGER.EMPTY
Erases the entire fingerprint database stored in the sensor’s memory.

Return values
   -   0 – Database cleared successfully.
   -   ≠ 0 – Error while clearing.
Example
WLOG FINGER.EMPTY

Getting Sensor Parameters
FINGER.GETPARAM
Prints internal sensor parameters (status_reg, system_id, capacity, security_level, device_addr, etc.) to the serial output.

Return values
   -   0 – Read successful.
   -   ≠ 0 – Communication error.
Example
WLOG FINGER.GETPARAM

Controlling the LED
FINGER.SETLED(mode)
Turns the sensor’s integrated LED on or off.

Arguments
   -   mode: 1 = turn on / 0 = turn off.
Return values
   -   0 – LED command executed.
   -   ≠ 0 – Execution error.
Example
WLOG FINGER.SETLED(1)
WLOG FINGER.SETLED(0)

Adjusting Baud Rate
FINGER.SETBAUD(baud)
Changes the serial communication speed between the microcontroller and the sensor.

Arguments
   -   baud: Speed must be between 9600 (9600×1) and 115200 (9600×12).
Return values
   -   0 – Baud rate successfully changed.
   -   ≠ 0 – Invalid or out-of-range value.
Example
WLOG FINGER.SETBAUD(57600)
WLOG FINGER.SETBAUD(115200)

Setting Security Level
FINGER.SETSECURITY(level)
Defines the security level for fingerprint matching precision.

Arguments
   -   level: Integer from 1 to 5 (higher = more strict).
Return values
   -   0 – Security level set successfully.
   -   ≠ 0 – Invalid configuration.
Example
WLOG FINGER.SETSECURITY(3)

Capturing an Image
FINGER.GETIMAGE
Instructs the sensor to capture a fingerprint image.

Return values
   -   0 – Image captured successfully.
   -   2 – No finger detected.
   -   ≠ 0 – Capture or communication failure.
Example
WLOG FINGER.GETIMAGE

Generating a Template
FINGER.GENCHAR(buffer)
Converts the captured image into a character file (template).

Arguments
   -   buffer: Choose buffer 1 or 2.

Return values
   -    0 – Conversion successful.
   -    ≠ 0 – Bad image quality or conversion failed.
Example
WLOG FINGER.GENCHAR(1)

Creating a Fingerprint Model
FINGER.CREATEMODEL
Combines the two template buffers into one fingerprint model.

Return values
   -    0 – Model created successfully.
   -    ≠ 0 – Mismatch or internal error.
Example
WLOG FINGER.CREATEMODEL

Storing a Model
FINGER.STOREMODEL(index)
Stores the fingerprint model in the sensor’s internal memory at the specified index.

Return values
   -    0 – Model stored successfully.
   -    ≠ 0 – Write error or invalid index.
Example
WLOG FINGER.STOREMODEL(4)

Deleting a Model
FINGER.DELETEMODEL(index)
Deletes a stored fingerprint at the given index.

Return values
   -    0 – Model deleted.
   -    ≠ 0 – Error or invalid index.
Example
WLOG FINGER.DELETEMODEL(2)

Counting Stored Models
FINGER.GETMODELCOUNT
Returns the total number of stored fingerprints.

Return values
   -    ≥ 0 – Number of enrolled fingerprints.
   -    < 0 – Read error. The same error codes meaning are valid but with the negative sign
Example
WLOG FINGER.GETMODELCOUNT

Getting Model Index Table
FINGER.GETINDEXTABLE(page)
Retrieves the index table for the given memory page.

Arguments
   -    page: Page number (0–1).
Return values
   -    0 – Read successful.
   -    ≠ 0 – Read or communication error.
   -    If the return value is 0 (success), the list of occupied indexes is available through FINGER.MESSAGE$, as as st separated by newline characters \n (CHR$(10)).
Example
WLOG FINGER.GETINDEXTABLE(0)
WLOG FINGER.MESSAGE$

Getting the Next Free Index
FINGER.GETFREEINDEX(page)
Returns the first free index in the specified page.

Arguments
   -    page: Page number (0–1).

Return values
   -    0 – n: First available index number (0 or positive value)
   -    < 0 : Error reading the page. The same error codes apply as listed in the table above, but returned with a negative sign.
Example
WLOG FINGER.GETFREEINDEX(0)

Uploading an Image
FINGER.UPLOADIMAGE
Captures a raw image (256×288 pixels, 4 bit/pixel) and sends it to the host system.
The image is transferred into the TFT.SPRITE #0 so that it can be pushed on the TFT or saved on the disk.
Notes: this command will not work on modules without PSRAM

Return values
   -    0 – Transfer successful.

   -   ≠ 0 – Communication or capture error.
Example
WLOG FINGER.UPLOADIMAGE

Searching Fingerprints
FINGER.SEARCH
Performs a complete fingerprint search in the database.

Return values
   -   0 – Match found.
   -   ≠ 0 – No match or communication error.
Note
If the search is successful (returns 0), the matching fingerprint ID and confidence score will be available through FINGER.IDENT and FINGER.CONFIDENCE.

Example
WLOG FINGER.SEARCH
WLOG FINGER.IDENT
WLOG FINGER.CONFIDENCE

Fast Searching
FINGER.FASTSEARCH
Performs an optimized and faster fingerprint search.

Return values
   -   0 – Match found.
   -   ≠ 0 – No match or error.
Note
If successful (return 0), matching results can be retrieved using FINGER.IDENT and FINGER.CONFIDENCE.

Example
WLOG FINGER.FASTSEARCH
WLOG FINGER.IDENT
WLOG FINGER.CONFIDENCE

Getting Identification and Confidence
FINGER.IDENT
Returns the ID number of the last matched fingerprint.
Return value: Numeric ID.

FINGER.CONFIDENCE
Returns the confidence score (higher = better match).
Return value: Integer confidence level.

Example
WLOG FINGER.IDENT
WLOG FINGER.CONFIDENCE

Getting the Last return code

FINGER.LASTRETURNCODE
Returns the latest code generated by the sensor (status or result information).

Return values
   -   0 – No error
   -   ≠ 0 – Error

Example
WLOG FINGER.LASTRETURNCODE

Getting the Last Message

FINGER.MESSAGE$
Returns the latest text message generated by the sensor (status or result information).

Return value:
Text string, e.g., the slot list returned by GETINDEXTABLE.

Example
WLOG FINGER.MESSAGE$

Typical Workflow Guide: AS608 Fingerprint Sensor
The most common operations for a fingerprint sensor project are:
   - Enrollment (adding a new fingerprint to the database)
   - Detection (identifying or verifying a fingerprint)
   - Deletion (removing an enrolled fingerprint)
Each process involves calling a sequence of FINGER functions, checking return codes, and handling results appropriately.

1. Enrolling a Fingerprint
Objective:
Capture a user’s fingerprint and store it in the sensor’s database under a chosen index.

Workflow Steps:
   1. Prompt the user to place their finger.
   2. Acquire the image and convert it to a template (slot 1).
   3. Ask the user to lift and place the same finger, then acquire again for slot 2.
   4. Create a combined model from the two templates.
   5. Store the fingerprint model at the target index.
Demo Program:

' enroll fingerprint and store at the position 1

' Initialize sensor connection
WLOG FINGER.BEGIN(7, 8)

' First scan (user places finger)
WLOG "Place finger for first scan"
DO 'loops until the finger is placed
LOOP UNTIL FINGER.GETIMAGE = 0
IF FINGER.GENCHAR(1) = 0 THEN
  WLOG "First scan successful. Remove finger, then place again."
  ' Second scan (same finger)
  PAUSE 2000
  DO 'loops until the finger is placed
  LOOP UNTIL FINGER.GETIMAGE = 0
  IF FINGER.GENCHAR(2) = 0 THEN
    IF FINGER.CREATEMODEL = 0 THEN
      IF FINGER.STOREMODEL(1) = 0 THEN
        WLOG "Enrollment completed at index 1"
      ELSE
        WLOG "Error storing model "; FINGER.LASTRETURNCODE
      ENDIF
    ELSE
      WLOG "Error creating model "; FINGER.LASTRETURNCODE
    ENDIF
  ELSE
    WLOG "Error in second image "; FINGER.LASTRETURNCODE
  ENDIF
ELSE
  WLOG "Error in first image "; FINGER.LASTRETURNCODE
ENDIF

Notes:
   -     Check each step’s return value (0 means success).
   -     Choose a free index for storage; use FINGER.GETFREEINDEX(page)

2. Detecting (Searching for) a Fingerprint
Objective:
Identify a fingerprint by comparing it with enrolled templates.

Workflow Steps:
   1. Prompt the user to place their finger.
   2. Acquire image and convert to template (slot 1 typically).
   3. Search the database for a match.
   4. If found, display the matching index/product and confidence score.
Demo Program:

' searching for a Fingerprint
'
' Initialize sensor connection
WLOG FINGER.BEGIN(7, 8)
DO
  WLOG "Place finger on sensor to identify"
  DO 'loops until the finger is placed
  LOOP UNTIL FINGER.GETIMAGE = 0
  IF FINGER.GENCHAR(1) = 0 THEN
    IF FINGER.SEARCH = 0 THEN
      WLOG "Finger found! ID: "; FINGER.IDENT
      WLOG "Confidence: "; FINGER.CONFIDENCE
    ELSE
      WLOG "No match found. Error code: "; FINGER.LASTRETURNCODE
    ENDIF
  ELSE
    WLOG "Error converting image "; FINGER.LASTRETURNCODE
  ENDIF
  pause 2000
LOOP

Notes:
   -     After a successful search, use FINGER.IDENT and FINGER.CONFIDENCE.
   -     If no match, handle code 0x09 (no fingerprint found) or 0x08.

3. Deleting a Fingerprint
Objective:
Remove a fingerprint template from the sensor’s database.

Workflow Steps:
   1. Determine the target index to delete (often by user input or from a previous search).
   2. Call FINGER.DELETEMODEL(index) to delete.
Demo Program:

' deleting a Fingerprint
'
' Initialize sensor connection
WLOG FINGER.BEGIN(7, 8)
indexToDelete = 2
WLOG "Deleting fingerprint at index "; indexToDelete
IF FINGER.DELETEMODEL(indexToDelete) = 0 THEN
  WLOG "Deletion successful."
ELSE
  WLOG "Deletion failed. Error code: "; FINGER.LASTRETURNCODE
ENDIF

Notes:
   -     Only enrolled indexes can be deleted.
   -     Use FINGER.GETINDEXTABLE(page) and FINGER.MESSAGE$ to view enrolled slots.

General Tips
   -     For robust applications, always check return values against the error code table.
   -     Use retry logic for typical issues (e.g., image acquisition errors: prompt the user to reposition finger).
   -     For enrollment, re-acquire if the two scans cannot be merged (0x0A).
   -     For deletion, ensure the index actually contains a template before attempting removal.

Complete Example:
'''''''''''''''''''''''''''''''''''''
' AS608 FINGERPRINT SENSOR
' MINIMALIST DEMO PROGRAM
' BY ciccioCB 2025
' version for ESP32-C3
''''''''''''''''''''''''''''''''''''
'set the serial port
wlog finger.BEGIN(7, 8)
wlog finger.getparam
wlog finger.setled(0) 'turns off the LED

status$ = ""
message$ = "----"
phase$ ="scan" ' or "enroll"
slots$ = ""

OnHTMLreload webpage
gosub webpage
gosub fill 'fills the listbox with the items stored

do
  select case phase$
    case "scan":
      res = finger.getimage
      if (res = 0) then
        wlog finger.setled(0)
        wlog finger.GenChar(1)
        s = finger.search
        wlog "Search "; s
        if s = 0 then
          wlog "ID :";finger.ident; " Conf:";finger.confidence
          status$ = "Found ID:" + str$(finger.ident) + " Confid:"
+str$(finger.confidence)
          status$ = status$ + " " + date$ + " " + time$
        else
          if (s = 9) then Message$ = "Not Found"
          if (s = 23) then Message$ = "Remove finger"
        endif
        pause 1000
        Message$ = ""
      end if

    case "enroll":
      'gets the first storage position available
      free_position = finger.GETfreeIndex(0)
      'takes the finger 2 times for enrolling
      for z = 1 to 2
        Message$ = "remove finger"
        pause 2000
        Message$ = "Place finger (" + str$(z) +"/2)"
        r = finger.setled(1)
        pause 2000
        do 'loops until the finger is placed
        loop until finger.getimage = 0
        r = finger.setled(0)
        wlog "GenChar ";finger.GenChar(z)
      next z
      cre = finger.createModel
      wlog "create model ";cre
      if (cre = 0) then
        wlog "number of model free "; free_position
        sto = finger.storemodel(free_position)
        wlog "Store "; sto
        if (sto = 0) then
           Message$ = "Stored in Position " + str$(free_position)
        else
           Message$ = "Store failed"
        endif
      else
        Message$ = "Merge failed"
      endif
      phase$ = "scan"
      gosub fill
  end select
loop

enroll:
phase$ = "enroll"
return

fill:
wlog finger.GETINDEXTABLE(0)
b$ = finger.message$
c$ = "<option>" + replace$(b$, chr$(10), "<option>")
jscall |_$("lbox").innerHTML = ")| + c$ + |"|

return

delete:
if len(slots$) = 0 then return
res = finger.DELETEMODEL(val(slots$))
wlog "delete ";res
if (res=0) then
  Message$ = "Model " + slots$ + " deleted!"
else
  Message$ = "Model not deleted"
endif
gosub fill
return

webpage:
cls
a$ = ""
a$ = a$ + "<h1>AS608 Fingerprint Scanner Demo</h1>"
a$ = a$ + button$("Enroll", enroll) + " "
a$ = a$ + button$("Delete", delete, "'style='float: right;")
a$ = a$ + "<br>Slot "+ listbox$(slots$,"","lbox")
a$ = a$ + "<br>Status " + textbox$(status$)
a$ = a$ + "<br>Phase " + textbox$(phase$)
a$ = a$ + "<br>Message " + textbox$(message$)

a$ = a$ + |<link rel="stylesheet"
href="https://cdnjs.cloudflare.com/ajax/libs/milligram/1.4.1/milligram.min.css"/>|
a$ = a$ + |<style>input[type='text'] {font-size: large;}</style>|
html a$
a$ = ""

gosub fill
autorefresh 250
return

Fingerprint sensor Error Table

Code Hex   Description

0x00    Instruction executed successfully or operation completed.

0x01    Data packet reception error; transmission corrupted or incomplete.

0x02    No finger detected on the sensor.

0x03    Failed to capture fingerprint image.

0x04    Fingerprint image too dry or too light to generate features.

0x05    Fingerprint image too moist or too blurry to generate features.

0x06    Fingerprint image too distorted or amorphous to generate features.

0x07    Fingerprint image valid but contains insufficient minutiae (too small area).

0x08    Fingerprint comparison failed; fingerprints do not match.

0x09    No matching fingerprint found in the database.

0x0A    Feature merging failed while creating the fingerprint model.

0x0B    Address exceeds the allowable range in the fingerprint database.

0x0C    Template read error or invalid fingerprint data.

0x0D    Feature upload to host failed.

0x0E    Module failed to receive continuous data packet.

0x0F    Image upload to host failed.

0x10    Template deletion failed.

0x11    Fingerprint database clearing failed.

0x12    Module cannot enter low-power consumption mode.

0x13    Incorrect password or password verification failed.

0x14    System reset failed.

0x15    No valid original image in buffer; cannot generate image file.

0x16    Online firmware upgrade failed.

0x17    Finger moved insufficiently or remained stationary between image captures.

0x18    Flash memory read/write operation failed.

0x19    Undefined general error.

0x1A    Invalid register number specified.

0x1B    Invalid register assignment or parameter value.

0x1C    Notepad page number error.

0x1D    Port operation failed.

0x1E    Automatic enrollment procedure failed.

0x1F    Fingerprint database full; no additional templates can be stored.

0x21    Password verification required before executing command.
