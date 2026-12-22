<!-- Annex32 manuale 2.99.29, sezione "Regular Expressions (RegEx)" (testo verbatim, immagini omesse) -->

Regular Expressions (RegEx)
Regular expressions (regex) are sequences of characters that form a search pattern, used to match and manipulate text strings based on certain rules. They provide a powerful way to search, replace, and
validate strings using patterns that define sets of strings, characters, or character classes. Regular expressions are widely used in text processing tasks, such as pattern matching, data validation, and text
manipulation, across various programming languages and software applications.
The current implementation processes regular expressions identical in syntax to Lua's string.match, string.find, and similar functions. This adaptation allows seamless integration with Lua code, facilitating
familiar usage
patterns for users accustomed to Lua's regular expression syntax.

The regex functions available are :

REGEX.FIND(string$, pattern$, [start], [result$])

   -   Searches string$ for the first occurrence of pattern$.

This function retrieves the position of the substring within the string$ that matches the specified pattern$, starting from the specified start position. If a capture is designated in the pattern$ (further
elaborated below) the function returns the position of the captured substring and if the result$ string variable is specified, the captured substring will be copied into it.

Parameters

   -   string$ : String to search.
   -   pattern$ : Lua-style pattern to match.
   -   start : Optional starting position within string$. The default is 1.
   -   result$ : Optional string variable that receives the matched text or capture.

Returns

   - Position (1-based) of the first match.
   - 0 if no match is found.

If the pattern contains captures, the returned position refers to the first captured substring, and result$ receives the contents of that capture.

Example:

p = regex.find("The quick brown fox", "(%a+)", 1, a$)
wlog p, a$ ' prints 1   The

REGEX.MATCH(string$, pattern$, [result_array$()])

   -   Attempts to match pattern$ against string$ and extracts any captured substrings

This function returns the number of captures designated in the pattern$ (further elaborated below) that match in the string$. If the array variable result_array$() is specified, all captures are copied into the
array.

Parameters

   - string$ : String to examine.
   - pattern$ : Lua-style pattern.
   - result_array$() : Optional string array that receives all captures.

Returns

   - Number of captures that matched.
   - 0 if no match is found.

Example:
n = regex.match("John Smith", "(%a+)%s+(%a+)", a$())
wlog n, a$(0), a$(1) 'prints 2    John    Smith

REGEX.GLOBALMATCH(string$, pattern$, [result_array$()])

   -   Searches string$ for all non-overlapping occurrences of pattern$ and extracts any captured substrings

This function returns the number of substrings within string$ that match the specified pattern$. If the array variable result_array$() is specified, each matched substring is copied into successive elements
of the array.

Parameters

   - string$ : String to examine.
   - pattern$ : Lua-style pattern.
   - result_array$() : Optional string array that receives all matched substrings.

Returns

    - Number of matches found.
    - 0 if no match is found.

If result_array$() is specified, each element of the array contains one complete match.

Example:
n = regex.globalmatch("The quick brown fox", "(%a+)", a$())
wlog n, a$(0), a$(1), a$(2), a$(3) ' prints 4    The    quick    brown    fox

n = regex.globalmatch("abc123def456", "%d+", a$())
wlog n, a$(0), a$(1) ' prints 2   123    456

regex.globalmatch() is particularly useful for tokenising text, extracting lists of values, and iterating over all occurrences of a pattern without repeatedly calling regex.find() or regex.match().

Patterns
The standard patterns (character classes) you can search for are:

. --- (a dot) represents all characters.
%a --- all letters.
%c --- all control characters.
%d --- all digits.
%l --- all lowercase letters.
%p --- all punctuation characters.
%s --- all space characters.
%u --- all uppercase letters.
%w --- all alphanumeric characters.
%x --- all hexadecimal digits.
%z --- the character with hex representation 0x00 (null).
%% --- a single '%' character.
%1 --- captured pattern 1.
%2 --- captured pattern 2 (and so on).
%f[s] transition from not in set 's' to in set 's'.
%b() balanced nested pair ( ... ( ... ) ... )

Important! - the uppercase versions of the above represent the complement of the class. eg. %U represents everything except uppercase letters, %D represents everything
except digits.

Magic characters

There are some "magic characters" (such as %) that have special meanings. These are:

^$()%.[]*+-?

If you want to use those in a pattern (as themselves) you must precede them by a % symbol.

eg. %% would match a single % .

In practice, it is safe to put % in front of any non-alphanumeric character. If in doubt, put a % in front of a special character.

Sets

You can build your own pattern classes (sets) by using square brackets, eg.

[abc] ---> matches a, b or c
[a-z] ---> matches lowercase letters (same as %l)
[^abc] ---> matches anything except a, b or c
[%a%d] ---> matches all letters and digits
[%a%d_] ---> matches all letters, digits and underscore
[%[%]] ---> matches square brackets (had to escape them with %)

You can use pattern classes in the form %x in the set. If you use other characters (like periods and brackets, etc.) they are simply themselves.

You can specify a range of characters inside a set by using simple characters (not pattern classes like %a) separated by a hyphen. For example, [A-Z] or [0-9]. These can be
combined with other things. For example [A-Z0-9] or [A-Z,.].

The end-points of a range must be given in ascending order. That is, [A-Z] would match upper-case letters, but [Z-A] would not match anything.

A hyphen at the start or end of a set is itself (matches a hyphen).

You can negate a set by starting it with a "^" symbol, thus [^0-9] is everything except the digits 0 to 9. The negation applies to the whole set, so [^%a%d] would match anything
except letters or digits. In anywhere except the first position of a set, the "^" symbol is simply itself.

Inside a set (that is a sequence delimited by square brackets) the only "magic" characters are:

] ---> to end the set, unless preceded by %
% ---> to introduce a character class (like %a), or magic character (like "]")
^ ---> in the first position only, to negate the set (eg. [^A-Z)
- ---> between two characters, to specify a range (eg. [A-F])

Thus, inside a set, characters like "." and "?" are just themselves.

Repetition

The repetition characters, which can follow a character, class or set, are:

+ ---> 1 or more repetitions (greedy)
* ---> 0 or more repetitions (greedy)
- ---> 0 or more repetitions (non greedy)
? ---> 0 or 1 repetition only

A "greedy" match will match on as many characters as possible, a non-greedy one will match on as few as possible.

Anchor to start and/or end of string

The standard "anchor" characters apply:

^ ---> anchor to start of subject string (must be the very first character)
$ ---> anchor to end of subject string (must be the very last character)

For example:

^You see ---> string must start with "You see"
experience$ ---> string must end with "experience"
^Tick$    ---> string must be exactly "Tick" with no other characters

Captures

You can also use round brackets to specify "captures":

You see (.*) here

Here, whatever matches (.*) becomes the first capture.

You can also refer to matched substrings (captures) later on in an expression:

wlog regex.find("You see dogs and dogs", "You see (.*) and %1", , z$)'print 9 (pos of dogs)

wlog z$ 'print dogs

wlog regex.find("You see dogs and cats", "You see (.*) and %1", , z$)'print 0 (not found)

wlog z$ 'empty string

This example shows how you can look for a repetition of a word matched earlier, whatever that word was ("dogs" in this case).

As a special case, an empty capture string returns as the captured pattern, the position of itself in the string. eg.
wlog regex.find("You see dogs and cats", "You .* ()dogs .*") 'print 9 (pos of dogs)

What this is saying is that the word "dogs" starts at column 9.

There is a limit of 32 captures that can be returned.

Balanced sequences

Finally you can look for nested "balanced" things (such as parentheses) by using %b, like this:

print (string.find ("I see a (big fish (swimming) in the pond) here",
     "%b()")) --> 9 41

After %b you put 2 characters, which indicate the start and end of the balanced pair. If it finds a nested version it keeps processing until we are back at the top level. In this case
the matching string was "(big fish (swimming) in the pond)".

Frontier patterns

A "frontier" (or boundary) pattern is used to assert a transition from one set of characters to another (eg. non-letters to letters, or non-digits to digits). This can be useful to detect
words, such as "log" but omit "blog" or "logging".

A frontier is specified as %f[set] and matches on a transition from not-in-set to in-set. For example, to match "log" on its own:

wlog regex.find ("There is a log here", "%f[%a]log%f[%A]") 'print 12 (pos of log)

wlog regex.find ("There is a blog here", "%f[%a]log%f[%A]") 'print 0 (not found)

wlog regex.find ("There is a logging here", "%f[%a]log%f[%A]") 'print 0 (not found)

The first frontier ("%f[%a]") matches on the transition from not-letters to letters. The second frontier ("%f[%A]") matches on letters to not-letters. Effectively this gives you a
word boundary match.

Multiple matches

The function REGEX.MATCH can be used to determine whether a string matches a given pattern and to extract captured substrings from it.
Basic Usage:

wlog regex.match ("You see dogs and cats" , "(dogs)") 'print 1 (1 capture)

wlog regex.match ("You see dogs and cats" , "(dogs).*(cats)") 'print 2 (2 captures)

wlog regex.match ("You see dogs and cats" , "(dos)") 'print 0 (no match)

Extracting multiple captures:
REGEX.MATCH can also be used to extract multiple captured substrings from a single match.

Example:

str$ = "date:1/11/2022 time:12:10:55 lat:N43.6047 long:E1.4442 elev:151"

pat$ = "date:(%d+/%d+/%d+) time:(%d+:%d+:%d+) lat:([NS][%d%.]+) long:([EW][%d%.]+) elev:(%d+)"

wlog regex.match(str$ , pat$, a$()) 'print 5 (5 captures)

for z = lbound(a$()) to ubound(a$())

  wlog a$(z) 'print 1/11/2022 12:10:55 N43.6047 E1.4442 151

next z

This function automatically creates or resizes the array a$() and fills it with the captured substrings.

If the array already exists, its content is replaced and it is automatically redimensioned to fit the number of captures.

Multiple occurrences in a string

To extract repeated patterns from a string (not just a single structured match), REGEX.GLOBALMATCH can be used.

This function scans the entire string and returns every non-overlapping match of the given pattern.

Example:
n = regex.globalmatch("The quick brown fox jumps over the lazy dog", "(%a+)", a$())

wlog n    ' prints 9

for i = lbound(a$()) to ubound(a$())
  wlog a$(i),
next i

Example with numeric extraction
n = regex.globalmatch("abc123def456ghi789", "%d+", a$())

wlog n   ' prints 3
wlog a$(0)   ' 123
wlog a$(1)   ' 456
wlog a$(2)   ' 789
