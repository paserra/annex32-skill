<!-- Annex32 manuale 2.99.29, sezione "ERRORS HANDLING" (testo verbatim, immagini omesse) -->

ERRORS HANDLING
Annex allows to control and manage errors that occur during the execution of the code.
This is managed with the command ONERROR.
This command defines what action is taken when an error occurs, and applies to all errors, including syntax errors.
It can be used in different ways, as specified in the table below:

    FUNCTIONS /    DESCRIPTION
    COMMANDS

Displays the error message then aborts the program.
ONERROR ABORT    This is the normal behaviour and is the default when a program starts running.

Any error will be simply ignored.
ONERROR IGNORE    As this can make it very difficult to debug a program it should be used wisely.

Ignore an error in the next command(s) executed after the current command (the
ONERROR SKIP [nn]    number of skipped commands depends on whether the number ‘nn’ is specified).
'nn' is optional, the default is 1 if not specified.
After the number of skipped commands has completed (with an error or not) the
behaviour will revert to ONERROR ABORT.

Reset the eventual pending error
ONERROR CLEAR

Jumps to the error handling routine defined by the label.
ONERROR GOTO    It can be removed (hence reverting to ONERROR ABORT) replacing the label with
[label | OFF]    OFF.
Using RETURN inside the error handling routine will continue the execution on the
line following the error.

When an error occurs, the following constants are available :

 CONSTANT    DESCRIPTION

            Returns the line number where the error happened. Value of 0 means no error.
BAS.ERRLINE It is reset to 0 with the command ONERROR CLEAR or running the program or with the
            command ONERROR IGNORE or ONERROR SKIP.

Returns a number where non zero means that there was an error.
BAS.ERRNUM    It is reset to 0 with the command ONERROR CLEAR or running the program or with the
command ONERROR IGNORE or ONERROR SKIP.

Return a string representing the error message that would have normally been displayed
BAS.ERRMSG$ on the console. It is reset to “No Error” running the program or with the command
ONERROR CLEAR or ONERROR IGNORE or ONERROR SKIP.

Example of error handling using the command ONERROR GOTO :

ONERROR GOTO Error_Handler
Print "start"
Print 3/0 ' this generates a divide by zero error
Print space$(60000) ' this generates an out of memory error
End

Error_Handler:
Print "Error text "; BAS.ErrMsg$
Print "Error num "; BAS.ErrNum
Print "Error line "; BAS.ErrLine
Return ' returns to the line following the error
