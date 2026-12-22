<!-- Annex32 manuale 2.99.29, sezione "FAT32 File System" (testo verbatim, immagini omesse) -->

FAT32 File System
Annex32 includes a FATFS file system hosted on the flash memory chip.
It “emulates” a disk file system enabling it to save and load files in a transparent way.
Depending on the size of the flash chip, the following free space is available :

Flash Chip size    Free space available

4M    1MB

8M    5MB

16M    13MB

Annex32 can also use an SD CARD connected as described in the chapter SD CARD ADAPTER.

Both the internal FATFS and the SD CARD utilise the FAT32 file system This means that there are no particular limitations in terms of filename length and directories, compared to the SPIFFS file system
limitations hosted in the ESP8266.

Unlike normal variables, filenames and folders are case sensitive. Annex32 supports SD CARDS up to 16GB.

The internal and the external (SDcard) space are mutually exclusive and cannot be accessed at the same time. By default Annex32 will use the SD, if available, otherwise it will use the internal flash disk
space (FATFS).

Both the internal FATFS and external SD CARD share the same command and functions.

All the file related functions share the same prefix FILE. followed by the specific function.

       FUNCTIONS / COMMANDS    DESCRIPTION

Copy the file filename$ into the file newfile$
FILE.COPY(filename$, newfile$)    Returns 1 in case of success or 0 if error

Delete the file specified by filename$
FILE.DELETE(filename$)    Returns 1 in case of success or 0 if error

Returns 1 if filename$ exists, otherwise returns 0
FILE.EXISTS(filename$)

Rename the file oldname$ to newname$
FILE.RENAME(oldname$,    Returns 1 in case of success or 0 if error
newname$)

Returns the size of the file (in bytes) if the file exist, otherwise
FILE.SIZE(filename$)    returns -1

Create a directory specified by dirname$
FILE.MKDIR(dirname$)    Returns 1 in case of success or 0 if error

Remote the directory specified by dirname$
FILE.RMDIR(dirname$)    Returns 1 in case of success or 0 if error

Will search for files and return the names of entries found.
FILE.DIR$(path$)    path$ represents the directory name.
path$ can include wildcards characters as ‘*’, ‘.’ and ‘?’
The function will return the first entry found.
To retrieve subsequent entries use the function with no
arguments. ie, FILE.DIR$.
The return of an empty string indicates that there are no more
entries to retrieve.

Returns the content of the file filename$.
FILE.READ$(filename$,    Specifying line_num, only the corresponding line is read from
[line_num] | [start, length])    the file.
If start and length options are specified, the file is read from
the start position for length characters, otherwise the
complete file is read in one go
The line number starts from 1.
If the line is not existing (reached the end of file), the function will
return “_EOF_” to indicate the end of the file.

Append the content of content$ to the file filename$.
FILE.APPEND filename$,    If the file does not exist, it will be created.
content$    The file can be read back using the function
FILE.READ$(filename$)
File size is only limited by available disk space (internal FFAT or
external SD card)

Save the content of content$ to the file filename$.
FILE.SAVE filename$, content$    The file can be read back using the function
FILE.READ$(filename$)
File size is only limited by available disk space (internal FFAT or
external SD card)

Same functionalities as the previous command.
FILE.WRITE filename$, content$    Implemented for homogeneity with other commands

Convert the file defined ‘source$’ into the file defined in ‘dest$’.
FILE.FROMBASE64 source$, dest$    The source file can be in any format but must be encoded in
base64 format. Useful for wokwi to store any file in text format

Convert the file defined ‘source$’ into the file defined in ‘dest$’.
FILE.TOBASE64 source$, dest$    The source file can be in any format and will be encoded in
base64 format.

See the chapter I/O buffer for more details
FILE.SAVE_IOBUFF

See the chapter I/O buffer for more details
FILE.WRITE_IOBUFF

See the chapter I/O buffer for more details
FILE.APPEND_IOBUFF

See the chapter I/O buffer for more details
FILE.READ_IOBUFF

Examples:

List all the files in the directory /html
d$ = FILE.DIR$("/html")
While D$ <> ""
  wlog d$
  d$ = FILE.DIR$

Wend

File operations
file.save "/test.bas", "The quick brown fox "
wlog "exists", file.exists("/test.bas")
wlog "size", file.size("/test.bas")
file.append "/test.bas", "jumps over the lazy dog"
wlog "size", file.size("/test.bas")
wlog "copy", file.copy("/test.bas", "/AAA.bas")
wlog "size", file.size("/AAA.bas")
wlog "rename", file.rename("/AAA.bas", "/BBB.bas")
wlog "size", file.size("/BBB.bas")
wlog "size", file.size("/AAA.bas")
wlog "read", file.read$("/test.bas")
wlog "delete", file.delete("/BBB.bas")

Download files from another module or WEB server

The command:    FILE.DOWNLOAD url$, file_path$

retrieves a file from a specified URL (url$) and saves it to the local file path (file_path$). This can be used both as a standalone command or as a function that returns a status code, indicating the success or
failure of the download operation.

     - url$: A string specifying the URL of the file to download. This should be a valid HTTP or HTTPS URL.
     - file_path$: A string specifying the local path where the downloaded file should be saved.

When used as a function, FILE.DOWNLOAD returns an integer value that indicates the status of the download:

     -   1: Download completed successfully.
     -   -1: Not enough space available to download the file.
     -   -2: Failed to open the file for writing.
     -   -3: Failed to create an HTTP client.
     -   Other HTTP error codes: Various HTTP error codes that may be returned by the server (e.g., 404 for "Not Found", 500 for "Internal Server Error").

This command is also useful for downloading (copying) a file from another Annex RDS module. By providing the appropriate URL, you can easily transfer files between modules, which is especially useful
for distributing updates or configurations across multiple devices.

Notes:

     - The function handles both HTTP and HTTPS URLs, using a secure client
     - The function checks for available space before attempting the download and will abort if there is insufficient space.
     - All operations are logged to the serial output for debugging purposes.

Example 1: download from the WEB
FILE.DOWNLOAD "https://updates.cicciocb.com/annex-logo.png", "/logo.png"
or
Wlog FILE.DOWNLOAD("http://updates.cicciocb.com/annex_bee_new.png", "/logo2.png")

Example 1: download from another Annex RDS Module with IP: 192.168.1.181
FILE.DOWNLOAD "http://192.168.1.181/program1.bas", "/program1.bas"
or
Wlog FILE.DOWNLOAD("http://192.168.1.181/program1.bas", "/program1.bas")

print file.download ("https://updates.cicciocb.com/annex-logo.png", "/logo.png")
