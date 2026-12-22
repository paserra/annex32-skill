<!-- Annex32 manuale 2.99.29, sezione "OPERATORS AND PRECEDENCE" (testo verbatim, immagini omesse) -->

OPERATORS AND PRECEDENCE
The following operators are available. These are listed in the following tables by order of precedence. Operators on the same line are processed with a left to right precedence.

Arithmetic operators:
^    Power

* /     \    MOD     Multiplication, division, integer division and modulo (remainder of the division)

+ -    Addition and subtraction

Shift operators:
x <<    These operate in a special way. << means that the value returned will be the value of x shifted
y    by y bits to the left while >> means the same only right shifted. They are integer functions and
x >> y    any bits shifted off are discarded and any bits introduced are set to zero.
For more information about the kinds of bitwise shifts, see Bitwise shifts.

Logical operators:
<>    <    >   <=    Not Equal, less than, greater than, less than or equal to,
  >=    =    greater than or equal to, equal

AND     OR    NOT XOR    Conjunction, disjunction, negation, Exclusive OR

String operators:
<>    <    >   <=    Not Equal, less than, greater than, less than or equal to,
  >=    =    greater than or equal to, equal

+    &    Add strings together

Bitwise operators:
AND OR    XOR NOT    Binary AND, binary OR, binary exclusive OR, binary negation
For more information about the bitwise operators, see Bitwise Operators

The operators AND, OR and XOR are integer bitwise operators. For example PRINT (3 AND 6) will output 2.

Expressions beginning with open parenthesis ‘(‘ are always considered numerical but the parser is able to determine if an expression is true or false even if the expression represents a string.

Each expression representing a comparison, returns a numerical value of 1 if the expression is true or 0 if false. For example 10 = 10 represents a value of 1 whereas 10 = 5 represents a value of 0.

The same logic is applied for string expressions where "abc" = "abc" represents a value of 1 and "abc" = "def" represents a value of 0.

This is very useful in the IF command and also in other expressions.
For example the following code :

 A$ = "on"
 If A$ = "on" then
    pin(4) = 1
 Else
   pin(4) = 0
 End if

Can be replaced by
 pin(4) = (a$ = "on")

The strings can also be compared to determine the alphabetical order.
To see whether a string is greater than another, Annex uses the so-called “ASCII” order.
In other words, strings are compared letter-by-letter.

For example:
("Z" > "A") is true
("Glow" > "Glee") is true
("Bee" > "Be") is true
("Bas" > "Bat") is false
The algorithm to compare two strings is simple:

Compare the first character of both strings.If the first character from the first string is greater (or less) than the other string, then the first string is greater (or less) than the second. We’re done. Otherwise, if
both strings’ first characters are the same, compare the second characters the same way. Repeat until the end of either string.

If both strings end at the same length, then they are equal. Otherwise, the longer string is greater.
In the examples above, the comparison "Z" > "A" gets to a result at the first step while the strings"Glow" and "Glee" are compared character-by-character:

    -    G is the same as G.
    -    l is the same as l.
    -    o is greater than e. Stop here. The first string is greater.

The comparison algorithm given above is roughly equivalent to the one used in dictionaries or phone books, but it’s not exactly the same. For instance, case matters. A capital letter "A" is not equal to the
lowercase "a". Which one is greater?
The lowercase "a". Why? Because the lowercase character has a greater index in the ASCII table.

Basic internal keywords:
IF command :
The IF can have the following syntax :
   1) IF expression THEN statement
   2) IF expression THEN statement1 ELSE statement 2
   3) IF expression THEN
              Statements
       ELSE
              Statements
       END IF
   4) IF expression THEN
Statements
              ELSEIF expression THEN
Statements
              ELSEIF ……..
………
       ELSE
              Statements
       END IF
Example:
 IF a > 100 THEN print "a"

 IF b <a THEN print "b" ELSE print "a"

 IF c > d THEN
    print "C"
    print "is greater"
 ELSE
    print "D"
    print "is greater"
 END IF ' (can also be ENDIF without space between END and IF)

 IF d = a THEN
    print "d"
    print "is like a"
 ELSEIF d = b
    print "d"
    print "is like b"
 ELSEIF d = c
    print "d"
    print "is like c"
 ELSE
    print "d"
    print "is unknown"
 END IF ' (can also be ENDIF without space between END and IF)

When the conditional is all on one line it does not need terminating with an END IF
Example    IF a=2 THEN PRINT "ok" ELSE PRINT "not ok"

The AND , OR keywords can be used between the expressions as long as they are in parenthesis.
Example:   IF (a=1) AND (b=2) THEN PRINT "ok"

Or

      IF ((a=2) AND (b=3) AND (c = 3)) OR (d=4) THEN PRINT "ok"

The IF can be nested
Example:

IF a=2 THEN
  IF b = 2 THEN
    IF c = 3 THEN
      PRINT "ok"
    END IF
  END IF
END IF

The “THEN” keyword can eventually be removed, even if this is not recommended.
Example:   IF a > 100 print "a" else print "b"

FOR loop
The FOR loop can have the following syntax :

FOR variable=init_value to end_value [step value]
 Statements
NEXT variable

The ‘step’ value can be positive or negative
Example:

FOR i=1 to 5
 Print i
NEXT i

Will print 1, 2, 3, 4, 5

FOR i=1 to 3 step 0.5
 Print i
NEXT i

Will print 1, 1.5, 2, 2.5, 3

FOR i=3 to 1 step -0.5
 Print i
NEXT i

Will print 3, 2.5, 2, 1.5, 1

The command EXIT FOR can be used to exit from the loop at any time:

FOR i=1 to 50
 IF i=10 THEN EXIT FOR
 Print i
NEXT i
Print "end of loop"

Optionally, the variable in the NEXT statement can be omitted.
This means that this program is valid :

FOR i=1 to 5
 Print i
NEXT

WHILE WEND loop
The WHILE WEND loop can have the following syntax :
WHILE expression
 Statements
WEND
The loop is iterated as long as the expression is true

Example:
i=0
WHILE i < 3
 Print i
 i=i+1
WEND

Will print 0, 1, 2

DO LOOP loop
The DO LOOP can have one of the following 4 syntax :

DO WHILE expression
  Statements
LOOP

DO UNTIL expression
  Statements
LOOP

DO
  Statements
LOOP WHILE expression

DO
  Statements
LOOP UNTIL expression

The command EXIT DO can be used to exit from the loop at any time

Example
i=0
DO
        Print i
        i = i + 0.5
LOOP UNTIL i >3
Will print 0, 0.5, 1, 1.5, 2, 2.5, 3

i=0
DO
        Print i
        i = i + 0.5
        IF i > 2 THEN EXIT DO
LOOP UNTIL i >3
Will print 0, 0.5, 1, 1.5, 2

SELECT CASE
The SELECT can have the following syntax:

SELECT CASE expression
 CASE exp1 [: Statements]
   Statements
 CASE exp2 TO exp3 [: Statements]
   Statements
 CASE exp4 [,exp5], ... [: Statements]
   Statements
 CASE ELSE
   Statements
END SELECT

Example:

a=4
SELECT CASE a
 CASE 1
  PRINT "case 1"
 CASE 2 : PRINT "case 2"
 CASE 3 : PRINT "case 3" : PRINT "can continue on same line"
 CASE 4 : PRINT "case 4"
  PRINT "can continue also on next line"
 CASE ELSE:
  PRINT "case else"
END SELECT

Multiple cases:
a=4

SELECT CASE a
 CASE 1     : PRINT "case 1"
 CASE 2, 3, 5 : PRINT "case 2 or 3 or 5"
 CASE 4     : PRINT "case 4"
 CASE 6 TO 8 : PRINT "case 6 to 8"
 CASE 9 TO 20 : PRINT "case 9 to 20"
 CASE ELSE:
  PRINT "case else"
END SELECT

The SELECT CASE can also handle string content:
SELECT CASE a$
 CASE "a" :
  PRINT "case a"
 CASE "a", "b", "c", "d" :
      PRINT "case a, b, c, or d"
 CASE "e" TO "h" :
      PRINT "case e to h"
 CASE ELSE:
  PRINT "case else"
END SELECT

GOTO
The GOTO can have the following syntax :
GOTO [LABEL | LAB$]

Example
a=5
   IF a > 5 THEN GOTO LABEL1
END
....

LABEL1:
PRINT "This is label1"
....

The goto must be considered as an obsolete command and is provided just for backward compatibility with old style Basic programs.

GOSUB
The GOSUB can have the following syntax :
GOSUB [LABEL | LAB$]
The called function must terminate with the command RETURN

Example
a=5
   IF a > 5 THEN GOSUB LABEL1
END
....

LABEL1:
PRINT "This is label1"
RETURN

DATA
The command DATA is used to store constant information in the program code, and is associated with the command READ. Each DATA-line can contain one or more constants separated by commas.
Expressions containing variables will be also evaluated here. The goal of the DATA is to avoid repetitive variable assignation lines, in particular for arrays.
The DATA values will be read from left to right, beginning with the first line containing a DATA statement. Each time a READ instruction is executed the saved DATA position of the last READ is advanced to
the next value. Strings must be written in quotes like string constants. The command RESTORE resets the pointer of the current DATA position, so the next READ will read from the first DATA found from the
beginning of the program.
In case READ uses the wrong variable type the error message "Type mismatch" appears while referring to the line number containing the READ statement that triggered the condition.
DATA lines may be scattered throughout the whole program code, but for the sake of clarity they would be better kept together at the beginning of the program.

The DATA can have the following syntax :    DATA const1 [,const2] …..
The constants can be Numerical or String.

Example :
DATA 1, 55.88, "constant", 99
READ A, B, C$, D
PRINT A, B, C$, D

Example without DATA:
dim colors$(5)
colors$(1) = "Red"
colors$(2) = "Green"
colors$(3) = "Blue"
colors$(4) = "Yellow"
colors$(5) = "Magenta"

Same example but using DATA:
DATA "Red", "Green", "Blue", "Yellow", "Magenta"
dim colors$(5)
For i=1 to 5
  Read colors$(i)
Next i

The command RESTORE can optionally define a label to set the DATA pointer to a specific point

Example
data 0, 1, 2, 3, 4, 5
block2:
data 10, 11, 12, 13, 14, 15
block3:
data 20, 21, 22, 23, 24, 25
block4:
data 30, 31, 32, 33, 34, 35

restore block3
for z = 0 to 5
  read a

  print a,
next z
restore block2
print " "
for z = 0 to 5
  read a
  print a,
next z
print "----------"

END
Define the end of the program. With this command the program stops.
It can also be :
END IF -> close the IF command
END SELECT -> closes the SELECT CASE command
END SUB -> closes the user defined SUB

EXIT
Permit to exit from a loop or a user defined SUB.
The syntax is :
EXIT DO -> exit from a DO loop
EXIT FOR -> exit from a FOR loop
EXIT SUB -> exit from a user defined SUB.

SUB
Define a user-defined subroutine, which the script can use like a command or function.
User-defined subroutines are effectively additional commands, so cannot be used as branch labels.
Permit to create a user defined command with optional parameters.
The syntax is SUB subname[(arg1 [,arg2] …)]
The variables are passed by reference; this means that the arguments, if modified inside the subroutine, will modify the original variable. This can be useful to return values from the subroutine (acting like a
function).
It is possible to pass arrays using the syntax array_name().
Using the LOCAL command will permit to define local variables (useful to avoid to modify existing global variables).

Example 1 : routine cube

SUB cube(x)
  PRINT X ^3
END SUB

cube 3 ' will print 27

Example 2: routine cube with returning argument

SUB cube(x,y)
  y = x ^3    ' the value is returned using the 2nd argument
 END SUB

 ret = 0
 cube 5, ret
 PRINT ret ' will print 125

Example 3: routine with local variables and returning argument

SUB left_trim(s$, ret$)
  LOCAL i
  i = 1
  DO UNTIL i = len(s$)
    IF mid$(s$, i, 1) <> " " THEN EXIT DO
    i = i + 1
  LOOP
  ret$ = mid$(s$, i)
END SUB

z$ = ""
FOR i = 1 to 3
  left_trim " remove space from left ", z$
  PRINT z$ + "--"
NEXT i

Will print
remove space from left    --
remove space from left    --
remove space from left    --
As you can see in this example, the variable i in the FOR loop is not modified by the LOCAL variable i in the subroutine.

Example 4: pass arrays

SUB pass_array(f(), c$())
  Dim myArray(10)
  myArray(0) = 456
  Print f(0), c$(0), myArray(0)
  f(1) = 123
  c$(1) = "myText"
END SUB

Dim alpha(10)
Dim beta$(10)
alpha(0) = 456
beta$(0) = "testme"
Pass_array alpha(), beta$()
Print alpha(1), beta$(1)

In this example, the array alfa() is passed locally to the array f() and the array beta$() is passed locally to the array c$().
Modifying locally these arrays change the value of the original one as their content is passed by reference.
The array “myArray” will disappear at the end of the SUB

Logical / boolean Operations
As the numerical variables are stored internally as double precision floating numbers, it is possible to store numbers with a precision equivalent to 32 bits.
Several boolean operators are available to manipulate these numbers..

The first operator is the bit shift; it can be shift left << or shift right >>
This operator permits to shift the number of a specified number of positions to left or right.

Example
A = 1
Print A << 3 ' will print 8

A = 16
Print A >> 2 ' will print 4

The operators AND , OR , XOR are also available :

A = 24
A = 15
Print A AND B ' will print 8

A = 24
A = 15
Print A OR B ' will print 31

A = 24
A = 15
Print A XOR B ' will print 23

The unary operator NOT is also available. It inverts all the bits from 0 to 1:
A = 0
Print Hex$(NOT A) ' will print FFFFFFFF

For a 32 bits number, assuming 4 bytes ABCD where A is the MSB and D the LSB, the bytes can be extracted as follows :

VAR = &h12345678 ' this is a 32 bits variable

D = VAR AND &hFF
C = (VAR >> 8) AND &hFF
B = (VAR >> 16) AND &hFF
A = (VAR >> 24) AND &hFF

For more information, see Bitwise Operators
