<!-- Annex32 manuale 2.99.29, sezione "BASIC KEYWORDS" (testo verbatim, immagini omesse) -->

BASIC KEYWORDS

Keyword : Used in combination with the SELECT command
CASE

Permits to define arrays.
DIM array(size) [,   The arrays can be floating point or string.
…]    The number of dimensions (subscripts) is limited to 5.
Look at the chapter "Arrays" for more details

The DO loop
DO

Keyword : Used in combination with the IF and SELECT commands
ELSE

Keyword : Used in combination with the IF command
ELSEIF

Used in several forms:
END [IF | SELECT     END alone terminate the execution of the program
| SUB]    END IF to terminate the IF
END SELECT : to terminate a SELECT CASE
END SUB : to terminate a SUB

Used in combination with the IF command; can be also written as END IF
ENDIF

Permit to exit from a DO LOOP (EXIT DO), a FOR LOOP (EXIT FOR) or a
EXIT {DO | FOR |     SUB (EXIT SUB)
SUB}

FOR command; Used in combination with the NEXT command
FOR

Jumps to a named label; the flow control will come back as soon as the
GOSUB [label |    command RETURN is reached.
lab$]    The label must begin with a letter, not a number.
The contents of a string variable can be used instead of a static label name,
allowing choice of destinations for creating dynamic function calls

Jumps to a named label; the label must begin with a letter, not a number.
GOTO [label |    The contents of a string variable can be used instead of a static label name,
lab$]    allowing choice of destinations for creating dynamic jumps

IF command; used in combination with THEN, ELSE, ELSEIF, ENDIF and
IF    END IF

Optional for variable assignment
LET var =
expression

Keyword : Used in combination with the DO command
LOOP

Keyword : Used in combination with the FOR command
NEXT

Keyword : used in combination with the INTERRUPT command
OFF

Keyword : Used in combination with the PIN.MODE command
OUTPUT

Keyword : Used in combination with the PIN.MODE command
PULLUP

Keyword : Used in combination with the PIN.MODE command
PULLDOWN

Define a comment(remark); the symbol ‘ can be used instead
REM

Returns to the caller after a Gosub or an Event happened
RETURN

The SELECT CASE
SELECT

Keyword : Used in combination with the PIN.MODE command
SPECIAL

Keyword : Used in combination with the FOR command
STEP

Defines "user named" subroutines.
SUB    Refer to the paragraph "SUB" and "Scope of the variables" for more details.

Keyword : Used in combination with the IF command; this keyword is optional
THEN    in the IF command

Keyword : Used in combination with the FOR command
TO

Keyword : Used in combination with the DO command
UNTIL

Keyword : Used in combination with the WHILE command
WEND

The WHILE LOOP; also used as condition for the DO LOOP
WHILE
