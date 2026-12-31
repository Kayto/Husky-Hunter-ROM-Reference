# 3. Hunter BASIC

Hunter BASIC is the machine's main programming language and lives entirely in ROM. This chapter
follows a program from the keyboard to execution: how lines are stored, how the interpreter runs
them, how numbers, variables and strings are kept, and how errors, event traps and files work.
Figures quoted from the manual (version V09F) are marked as such; everything else comes from the
firmware.

## Where BASIC lives

BASIC is spread across the ROM rather than sitting in one EPROM:

| Part | Where |
|------|-------|
| Statement loop, error handling, expression evaluation, line search, INCHR and LINCHR | EPROM0 (0F2CH-1FFFH) |
| Keyword table, tokeniser and detokeniser, dispatch tables, decimal floating-point maths, messages, WINCHR, WINPUT, OPCHR and LOPCHR | EPROM1 |
| File channels (OPEN, CLOSE, PRINT #) | EPROM2 |
| Statements such as POWER, ON COM, ON TIME$, graphics, error statements | EPROM4 |
| Variable table access, string input scanning, the program loader | The font / BASIC overlay (ROM BA60H, run from RAM at E72AH) |

## From a typed line to a stored line

When a line is entered, `TOKENIZE_LINE` (205BH) replaces every keyword with a token, a single byte
with the top bit set, and builds the result in a line buffer at F400H. Keywords come in two sets.
Most are one byte; a second set is written as an FEH prefix byte followed by the token, which lets
the same token value mean two different keywords. Token 80H is LET while FE 80H is LINE, and 8BH is
DIM while FE 8BH is COM. The keyword table in EPROM1 holds both sets: plain keywords first, then,
after an end marker, the FEH-prefixed ones (`EPROM1_TOKEN_TBL_FE`, 2367H). A few keywords share a
token as aliases; `?` is the same token as PRINT.

[Chapter 5](05_LOCATIONS.md#basic-keyword-to-handler-map) lists every keyword with its token and the
ROM routine that carries it out. A handful of keywords are reserved in the table but have no
implementation in this ROM; using one gives a syntax error. MOD is an example: it is in the keyword
table and has an operator slot, but the slot holds only the syntax-error routine, so `7 MOD 2`
gives STX. DELETE is a different case. It is in the manual's list of reserved words, with no entry
of its own, and its table slot leads to a routine that returns at once. DELETE on its own is
accepted and does nothing; anything after it, such as a line range, gives STX.

### How a program is stored

A BASIC program sits in the execution page of RAM (page 80H, see [chapter 1](01_MACHINE.md)),
starting at 0101H. Each line is one record:

| Bytes | Contents |
|------:|----------|
| 1 | Length of the whole record |
| 2 | Line number, low byte first (0 to 65535) |
| n | The line's text with keywords replaced by tokens |
| 1 | Carriage return (0DH) |

A record whose length is 01H marks the end of the program, and the firmware keeps a pointer to the
end in `RAM_PAGE_CTX_HL` (F809H). This matches the manual, which gives four bytes as the minimum cost
of a line and 254 characters as the longest line. To find a line, the interpreter walks the records
from the start, comparing line numbers, and stops at the first one that is equal or higher. That is
how GOTO and GOSUB find their target, and how a new line is put in its place.

## Running a program

At the heart of the interpreter is a short loop, `BASIC_STMT_LOOP` (13ADH), run once per statement:

1. Check the event traps: a key with ON KEY set, data arriving with ON COM set, the clock reaching
   an ON TIME$ alarm, the power key. If one has fired, its handler is called first.
2. Check the keyboard: ESC or Ctrl-C stops the program with `* Break`; the BRK key goes to the
   ON BREAK handler if one is set.
3. Execute one statement (`BASIC_STMT_EXEC`, 1413H). If the statement starts with a keyword token,
   the routine for that keyword is looked up in the dispatch tables. Otherwise the statement is an
   assignment, handled by the expression code.
4. Skip the statement separator (`:` or the end of the line) and go round again.

Because the traps are checked between statements, an event can interrupt a program at any statement
boundary but never part-way through one. The manual describes the same rule for ON KEY: "the
interrupts are tested at the beginning of every Basic statement".

### Tracing

TRON, LTRON and TROFF work as the manual describes. When a new program line starts, the
interpreter prints its number in square brackets followed by a space: on the screen after TRON, on
the printer after LTRON. TROFF stops both. The setting is one byte, `RAM_TRACE_MODE` (F9CCH):
0 for off, 1 for the screen, 2 for the printer. A second flag, set by GOSUB and cleared by GOTO and
by the three trace statements, can also hold the trace back; what it is for has not been traced.

### The stacks

Three small stacks in common RAM keep the interpreter's working state:

| Stack | Where | Holds |
|-------|-------|-------|
| Control stack | Downward from FB2CH, limit FAC9H (`CTRL_STK_LIMIT`) | FOR, WHILE and GOSUB records. Running out gives error CSK. |
| Floating-point heap | Downward from FCE5H | Intermediate numbers while an expression is evaluated, 9 bytes each |
| String-function stack | Downward from FFC1H | Pending LEFT$ / RIGHT$ / MID$ while a string expression is parsed |

## Expressions and numbers

Expressions are evaluated with an operator-precedence table (`OP_DISPATCH_TBL`, 272FH): each
operator has a priority and a routine, so `2+3*4` multiplies first. Functions are found through two
more tables, one for plain function tokens (`FN_DISPATCH_TBL`) and one for FEH-prefixed ones
(`FE_FN_DISPATCH_TBL`). A few, such as `JSR$`, are recognised directly by the expression code
instead.

Numbers are decimal floating point: digits are held two to a byte (binary-coded decimal) with a
separate exponent byte, so decimal fractions such as 0.1 are exact. Working values on the
floating-point heap use 9 bytes. Stored numbers come in two sizes:

| Kind | Bytes | Accuracy (manual) |
|------|------:|-------------------|
| Single precision (all simple variables, ordinary arrays) | 5 | 6 digits |
| Double precision (arrays declared with `!`, such as `DIM A!(10)`) | 9 | 14 digits |

The manual gives the range as plus or minus 9.99999E plus or minus 126.

## Variables

Variables are kept in a table, the "symbol table" in the manual, in the execution page. It starts
at the address held in `RAM_VAR_TBL` (FF65H) and grows downward, towards the end of the program
text. Every entry is 7 bytes: the 2-character name and a 5-byte value. A new variable is added at the
end of the table when it is first used. If the table would run into the program, BASIC stops with
error MEM.

A name is one letter, optionally followed by a letter or digit, which the manual counts as 962
possible names. The top bit of each name byte serves as a type flag, used for example to mark
arrays; DIM creates the array's entry, and dimensioning a name that already exists gives error
DIM. The same table also holds things that are not ordinary variables:

- **PI** is built in. Looking up the name PI returns a fixed record in ROM holding 3.14159, which is
  why the manual lists PI among the names to avoid.
- **Open files** are recorded as entries with a reserved name (see Files below).

Array elements take 5 bytes each for single precision, 9 for double precision and N for a string
array of N-character strings, plus a 7-byte header (manual figures).

## Strings

A string can be up to 254 characters long (manual). String expressions are built in a working
buffer; an expression too long or too complex for it gives error STR ("string complexity"). The
less common string functions include `JSR$(A,N)`, which turns a number into an N-character string,
right-justified and padded with zeros: `JSR$(-12.34,8)` gives `-0012.34`.

## Errors

When something goes wrong, `BASIC_ERROR` (106EH) records the error code and the current line number,
then either jumps to an ON ERROR handler or prints a report such as `* MEM Error in line 120`. The
messages are three-letter codes, kept in a table in EPROM1 (`BASIC_ERR_TBL`, 2502H). The ERR and ERL
functions return the code and line of the last error, ERROR *n* raises one deliberately, and RESUME
returns from an ON ERROR handler.

| Code | Message | Meaning (from the manual) |
|-----:|---------|---------------------------|
| 0 | ARG | Function called with an argument out of range |
| 1 | STX | Syntax error |
| 2 | CSK | Control stack: FOR / NEXT, WHILE / WEND or GOSUB / RETURN out of step |
| 3 | SSK | System stack: POP of a variable that was never pushed |
| 4 | DIN | Direct input: a statement that makes no sense as a command, such as NEXT |
| 5 | DIM | Attempt to redefine an existing variable |
| 6 | FP | Illegal floating-point operation, such as division by zero |
| 7 | LNo | Reference to a line number that does not exist |
| 8 | SQR | Square root of a negative number |
| 9 | MAG | Array element beyond the array's dimension |
| 10 | RD | READ with invalid or missing DATA |
| 11 | MEM | Program, variables or arrays have run out of memory |
| 12 | ARY | Element of an array that was never dimensioned |
| 13 | BAS | Attempt to run something that is not a BASIC program |
| 14 | HLP | HELP statement with an illegal line number |
| 15 | TYP | Type mismatch: string where a number was expected |
| 16 | STR | String expression too complex for the space available |
| 17 | RES | RESUME without an error |
| 18 | FNF | File not found |
| 19 | IFN | Illegal file name |
| 20 | FOP | File already open |
| 21 | FNo | File number greater than MAXFILES |
| 22 | FCL | File not open |
| 23 | FOO | File is open for output |
| 24 | FOI | File is open for input |
| 25 | WWD | WHILE without WEND, or WEND without WHILE |
| 26 | DSK | Disk access error |
| 27 | SFE | Not in the manual. Raised only by the `.SYS` loader (system call 49) when the file is missing or empty, fails its checksum or does not start with the expected ID |
| 28 | IPE | Not in the manual. Raised when a program reads past the end of a file, including OPEN ... FOR INPUT of an empty file |

The manual reserves codes 27 to 255 for user-defined errors, shown as `???`. This ROM uses 27 and 28
itself, so only codes 29 and up print `???`: a sign that SFE and IPE were added after the manual was
written.

## Event traps

Hunter BASIC can run a subroutine or line when something happens outside the program. All the traps
are checked by the statement loop between statements.

| Statement | Fires when | Notes |
|-----------|------------|-------|
| ON ERROR GOTO *line* | An error occurs | GOTO 0 inside the handler gives up and reports the error |
| ON BREAK GOTO *line* | The BRK key is pressed | BRK and ESC are one key; ESC, its shifted form, still stops the program |
| ON KEY (*n*) GOSUB *line* | Function key *n* is pressed (1 to 8), or a cursor code arrives (11 to 14) | 11 to 14 trap cursor up, left, right and down, which the manual does not number. A key that has fired cannot fire again until its handler is done, though one further press is remembered. KEY (*n*) ON / OFF / STOP control each key |
| ON COM GOSUB *line* | Data arrives at the RS-232 port | COM ON / OFF / STOP control it. COM STOP remembers an event and delivers it when the trap is turned back on |
| ON COMMS GOTO *line* | A communications failure | A separate statement from ON COM, with its own line and switch |
| ON TIME$ = "*time*" GOSUB *line* | The real-time clock reaches the given time | The time is compared at each statement |
| ON POWER *line* | The power key is pressed, or the automatic switch-off time-out expires | ON POWER RESUME switches off but resumes the program at the next power-on; ON POWER OFF restores normal switch-off |

The handlers are found with the ordinary line search, and the GOSUB-style traps leave a return
record on the control stack so that RETURN goes back to the interrupted statement.

## Help text

HELP *n* makes a block of REM lines the text for the HELP key. The statement checks that line *n*
exists (HLP error if it does not) and stores the line's address in the help vector at F784H
(`RAM_HELP_VECTOR`, VECTOR in the manual). The manual says the HELP key does nothing until a HELP
statement has run. The statement also writes the key's code, 86H, to FF64H, which is probably what
turns the key on.

Pressing HELP then runs `HELP_DISPLAY` (B324H). It clears the screen, skips the first four bytes
of the line (the length, the line number and the REM token, as the manual says) and shows the text.
The cursor down and up keys scroll, other keys beep, and HELP again restores the screen and cursor
and goes back to whatever was running. The keyboard handler ignores the key in graphics mode, as
the manual says, and also in the editor. CALL saves the help vector before it enters a
machine-code routine and puts it back afterwards.

## Files

BASIC files live on the RAM disk managed by DEMOS (see [chapter 2](02_DEMOS.md#the-ram-disk)).
OPEN, CLOSE, PRINT # and INPUT # work through numbered channels, up to the limit set by MAXFILES.
Each open channel is recorded in the variable table under a reserved name, the byte AFH followed
by the channel number, so finding a file's state uses the same lookup as finding a variable. The
checks a program can run into, in order, are: channel number too large (FNo), channel not open
(FCL), and writing to a file open for input (FOI). When a program ends, all channels are closed
and output files are finished with the end-of-file character (Ctrl-Z, 1AH).

MAXFILES n (`STMT_MAXFILES`, 4292H) sets aside n channels of 168 bytes each just below D6FFH,
moving the top of the variable table down to make room. A channel holds a CP/M file control
block, a position byte and a 128-byte record. OPEN name FOR INPUT, OUTPUT or APPEND AS #n
(`STMT_OPEN`, 42B8H) gives the name the extension DTA unless it has one, refuses a channel that
is already open (FOP), and then:

- INPUT opens the file and reads its first record; an empty file gives IPE and a missing one DSK.
- OUTPUT deletes any file of that name and makes a new one.
- APPEND makes the file if it does not exist; otherwise it reads the last record and positions
  at its Ctrl-Z, so that new text replaces the end-of-file mark.

PRINT # and INPUT # then move one character at a time through the channel's record, writing it to
the RAM disk when it is full and reading the next when it runs out (IPE past the end of the
file). All of this goes through the CP/M-style file functions described in
[chapter 2](02_DEMOS.md#the-ram-disk). Saving or loading a program as text uses the same code
through an internal channel, 11H, that works on DEMOS's own file control block.

## Editing programs

The manual describes the Hunter's editor as one tool for text files and for BASIC programs. Typing
EDIT at the BASIC prompt, or pressing function key 3, turns the program in memory back into plain
text and opens it in the text editor. That editor is also used by the DEMOS EDIT command, and is
entered through `EDITOR_MODE_ENTER` (9677H). EDIT followed by a file name edits that file instead;
a BASIC program file (extension HBA) is shown as text and turned back into a program when the
editor saves it or is left. EDIT on its own gives error MEM if the stored program already reaches
9000H, which leaves room for the text to grow as the keywords are spelled out.

When the editor is left, the text is turned back into a stored program by a loader that runs in the
font / BASIC overlay. `FONT_TOKEN_PARSE` starts it and `FONT_LOAD_LINE_COPY` takes one line of text
at a time. `TOKENIZE_LINE` then compresses each line and `FONT_PROG_LINE_PLACE` finds where it
belongs. A line with the same number replaces the old one; a line number on its own deletes that
line.

## Serial, wand and character input

Beyond PRINT and INPUT, Hunter BASIC has single-character I/O statements for its peripherals:

| Statement | What it does |
|-----------|--------------|
| INCHR | Reads one character from the keyboard without waiting for ENTER |
| LINCHR | The same from the RS-232 port |
| WINCHR | The same from the optional bar-code wand |
| WINPUT | INPUT from the wand |
| OPCHR / LOPCHR | Output characters to the screen / the RS-232 port |
| COM ON / OFF / STOP | Control RS-232 receive events for ON COM |

The wand statements work through a separate driver loaded from the RAM disk (`WAND39.SYS`,
`WANDEAN.SYS` or `WANDI25.SYS`). Those driver files were not part of a standard Hunter, so on a stock
machine the wand statements have nothing to load.

## Further reading

- [5. Useful ROM locations](05_LOCATIONS.md): the keyword map, the interpreter's entry points and its
  RAM variables.
- [2. DEMOS](02_DEMOS.md): the RAM disk and the file control blocks behind BASIC's files.
- [4. Display, keyboard and serial](04_IO.md): the screen, keyboard and serial port that BASIC's
  statements drive.
