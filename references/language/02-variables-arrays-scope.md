<!-- Annex32 manuale 2.99.29, sezione "Variables:" (testo verbatim, immagini omesse) -->

Variables:
The interpreter has 2 types of variables:
   -     Floating Point (double precision)
   -     String
Floating point variables can store numbers with decimal points; they can also store integer numbers with a precision equivalent to 32bits.

Strings contain sequences of characters (example "my program") and must be terminated by "$".
The strings are not limited in size, they are only limited by the amount of memory available.
NOTE: The string variables cannot contain the character with ASCII code 0 (zero) because it is used internally as an end of string delimiter.

The variables are defined as any name starting with an alpha character (a, b, ..z) followed by any alphanumeric character (a..z, 0..9); it can also include the "_" (underscore).
The case is don’t care, so ‘’Num" is equivalent to "nuM".
The variable name length is limited to 31 characters maximum, including the "$" for the strings.
There are no limits in terms of number of variables; the only limit is the RAM memory available.
Example:

NUM = 10.56
myString$ = "this is My String"
this_is_my_value$ = "ESP8266"
number = 8826621

Numeric variables and string variables are managed separately so the same name can be used; this means that A and A$ are different variables that can coexist at the same time (even if this could lead to
confusion).

Constants:
The numeric constants can have the following format :
A = 5 : Z = 1.5
B = 1.23456E5 -> same as 123456
C = 1.23456E+5 -> same as 123456
D = 1.23456E-3 -> same as 0.00123456

The string constants are simply defined as a text between quotes:
A$ = "This is my string" : B$ = "another string"

The strings can include the character " (quote) simply typing it two times :
A$ = "this is ""MY"" string"

The | (vertical bar) can also be used as a string literal.
This permit to include the " (quote) easily inside a string constant :
A$ = |this is a "string" constant|

The hexadecimal constants can be defined simply prefixing it with &h :
E = &hABCD -> equivalent of decimal 43981 (hexadecimal constant)
F = &hA0 -> equivalent of decimal 160

The binary constants can be defined simply prefixing it with &b :
E = &b00000101 -> equivalent of decimal 5 (binary constant)
F = &b10000001 -> equivalent of decimal 129

The octal constants can be defined simply prefixing it with &o :
E = &o377 -> equivalent of decimal 255 (octal constant)
F = &o17 -> equivalent of decimal 15

Arrays:
Arrays are defined using the DIM command.

Their names follow the same rules as the regular variables and are followed by parenthesis (brackets) containing the index. The subscript starts from 0, but you can adjust the lower limit using

OPTION.BASE 1.

The scope of the Arrays is always global (see next paragraph).
Example:
DIM A(100)    define a floating point array with 101 elements (index from 0 to 100)
DIM ABC$(50)    define a string array with 51 elements (index from 0 to 50)
A(15) = 1234.5678
ABC$(49) = "Hi friend!"

The arrays can have up to 5 subscripts (dimensions), examples:
DIM A(50,50) -> create a floating point array with 51*51 elements (2601)
DIM J$(4, 4, 4) -> create a string array with 5 * 5 * 5 elements (125)

If the command OPTION.BASE 1 is executed the subscripts start from 1 and an error will be raised when trying to use the index 0.
This line OPTION.BASE 1 must be present in the code before array declaration.
In this case
DIM A(100)    define a floating point array with 100 elements (index from 1 to 100)
DIM ABC$(50)    define a string array with 50 elements (index from 1 to 50)

Notice that declaring a multi-dimensional array with multiple subscripts uses elements for every possible combination of subscripts, whereas in practice it may be preferable to declare multiple arrays with
the same subscript, eg:
users=4
DIM Name$(users)
DIM Address$(users)
DIM Tel$(users)
Which only uses 5 + 5 + 5 elements (15)

NOTE:
The numerical Arrays are always initialised at 0 with the command DIM.
The string Arrays are always initialised as null string with the command DIM.
There are no limits to the number of arrays or their size, the only restriction is the RAM memory available.

The arrays can be re-dimensioned using the same command DIM.
In this case all the existing elements will maintain the previous value except the new elements that will be initialised at 0 or null string.

Example :
 DIM A(5)    ' all the elements are initialised at 0
 A(0) = 123
 Print A(0)   ' print 123
 Dim A(10)
 Print A(0) ' print the same value 123
 Print A(10) ' print 0

In addition the elements of the arrays can be initialised with a given value during the command DIM.
Example :
DIM A(5) = 0, 1, 2, 3, 4, 5    ' set A(0)= 0, A(1)= 1, A(2)=2, ….
If the command OPTION.BASE 1 is executed before
DIM A(5) = 0, 1, 2, 3, 4, 5    ' set A(1)= 0, A(2)= 1, A(3)=2, ….

The same can be done with string arrays.
Example :
DIM A$(5) = "zero", "one", "two", "three", "four", "five"

Two additional functions can be used to determine the bound limits of arrays:

LBOUND(array() [, dimension]) : Returns the lower bound of the specified array dimension.

UBOUND(array() [, dimension]) : Returns the upper bound of the specified array dimension.

Example :
 OPTION.BASE 0
 DIM A(100)
 print LBOUND(a()) ' print 0 (option.base 0)
 print UBOUND(a()) ' print 100

 OPTION.BASE 1
 DIM A(10, 20)
 print LBOUND(a(), 1) ' print 1 (option.base 1)
 print LBOUND(a(), 1) ' print 1 (option.base 1)
 print UBOUND(a(), 1) ' print 10
 print UBOUND(a(), 2) ' print 20

Scope of the variables:
Variables and arrays defined in the main code are global, therefore any variable is accessible from any part of the code after it has been previously defined there.

Variables and arrays defined inside “user defined” subroutine (SUB) are visible only inside that sub and inside all the code called by that subroutine; their content (and their memory space) is removed at
the end of the SUB

The LOCAL command permits defining local variables inside of "user defined" subroutines; this permits to use the same name of an “already existing” variable locally without modifying the original.

As for all the variables defined inside SUB, they will disappear at the end of the subroutine.

Example:
 A = 10
 B = 20
 C = 30
 mysub "Hello"
 PRINT A,B, C
 END

 SUB mysub(a$)
   LOCAL A,B
   A = 123
   B = 456

   C = 789
   D = 8888
   PRINT A$, D
 END SUB

In this example, calling the user-defined subroutine "mysub" will not modify the content of the global variables A and B (defined locally) but will modify the content of the variable C (not defined locally) and
the variable D will disappear at the end of the SUB.

Bases of the language
The keywords recognized by the interpreter can be defined into 3 classes:
   - Operators
   - Commands
   - Functions

The Operators are symbols that tell the compiler to perform specific mathematical or logical manipulations.
Commands and Functions both execute an action, but functions also return a data value.
For example PRINT is a command and SIN() is a function whereas the ‘+’ in a = b + 5 is an operator.
The string functions are always followed by the "$" symbol if they return a string value.
In addition to commands and functions there are all the internal interpreter internal commands that are part of the language itself.
