# 6. What the ROM tells us

The Hunter manual (version V09F) describes the machine as Husky meant it to be used. The firmware,
DEMOS 2.2 build 9G06, is the machine as it was shipped. This chapter collects the places where the
two part company: features in the ROM that the manual does not mention, points on which they
disagree, details the manual leaves out, early readings of the code that turned out to be wrong, and
the questions that are still open. Each item is kept short; the chapter linked from it has the
detail.

## Features the manual does not mention

### DEMOS

- **Four commands missing from the DEMOS list.** The command table holds 22 commands, of which the
  manual's DEMOS chapter lists 18. The other four are /DO, which runs a BASIC program in place on
  the RAM disk; MON, which loads a monitor program, `MON.SYS`, that was never supplied; CRT, which
  moves the console to a terminal on the RS-232 port (the manual documents CRT only as a BASIC
  statement, and the DEMOS command runs the same code); and `^ PKT@$`, which locks the files in the
  first file page so that FORMAT leaves them alone (on a real Hunter, a locked file does come
  through FORMAT). Together, /DO and the lock look like a way for a supplier to install an
  application that the operator could neither erase nor lose by formatting.
  ([Chapter 2](02_DEMOS.md#the-four-commands-missing-from-the-manuals-list))
- **Two more system calls.** The manual lists the Hunter's own system calls 38 to 48 but leaves out
  45 and 46, which send and receive memory as Intel hex. SEND *n* and INP use them.
  ([Chapter 2](02_DEMOS.md#system-calls))
- **A read-only message.** "File R/O" is not in the manual's list of DEMOS messages. SAVE, INP and
  the editor give it when the file they would write is read-only; ERA shows "R/O!" and keeps the
  file. ([Chapter 2](02_DEMOS.md#error-messages))
- **Six more system calls, and no check on the number.** The table goes on past 48: 49 loads and
  runs a `.SYS` file, and 50-54 are serial services (send the last block, send a character with no
  protocol, repeat the last time-out action, read a line, report whether output is waiting).
  Numbers above 54 are not refused: they jump to the communication-error screen or into the code
  that follows the table. ([Chapter 2](02_DEMOS.md#system-calls))

### BASIC

- **Two more error codes.** The manual numbers BASIC's errors 0 to 26 and reserves 27 to 255 for
  programs' own errors, which print as `???`. The firmware uses 27 for SFE (raised only by the
  `.SYS` loader, for a file it cannot use) and 28 for IPE (reading past the end of a file), so only codes from 29
  print `???`. The likeliest explanation is that both were added after the manual was written.
  ([Chapter 3](03_BASIC.md#errors))
- **Cursor keys for ON KEY.** The manual says ON KEY can trap "a soft key or cursor control key",
  but it numbers only the eight soft keys. The firmware also accepts ON KEY 11 to 14, which trap the
  codes 0BH, 08H, 0CH and 0AH: cursor up, left, right and down for the screen and the editor.
  ([Chapter 3](03_BASIC.md#event-traps))
- **MOD.** The keyword table includes MOD and the operator table has a slot for it, but the slot
  holds only the syntax-error routine, so `7 MOD 2` gives STX. The manual does not list MOD.
  ([Chapter 3](03_BASIC.md#from-a-typed-line-to-a-stored-line))
- **DELETE does nothing.** DELETE is in the manual's list of reserved words, with no description.
  It has a slot in the statement table, but the slot leads to a routine that returns at once, so
  DELETE on its own is accepted and does nothing, and DELETE with anything after it gives STX.
  ([Chapter 3](03_BASIC.md#from-a-typed-line-to-a-stored-line))

### The RS-232 port

- **A file that unlocks bisync.** COMS offers speed CLK (the external clock) and the IBM2780
  protocol only when a file called `BISYNC.SYS` is on the RAM disk. The firmware never reads the
  file; the protocol is all in ROM. ([Chapter 4](04_IO.md#settings))
- **An unusual end record.** The Intel-hex end-of-file record the Hunter sends carries the address
  4BFCH where 0000H is usual. Most receivers ignore the field.
  ([Chapter 4](04_IO.md#file-transfer-inp-send-and-intel-hex))

### Hooks for files that were never supplied

The ROM names five files for the RAM disk. It can load and run `MON.SYS` and three bar-code wand
drivers (`WAND39.SYS`, `WANDEAN.SYS`, `WANDI25.SYS`); none of them was part of a standard Hunter,
so on a stock machine MON fails and the wand statements have nothing to load. The fifth,
`BISYNC.SYS`, is only looked for: COMS checks whether it exists and, if it does, offers the
external clock and the IBM2780 protocol, which the ROM implements in full.
([Chapter 2](02_DEMOS.md#built-in-programs-and-sys-files))

The loader was written with the wand drivers in mind: it accepts a file only if it starts with the
ID of the wand driver chosen by the bar-code type, whichever file it was asked for. A `MON.SYS`
marked with its own ID would be refused. ([Chapter 2](02_DEMOS.md#built-in-programs-and-sys-files))

## Where the manual and the firmware disagree

| Topic | Manual | Firmware | See |
|-------|--------|----------|-----|
| Screen code 02H | "Home cursor" (CP/M installation appendix) | Ignored, like every other control code the screen handler does not list | [4](04_IO.md#screen-control-codes) |
| Low-battery signal | Port 02H bit 2 = 1 means "power OK" | 1 means the batteries are low: the firmware warns when the bit reads 1, and a real Hunter with good batteries reads 0 | [4](04_IO.md#the-low-battery-warning) |
| Reminder before the automatic switch-off | A beep every 150 seconds | A beep every 32 five-second periods, about every 160 seconds | [1](01_MACHINE.md#the-automatic-switch-off) |
| POWER 255 | 255 five-second periods, about 21 minutes (the range is 10-255) | No timed switch-off: the firmware stores *n* + 1, which for 255 wraps round to 0, the value POWER 0 stores | [1](01_MACHINE.md#the-automatic-switch-off) |
| Error codes 27 and up | All left to programs, shown as `???` | 27 is SFE, 28 is IPE; `???` from 29 | [3](03_BASIC.md#errors) |
| A file whose checksum is wrong | "Disk Error" in the list of messages (and "no file" in another place) | Opening it reports the file as not found | [2](02_DEMOS.md#the-directory) |
| System call 39 | "Initialise the clock" from the time and date buffer | Its table entry leads to the interactive CLCK screen (unresolved, see below) | [2](02_DEMOS.md#system-calls) |
| Parity setting (TXPTY, RXPTY) | 0 none, 1 odd, 2 even in the memory map | 3 is 8-bit, the COMS choice that section 6.4.6 describes | [4](04_IO.md#settings) |
| Bisync reply time-out | 3 seconds, in the message-sequence figures (section 6.7.5) | 4 to 5 seconds: the deadline is the clock's units-of-seconds digit plus 5 | [4](04_IO.md#settings) |
| DATE$ example | `DATE$ = "15/12/86"`, with the format given as MM-DD-YYYY | The first field is the month (1 to 12) and the second the day, as the stated format says, so the example gives MAG | [4](04_IO.md#the-clock) |
| Communication error 05 | No ENQ received in reply to a WACK (sections 6.7.9 and 6.9) | Raised only by the sending Hunter, after a WACK and ten ENQs without a reply; a receiving Hunter that has sent WACK waits for the ENQ without a time-out | [4](04_IO.md#settings) |
| The DEMOS screen | The picture shows "DEMOS VER 2.2 9.A" with the date and time | The banner reads "** DEMOS 2.2 9G06h"; the picture is of an earlier build | [2](02_DEMOS.md#the-demos-screen) |

## What the firmware adds to the manual's account

The manual explains what the machine does; the firmware shows how. Points worth knowing:

- **The keyboard is read by a timer interrupt.** The housekeeping interrupt scans the key matrix
  about 61 times a second and fills a 32-key buffer; programs, DEMOS and BASIC only ever read the
  buffer. ([Chapter 1](01_MACHINE.md#interrupts), [chapter 4](04_IO.md#the-keyboard))
- **There is no serial chip.** The RS-232 port is worked one bit at a time: transmit by a timer
  driving the non-maskable interrupt, receive by an interrupt on the start bit followed by timed
  sampling. ([Chapter 4](04_IO.md#bit-by-bit-in-software))
- **Power save is in the key wait.** While it waits for a key, the firmware stops the processor
  and sets the clock chip to wake it every five seconds. Each wake is also a tick of the automatic
  switch-off, which is why POWER *n* counts in five-second periods. A program that keeps checking
  for a key itself never sleeps. ([Chapter 1](01_MACHINE.md#power-save))
- **POWER CONT is two switches.** The manual's memory map lists NYMPHO (F7B8H) and FOREVER (F7BBH);
  the normal switch-off routine checks the first before acting on a request, and the countdown
  checks the second before the time-out makes one. ([Chapter 1](01_MACHINE.md#switching-off))
- **Retrying for ever has a flaw.** With the bisync "retry for ever" setting on, the path for a
  wrong acknowledgment that keeps coming back takes one word too many off the stack, so the
  exchange loses its place. Without the setting the path gives communication error 03 as the
  manual says. An RVI from the other end ends the Hunter's transmission at once, and any text not
  yet sent is dropped. ([Chapter 4](04_IO.md#settings))
- **Time-outs depend on the clock.** Communication time-outs are timed from the clock chip's
  seconds, so they behave only if the clock is running in real time, which matters in an emulator.
  ([Chapter 4](04_IO.md#time-outs-and-communication-errors))
- **The clock keeps no year.** The clock chip counts up to the month only. The firmware keeps the
  year in RAM and advances it when it sees December turn into January.
  ([Chapter 4](04_IO.md#the-clock))
- **The ROM survives being paged out.** A copy of the first 4 KB of the ROM in common RAM, and
  copies of the interrupt vectors at the bottom of every RAM page, keep the system working whatever
  page is selected; the one vector not copied, the NMI's, is handled by the hardware. Both halves
  were confirmed on a real Hunter. ([Chapter 1](01_MACHINE.md#the-ram-copy-of-the-rom-at-e000h))
- **The RAM disk's shape.** Files are stored in 2 KB blocks, 23 to a 48 KB page, and the last page
  may be only partly fitted (16, 32 or 48 KB), which FORMAT detects. Each directory entry carries
  an 8-bit checksum of its blocks in a byte CP/M reserves. ([Chapter 2](02_DEMOS.md#the-ram-disk))
- **The text screen is bigger than the display.** Programs write to an 80 x 24 virtual screen and
  the LCD shows a 40 x 8 window onto it. The cursor does not wrap at the edges; the Hunter beeps
  instead. ([Chapter 4](04_IO.md#text-mode-the-virtual-screen-and-the-window))
- **The two fonts differ.** The small character set has a pound sign and a yen sign in place of #
  and the backslash, and arrows at 7EH and 7FH; the standard set marks the characters with
  descenders with a flag bit so that they are drawn lower.
  ([Chapter 4](04_IO.md#graphics-mode-and-the-fonts))
- **The viewing angle.** The manual's port table gives ANGLE (port 60H) as 0-1FH. The firmware
  writes four times its setting, 48 at start-up, as the Husky Technical Notes of 1984 describe (16
  positions, every fourth value from 0 to 63). ([Chapter 4](04_IO.md#the-lcd-controller))

## Where the manual is borne out

Much of what the manual says can be checked against the code, and most of it holds:

- BASIC's error codes 0 to 26 are in the manual's order, with its three-letter names.
- Event traps are tested at the start of every statement, and ON KEY's rule (a key that has fired
  cannot fire again until its handler is done, but one more press is remembered) matches the
  states the firmware keeps for each key.
- POWER *n* counts five-second periods with a default of 60 (five minutes); POWER 0 turns the
  time-out off; POWER CONT disables the power key and the time-out. On a real Hunter, POWER 10
  switches it off about 50 seconds after the last key.
- The CONT escape code is 56580, held in RAM and reset by FORMAT, and FORMAT empties the BASIC
  workspace as well as the files.
- Each file's checksum is kept in its directory and checked when the file is opened.
- The locations the manual names in its memory map (VERSCRN, KEYBUF, SPELFLG, IPFLAG, APHRO, COMERR
  and the serial settings among them) are where the manual says, and the firmware uses them as
  described.
- The editor's keys follow WordStar, as the manual says.
- The bisync protocol of section 6.7 is all there: EBCDIC with the manual's control characters,
  two SYN characters to synchronise and FFH to turn the line round, an AAH pad before each block,
  a CRC-16 block check, ten retries before a communication error (or retrying for ever), the
  "Unanswered line bid" prompt, and the settings bytes at F853H-F85BH.
- CRT does what the manual's BASIC statement says, and the DEMOS command of the same name runs the
  same code.
- TRON and LTRON print each line number in square brackets, on the screen or the printer
  ([chapter 3](03_BASIC.md#tracing)). HELP shows the text of the line it names, skipping the four
  bytes before the text, and the HELP key is ignored in graphics mode
  ([chapter 3](03_BASIC.md#help-text)).

## Readings corrected along the way

The names in this reference are the analysis's own, and several early readings of the code proved
wrong. Anyone who has seen earlier write-ups about this ROM may meet the old interpretations; these
are the main ones.

- **There is no tape interface.** Routines once taken for cassette loading and saving are the
  RS-232 transfers (Intel hex and raw 8-bit data), and a pair once read as "tape transmit" is the
  power-save sleep. The ROM has no cassette code at all.
- **Graphics mode, not a "font mode".** SCREEN chooses text or graphics mode, and CHAR chooses one
  of five character sets in graphics mode. The two were first read the other way round, and the
  standard character set was taken for a "menu" font.
- **One system-call table.** What looked like two address tables, one for each of the RST 18H and
  RST 20H call gates, is the CP/M system-call table, three bytes per function.
- **No loader routine at the end of the table.** The entries from 49 on were read as one routine
  that loads and starts a `.SYS` file. Each call gate returns straight to whoever called the entry,
  so they are separate system calls; the loader is the handler of call 49, and 50-54 are serial
  services. ([Chapter 2](02_DEMOS.md#system-calls))
- **The timer interrupt uses vector 003CH and is busy at the prompt.** It was first assumed to use
  the Z80's 0038H and to be idle at the BASIC prompt. It is the NSC800's RSTA at 003CH, runs
  whenever the processor is awake (only power save stops it) and scans the keyboard.
- **Serial code taken for sound, tape and keyboard code.** Routines once read as sound or tape
  timing, an "NMI phase" counter and a keyboard state reset are the serial receivers, the serial
  and bisync set-up and the bisync synchronisation; routines named for the LCD in the bisync code
  handle blocks and acknowledgements. Speed 10 was read as 9600 baud; it is CLK, the external
  clock. ([Chapter 4](04_IO.md#the-rs-232-port))
- **The "screen editor" is the text editor.** Code first taken for a screen editor belonging to
  BASIC's LIST is the Hunter's text editor, shared by DEMOS and BASIC.
- **The power vector is for switching off.** F7B9H was first read as a power-up vector. It is
  where a switch-off request goes, which is why ON POWER traps the power key.
- **The overlay at BA60H holds BASIC code.** Because it follows the fonts, the block copied from
  BA60H into the overlay window was first taken for font code. It holds BASIC's variable-table
  routines, its string input and its program loader; many of those routines keep a FONT_ prefix as
  a reminder of where they are stored.
- **The EBCDIC tables are in use.** The EBCDIC-to-ASCII table was first placed at 6D00H, where
  nothing refers to it, and taken to be waiting for the missing `BISYNC.SYS`. It starts 64 bytes
  earlier, at 6CC0H (`EBCDIC_TO_ASCII`), and it and an ASCII-to-EBCDIC table at 6C40H
  (`ASCII_TO_EBCDIC`) are read by two small lookup routines in the ROM's own bisync code. Some of
  that code sits in the spare bytes after the second font, which suggests a late fix.

## Open questions

These are the open points a reader is most likely to care about, with what would settle each.

- **How power save works in hardware.** The firmware's side is clear, and on a real Hunter each
  sleep lasts the five seconds it should (POWER 10 switches it off after about 50 seconds). How the
  write to port 80H stops and restarts the processor, and which signals wake it, has not been traced
  on the board.
- **The housekeeping interrupt rate.** About 61 times a second follows from the timer setting and
  has been measured under emulation, but not yet on a real Hunter.
- **System call 39.** The manual says it sets the clock from the time and date buffer; its table
  entry leads to the interactive CLCK screen. A non-interactive path may exist.
- **System call 8.** CP/M passes the new I/O byte in register E. The Hunter's handler takes it from
  A, which the dispatcher changes first, so it is not clear that a program can set the I/O byte
  through address 0005H at all.
- **The external clock in hardware.** At speed CLK the firmware sets timer 0 to a mode it uses
  nowhere else and takes received bits on the maskable interrupt. How the modem's clocks on pins
  15 and 17 reach the timer and the interrupt has not been traced on the board.
- **Two bisync bytes nothing sets.** FABFH and FAC5H are read by the bisync code but only ever
  cleared. Set by hand, the first would make the Hunter send an acknowledged block again, over and
  over until the byte has counted up to zero, and the second would change the 5-second end of a
  message. The manual's bisync settings stop at F85BH, so whether these were
  meant to be set is not known.
- **ON KEY 11 to 14 on a real keyboard.** Which keys on a Hunter produce the cursor codes that
  these trap has not been tried on a machine.
- **The missing files.** No copies of `MON.SYS` or the wand drivers are known. (`BISYNC.SYS` is
  not needed: an empty file of that name should be enough to unlock the bisync options.)

The analysis notes keep the complete list for each EPROM, including naming work still to do.

## Further reading

- [1. The machine](01_MACHINE.md): power save and the automatic switch-off.
- [4. Display, keyboard and serial](04_IO.md): the serial port, the time-outs and the bisync
  protocol.
- [7. Status](07_STATUS.md): how much of the ROM is understood so far.
