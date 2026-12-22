<!-- Annex32 manuale 2.99.29, sezione "I/O BUFFERS" (testo verbatim, immagini omesse) -->

I/O BUFFERS
The I/O BUFFER is a functionality that gives the capability to hold and manage binary data. In short, the I/O buffer is a block of RAM memory that can be exchanged as a block or read and written byte per
byte. It overcomes the limitation of strings, which are unable to include the character ASCII 0 (NUL).
It has a defined length and can be freely dimensioned and cleared.

It can be used in the code using the IOBUFF keyword, and Annex exposes 5 I/O buffers numbered from 0 to 4.
The I/O buffers can have any size within the limits of the free RAM memory available. The main goal of this functionality is to interface with all the functions that require exchanges using binary data.
In the current implementation it can be used with :
     - Files
     - Serial Ports
     - SPI
     - I2C
     - UDP

Define the Size of an I/O Buffer

IOBUFF.DIM(buff_num, size)

This command allocates memory for an I/O buffer by defining its size.

   - Parameters:
           - buff_num: Specifies the buffer ID, ranging from 0 (first buffer) to 4 (last buffer).
           - size: Specifies the size of the buffer in bytes. The value can range from 0 to the maximum available RAM.
   - Return Value:
           - The size of the allocated memory or 0 in case of error
   - Behaviour:
         - Allocates the specified amount of memory to the selected buffer.
         - The buffer retains its size until it is manually destroyed or the program ends.
Example:

IOBUFF.DIM(0, 1000) 'dimension the I/O buffer 0 with 1000 bytes
Print IOBUFF.DIM(1, 25) 'dimension the I/O buffer 1 with 25 bytes (prints 25)

Fill a Buffer with Predefined Data

IOBUFF.DIM(buff_num, size) = data_list

The IOBUFF.DIM command can also initialise a buffer with a sequence of values during its creation.
   - Parameters:
           - buff_num: Specifies the buffer ID, ranging from 0 (first buffer) to 4 (last buffer).
           - size: Specifies the size of the buffer in bytes. The value can range from 0 to the maximum available RAM.
           - data_list: A list of values (e.g., integers, hexadecimal, binary) to store in the buffer.

   - Return Value:
          - The size of the allocated memory or 0 in case of error
   - Behaviour:
          - Reserves memory for the buffer and populates it with the specified values.

Example:

' Fills buffer 0 with 10 values
Print IOBUFF.DIM(0, 10) = 1, 2, 3, 4, 5, 6, 7, 8, 9, 10    ' prints 10
' Fills buffer 1 with 5 values
IOBUFF.DIM(1, 5) = &h12, &hAA, &h50, &O377, &B10101010

Release a Buffer

IOBUFF.DESTROY(buff_num, size)

Releases the memory allocated to a specific buffer.

   - Parameters:
          - buff_num: Specifies the buffer ID to be destroyed (0–4).
   - Return Value:
          - Always 0
   - Behaviour:
          - Frees the memory allocated for the specified buffer.
          - After destruction, the buffer is no longer accessible until reallocated.

Example:

IOBUFF.DESTROY(0) ' Destroys buffer 0, releasing its allocated memory

Note: All buffers are automatically destroyed when the program ends.

Get the Size of a Buffer

IOBUFF.LEN(buff_num)

Returns the current size (in bytes) of the specified buffer.

   - Parameters:
          - buff_num: The ID of the buffer to query (0–4).
   - Return Value:
          - The size of the buffer in bytes.

Example:

Print IOBUFF.LEN(0) ' Prints the size of buffer 0

Read Data from a Buffer

IOBUFF.READ(buff_num, position)

Reads a single byte from a specified position in a buffer.

   - Parameters:
          - buff_num: The ID of the buffer to read from (0–4).
          - position: The byte position to read (0 to buffer length - 1).
   - Return Value:
          - The value of the byte at the specified position (0–255).

Example:

Print IOBUFF.READ(0, 4) ' Prints the byte at position 4 from buffer 0
A = IOBUFF.READ(0, 7) ' Stores the byte at position 7 in variable A

Write Data to a Buffer

IOBUFF.WRITE(buff_num, position, value)

Writes a single byte to a specified position in a buffer.

   - Parameters:
          - buff_num: Specifies the buffer ID to be destroyed (0–4).
          - position: The byte position to read (0 to buffer length - 1).
          - value: The byte value to write (0–255).
   - Return Value:
          - Always 0
   - Behaviour:
          - Updates the specified position in the buffer with the given value.

Example:

IOBUFF.WRITE(0, 5, 123) ' Writes the value 123 at position 5 of buffer 0

The I/O buffers communicate with the other modules using the following syntax:
   - xxxx.READ_IOBUFF(buff_num)
      Receive data in the buffer buff_num

   - xxxx.WRITE_IOBUFF(buff_num, start, size)
      Transmit (send) data from the buffer buff_num starting from the position ‘start’ for ‘size’ bytes

   - xxxx.REPLY_IOBUFF(buff_num, start, size)
      Reply to the sender data from the buffer buff_num starting from the position ‘start’ for ‘size’ bytes

Where xxxx can be :
UDP
SERIAL
SERIAL2
FILE
I2C
SPI

Detailed syntax :
UDP.READ_IOBUFF(buff_num)
SERIAL.READ_IOBUFF(buff_num)
SERIAL2.READ_IOBUFF(buff_num)
FILE.READ_IOBUFF(buff_num), filename$ [, position, nb_of_bytes_to_read]
I2C.READ_IOBUFF(buff_num), address, register, nb_of_bytes_to_read
SPI.READ_IOBUFF(buff_num), nb_of_bytes_to_read

UDP.WRITE_IOBUFF(buff_num [, start [, size]]), IP$, port
SERIAL.WRITE_IOBUFF(buff_num [, start [, size]])
SERIAL2.WRITE_IOBUFF(buff_num [, start [, size]])

FILE.SAVE_IOBUFF(buff_num [, start [, size]]), filename$
FILE.WRITE_IOBUFF(buff_num [, start [, size]]), filename$
FILE.APPEND_IOBUFF(buff_num [, start [, size]]), filename$

I2C.WRITE_IOBUFF(buff_num [, start [, size]]), address, register
SPI.WRITE_IOBUFF(buff_num [, start [, size]])

UDP.REPLY_IOBUFF(buff_num [, start [, size]]) [,port]
SPI.REPLY_IOBUFF(buff_num [, start [, size]]), (buff_num_reception)

The IOBUFFER can be used for sending or receiving data.

Read Operations
When used for receiving data, the syntax is always .READ_IOBUFF(buff_num).

When receiving data, it is not necessary to dimension the buffer before as it will be automatically dimensioned depending on the size of the data received. If the buffer was already containing some data,
these will be flushed and replaced by the new data.

For example, the following command receives all the data available from the serial port 2 in the buffer 3 :
SERIAL2.READ_IOBUFF(3)

This command receives the data coming from an UDP connection in the buffer 1:
UDP.READ_IOBUFF(1)

Additionally some other arguments may be required.
This command reads 512 bytes from the file data.bin starting from the file position 123 in the buffer 0:
FILE.READ_IOBUFF(0), “/data.bin”, 123, 512

This command reads 8 bytes from an I2C device with address 63 from the register 19 in the buffer 4 :
I2C.READ_IOBUFF(4), 63, 19, 8

This command reads 32 bytes from the SPI bus in the buffer 2 :
SPI.READ_IOBUFF(2), 32

Write Operations
When used for sending data, the syntax is always .WRITE_IOBUFF(buff_num [, start [, size]])

When sending data, it is possible to send the entire buffer or only a part of it. Specifying the optional arguments start and size it is possible to define the part of the buffer to be sent; otherwise, if omitted, the
entire buffer will be transferred.

For example, the following command sends 10 bytes from the buffer 1 starting from the position 45 to the serial port :
SERIAL.WRITE_IOBUFF(1, 45, 10)

This command sends the complete buffer 1 to the serial port 2
SERIAL2.WRITE_IOBUFF(1)

This command sends 8 bytes from the buffer 2 starting from the position 128 to the SPI bus
SPI.WRITE_IOBUFF(2, 128, 8)

Additionally some other arguments may be required.

This command sends 12 bytes from the buffer 1 starting from the position 64 to the UDP on the address 192.168.1.89 and port 8080 :
UDP.WRITE_IOBUFF(2, 128, 8), “192.168.1.89”, 8080

This command sends the entire buffer 2 on the same UDP device :
UDP.WRITE_IOBUFF(2), “192.168.1.89”, 8080

This command writes the buffer 1 to the file data.bin
FILE.WRITE_IOBUFF(1), “data.bin”

This command has the same result and is provided for compatibility with the existing syntax
FILE.SAVE_IOBUFF(1), “data.bin”

This command appends 36 bytes from the buffer 0 starting from the position 25 to data.bin
FILE.APPEND_IOBUFF(0, 25, 36), “data.bin”

This command sends the buffer 2 to the I2C device with address 63 and register 19 :
I2C.WRITE_IOBUFF(2), 63, 19

The same operation but sending only 4 bytes starting from position 0:
I2C.WRITE_IOBUFF(2, 0, 4), 63, 19

Special operations
The syntax .REPLY_IOBUFF(buff_num [, start [, size]]) defines some kind of special operations.

For example, this command sends the buffer 0 back to the UDP message sender:
UDP.REPLY_IOBUFF(0)

This is the equivalent of UDP.REPLY message$ but with the IOBUFFER

Optionally it is also possible specify part of the buffer and the destination port (eg: 5001) as below:
UDP.REPLY_IOBUFF(0, 2, 6), 5001

When used with the SPI bus, it transmits and receives at the same time.
As this operation requires 2 buffers, both must be specified.
For example, this command sends the buffer 0 and receive into the buffer 2:
SPI.REPLY_IOBUFF(0), (2)
This command sends 4 bytes from the buffer 0 starting from the position 89 and receive 4 bytes in the buffer 3:
SPI.REPLY_IOBUFF(0, 89, 4), (3)

Advanced operations
Several other functions / commands are available for advanced users.
These enable bit, string and hex operations

Convert a String into Buffer Content

IOBUFF.FROMSTRING(buff_num, var$ [, pos])
   - Parameters:
          - buff_num: The ID of the buffer (0–4) where the string will be written.
          - var$: The input string containing the text to be converted, e.g., "This is a text string".
          - pos: (Optional) The starting position in the buffer where the string will be written.
            Default: 0 (write from the beginning of the buffer).
   - Return Value:
          - The number of characters successfully written into the buffer.
          - If used as a command, the return value is ignored.
   - Behaviour:
          - Converts the input string (var$) into its binary representation and writes it to the specified buffer (buff_num).
          - If pos is specified, the string starts at the given byte position in the buffer.
          - If the buffer does not have enough space, it is automatically resized to fit the string.

Example:
IOBUFF.FROMSTRING(0, "Hello")    ' Writes "Hello" into buffer 0 starting at
position 0.
IOBUFF.FROMSTRING(0, "World", 10) ' Writes "World" into buffer 0 starting at
position 10.
print IOBUFF.FROMSTRING(0, "World") ' Outputs "5" (the size of the string)

Convert Buffer Content to a String

IOBUFF.TOSTRING$(buff_num, [, start [, size]])
   - Parameters:
           - buff_num: The ID of the buffer (0–4) to read data from.
           - start : (Optional) The starting position in the buffer for reading data.
            Default: 0 (start from the first byte).
           - size: (Optional) The number of bytes to read from the buffer.
            Default: Reads from the starting position to the end of the buffer.
   - Return Value:
           - The text string generated from the specified portion of the buffer content.
   - Behaviour:
           - Converts binary data in the specified buffer (buff_num) into a string representation.
           - If start and size are not provided, the entire buffer content is converted to a string.
           - If the specified range (start + size) exceeds the buffer length, only the available data within the range is converted.
           - Non-printable or invalid text characters may result in an incomplete or unexpected string.
   - Note:
           - start and size work like MID$ but the 1st byte is 0
Example:
IOBUFF.FROMSTRING(0, "Hello, World!")    ' Write "Hello, World!" into buffer 0.

text$ = IOBUFF.TOSTRING$(0)    ' Convert entire buffer content to a string.
PRINT text$    ' Outputs: "Hello, World!"

partial$ = IOBUFF.TOSTRING$(0, 7, 5) ' Read 5 bytes starting from position 7.
PRINT partial$    ' Outputs: "World"

Convert Hexadecimal String to Buffer Content

IOBUFF.FROMHEX(buff_num, var$ [, pos])
   - Parameters:
          - buff_num: The ID of the buffer (0–4) to store the converted data.
          - var$: The hexadecimal string to convert.
            Must contain only valid hexadecimal characters (0–9 and A–F/a–f) with an even length.
            Example: "aabbcc1235".
          - pos: (Optional) The starting position in the buffer where the converted data will be stored.
            Default: 0 (start writing at the beginning of the buffer).
   - Return Value:
          - The number of bytes successfully converted and written to the buffer.
          - If used as a command, this return value is ignored.
   - Behaviour:
          - Converts the specified hexadecimal string (var$) into its binary representation and writes it into the buffer (buff_num).
          - If pos is specified, the conversion starts from the given position in the buffer.
          - If the string contains invalid characters an error is raised.
          - If the buffer does not have enough space, it is automatically resized.

Example:
bytes_written = IOBUFF.FROMHEX(0, "aabbcc1235")
PRINT bytes_written    ' Outputs: 5 (bytes converted and stored).
PRINT IOBUFF.TOHEX$(0)    ' Outputs: "AABBCC1235"

IOBUFF.FROMHEX(0, "ff", 10)    ' Write single byte (FF) at position 10.
PRINT IOBUFF.READ(0, 10)    ' Outputs: 255 (decimal value of FF).

' Advanced example

IOBUFF.FROMHEX(1, "01020304050607080910")
IOBUFF.FROMHEX(1, MID$("abcdef123456", 3, 4), 5) ' Convert "cdef" and write at
position 5.
PRINT IOBUFF.TOHEX$(1)    ' Outputs: "0102030405CDEF080910"

Convert Buffer Content to Hexadecimal String

IOBUFF.TOHEX$(buff_num, [, start [, size]])
   - Parameters:
          - buff_num: The ID of the buffer (0–4) containing the data to convert.
          - start: (Optional) The starting position in the buffer for the conversion.
            Default: 0 (start from the beginning of the buffer).
          - size: (Optional) The number of bytes to convert from the starting position.
            Default: Converts all bytes from start to the end of the buffer.
   - Return Value:
          - A hexadecimal string representing the converted binary data from the buffer.
          - Each byte in the buffer is converted to a two-character hexadecimal value (e.g., 255 → "FF").
   - Behaviour:
          - Reads the specified range of bytes from the buffer (buff_num) and converts them into a continuous hexadecimal string.
          - If start and size are omitted, the entire buffer is converted.
          - The conversion does not modify the content of the buffer.
   - Note:
          - start and size work like MID$ but the 1st byte is 0

Example:
IOBUFF.DIM(0, 10)    ' Allocate buffer 0 with 10 bytes.
IOBUFF.WRITE(0, 0, &hFF)    ' Write byte 255 (hex FF) at position 0.
IOBUFF.WRITE(0, 1, &hAA)    ' Write byte 170 (hex AA) at position 1.
PRINT IOBUFF.TOHEX$(0)    ' Outputs: "FFAA0000000000000000"

PRINT IOBUFF.TOHEX$(0, 0, 2)    ' Outputs: "FFAA" (first two bytes).
PRINT IOBUFF.TOHEX$(0, 1, 1)    ' Outputs: "AA" (second byte only).

' Advanced example
IOBUFF.DIM(1, 20)    ' Allocate buffer 1 with 20 bytes.
IOBUFF.WRITE(1, 5, &h12)    ' Write byte 18 (hex 12) at position 5.
IOBUFF.WRITE(1, 6, &h34)    ' Write byte 52 (hex 34) at position 6.
hex_str$ = IOBUFF.TOHEX$(1, 5, 2)    ' Convert bytes at position 5–6 to hex.
PRINT hex_str$    ' Outputs: "1234"

Base64 conversion
Encode Buffer Content to Base64

IOBUFF.TOBASE64(buff_num)
Encodes the content of the specified buffer into a Base64-encoded string.
   - Parameters:
           - buff_num: The ID of the buffer (0–4) containing the data to encode.
   - Return Value:
           - The size of the Base64-encoded string (in bytes).
           - If used as a command, this return value is ignored.
   - Behaviour:
           - Converts the binary data in the buffer into a Base64 string.
           - The original data in the buffer is replaced by the Base64 string
           - Automatically resizes the buffer to fit the decoded data.

Example:

' Encodes buffer 0 into Base64 and returns the size
Base64Size = IOBUFF.TOBASE64(0)
Print Base64Size ' Displays the size of the Base64 string

Decode Base64 String into Buffer Content

IOBUFF.FROMBASE64(buff_num, Base64String$)
Decodes a Base64 string and writes the resulting binary data into the specified buffer.
   - Parameters:
           - buff_num: The ID of the buffer (0–4) containing the data to decode.
           - Base64String$: The Base64-encoded string to decode.
   - Return Value:
           - The size of the decoded buffer (in bytes).
           - If used as a command, this return value is ignored.
   - Behaviour:
           - Decodes the Base64 string into binary data.
           - The original data in the buffer is replaced by the decoded data.
           - Automatically resizes the buffer to fit the decoded data.

Example:

' Decodes buffer 0 from Base64 format and returns the size
DecodedSize = IOBUFF.FROMBASE64(0)
Print DecodedSize ' Displays the size of the Decoded buffers

Cryptography
Encrypts the data in the buffer using the AES-128 algorithm with PKCS7 padding

IOBUFF.ENCRYPT(buff_num, key$)
   - Parameters:

          - buff_num: ID of the buffer (0–4).
          - key$: A 16-character string representing the encryption key (128 bits).
   - Return Value:
          - The size of the encrypted buffer (in bytes).
          - If used as a command, this return value is ignored.
   - Behaviour:
          - Encrypts the content of the specified buffer in place using the AES-128 algorithm.
          - The original data in the buffer is replaced by its encrypted form.
          - The key must be exactly 16 characters long.
          - The encrypted buffer can only be decrypted using the same key.
          - The buffer content is padded according to the PKCS7 method to ensure alignment with AES-128 block size (16 bytes).

Decrypts data in the buffer using the AES-128 algorithm

IOBUFF.DECRYPT(buff_num, key$)
   - Parameters:
           - buff_num: ID of the buffer (0–4).
           - key$: The 16-character encryption key used during encryption.
   - Return Value:
           - The size of the decrypted buffer (in bytes).
           - If used as a command, this return value is ignored.
   - Behaviour:
           - Decrypts the content of the specified buffer in place using the AES-128 algorithm.
           - The original encrypted data in the buffer is replaced by its decrypted form.
           - The key must match the one used for encryption.
           - The buffer is unpadded to its original content according to the PKCS7 method.

Example:
key$ = "my_Personal_key1"    ' Sets the crypting key
IObuff.FromString(0, "Hello, World!") ' Converts a string into IO Buffer
print IObuff.Encrypt(0, key$)    ' Encrypts using a 16 characters key
wlog IObuff.ToHex$(0)    ' Shows the result in Hex format

wlog IObuff.Decrypt(0, key$) ' Decrypts using the same key
wlog IObuff.ToString$(0)   ' shows the decrypted string (same as the original)

CRC Function:
Calculates a Cyclic Redundancy Check (CRC) value for a given input buffer.

IOBUFF.CRC(buff_num, nb_bits, polynom, initial_value, ref_in, ref_out, xor_out)
   - Parameters:
          - buff_num: ID of the buffer (0–4) containing the data for which the CRC needs to be calculated.
          - nb_bits: Bit order for the CRC calculation. It can be set from 8 to 32 (i.e. 16 for a 16-bit CRC).
          - polynom: CRC polynomial used in the calculation .
          - initial_value: Initial CRC value. This value is used to initialise the CRC calculation.
          - ref_in: Input reflection flag (1 for true, 0 for false). If set to 1, the input data is processed in reverse bit order.
          - ref_out: Output reflection flag (1 for true, 0 for false). If set to 1, the CRC output is reflected (i.e., processed in reverse bit order).
          - xor_out: Final XOR value. This value is applied to the final CRC value before returning it.
   - Return Value:
          - The calculated CRC value, or 0 if the input buffer is empty.
   - Behaviour:
          - This function computes the CRC value for the data in the specified I/O buffer. It supports customizable CRC parameters to accommodate different CRC algorithms. You can define the
            polynomial, initial value, and final XOR value, and also specify whether to reflect the input data and/or output CRC.
          - Nb_bits specifies the bit size of the CRC (e.g., 16-bit, 32-bit).
          - polynom defines the polynomial used for the calculation (e.g., 0x4c11db7 for CRC-32).
          - initial_value is the initial CRC value, commonly 0xffffffff for CRC-32.
          - ref_in and ref_out allow for reflection of input and output bits.
          - xor_out applies an XOR operation to the final CRC value before returning.
   - Note:
          - Ensure that the I/O buffer contains the data you want to calculate the CRC for before calling this function. If the buffer is empty, the function returns 0.

CRC Demo Code

This demo code demonstrates how to calculate various CRC (Cyclic Redundancy Check) values for the string "123456789". It uses a variety of CRC algorithms, from CRC-8 to CRC-32, with different
settings for each. The results are compared with expected CRC values, which can be verified using online tools like crc-calculator.

'CRC demo code
'references to https://crccalc.com/
a$ = "123456789"
wlog IObuff.fromstring(0, a$)

wlog "Algo CRC ", "Expected", "Result"
wlog "CRC-8/AUTOSAR", hex$(0xDF), hex$(IObuff.CRC(0, 8, 0x2F, 0xFF, 0, 0,
0xFF))
wlog "CRC-8/BLUETOOTH", hex$(0x26), hex$(IObuff.CRC(0, 8, 0xA7, 0x00, 1, 1,
0x00))
wlog "CRC-8/CDMA2000", hex$(0xDA), hex$(IObuff.CRC(0, 8, 0x9B, 0xFF, 0, 0,
0x00))
wlog "CRC-8/DARC", hex$(0x15), hex$(IObuff.CRC(0, 8, 0x39, 0x00, 1, 1, 0x00))
wlog "CRC-8/DVB-S2", hex$(0xBC), hex$(IObuff.CRC(0, 8, 0xD5, 0x00, 0, 0, 0x00))
wlog "CRC-8/GSM-A", hex$(0x37), hex$(IObuff.CRC(0, 8, 0x1D, 0x00, 0, 0, 0x00))
wlog "CRC-8/GSM-B", hex$(0x94), hex$(IObuff.CRC(0, 8, 0x49, 0x00, 0, 0, 0xFF))
wlog "CRC-8/HITAG", hex$(0xB4), hex$(IObuff.CRC(0, 8, 0x1D, 0xFF, 0, 0, 0x00))
wlog "CRC-8/I-432-1", hex$(0xA1), hex$(IObuff.CRC(0, 8, 0x07, 0x00, 0, 0,
0x55))
wlog "CRC-8/I-CODE", hex$(0x7E), hex$(IObuff.CRC(0, 8, 0x1D, 0xFD, 0, 0, 0x00))
wlog "CRC-8/LTE", hex$(0xEA), hex$(IObuff.CRC(0, 8, 0x9B, 0x00, 0, 0, 0x00))
wlog "CRC-8/MAXIM-DOW", hex$(0xA1), hex$(IObuff.CRC(0, 8, 0x31, 0x00, 1, 1,
0x00))
wlog "CRC-8/MIFARE-MAD", hex$(0x99), hex$(IObuff.CRC(0, 8, 0x1D, 0xC7, 0, 0,
0x00))
wlog "CRC-8/NRSC-5", hex$(0xF7), hex$(IObuff.CRC(0, 8, 0x31, 0xFF, 0, 0, 0x00))
wlog "CRC-8/OPENSAFETY", hex$(0x3E), hex$(IObuff.CRC(0, 8, 0x2F, 0x00, 0, 0,
0x00))
wlog "CRC-8/ROHC", hex$(0xD0), hex$(IObuff.CRC(0, 8, 0x07, 0xFF, 1, 1, 0x00))

wlog "CRC-8/SAE-J1850", hex$(0x4B), hex$(IObuff.CRC(0, 8, 0x1D, 0xFF, 0, 0,
0xFF))
wlog "CRC-8/SMBUS", hex$(0xF4), hex$(IObuff.CRC(0, 8, 0x07, 0x00, 0, 0, 0x00))
wlog "CRC-8/TECH-3250", hex$(0x97), hex$(IObuff.CRC(0, 8, 0x1D, 0xFF, 1, 1,
0x00))
wlog "CRC-8/WCDMA", hex$(0x25), hex$(IObuff.CRC(0, 8, 0x9B, 0x00, 1, 1, 0x00))
wlog "CRC-16/ARC", hex$(0xBB3D), hex$(IObuff.CRC(0, 16, 0x8005, 0x0000, 1, 1,
0x0000))
wlog "CRC-16/CDMA2000", hex$(0x4C06), hex$(IObuff.CRC(0, 16, 0xC867, 0xFFFF, 0,
0, 0x0000))
wlog "CRC-16/CMS", hex$(0xAEE7), hex$(IObuff.CRC(0, 16, 0x8005, 0xFFFF, 0, 0,
0x0000))
wlog "CRC-16/DDS-110", hex$(0x9ECF), hex$(IObuff.CRC(0, 16, 0x8005, 0x800D, 0,
0, 0x0000))
wlog "CRC-16/DECT-R", hex$(0x007E), hex$(IObuff.CRC(0, 16, 0x0589, 0x0000, 0,
0, 0x0001))
wlog "CRC-16/DECT-X", hex$(0x007F), hex$(IObuff.CRC(0, 16, 0x0589, 0x0000, 0,
0, 0x0000))
wlog "CRC-16/DNP", hex$(0xEA82), hex$(IObuff.CRC(0, 16, 0x3D65, 0x0000, 1, 1,
0xFFFF))
wlog "CRC-16/EN-13757", hex$(0xC2B7), hex$(IObuff.CRC(0, 16, 0x3D65, 0x0000, 0,
0, 0xFFFF))
wlog "CRC-16/GENIBUS", hex$(0xD64E), hex$(IObuff.CRC(0, 16, 0x1021, 0xFFFF, 0,
0, 0xFFFF))
wlog "CRC-16/GSM", hex$(0xCE3C), hex$(IObuff.CRC(0, 16, 0x1021, 0x0000, 0, 0,
0xFFFF))
wlog "CRC-16/IBM-3740", hex$(0x29B1), hex$(IObuff.CRC(0, 16, 0x1021, 0xFFFF, 0,
0, 0x0000))
wlog "CRC-16/IBM-SDLC", hex$(0x906E), hex$(IObuff.CRC(0, 16, 0x1021, 0xFFFF, 1,
1, 0xFFFF))
wlog "CRC-16/ISO-IEC-14443-3-A", hex$(0xBF05), hex$(IObuff.CRC(0, 16, 0x1021,
0xC6C6, 1, 1, 0x0000))
wlog "CRC-16/KERMIT", hex$(0x2189), hex$(IObuff.CRC(0, 16, 0x1021, 0x0000, 1,
1, 0x0000))
wlog "CRC-16/LJ1200", hex$(0xBDF4), hex$(IObuff.CRC(0, 16, 0x6F63, 0x0000, 0,
0, 0x0000))
wlog "CRC-16/M17", hex$(0x772B), hex$(IObuff.CRC(0, 16, 0x5935, 0xFFFF, 0, 0,
0x0000))
wlog "CRC-16/MAXIM-DOW", hex$(0x44C2), hex$(IObuff.CRC(0, 16, 0x8005, 0x0000,
1, 1, 0xFFFF))
wlog "CRC-16/MCRF4XX", hex$(0x6F91), hex$(IObuff.CRC(0, 16, 0x1021, 0xFFFF, 1,
1, 0x0000))
wlog "CRC-16/MODBUS", hex$(0x4B37), hex$(IObuff.CRC(0, 16, 0x8005, 0xFFFF, 1,
1, 0x0000))
wlog "CRC-16/NRSC-5", hex$(0xA066), hex$(IObuff.CRC(0, 16, 0x080B, 0xFFFF, 1,
1, 0x0000))
wlog "CRC-16/OPENSAFETY-A", hex$(0x5D38), hex$(IObuff.CRC(0, 16, 0x5935,
0x0000, 0, 0, 0x0000))
wlog "CRC-16/OPENSAFETY-B", hex$(0x20FE), hex$(IObuff.CRC(0, 16, 0x755B,
0x0000, 0, 0, 0x0000))
wlog "CRC-16/PROFIBUS", hex$(0xA819), hex$(IObuff.CRC(0, 16, 0x1DCF, 0xFFFF, 0,
0, 0xFFFF))
wlog "CRC-16/RIELLO", hex$(0x63D0), hex$(IObuff.CRC(0, 16, 0x1021, 0xB2AA, 1,
1, 0x0000))
wlog "CRC-16/SPI-FUJITSU", hex$(0xE5CC), hex$(IObuff.CRC(0, 16, 0x1021, 0x1D0F,
0, 0, 0x0000))
wlog "CRC-16/T10-DIF", hex$(0xD0DB), hex$(IObuff.CRC(0, 16, 0x8BB7, 0x0000, 0,
0, 0x0000))
wlog "CRC-16/TELEDISK", hex$(0x0FB3), hex$(IObuff.CRC(0, 16, 0xA097, 0x0000, 0,
0, 0x0000))
wlog "CRC-16/TMS37157", hex$(0x26B1), hex$(IObuff.CRC(0, 16, 0x1021, 0x89EC, 1,
1, 0x0000))
wlog "CRC-16/UMTS", hex$(0xFEE8), hex$(IObuff.CRC(0, 16, 0x8005, 0x0000, 0, 0,
0x0000))
wlog "CRC-16/USB", hex$(0xB4C8), hex$(IObuff.CRC(0, 16, 0x8005, 0xFFFF, 1, 1,
0xFFFF))
wlog "CRC-16/XMODEM", hex$(0x31C3), hex$(IObuff.CRC(0, 16, 0x1021, 0x0000, 0,
0, 0x0000))
wlog "CRC-32/AIXM", hex$(0x3010BF7F), hex$(IObuff.CRC(0, 32, 0x814141AB,
0x00000000, 0, 0, 0x00000000))
wlog "CRC-32/AUTOSAR", hex$(0x1697D06A), hex$(IObuff.CRC(0, 32, 0xF4ACFB13,
0xFFFFFFFF, 1, 1, 0xFFFFFFFF))
wlog "CRC-32/BASE91-D", hex$(0x87315576), hex$(IObuff.CRC(0, 32, 0xA833982B,
0xFFFFFFFF, 1, 1, 0xFFFFFFFF))
wlog "CRC-32/BZIP2", hex$(0xFC891918), hex$(IObuff.CRC(0, 32, 0x04C11DB7,
0xFFFFFFFF, 0, 0, 0xFFFFFFFF))
wlog "CRC-32/CD-ROM-EDC", hex$(0x6EC2EDC4), hex$(IObuff.CRC(0, 32, 0x8001801B,
0x00000000, 1, 1, 0x00000000))
wlog "CRC-32/CKSUM", hex$(0x765E7680), hex$(IObuff.CRC(0, 32, 0x04C11DB7,
0x00000000, 0, 0, 0xFFFFFFFF))
wlog "CRC-32/ISCSI", hex$(0xE3069283), hex$(IObuff.CRC(0, 32, 0x1EDC6F41,
0xFFFFFFFF, 1, 1, 0xFFFFFFFF))
wlog "CRC-32/ISO-HDLC", hex$(0xCBF43926), hex$(IObuff.CRC(0, 32, 0x04C11DB7,
0xFFFFFFFF, 1, 1, 0xFFFFFFFF))
wlog "CRC-32/JAMCRC", hex$(0x340BC6D9), hex$(IObuff.CRC(0, 32, 0x04C11DB7,
0xFFFFFFFF, 1, 1, 0x00000000))
wlog "CRC-32/MEF", hex$(0xD2C22F51), hex$(IObuff.CRC(0, 32, 0x741B8CD7,
0xFFFFFFFF, 1, 1, 0x00000000))
wlog "CRC-32/MPEG-2", hex$(0x0376E6E7), hex$(IObuff.CRC(0, 32, 0x04C11DB7,
0xFFFFFFFF, 0, 0, 0x00000000))
wlog "CRC-32/XFER", hex$(0xBD0BE338), hex$(IObuff.CRC(0, 32, 0x000000AF,
0x00000000, 0, 0, 0x00000000))

Bit Operations on Buffer Data
These bit operations provide low-level control over the buffer's contents, enabling manipulation of individual bits in each byte.

Get the Value of a Specific Bit in a Byte

IObuff.bit(buff_num, position, bit)
   - Parameters:
          - buff_num: The ID of the buffer (0–4).
          - position: The byte position in the buffer to examine.
          - bit: The bit position within the byte (0–7).
■ 0 is the least significant bit (rightmost bit).
■ 7 is the most significant bit (leftmost bit).
   - Return Value:
          - The value of the specified bit within the byte.
■ Returns 0 if the bit is clear (0).
■ Returns 1 if the bit is set (1).
   - Behaviour:
          - Extracts the bit value from the specified byte in the buffer.
          - Does not modify the buffer content.

Example:
IOBUFF.DIM(0, 2)    ' Allocate buffer 0 with 2 bytes.
IOBUFF.WRITE(0, 0, &hF0)    ' Write byte 240 (hex F0) at position 0.
PRINT IOBUFF.BIT(0, 0, 7)    ' Outputs: 1 (bit 7 of 0th byte is set).
PRINT IOBUFF.BIT(0, 0, 3)    ' Outputs: 0 (bit 3 of 0th byte is clear).

Set a Specific Bit in a Byte

IObuff.setbit(buff_num, position, bit)
   - Parameters:
          - buff_num: The ID of the buffer (0–4).
          - position: The byte position in the buffer where the bit will be set.
          - bit: The bit position (0–7) to be set to 1.
■ 0 is the least significant bit (rightmost bit).
■ 7 is the most significant bit (leftmost bit).
   - Return Value:
          - The value of the bit after setting (should always return 1).
          - The return value is ignored if used as a command.
   - Behaviour:
          - Sets the specified bit in the specified byte of the buffer to 1.
          - Does not affect other bits in the byte.
          - The function returns 1 but this is typically ignored when used as a command.

Example:
IOBUFF.DIM(0, 1)    ' Allocate buffer 0 with 1 byte.
IOBUFF.WRITE(0, 0, &h01)    ' Write byte 1 (hex 01) at position 0.
PRINT IOBUFF.SETBIT(0, 0, 7)    ' Set bit 7 in byte 0. Returns: 1.
PRINT IOBUFF.BIT(0, 0, 7)    ' Outputs: 1 (bit 7 is now set).

Clear a Specific Bit in a Byte

IObuff.clearbit(buff_num, position, bit)
   - Parameters:
          - buff_num: The ID of the buffer (0–4).
          - position: The byte position in the buffer where the bit will be cleared.
          - bit: The bit position (0–7) to be cleared to 0.
■ 0 is the least significant bit (rightmost bit).
■ 7 is the most significant bit (leftmost bit).
   - Return Value:
          - The value of the bit after clearing (should always return 0).
          - The return value is ignored if used as a command.
   - Behaviour:
          - Clears the specified bit in the specified byte of the buffer, setting it to 0.
          - Does not affect other bits in the byte.
          - The function returns 0 but this is typically ignored when used as a command.

Example:
IOBUFF.DIM(0, 1)    ' Allocate buffer 0 with 1 byte.
IOBUFF.WRITE(0, 0, &hFF)    ' Write byte 255 (hex FF) at position 0.
PRINT IOBUFF.CLEARBIT(0, 0, 7)    ' Clear bit 7 in byte 0. Returns: 0 (ignored).
PRINT IOBUFF.BIT(0, 0, 7)    ' Outputs: 0 (bit 7 is now cleared).

Toggle a Specific Bit in a Byte

IObuff.togglebit(buff_num, position, bit)
   - Parameters:
          - buff_num: The ID of the buffer (0–4).
          - position: The byte position in the buffer where the bit will be toggled.
          - bit: The bit position (0–7) to toggle
■ 0 is the least significant bit (rightmost bit).
■ 7 is the most significant bit (leftmost bit).
   - Return Value:
          - The new value of the toggled bit (0 or 1).
          - The return value is ignored if used as a command.
   - Behaviour:
          - Toggles the specified bit in the specified byte of the buffer:
■ If the bit is 0, it becomes 1.
■ If the bit is 1, it becomes 0.
          - Does not affect other bits in the byte.
          - The function returns the new value of the bit but this is typically ignored when used as a command.

Example:
IOBUFF.DIM(0, 1)    ' Allocate buffer 0 with 1 byte.
IOBUFF.WRITE(0, 0, &h0F)    ' Write byte 15 (hex 0F) at position 0.
PRINT IOBUFF.TOGGLEBIT(0, 0, 3)    ' Toggle bit 3 in byte 0. Returns: 0.
PRINT IOBUFF.BIT(0, 0, 3)    ' Outputs: 0 (bit 3 is now toggled).

Buffer copy
Copy Data from One Buffer to Another

IObuff.copy(dest_buff_num [,pos]) , (source_buff_num, [, start [, size]])
   - Parameters:
          - dest_buff_num: The ID of the destination buffer (0–4) where the data will be copied to.
          - pos: (optional) The position within the destination buffer where the copy will begin.
            Defaults to 0 if not specified.
          - source_buff_num: The ID of the source buffer (0–4) from which the data will be copied.
          - start: (optional) The starting byte in the source buffer from where copying will begin.
            Defaults to 0 if not specified.
          - size: (optional) The number of bytes to copy from the source buffer.
            If omitted, it will copy from the start position to the end of the source buffer.
   - Return Value:
          - The number of bytes successfully copied to the destination buffer.
          - If used as a command, the return value is ignored.
   - Behaviour:
          - Copies data from a source buffer to a destination buffer.
          - If start and size are specified, only the selected portion of the source buffer will be copied.
          - If pos is specified, it determines where in the destination buffer the data will be copied to.
          - The content of the destination buffer is replaced or modified by the copied data, depending on the pos value.
          - The copy operation automatically resizes the destination buffer if the size exceeds its capacity.

Example:
IOBUFF.DIM(1, 10)    ' Allocate 10 bytes for buffer 1 (source).
IOBUFF.WRITE(1, 0, &h01)    ' Write byte 1 at position 0 in buffer 1.
IOBUFF.WRITE(1, 1, &h02)    ' Write byte 2 at position 1 in buffer 1.
IOBUFF.COPY(0, 0), (1, 0, 2) ' Copy 2 bytes from buffer 1 (starting from
position 0) to buffer 0 (starting at position 0).
PRINT IOBUFF.TOHEX$(0)    ' Outputs: "0102" (2 bytes copied to buffer 0).

Code examples :

UDP - use the remote controller APP for IOS devices (iphone and Ipad)

' I/O buffers example using the RCWController
' available in the IOS app store.
' It uses by default the port 10000
' The APP sends a block of 10 bytes that
' will be printed in the console on the same line
udp.begin 10000

' define the place where jump on message reception
onudp received
wait

received:
' read the incoming data in the buffer 0
udp.read_iobuff(0)
size = iobuff.len(0)
print "received "; size; " bytes"
for z = 0 to 9
  ' read and print 1 byte at the time on the same line
  print iobuff.read(0, z),
next z
Print ' print an empty line
return

File read and transfer to the serial port by blocks

' I/O BUFFERS example using files
' read a file in blocks of 512 characters
' and send them to the serial port (print)
fileName$ = "/data8.txt"
block_size = 512 ' size of the block to be read
file_size = file.size(fileName$)
print "File size "; file_size
print file_size
for z = 0 to file_size - 1 step block_size
  file.read_iobuff(0), fileName$, z, block_size
  ' send the block on the serial port (print)
  serial.write_iobuff(0)
next

Serial port data logger

' I/O BUFFERS example to create a serial data logger
' receive bytes from the serial port and
' write them into the file /mylog.txt
' all the characters will be recorded
' including the ASCII 0 (NUL)

filename$ = "/mylog.txt"

' define the place where jump on message reception
onserial received
wait

received:
' waits for 10 millisec giving time to receive all the data
pause 10
' read the incoming data in the buffer 0
serial.read_iobuff(0)
size = iobuff.len(0)
print "received "; size; " bytes"
' appends the received data to the file
file.append_iobuff(0), filename$
return
