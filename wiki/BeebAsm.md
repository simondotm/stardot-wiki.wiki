---
title: BeebAsm
permalink: wiki/BeebAsm/
layout: wiki
---

BeebAsm
=======

License
-------

This software is licensed under the [GNU GPLv3
license](http://en.wikipedia.org/wiki/GNU_General_Public_License) and
can be used for commercial or non-commercial purposes.

Downloads
---------

Never mind all the waffle! Where can I download this thing?!

The latest version of BeebAsm (1.00) for Windows is available here:

[`BeebASM-v1.00.zip`](/wiki/Media:BeebASM-v1.00.zip "wikilink") `  Mar` `30`
`2008` `13:02:19` `  217612` `bytes`

Previous versions are available here, should you wish to try them for
some reason:

[`BeebASM-v0.06.zip`](/wiki/Media:BeebASM-v0.06.zip "wikilink") `  Jan` `22`
`2008` `19:21:21` `  231418` `bytes`  
[`BeebASM-v0.05.zip`](/wiki/Media:BeebASM-v0.05.zip "wikilink") `  Jan` `10`
`2008` `10:55:42` `  231063` `bytes`  
[`BeebASM-v0.04.zip`](/wiki/Media:BeebASM-v0.04.zip "wikilink") `  Jan` `07`
`2008` `09:14:08` `  220084` `bytes`  
[`BeebASM-v0.02.zip`](/wiki/Media:BeebASM-v0.02.zip "wikilink") `  Dec` `20`
`2007` `13:41:35` `  218016` `bytes`  
[`BeebASM-v0.01.zip`](/wiki/Media:BeebASM-v0.01.zip "wikilink") `  Dec` `20`
`2007` `13:50:25` `  210048` `bytes`  

Additionally, versions for other platforms are available here:

*To be added: other platform downloads here*

About BeebAsm
-------------

BeebAsm is a 6502 assembler designed specially for developing assembler
programs for the BBC Micro. It uses syntax reminiscent of BBC BASIC's
built-in assembler, and is able to output its object code directly into
emulator-ready DFS disc images.

Many of the luxuries which come from assembling within the BBC BASIC
environment on a real BBC Micro are also available here, including
FOR...NEXT loops, conditional assembly (IF...ELSE...ENDIF), and all of
BASIC's numerical functions, including SIN, COS and SQR - very useful
for building lookup tables directly within a source file.

BeebAsm is distributed with source code, and should be easily portable
to any platform you wish.

BeebAsm 'philosophy'
--------------------

BeebAsm is not like most modern assemblers, in that it doesn't just
accept a source file, and output the corresponding object code file -
after all, what use is a raw 6502 executable file on a PC, outside of an
emulated BBC Micro environment?

Although BeebAsm *is* able to do this, this isn't the way it was
intended to be used. Instead, BeebAsm can be pointed at a BBC Micro DFS
disc image (.ssd or .dsd file), and can save blocks of assembled object
code directly onto the 'disc', as many or as few as you wish. It is up
to the source code to specify which blocks of assembled code to save,
and with which name, just as if you were assembling from within BBC
BASIC itself.

Features
--------

-   Uses standard 6502 syntax
-   Denote hex with '&'
-   Multiple statement lines, statements separated by colons
-   Define labels with .label, like BBC BASIC
-   Assign variables with addr=&70, like BBC BASIC
-   Add bytes, words and strings with EQUB, EQUW and EQUS - as an
    extension to BBC BASIC, these can take a comma-separated list
-   FOR...NEXT
-   IF...ELSE...ENDIF
-   Supports all of the BBC BASIC functions and operators in
    expressions, e.g. SIN, COS, SQR, DIV, MOD, etc etc
-   Save object code to a disc image or to a standalone file
-   INCLUDE "file" to include another source file
-   Ability to set a guard on a memory address so it will warn you if it
    is assembled over
-   Use braces { } to enclose blocks of code so that all labels and
    variables defined within will be local to that block.
-   INCBIN command to include a binary file in the object code.
-   SKIPTO <addr> to move the address pointer to the specified address,
    generating an error if we are already beyond this address.
-   MAPCHAR command to allow strings to be assembled using non-ASCII
    codes (this is maybe more useful than it sounds; there's an example
    in the documentation).
-   Warns if there is no SAVE command in the source code.

Example
-------

Rather than trying to explain anything about BeebAsm now, let's leap
straight into an example, as it can probably illustrate more about how
BeebAsm should be used than a thousand lines of text.

Take the following highly contrived source file: simple.asm

<tt>

`\ Simple example illustrating use of BeebAsm`  
  
`oswrch = &FFEE`  
`osasci = &FFE3`  
`addr = &70`  
  
`ORG &2000         ; code origin (like P%=&2000)`  
  
`.start`  
`    LDA #22:JSR oswrch`  
`    LDA #7:JSR oswrch`  
`    LDX #mytext MOD 256:STA addr`  
`    LDY #mytext DIV 256:STA addr+1`  
`    LDY #0`  
`.loop`  
`    LDA (addr),Y`  
`    BEQ finished`  
`    JSR osasci`  
`    INY`  
`    BNE loop`  
`.finished`  
`    RTS`  
  
`.mytext EQUS "Hello world!", 13, 0`  
`.end`  
  
`SAVE "MyCode", start, end`

</tt>

...and then build it with the following command:

<tt>

`beebasm -i simple.asm -do test.ssd -boot MyCode -v`

</tt>

This will do the following:

-   create a new disc image called test.ssd, set to \*OPT 4,3
-   assemble the 6502 code and create an executable on the disc called
    'MyCode'
-   create a !Boot file containing '\*RUN MyCode'
-   output a listing of the assembled code

Note how the syntax in the source file is very much like BBC BASIC, with
a few small differences which we'll look at in detail later.

Note also that the source code tells the assembler what should be saved
- in this example, all of the assembled code (from .start to .end), with
the filename 'MyCode'. This might at first seem strange, but it's
actually very simple and powerful: you have absolute control over what
gets saved. If we wished, we could assemble more code elsewhere and save
it as a separate file, whilst all the defined labels remained visible to
both chunks of code.

Command line options
--------------------

At its very most basic, you need know only one command line option:

`-i` `<filename>`

This specifies the name of the source file for BeebAsm to process. In
the absence of any switches specifying disc image filenames, SAVE
commands in the source code will write out object files directly to the
current directory.

`-do` `<filename>`

This specifies the name of a new disc image to be created. All object
code files will be saved to within this disc image.

`-boot` `<DFS` `filename>`

If specifed, BeebAsm will create a !Boot file on the new disc image,
containing the command '\*RUN <DFS filename>'. The new disc image will
already be set to \*OPT 4,3 (\*EXEC !Boot).

`-di` `<filename>`

If specified, BeebAsm will use this disc image as a template for the new
disc image, rather than creating a new blank one. This is useful if you
have a BASIC loader which you want to run before your executable. Note
this cannot be the same as the -do filename!

`-v`

Verbose output. Assembled code will be output to the screen.

`-d`

Dumps all global symbols in Swift-compatible format after assembly. This
is used internally by Swift, and is just documented for completeness.

Source file syntax
------------------

Assembler instructions are written with the standard 6502 syntax.

A label is defined by preceding it with a ".", as per the BBC Micro
assembler, e.g. .loop

Instructions can be written one-per-line, or many on one line, separated
by colons. A label need not be followed by a colon.

Comments are introduced by a semicolon or backslash. Unlike the BBC
Micro assembler, these continue to the end of the line, and are not
terminated by a colon (because this BBC Micro feature is horrible!).

Numeric literals are in decimal by default, and can be integers or
reals.

Hex literals are prefixed with "&".

A character in single quotes (e.g. 'A') returns its ASCII code.

BeebAsm can accept complex expressions, using a wide variety of
operators and functions. Here's a summary:

|                   |                                                                                   |
|-------------------|-----------------------------------------------------------------------------------|
| `+` `-` `*` `/`   | Addition, subtraction, multiplication, division                                   |
| `<<`              | Arithmetic shift left; same precedence as multiplication                          |
| `>>`              | Arithmetic shift right; same precedence as division                               |
| `^`               | Raise to the power of                                                             |
| `()` or `[]`      | Bracketed expression. Use \[\] to avoid confusion with 6502 indirect instructions |
| `=` or `==`       | Test equality; returns 0 or -1                                                    |
| `<>` or `!=`      | Test non-equality; returns 0 or -1                                                |
| `<` `>` `<=` `>=` | Other comparisons; returns 0 or -1                                                |
| `AND`             | Bitwise AND                                                                       |
| `OR`              | Bitwise OR                                                                        |
| `EOR`             | Bitwise EOR                                                                       |
| `DIV`             | Integer division                                                                  |
| `MOD`             | Integer modulus                                                                   |

<table>
<tbody>
<tr class="odd">
<td><p><code>LO(val)</code> or <code>&lt;val</code></p></td>
<td><p>Return lsb of 16-bit expression (like 'val MOD 256')</p></td>
</tr>
<tr class="even">
<td><p><code>HI(val)</code> or <code>&gt;val</code></p></td>
<td><p>Return msb of 16-bit expression (like 'val DIV 256')</p></td>
</tr>
<tr class="odd">
<td><p><code>-</code></p></td>
<td><p>Negate (unary minus)</p></td>
</tr>
<tr class="even">
<td><p><code>SQR(val)</code></p></td>
<td><p>Return square root of val</p></td>
</tr>
<tr class="odd">
<td><p><code>SIN(val)</code></p></td>
<td><p>Return sine of val</p></td>
</tr>
<tr class="even">
<td><p><code>COS(val)</code></p></td>
<td><p>Return cosine of val</p></td>
</tr>
<tr class="odd">
<td><p><code>TAN(val)</code></p></td>
<td><p>Return tangent of val</p></td>
</tr>
<tr class="even">
<td><p><code>ASN(val)</code></p></td>
<td><p>Return arc-sine of val</p></td>
</tr>
<tr class="odd">
<td><p><code>ACS(val)</code></p></td>
<td><p>Return arc-cosine of val</p></td>
</tr>
<tr class="even">
<td><p><code>ATN(val)</code></p></td>
<td><p>Return arc-tangent of val</p></td>
</tr>
<tr class="odd">
<td><p><code>RAD(val)</code></p></td>
<td><p>Convert degrees to radians</p></td>
</tr>
<tr class="even">
<td><p><code>DEG(val)</code></p></td>
<td><p>Convert radians to degrees</p></td>
</tr>
<tr class="odd">
<td><p><code>INT(val)</code></p></td>
<td><p>Round to integer (towards zero)</p></td>
</tr>
<tr class="even">
<td><p><code>ABS(val)</code></p></td>
<td><p>Take the absolute value</p></td>
</tr>
<tr class="odd">
<td><p><code>SGN(val)</code></p></td>
<td><p>Return -1, 0 or 1, depending on the sign of the argument</p></td>
</tr>
<tr class="even">
<td><p><code>RND(val)</code></p></td>
<td><p>RND(1) returns a random number between 0 and 1<br />
RND(n) returns an integer between 0 and n-1</p></td>
</tr>
<tr class="odd">
<td><p><code>NOT(val)</code></p></td>
<td><p>Return the bitwise 1's complement of val</p></td>
</tr>
<tr class="even">
<td><p><code>LOG(val)</code></p></td>
<td><p>Return the base 10 log of val</p></td>
</tr>
<tr class="odd">
<td><p><code>LN(val)</code></p></td>
<td><p>Return the natural log of val</p></td>
</tr>
<tr class="even">
<td><p><code>EXP(val)</code></p></td>
<td><p>Return e raised to the power of val</p></td>
</tr>
</tbody>
</table>

Also, some constants are defined:

|             |                                                                        |
|-------------|------------------------------------------------------------------------|
| `PI`        | The value of PI (3.1415927...)                                         |
| `FALSE`     | Returns 0                                                              |
| `TRUE`      | Returns -1                                                             |
| `*` or `P%` | A special symbol which returns the current address being assembled at. |

Variables can be defined at any point using the BASIC syntax, i.e. addr
= &70.

Note that it is not possible to reassign variables once defined. However
FOR...NEXT blocks have their own scope (more on this later).

Assembler directives
--------------------

These are keywords which control the assembly of the source file.

Here's a summary:

`ORG` `<addr>`

Set the address to be assembled from. This can be changed multiple times
during a source file if you wish (for example) to assemble two separate
blocks of code at different addresses, but share the labels between both
blocks. This is exactly equivalent to BBC BASIC's 'P%=<addr>'.

`SKIP` `<bytes>`

Moves the address pointer on by the specified number of bytes. Use this
to reserve a space of a fixed size in the code.

`SKIPTO` `<addr>`

Moves the address pointer to the specified address. An error is
generated if this address is behind the current address pointer.

`ALIGN` `<alignment>`

Used to align the address pointer to the next boundary, e.g. use ALIGN
&100 to move to the next page (useful perhaps for positioning a table at
a page boundary so that index accesses don't incur a "page crossed"
penalty.

`INCLUDE` `"filename"`

Includes the specified source file in the code at this point.

`INCBIN` `"filename"`

Includes the specified binary file in the object code at this point.

`EQUB` `a` `[,` `b,` `c,` `...]`

Insert the specified byte(s) into the code. Note, unlike BBC BASIC, that
a comma-separated sequence can be inserted.

`EQUW` `a` `[,` `b,` `c,` `...]`

Insert the specified 16-bit word(s) into the code.

`EQUS` `"string"` `[,` `"string",` `byte,` `...]`

Inserts the specified string into the code. Note that this can take a
comma-separated list of parameters which may also include bytes. So, to
zero-terminate a string, you can write:

<tt>

`EQUS "My string", 0`

</tt>

In fact, under the surface, there is no difference between EQUS and
EQUB, which is also able to take strings!

`MAPCHAR` `<ascii` `code>,` `<remapped` `code>`  
`MAPCHAR` `<start` `ascii` `code>,` `<end` `ascii` `code>,` `<remapped`
`code>`

By default, when EQUS "string" is assembled, the ASCII codes of each
character are written into the object code. MAPCHAR allows you to
specify which value should be written to the object code for each
character. Suppose you have a font which contains the following symbols
- space, followed by A-Z, followed by digits 0-9, followed by .,!?-'

You could specify this with MAPCHAR as follows:

<tt>

`MAPCHAR ' ', 0`  
`MAPCHAR 'A','Z', 1`  
`MAPCHAR '0','9', 27`  
`MAPCHAR '.', 37`  
`MAPCHAR ',', 38`  
`MAPCHAR '!', 39`  
`MAPCHAR '?', 40`  
`MAPCHAR '-', 41`  
`MAPCHAR ''', 42`

</tt>

Now, when writing strings with EQUS, these codes will be written out
instead of the default ASCII codes.

`GUARD` `<addr>`

Puts a 'guard' on the specified address which will cause an error if you
attempt to assemble code over this address.

`CLEAR` `<start>,` `<end>`

Clears all guards between the <start> and <end> addresses specified.
This can also be used to reset a section of memory which has had code
assembled in it previously. BeebAsm will complain if you attempt to
assemble code over previously assembled code at the same address without
having CLEARed it first.

`SAVE` `"filename",` `start,` `end` `[,` `exec]`

Saves out object code to either a DFS disc image (if one has been
specified), or to the current directory as a standalone file. 'exec'
specifies the execution address of the file when saved to a disc image.
A source file must have at least one SAVE statement in it, otherwise
nothing will be output. BeebAsm will warn if this is the case.

`PRINT`

Displays some text. PRINT takes a comma-separated list of strings or
values. To print a value in hex, prefix the expression with a '~'
character.

Examples:

<tt>

`PRINT "Value of label 'start' =", ~start`  
`PRINT "numdots =", numdots, "dottable size =", dotend-dotstart`

</tt>

`FOR` `<var>,` `start,` `end` `[,` `step]` `...` `NEXT`

I wanted this to have exactly the same syntax as BASIC, but I couldn't
without rewriting my expression parser, so we're stuck with this for
now.

It works exactly like BASIC's FOR...NEXT. For example:

<tt>

`FOR n, 0, 10, 2    ; loop with n = 0, 2, 4, 6, 8, 10`  
`    PRINT n`  
`    LDA #0:STA &900+n`  
`    LDA #n:STA &901+n`  
`NEXT`

</tt>

The variable n only exists for the scope of the FOR...NEXT loop. Also,
any labels or variables defined within the loop are only visible within
it. However, unlike BBC BASIC, forward references to labels inside the
loop will work properly, so, for example, this little multiply routine
is perfectly ok:

<tt>

`.multiply`  
`    \\ multiplies A*X, puts result in product/product+1`  
`    CPX #0:BEQ zero`  
`    DEX:STX product+1`  
`    LSR A:STA product:LDA #0`  
`    FOR n, 0, 7`  
`        BCC skip:ADC product+1:.skip   \\ would break BBC BASIC!`  
`        ROR A:ROR product`  
`    NEXT`  
`    STA product+1:RTS`  
`.zero`  
`    STX product:STX product+1:RTS`

</tt>

`IF...ELSE...ENDIF`

Use to assemble conditionally. Like anything else in BeebAsm, these
statements can be placed on one line, separated by colons, but even if
they are, ENDIF must be present to denote the end of the IF block
(unlike BBC BASIC).

Examples of use:

<tt>

`\\ build a rather strange table`  
`FOR n, 0, 9`  
`    IF (n AND 1) = 0`  
`        a = n*n`  
`    ELSE`  
`        a = -n*n`  
`    ENDIF`  
`    EQUB a`  
`NEXT`

`IF debugraster:LDA #3:STA &FE21:ENDIF`

</tt>

`{` `...` `}`

Curly braces can be used to specify a block of code in which all symbols
and labels defined will exist only within this block. Effectively, this
is a mechanism for providing 'local labels' without the slightly
cumbersome syntax demanded by some other assemblers. These can be
nested. Any symbols defined within a block will override any of the same
name outside of the block, exactly like C/C++ - not sure if I like this
behaviour, but for now it will stay.

Example of use:

<tt>

`.initialise`  
`{`  
`    LDY #31`  
`    LDA #0`  
`.loop              ; label visible only within the braces`  
`    STA buffer,Y`  
`    DEY`  
`    BPL loop`  
`    RTS`  
`}`  
  
`.copy`  
`{`  
`    LDY #31`  
`.loop              ; perfectly ok to define .loop again in a new block`  
`    LDA source,Y`  
`    STA dest,Y`  
`    DEY`  
`    BPL loop`  
`    RTS`  
`}`

</tt>

Tips and tricks
---------------

BeebAsm's approach of treating memory as a canvas which can be written
to, saved, and rewritten if desired makes it very easy to create certain
types of applications.

Imagine wanting to create a program which used the BBC Micro's main RAM,
plus 2 sideways RAM banks. If there was executable code in main RAM and
in both banks, it's quite likely that you'd want to share label names
amongst all of these blocks of code, so that main RAM routines could
page in the appropriate RAM bank and call a routine in it, and likewise
sideways RAM banks could call routines in main RAM.

Here's one way you could do that in BeebAsm:

<tt>

`   \\ Declare origin of main RAM code`  
`   ORG &1100`  
  
`   \\ Put a guard at the start of screen`  
`   GUARD &5800`  
  
`   .mainstart`  
`     LDA #5:STA &FE30   ; page in RAM bank 2`  
`     JSR bank2routine`  
`     ...`  
`   .mainroutine`  
`     ...`  
`   .mainend`  
  
`   SAVE "Main", mainstart, mainend, mainentry`  
  
  
`   \\ Declare origin of bank 1 code`  
`   ORG &8000`  
  
`   \\ Put a guard after the RAM bank so we don't stray over our boundary`  
`   GUARD &C000`  
  
`   .bank1start`  
`     ...`  
`     JSR mainroutine`  
`     ...`  
`   .bank1end`  
  
`   SAVE "Bank1", bank1start, bank1end`  
  
  
`   \\ Clear memory used by previous bank`  
`   CLEAR &8000, &C000`  
  
`   \\ Declare origin of bank 2 code`  
`   ORG &8000`  
  
`   \\ Put a guard after the RAM bank so we don't stray over our boundary`  
`   GUARD &C000`  
  
`   .bank2start`  
`     ...`  
`   .bank2routine`  
`     RTS`  
`     ...`  
`   .bank2end`  
  
`   SAVE "Bank2", bank2start, bank2end`

</tt>

Because all of this code is assembled in one session, label and variable
names persist across the assembly of all blocks of code.

For tidiness, you could move the source code for each block of code into
a different file, and then just INCLUDE these in your main source file:

<tt>

`   INCLUDE "main.asm"`  
`   INCLUDE "bank1.asm"`  
`   INCLUDE "bank2.asm"`

</tt>

Demo
----

There's a little assembler demo included called "demo.asm".

Build it with something like:

<tt>

`beebasm -i demo.asm -do demo.ssd -boot Code -v`

</tt>

and it will create a bootable disc image.

As well as demonstrating some of the features of BeebAsm (including
building lookup tables), it's also a fairly good demo of pushing the
hardware to its limits, in terms of creating a flicker-free animation,
updating at 50Hz. (This is not to say that it's particularly impressive,
but nonetheless, it really is pushing the hardware!!)

Version history
---------------

<table>
<tbody>
<tr class="odd">
<td><p>22/01/2008</p></td>
<td><p>0.06</p></td>
<td><p>Fixed bug with forward-referenced labels in indirect instructions.</p></td>
</tr>
<tr class="even">
<td><p>09/01/2008</p></td>
<td><p>0.05</p></td>
<td><p>Added MAPCHAR.<br />
Fixed SKIPTO (see, told you I was doing it quickly!).<br />
Enforce '%' as an end-of-symbol character.<br />
Fixed bug in overlayed assembly.<br />
Warns if there is no SAVE command in the source file.</p></td>
</tr>
<tr class="odd">
<td><p>06/01/2008</p></td>
<td><p>0.04</p></td>
<td><p>Added braces for scoping labels.<br />
Added INCBIN, SKIPTO.<br />
Added some missing functions (NOT, LOG, LN, EXP).<br />
Tightened up error checking on assembling out of range addresses (negative, or greater than &amp;FFFF).<br />
Now distinguishes internally between labels and other symbols.</p></td>
</tr>
<tr class="even">
<td><p>05/01/2008</p></td>
<td><p>0.03</p></td>
<td><p>Added symbol dump for use with Swift.</p></td>
</tr>
<tr class="odd">
<td><p>20/12/2007</p></td>
<td><p>0.02</p></td>
<td><p>Fixed small bug which withheld filename and line number display in error messages.</p></td>
</tr>
<tr class="even">
<td><p>16/12/2007</p></td>
<td><p>0.01</p></td>
<td><p>First released version.</p></td>
</tr>
</tbody>
</table>

Reporting bugs
--------------

There are bound to be loads. I wrote it quickly! Please help me zap all
the problems by reporting any bugs to me, Rich Talbot-Watkins,
[here](http://www.retrosoftware.co.uk/forum/viewforum.php?f=17) or via
[email](http://www.retrosoftware.co.uk/forum/memberlist.php?mode=viewprofile&u=57).

Thank you!
