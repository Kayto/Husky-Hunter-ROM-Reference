# 2. DEMOS: the command shell and the RAM disk

DEMOS ("Disk EMulation Operating System") is the part of the firmware a Hunter user meets first. It
is a small CP/M-style operating system: a command prompt, a file system that keeps files in
battery-backed RAM as if it were a disk, and the CP/M system-call interface, so that ordinary CP/M
programs run unchanged. This chapter covers the shell and its commands, the built-in programs, the
text editor, the RAM disk, the CONT (auto-run) mode and the CP/M interface. Figures quoted from the
manual (version V09F) are marked as such; everything else comes from the firmware.

## Where DEMOS lives

| Part | Where |
|------|-------|
| The system-call dispatcher and its table, the CP/M jump table, the RAM-disk services | EPROM0, run from the E000H copy and the dispatch overlay |
| Console and serial handlers for the system calls | EPROM2 and EPROM3 |
| The built-in COMS, CLCK and TERM programs | EPROM2 and EPROM3 |
| The text editor | EPROM4, continuing into EPROM5 |
| The command shell, the file commands, FORMAT, messages | EPROM5 (A4DFH-B31FH) |

## The DEMOS screen

When the Hunter starts from cold, or a program ends, `DEMOS_RESTART` (A7E2H) redraws the screen:
it clears the display, prints the banner `** DEMOS 2.2 9G06h`, turns on the label line along the
bottom row and lists the built-in programs, then waits at the prompt. The manual's picture of this
screen shows an earlier build, "DEMOS VER 2.2 9.A", with the date and time on the top row.

The built-in programs are shown as if they were files: `BAS.sys`, `COMS.sys`, `CLCK.sys`,
`TERM.sys` and `EDIT.sys`, with a lowercase extension. They are not files. The list is a fixed table
of five names in ROM (`OS_SYS_NAMES_TBL`, B243H), and each program is code in ROM reached through a
command of the same name.

## The command prompt

`CMD_PROMPT` (A808H) prints `>` and reads a line with the standard line editor (`INPUT_LINE`, the
same routine as system call 10). The manual lists its control keys:

| Key | Effect |
|-----|--------|
| Ctrl-C | Restart DEMOS, when typed at the start of a line |
| Ctrl-E | Physical end of line |
| Ctrl-H | Backspace one character |
| Ctrl-J, Ctrl-M (Enter) | End the line |
| Ctrl-R | Retype the current line |
| Ctrl-U | Discard the current line |
| Ctrl-X | Back to the start of the line |

The first word of the line is looked up in the command table, `CMD_DISPATCH_TBL` (A83BH), by
`CMD_TABLE_SCAN` (A9F6H). Each entry is a name, with bit 7 set on its last character, followed by
the address of its handler; a byte FFH ends the table. Case does not matter. The stored names fall
into three kinds. Names stored with a trailing space (ERA, SAVE, REN, TYPE, /DO, LOAD, SEND, CONT,
EDIT) are recognised only when an argument follows. Names stored with a trailing carriage return
(KEYS, EXECUTE, BAS, CLCK, MON, TERM, COMS, FORMAT, CRT) are recognised only when typed on their
own. DIR, STAT and INP take an argument or none. A word that is not in the table is treated as the
name of a file to run (below).

The table holds 22 commands. Eighteen are in the manual's list of DEMOS commands; four are not,
although one of them, CRT, is documented as a BASIC statement.

| Command | Manual | What it does |
|---------|--------|--------------|
| DIR [name] | yes | List the directory; wildcards `?` and `*` select files |
| STAT [name] | yes | Without a name, the free space ("K Bytes available"); with a name, records, bytes, extents and access (R/W or R/O) for each matching file |
| ERA name | yes | Erase files, asking Y/N for each match. A read-only file is kept: after the Y, ERA shows "R/O!" and leaves it |
| REN new=old | yes | Rename a file |
| TYPE name | yes | Show a text file. Ctrl-S pauses it and the next key resumes; any other key stops it |
| SAVE n name | yes | Write n 256-byte blocks from 0100H of the execution page to a file |
| LOAD name | yes | Load a file into the execution page at 0100H, for EXECUTE or SEND |
| EXECUTE | yes | Run what is in the execution page: a BASIC program if one is there, otherwise the machine code at 0100H |
| INP [n name] | yes | Receive over RS-232: Intel hex into the execution page, or n blocks of 8-bit data straight into a file |
| SEND name [A] / SEND n | yes | Send a file over RS-232 as 8-bit data (A: as text, stopping at Ctrl-Z), or n blocks of the execution page as Intel hex |
| BAS | yes | Enter Hunter BASIC (chapter 3) |
| COMS | yes | Set the communication parameters (two screens) |
| CLCK | yes | Set the date and time |
| TERM | yes | Terminal emulation |
| EDIT name | yes | The text editor; default extension TXT |
| KEYS | yes | Swap the two sets of function-key labels |
| FORMAT | yes | Reset the file system after an "Are you sure (Y/N)" prompt |
| CONT name | yes | Run a program in CONT mode, so that it resumes after power off |
| /DO name | no | Run a BASIC program in place from the RAM disk (below) |
| MON | no | Load and run `MON.SYS`, a monitor that was not supplied (below) |
| CRT | as BASIC | Make a terminal on the RS-232 port the console (below) |
| `^ PKT@$` | no | Lock or unlock the files in the first file page (below) |

BAS, COMS, CLCK, TERM and EDIT are the "sys" programs listed on the DEMOS screen. COMS, CLCK and
TERM have small handlers in EPROM3 (`CMD_TERM_HDL`, `CMD_CLCK_HDL` and `CMD_COMS_HDL`, from 704AH)
that call the program proper and then go back to the prompt.

### Running a file

A word that is not a command goes to `CMD_RUN_FILE` (AE0BH). If the name ends in `.HBA`, the file is
loaded as a BASIC program and BASIC runs it. Otherwise the extension defaults to COM
(`RUN_DFLT_EXT`, AE3EH) and the file is treated as a CP/M program: it is loaded at 0100H of the
execution page (RAM page 80H), the rest of the line is set up as the CP/M command tail and default
file control block (005CH), and `CMD_EXECUTE_HDL` jumps to 0100H. A CP/M program ends as it would
under CP/M, with a jump to 0000H or system call 0, which brings back the DEMOS screen. The handler
also leaves a return address to the prompt on the stack, so a program that simply returns ends up
there too.

The manual notes that a .COM file's extension may be left out, but a BASIC file's `.HBA` must be
typed.

### The four commands missing from the manual's list

**/DO name** (`CMD_DO_HDL`, A4DFH) opens a BASIC program file and runs it where it is stored,
instead of copying it into the execution page. It points BASIC's program text at the file's first
block, makes RAM page 81H (the first file page) BASIC's working page, puts up the BASIC
function-key labels and enters BASIC's statement loop. Because the program is run where it lies, it
has to be in that page and, if it is longer than one 2 KB block, in consecutive blocks. A program
saved first after FORMAT is stored that way, since a new block is always the lowest free one. The
name is taken as typed, so the `.HBA` must be included, and a file that /DO cannot open gives "Disk
Error" rather than "No File". /DO fits with the file lock described below.

**MON** tries to load and run `MON.SYS` from the RAM disk through the `.SYS` loader (system call
49, `SYS_FILE_RUN`). No such file was supplied with the Hunter, so on a standard machine the command
fails: the loader raises error SFE.

**CRT** (`CMD_CRT_HDL`, A8D6H) redirects the console to the RS-232 port. The manual documents CRT
only as a BASIC statement (section 5.4.11: "CRT sets keyboard and display functions to the RS-232
port"); the DEMOS command runs the same code (`CRT_CONSOLE_SET`, 115CH). It rewrites four entries of
the system-call table in RAM (console input, console output, direct console I/O and console status)
to point at the serial routines, and sets the I/O byte so that ordinary character output also goes
to the serial port. With a terminal attached, CP/M programs then run on the terminal's screen and
keyboard.

**`^ PKT@$`** (`CMD_FILE_LOCK_HDL`, AFE7H; typed exactly so, with a space after the caret and
another after the dollar sign) toggles a lock on the files in the first file page. Locking marks
every file then in page 81H read-only and records where page 81H's directory and block allocation
stood; from then on FORMAT leaves those files and their blocks in place. Typing the command again
removes the lock, but the files stay read-only. The command shows no message either way. Together
with /DO it looks like a way for a supplier to install an application that the operator could
neither erase nor lose by formatting; what Husky meant it for is not known. The details, and a
check on a real Hunter, are under "The file lock" below.

## Built-in programs and .SYS files

The manual calls the built-in programs "system files" and gives them the extension SYS, described
as "a 'pseudo file', generally in ROM". In the 9G06 firmware the five listed programs are all in
ROM. The ROM also has a second table, `OS_DRV_OVERLAY_TBL` (B27BH), with five real file names: four
that it can load from the RAM disk and run, and one that it only looks for:

| File | Used by |
|------|-----------|
| `MON.SYS` | The MON command |
| `WAND39.SYS`, `WANDEAN.SYS`, `WANDI25.SYS` | BASIC's wand statements, according to the bar-code type selected |
| `BISYNC.SYS` | COMS, which checks every time it starts whether the file exists but never loads it. If it does, COMS also offers speed CLK (the external clock) and the IBM2780 protocol, both handled by code in ROM |

None of these files was part of a standard Hunter, so on a stock machine these are hooks with
nothing behind them. The loader is system call 49 (`SYS_FILE_RUN`); MON and the wand code call its
table entry directly (`SYS_FILE_RUN_GATE`, E356H). It finds the named file on the RAM disk, checks
its checksum, copies 1.5 KB of it (600H bytes) into the overlay window at E72BH and runs it from
E72CH; the overlay the window normally holds is put back when the file returns. In the ROM's list
of these files each name follows an ID byte (A1H to A4H, and 04H for `BISYNC.SYS`), and the loader
expects the file itself to start with the ID of the wand driver chosen by the bar-code type: A1H
for Code 39, A2H for EAN, A3H for Interleaved 2 of 5. That suits the wand drivers. A `MON.SYS`
starting with its own ID, A4H, would be refused unless the bar-code type were 3. A missing, empty
or unacceptable file raises BASIC's error SFE, which nothing else raises.

## Function keys and the label line

The bottom row of the screen shows labels for the eight function keys. Pressing a key runs the
command named above it. DEMOS has two label sets, and the KEYS command (`CMD_KEYS_HDL`, B087H) swaps
between them:

| Set | F1 | F2 | F3 | F4 | F5 | F6 | F7 | F8 |
|-----|----|----|----|----|----|----|----|----|
| 1 | Dir | Stat | Bas | Coms | Clck | Term | Edit | Keys |
| 2 | Dir | Stat | Inp | Save | Type | Ren | Send | Keys |

DIR and STAT are in the same place in both sets, as the manual points out. Inside the ROM the label
sets are numbered in one sequence shared with BASIC and the editor: BASIC's set is 1, the two DEMOS
sets are 3 (shown at start-up, `DEMOS_LABELS_ON`) and 2, and the editor's is 5. `LABEL_SET_APPLY`
(A51FH) selects a set and `LABEL_LINE_DRAW` (7F07H) draws it.

## The text editor

The editor is shared by DEMOS and BASIC. DEMOS `EDIT name` opens a text file (extension TXT if none
is given); BASIC's EDIT opens the program in memory or a named BASIC file, shown as plain text (see
chapter 3). The editor works on a copy of the text in the execution page from 0100H and returns to
whichever side started it.

The screen has a status line at the top (column, insert mode on or off, caps lock on or off), six
rows of text and the label line. Each row is 80 characters wide, of which the 40-column display
shows a window; longer lines continue on the next row. Typing changes the screen row; the row is
written back into the text when the cursor leaves it.

The keys follow WordStar, as the manual says, with the function keys as shortcuts:

| Keys | Function |
|------|----------|
| Ctrl-E / Ctrl-X / Ctrl-S / Ctrl-D (also Ctrl-K / J / H / L) | Cursor up / down / left / right |
| Ctrl-A / Ctrl-F | Word left / right |
| Ctrl-Q / Ctrl-T | Start / end of line |
| Ctrl-R / Ctrl-C | Page up / down |
| Ctrl-W / Ctrl-Z | Start / end of file |
| TAB | Next multiple of 8 columns |
| DEL / Ctrl-G | Delete left / delete under the cursor |
| F1 | Caps lock |
| F2, Ctrl-O | Find |
| F3, Ctrl-V | Character insert on / off |
| F6, Ctrl-B | Save |
| F7, Ctrl-Y | Delete line |
| F8, Ctrl-U | Exit |

F4 and F5 have no function in the editor. Find, Save and Exit prompt on the bottom row in place of
the labels. Saving writes the text back to the file; a BASIC program is turned back into its stored
form.

## The RAM disk

### Pages

The Hunter's RAM is divided into pages that appear one at a time at 0000H-BFFFH (chapter 1). The
firmware numbers them from 80H:

- Page 80H is the execution page: BASIC programs and variables, and CP/M programs at 0100H.
- Pages 81H upwards hold the RAM disk. How many there are depends on the RAM fitted; the highest is
  kept in `RAM_TOP_PAGE` (F861H). The last page may be only partly fitted (16, 32 or 48 KB), so the
  RAM disk does not have to come in whole 48 KB pages.

### Blocks and records

File space is handed out in **2 KB blocks** of sixteen 128-byte records, as on a CP/M disk; the
manual points out that the smallest file therefore takes 2 KB. Block numbers run across all pages:
block n is in page 80H + n/32, at offset (n mod 32) x 800H. Each page thus has 32 block numbers but
only 24 of them fall in the 48 KB window, so blocks 24-31 of every page never exist. Block 0 of each
page is also reserved, because it holds the page's vectors and directory. That leaves 23 blocks
(46 KB) of file space in a fully fitted page.

### The allocation bitmap

Which blocks are in use is recorded in an 80-byte bitmap, one bit per block, at 0040H-008FH of page
81H. A copy is kept in common RAM at D780H so that it can be read without switching pages, and
`PRAM_BITMAP_FLUSH` (EC48H) refreshes the copy after every change. `PRAM_BLOCK_ALLOC` (EC5EH)
finds and claims a free block, and `PRAM_BLOCK_FREE` (ECA7H) releases one. The bitmap's 640 bits
cover pages 80H-93H; the execution page and the non-existent blocks are always marked as used.
`PRAM_FREE_BLOCKS` (run from E5DFH) counts the free blocks; STAT doubles the count to report
"K Bytes available".

### The directory

Each file page has a directory at 0100H-07FFH: 56 entries of 32 bytes, in the CP/M 2.2 layout. An
entry holds a status byte (E5H for a free entry), the 8-character name and 3-character extension,
the extent number, the record count, and eight 16-bit block numbers. One entry therefore describes
up to 16 KB of a file (an "extent", the Ext column of STAT); a bigger file has an entry per extent.
Bit 7 of the first extension character marks a file read-only, as in CP/M. The directory search
walks the pages from 81H up to `RAM_TOP_PAGE`; `?` in a name matches any character.

The manual says that a checksum of each file is kept in its directory and checked whenever the file
is read or run. `PRAM_REC_CHECKSUM` (EB25H) computes it as an 8-bit sum of every byte in the blocks
of one directory entry. Closing a file (function 16) stores the sum in byte 14 of the entry, a byte
CP/M reserves for its own use. Opening the file (function 15, through `PRAM_OPEN_VERIFY`, run from
EDC1H) sums the blocks again, keeps the result in byte 13, and reports the file as not found if the
two differ; each further extent is checked the same way when it is opened. That fits the manual
describing a damaged file as "no file" in one place, although it also lists "Disk Error" among its
messages.

### File control blocks

Programs refer to files through a 36-byte file control block (FCB) in the CP/M layout. The manual
gives the default FCB address as 005CH; DEMOS sets it up there before running a program. Internally
the file services copy the caller's FCB into a working slot at E05CH in common RAM, so that they can
reach it whatever page is selected.

Records travel the same way. Every record read or written passes through a 128-byte buffer at
E080H in common RAM (`PRAM_REC_BUF`), which the file services copy to or from the program's DMA
address (function 26). DEMOS's own file commands set the DMA address to that buffer, so for
them nothing more is copied.

### FORMAT

FORMAT (`CMD_FORMAT_HDL`, B097H) asks "Are you sure (Y/N)" and then calls `FORMAT_RAMDISK`
(B0C5H). That routine first measures the RAM. It writes each page's own number into the page and
reads it back until the numbers wrap round, which gives the last page fitted. It then tests whether
RAM answers at BFFFH and at 7FFFH of that page (`RAM_PROBE_55`, writing 55H and reading it back),
which tells whether the last page has 48, 32 or 16 KB. Next it marks every directory entry free
(E5H) in every file page, and `PRAM_BITMAP_BUILD` (run from E55DH) records the top page and builds
the bitmap.

FORMAT also restores the default CONT escape code (`CONT_ESC_RESET`) and empties the BASIC workspace
(`BASIC_WORKSPACE_RESET`). That second step is why the manual warns that FORMAT deletes the BASIC
program in memory as well as the files.

### The file lock

The hidden `^ PKT@$` command changes what FORMAT does. It keeps its state in a few bytes of page 81H
next to the bitmap:

| Page 81H | Content |
|----------|---------|
| 0091H | Highest page fitted, written by FORMAT |
| 0092H | 55H when the lock is set |
| 0093H-0096H | Page 81H's four bitmap bytes, saved when the lock was set |
| 0098H-0099H | Address of the first free directory entry in page 81H when the lock was set |

Setting the lock (`PRAM_FILES_LOCK`, run from E601H) marks every file in page 81H's directory
read-only and saves the two values above. While 0092H holds 55H, FORMAT starts clearing page 81H's
directory at the saved address rather than at 0100H, and the bitmap build puts back the saved
bitmap bytes, so the locked files and their blocks come through a FORMAT intact. The lock covers
only page 81H. On a real Hunter, a file created after FORMAT and then locked was still there after
later FORMATs.

Read-only is enforced by the file services rather than by the commands. Finding, opening and
reading a file ignore the bit, so a locked file can still be listed, typed, loaded and run.
Writing, deleting and renaming refuse it, and a new file cannot be made over it. At the prompt:

- ERA asks Y/N as usual, then shows "R/O!" and keeps the file.
- REN reports "No File".
- SAVE, INP *n* and the editor report "File R/O" when the file they would write is read-only.
- STAT shows R/O.

Of the DEMOS commands, only the lock sets the bit, and none clears it; a program can, with system
call 30 (set file attributes).

The walk that marks the files starts at page 81H's first directory entry and stops at the first
unused one. If a file in page 81H was erased before the lock was set, the gap it left ends the walk
there: the files listed after it are neither marked read-only nor kept by FORMAT. Files saved in
page 81H after the lock is set are not covered either, and FORMAT clears them as usual.

Typing the command again writes 00H over the 55H. The next FORMAT then clears page 81H from its
first entry, read-only files included; short of a program that clears the read-only bits, that is
how locked files are removed. This step is read from the code and has not yet been tried on a real
Hunter.

## CONT mode

`CONT name` runs a BASIC or CP/M program in CONT (auto-run) mode. Once started, the program carries
on from where it stopped whenever the Hunter is switched back on, whether it was switched off by the
power key, by the automatic power-off or by BASIC's POWER OFF. The manual adds that if the batteries
are removed, the program is reloaded and started again from the beginning at the next power-up.

The only way out is the escape sequence in the manual: hold Ctrl-C while switching on, wait for two
beeps, release the keys and type the escape code. The default code is 56580. It is held in common
RAM (`RAM_CONT_ESC_CODE`, F80EH), and `CONT_ESC_RESET` (0F05H) copies the default from ROM
(`CONT_ESC_DFLT`, 0F00H), as FORMAT does. A wrong code gives a beep and the program carries on; the
right one switches the Hunter off, and the next power-up returns to DEMOS (both as the manual
describes). For a BASIC program the manual also allows ESC followed by the code.

## The CP/M interface

### System calls

A program makes a system call as under CP/M 2.2: function number in register C, any argument in DE
(or E), then `CALL 0005H`. The path through the firmware is:

1. Address 0005H, in ROM and in every RAM page, jumps to D700H in common RAM.
2. D700H jumps to E000H, the start of the RAM copy of the ROM, which saves the caller's stack pointer
   (`RAM_BDOS_SP`, F7A3H).
3. `BDOS_DISPATCH` (003FH, run from E03FH) switches to its own stack and works out the address of
   entry C in the function table.
4. `BDOS_FN_JUMP` (036BH) runs that entry. Each entry is a three-byte call gate (chapter 1): RST 18H
   for a ROM routine, RST 20H for a RAM-disk service, followed by the handler's address. When the
   handler returns, the caller's stack is restored and control goes back to the program.

`RST 08H` enters the same dispatcher. Start-up itself ends by entering the dispatcher with C = 0, so
a cold start finishes the same way as a program calling function 0.

The function table, `BDOS_FN_TBL`, is at 02C3H (run from E2C3H). Functions 0-37 are the CP/M 2.2
set:

| Functions | Group | Handled by |
|-----------|-------|------------|
| 0 | System reset | `WARM_INIT`, which restarts DEMOS |
| 1-12 | Console and I/O: console input and output, reader, punch and list (all three on the RS-232 port), direct console I/O, get and set the I/O byte, print string, read console buffer, console status, version number (22H, CP/M 2.2) | ROM routines in EPROM2 and EPROM3 |
| 13-37 | Files: open, close, search, delete, read and write sequential, make, rename, set DMA address, random access, file size and the disk-management calls | The RAM-disk services, through the dispatch overlay |

The disk-management calls that make no sense on a single RAM disk (reset disk, select disk, login
vector and so on) are short stubs that return a fixed answer.

Functions 38-48 are the Hunter's own. The manual describes them as:

| Fn | Function |
|---:|----------|
| 38 | Set up the RS-232 port |
| 39 | Initialise the clock |
| 40 | Write random with zero fill (the manual notes that early Hunters used this number for something else) |
| 41 | Initialise communications (the COMS screens) |
| 42 | Serial status: A non-zero if a character has been received |
| 43 | Terminal emulation (TERM) |
| 44 | Wand input into a buffer, in the format of function 10 |
| 45, 46 | Not described in the manual: send memory as Intel hex (45, used by SEND n) and receive Intel hex (46, as INP does); see [chapter 4](04_IO.md#file-transfer-inp-send-and-intel-hex) |
| 47 | Fetch a key without echo |
| 48 | Read the clock into the time and date buffer |

The table goes on to 54. These six functions are not in the manual, and nothing in the ROM asks for
them by number (MON and the wand code use the entry for 49 directly):

| Fn | Function |
|---:|----------|
| 49 | Load and run a `.SYS` file: DE points at a 12-byte entry, an ID byte and the 11-character name (see "Built-in programs and .SYS files") |
| 50 | Send the last, partly filled block of a block protocol; the same happens by itself after a pause in the output |
| 51 | Send the character in E with the parity applied but no other protocol handling |
| 52 | Run again the protocol time-out action that ran last |
| 53 | Read a line from the RS-232 port into the buffer at F403H, up to a carriage return or 96 characters (nulls and line feeds dropped) |
| 54 | Serial output status: A = FFH while output is still waiting to go, 0 when it has all gone |

The dispatcher does not check the function number. The three bytes after entry 54 jump to the
communication-error screen without the switch to ROM page 0 that the table's entries make, and
larger numbers jump into whatever follows. A program should not use numbers above 54. Reading the
entries from 49 on as one routine, an "overlay loader", was a mistake: each call gate returns
straight to whoever called the entry, so only the first would ever run.

### The BIOS jump vector

Some CP/M programs bypass the system calls and use the BIOS jump vector, whose address they take
from the word at 0001H. Every RAM page has a jump to D706H at 0000H, so such a program finds a BIOS
vector at D703H, set up at start-up from a 100-byte template (`PAGED_JUMP_TBL`, 6F77H). It holds
the fifteen CP/M 2.2 BIOS entries from BOOT to WRITE, each passed on to a system call:

| Entry | Goes to |
|-------|---------|
| BOOT | System call 0 |
| WBOOT | `BIOS_WBOOT` (run from E5D6H): back to the DEMOS screen |
| CONST, CONIN, CONOUT | Console status, key without echo (47), console output |
| LIST, PUNCH, READER | The RS-232 port |
| HOME, SELDSK, SETTRK, SETSEC | Nothing to do on a RAM disk; they return at once |
| SETDMA | Set DMA address |
| READ, WRITE | Read and write sequential |

The last two CP/M 2.2 entries, LISTST and SECTRAN, are not provided. The manual's appendix has a
section on configuring typical CP/M programs for the Hunter.

### The I/O byte

CP/M's I/O byte, which selects devices for the console and printer, is kept at F780H
(`RAM_IOBYTE`), read and set by functions 7 and 8. The firmware tests bit 6: when it is set,
console output (function 2) goes to the RS-232 port instead of the screen. CRT sets this bit as part
of making a terminal the console.

## Error messages

DEMOS reports errors with short messages, stored together in EPROM5 (AA38H onwards):

| Message | Manual's explanation |
|---------|----------------------|
| Syntax | A command is missing a part, such as the `=` in REN or the block count in SAVE, INP or SEND |
| No File | The file does not exist, or a file name is missing |
| Bad Name | The file name is not a valid name |
| Memory Overflow | Too many blocks for SAVE or SEND, or a BASIC file whose text does not fit in the execution page |
| Aborted | ESC pressed during TYPE or INP |
| File R/O | The file that SAVE, INP or the editor would write is read-only (not in the manual's list). ERA shows "R/O!" instead and keeps the file |
| Disk Full | No free blocks are left |
| Disk Error | A file is damaged, for example its checksum is wrong |

## Further reading

- [1. The machine](01_MACHINE.md): paging, the E000H copy of the ROM and the call gates.
- [3. Hunter BASIC](03_BASIC.md): BASIC's file channels and the BASIC side of the editor.
- [5. Useful ROM locations](05_LOCATIONS.md): the CP/M interface and DEMOS entry points.
- [6. What the ROM tells us](06_FINDINGS.md): the hidden commands, system calls and messages in
  summary.
