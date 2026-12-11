# 1. The machine

How the Hunter's memory, paging, interrupts and power control fit together, as the firmware uses
them. The processor is an NSC800: it runs Z80 code, adds three extra interrupt inputs of its own, and
is built for low power. Everything below is seen from the firmware's side; where a point has been
confirmed on a real Hunter, the text says so.

## Memory map

The CPU sees 64 KB at any moment. The top 16 KB is always RAM; the lower 48 KB shows either the ROM
or one page of RAM.

| Address | Contents |
|---------|----------|
| 0000H-BFFFH | The 48 KB ROM (six 8 KB EPROMs), or one 48 KB page of RAM when a RAM page is selected |
| C000H-DFFFH | RAM that is never paged out: working storage, the display buffer (from D800H) and the CP/M jump table at D700H |
| E000H-EFFFH | The "paged-RAM window": a RAM copy of the first 4 KB of the ROM, made at start-up, plus an overlay area (see below) |
| F000H-FFFFH | System variables, the stack, BASIC's control stack and floating-point heap |

The user manual describes the same memory in its own terms: one page of ROM for the operating system
and BASIC, one page of RAM for executing programs (the "execution memory", 48 KB plus the 6 KB at the
top that is never paged out, so up to 54 KB for a program and its variables), further 48 KB pages of
RAM for files, and about 10 KB of common RAM that links the pages together. Hunters were sold with
80 KB, 144 KB or 208 KB of RAM; the difference is the number of file pages. All of it is battery
backed, which is why programs and files survive switching off.

## Paging

An output to port E0H chooses what appears at 0000H-BFFFH. With bit 7 clear the ROM is there, all
48 KB of it at once: unlike earlier Husky machines there is no banking within the ROM. With bit 7
set, a RAM page appears instead, chosen by the low bits. In the firmware's own numbering the
execution page is 80H (BASIC programs and variables live there) and the file pages start at 81H (the
RAM disk's directory and data).

The firmware keeps two copies of the paging state in RAM: `RAM_PAGE_REG` (F7C6H) is always what was
last written to port E0H, and `RAM_PAGE_SAVE` (F992H) is the page to go back to. Two small routines
do almost all the switching: `PAGE_RESTORE` selects the saved page and `PAGE_SELECT_0` returns to the
ROM. Routines that need data from another page bracket the access with these two, so a BASIC program
can read its own text from page 80H while the interpreter runs from ROM.

## The RAM copy of the ROM at E000H

When a RAM page is selected, the ROM disappears, including the code that would switch it back. The
firmware's answer is to copy the first 4 KB of the ROM (0000H-0FFEH) into RAM at E000H at start-up.
That copy is always present, so the paging routines, the restart and interrupt entry code and the
call gates stay reachable whatever page is selected. The rule is simple: the copy of ROM address
`xxxx` lives at `E000H + xxxx`, so `PAGE_RESTORE` runs at E49AH from bytes that sit at 049AH in the
ROM. This is why many routines in this reference have a "live" address in the E000H window and a
"source" address in the ROM.

### Vectors in RAM pages

Interrupts are a second problem: if one arrives while a RAM page is selected, the CPU fetches its
interrupt vector from RAM, not ROM. During start-up the firmware therefore copies the first 64 bytes
of the ROM (0000H-003FH) into the bottom of every RAM page. That covers the restart vectors and the
NSC800's RSTA vector at 003CH, so the main timer interrupt works on any page. It does not reach the
non-maskable interrupt vector at 0066H. For that one the hardware itself forces the ROM to be
selected while the NMI is being acknowledged. Both halves of this were confirmed on a real Hunter:
page 0 of RAM holds the RSTA vector copy, while its byte at 0066H holds ordinary data.

## Two overlays in one window

Inside the E000H window, 1792 bytes at E72AH-EE29H are shared by two different blocks of code, only
one of which is present at a time. The first byte of the area says which one is loaded.

| Overlay | Copied from | Marker at E72AH | What it holds |
|---------|-------------|-----------------|---------------|
| Dispatch overlay | ROM 072AH | FFH | The RAM-disk file services: finding, creating, reading, writing and deleting files |
| Font / BASIC overlay | ROM BA60H | AAH | BASIC's variable table routines, string input scanning, the ASCII program loader, and small paging helpers |

Which one is present depends on what is running. At the BASIC prompt it is the font / BASIC
overlay; that was confirmed by reading the window on a real Hunter. The DEMOS command shell and the
file services run with the dispatch overlay (this follows from the code they call; it has not been
observed directly). When BASIC needs a file service, the RST 20H call gate
(below) loads the dispatch overlay, runs the service, and loads the font / BASIC overlay back.

The consequence for anyone reading the code is that the same address can mean two different
routines. A call to E7E6H from BASIC selects RAM page 80H; the same call from the file services
copies 128 bytes. The naming in this reference follows the routine that most callers actually reach;
the other is named at its ROM address, and the analysis notes record which callers see which.

## Calling the ROM: the call gates

Code running from a RAM page (a machine-code program, or the operating system's own RAM-resident
code) cannot simply call into ROM, because the ROM is not selected. The Hunter provides restart
instructions as call gates. Each is a one-byte restart followed by the two-byte address of the
routine wanted.

| Gate | What it does |
|------|--------------|
| RST 18H | Saves the caller's page, selects the ROM, calls the routine whose address follows the restart, then restores the caller's page. |
| RST 20H | The same idea for RAM-disk services: makes sure the dispatch overlay is loaded, calls the service, and restores the font / BASIC overlay if it swapped it out. |
| RST 28H | Jumps to the address in HL; used by the system-call dispatcher to enter the right gate. |

The gates are used mostly through one table. The 165 bytes at 02C3H (`BDOS_FN_TBL`) are a list of
three-byte gates, one per system call: a restart byte (RST 18H, or RST 20H for file services)
followed by the address of the handler. This is the Hunter's version of the CP/M system-call
interface. A program loads a function number into register C and calls address 0005H, exactly as
under CP/M. Address 0005H jumps to D700H in common RAM, which jumps on into the E000H copy of the
ROM; there `BDOS_DISPATCH` saves the caller's stack pointer, switches to its own stack, picks entry
C of the table and runs that gate. Functions 0-37 follow CP/M 2.2 (console input and output, the
I/O byte, file open, close, read, write, delete, rename and so on); 38-48 are Hunter additions such
as running the built-in COMS, CLCK and TERM programs and reading the clock. RST 08H enters the same
dispatcher. The jump table at D700H also holds a CP/M BIOS vector for programs that call the BIOS
directly. [Chapter 2](02_DEMOS.md#the-cpm-interface) lists the functions and describes the BIOS
vector.

## Start-up

When power comes on, the processor starts at address 0000H. The sequence, in outline:

1. `COLD_START` (0120H) first latches the power on through port 83H (the power-hold line), then waits
   until RAM reads back reliably and pauses briefly. It does not clear memory: programs and files
   in battery-backed RAM are kept.
2. `MACHINE_TYPE_DETECT` (482AH) probes the keyboard and an expansion port to tell three machine
   configurations apart and records the result.
3. One keyboard column is read. If particular keys are held down, the "resume" flags are cleared and
   the machine restarts, which forces a fresh start instead of a resume.
4. `WARM_START_CHK` (0135H) looks at the warm-start sentinel (FA8DH). If it says the machine was
   switched off with its state saved (55H or 5AH), `BASIC_WARM_START` restores the saved processor
   state and carries on exactly where it stopped.
5. Otherwise the first 4 KB of the ROM is copied to E000H and `PAGED_COLD_INIT` sets up paged
   RAM: the CP/M jump table at D700H, the vector copies in every RAM page, and the overlay window.
   The I/O chips, timers and display are initialised, and the system starts.

## Interrupts

The NSC800 has the usual Z80 interrupts plus three restart inputs with fixed vectors (RSTA, RSTB and
RSTC). The Hunter uses them like this:

| Interrupt | Vector | Goes to | Used for |
|-----------|--------|---------|----------|
| RSTA | 003CH | `TIMER_AB_ISR` (FDFBH) | The housekeeping timer, about 61 times a second: keyboard scanning and other routine checks. Stopped only while the Hunter sleeps in power save. The serial receivers borrow the same timer to time the bits of each incoming character. |
| RSTB | 0034H | F848H | A start bit arriving on the RS-232 receive line (for bisync, an edge on it). It starts the receiver, which puts each character into the receive buffer; ON COM and LINCHR read from there. |
| RSTC | 002CH | F806H | A change on the RS-232 CTS line. |
| NMI | 0066H | F814H | Bit timing for serial transmit, armed only while transmitting. |
| Maskable (IM 1) | 0038H | `JP_TRAMPOLINE` (FAC6H) | Used only for bisync at speed CLK, when the modem supplies the clock: the receive routine for one bit is installed there. Not in use otherwise. |

The handlers sit in RAM (F806H, F814H, F848H, FDFBH). At set-up the firmware copies in a small
template suited to the current job (for example the serial-transmit bit handler at F814H), so the
same vector serves different purposes in different modes.

The keyboard is scanned inside the RSTA timer interrupt, which fills a key buffer. BASIC's INKEY$
and INPUT, and the DEMOS shell, read that buffer; they never scan the keyboard matrix themselves. The
61-per-second rate comes from the timer setting and has been measured under emulation; a measurement
on real hardware is still to be made.

## Power

The Hunter switches itself off in software. Its power stays on only while the firmware holds the
power-hold line (port 83H). To switch off, `BASIC_HALT_LOOP` turns off the timers, releases that line
and halts the processor.

### Power save

Between switching on and off, the Hunter spends most of its time in power save. The manual (section
2.8) says it enters power save "whenever it is awaiting a keyboard entry": the screen stays on and
any key wakes it, at a fraction of the normal current. The firmware's wait for a key
(`INPUT_WAIT_LOOP`, 7662H) looks at the key buffer sixteen times and, if nothing has arrived, tries
to sleep (`POWER_SAVE_TRY`, 767EH). It stays awake while one of the serial protocols' timers is
running, while the timer interrupt code is not in its idle state, or while a key is held down.
Otherwise it stops the housekeeping timer, sets the clock chip to raise an interrupt five seconds
later, and writes to port 80H, the power-save latch (`POWER_SAVE_SLEEP`, 76CCH). The processor
then waits for a key or for the clock, restarts the timer and goes round again. When the console
is on the serial port, the wait sleeps in half-second steps instead. On a real Hunter each sleep
does last five seconds (see the automatic switch-off below); how the hardware stops and restarts
the processor has not been traced on the board.

Only waiting through the firmware's console input gets this. A program that keeps checking for a
key itself never sleeps, and the manual makes the same point about CP/M programs that do not use
the console system calls.

### The automatic switch-off

The time-out set by POWER *n* is counted in the same wait. *n* is a number of five-second periods
from 10 to 255; the default is 60 (five minutes), and POWER 0 turns the time-out off (manual
section 5.17.7). Values from 1 to 9 are refused with error ARG. The firmware stores *n* + 1, so
POWER 255 wraps round to 0 and also turns the time-out off, where the manual promises about 21
minutes. The firmware keeps the setting at F78AH (`RAM_AUTO_OFF_TIME`). Every key press
restarts the count (`AUTO_OFF_RESTART`, 7875H), and so does the single input line on port 02H bit 3
(shared with the RS-232 TXCLK and the bar-code wand) for as long as it reads 1: the key wait checks
it each time round. With nothing plugged in it reads 0. Every five-second wake takes one off
(`AUTO_OFF_TICK`, 784EH), with a reminder beep every 32 periods, about every 160 seconds. When the
count runs out, the firmware makes the same request as the power key. On a real Hunter, POWER 10
switches the machine off about 50 seconds after the last key: the count starts at 11 and the first
step comes straight after the key, so ten five-second sleeps pass.

### Switching off

A request to switch off can come from two places: the power key (the keyboard handler records its
key code, 88H, in `RAM_POWER_KEY_FLAG`), or the automatic time-out. Either way the firmware jumps
through `RAM_POWER_VEC` (F7B9H), which BASIC can redirect:

| Setting | Effect of the power key or time-out |
|---------|-------------------------------------|
| Normal | `POWER_OFF_DEFAULT`: wait for the key to be released and switch off |
| POWER CONT | Requests are ignored (power key and time-out disabled) |
| ON POWER *line* | The BASIC line runs instead of switching off |
| ON POWER RESUME | The program's state is saved and the machine switches off; the next power-on resumes it |

POWER CONT works through two bytes in the manual's memory map: NYMPHO (F7B8H, `RAM_POWER_CONT`),
which the normal switch-off routine checks before acting on a request, and FOREVER (F7BBH,
`RAM_AUTO_OFF_INHIBIT`), which the countdown checks before making one. POWER CONT sets both and
POWER *n* clears both.

POWER OFF switches off directly, and POWER OFF,RESUME saves the state first. "Saving the state" means
`CONTEXT_SAVE` pushes every processor register onto the stack, records the stack pointer, and sets
the warm-start sentinel at FA8DH, which is what step 4 of start-up looks for. Because RAM is battery
backed, nothing else needs saving.

## Further reading

- [5. Useful ROM locations](05_LOCATIONS.md): the routines and variables named in this chapter, with
  addresses.
- [2. DEMOS](02_DEMOS.md): the system calls and the BIOS vector that the call gates serve.
- [6. What the ROM tells us](06_FINDINGS.md): what the firmware adds to the manual's account,
  including power save and the automatic switch-off.
