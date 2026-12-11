# The Husky Hunter ROM: a reference

A readable guide to the firmware of the 1983 **Husky Hunter** handheld computer, and to what that
firmware reveals about the machine. It is written for vintage-computing enthusiasts, collectors and
anyone programming or emulating a Hunter today.

## The machine

The Husky Hunter was a rugged, battery-powered handheld computer launched in 1983 by DVW
Microelectronics (later Husky Computers Ltd) of Coventry, UK. It was built for field data
collection: a waterproof diecast-aluminium case, a sealed QWERTY keyboard, a 240 x 64 pixel LCD, an
RS-232 port, a real-time clock and battery-backed CMOS RAM that kept programs and files between
power cycles. The processor is a National Semiconductor NSC800, a low-power CMOS part that runs Z80
code and adds its own interrupt inputs.

Its firmware is **DEMOS 2.2** ("Disk EMulation Operating System"), build 9G06, together with
**Hunter BASIC**. DEMOS gives the machine a CP/M-like command shell and a RAM disk; BASIC is the
main programming environment, with statements for the serial port, the clock, the display and
interrupt-driven event handling.

## The firmware and how this reference was made

The original source code of DEMOS and Hunter BASIC exists, but it is not publicly available. This
reference does not attempt to stand in for it. It works from the firmware itself: six 2764 EPROMs of
8 KB each, 48 KB in all, mapped at 0000H-BFFFH.

The analysis behind it was done on a private working disassembly of those EPROMs, checked to
reassemble byte for byte to the original images so that nothing in it is guessed at the byte level.
That working copy is not distributed, out of respect for the original authors and the holders of
the real source. What is published here is commentary: what the parts of the firmware do, where
they are, and what they reveal about the machine. The names given to routines, tables and variables
are not Husky's; they describe what each piece was worked out to do, and a name is changed whenever
better evidence turns up.

The understanding comes from three directions:

- **Reading the code**: following calls, jump tables and data structures through the firmware.
- **Running it**: small BASIC probe programs run on a real Hunter and under the MAME emulator, to
  check behaviour and memory contents that reading alone leaves open.
- **The manual**: the Hunter user manual (version V09F) for what each feature was meant to do,
  and for spotting where the ROM does more than, or differs from, what was documented.

This reference does not reproduce the firmware or any substantial part of its code.

### The six EPROMs

| EPROM | Address range | Main contents |
|------:|---------------|---------------|
| 0 | 0000H-1FFFH | Reset and interrupt vectors; code copied to RAM at boot; the RAM-disk file system; the core of the BASIC interpreter (statement loop, errors, expressions) |
| 1 | 2000H-3FFFH | BASIC keyword tables, tokeniser and detokeniser, dispatch tables, floating-point maths, messages, character output |
| 2 | 4000H-5FFFH | Start-up, file channels (PRINT #, OPEN, CLOSE), keyboard scanning and key handling, serial transmit, the CLCK / COMS / TERM application bodies |
| 3 | 6000H-7FFFH | LCD driver and virtual screen, serial and interrupt set-up, communication time-outs, the IBM bisync protocol and its EBCDIC tables, Intel-hex transfers, power save and the automatic switch-off, ON KEY handling |
| 4 | 8000H-9FFFH | BASIC run-time: most of the text editor (entered by EDIT from DEMOS or BASIC, and continuing into EPROM5), graphics (LINE, PSET, CIRCLE), font rendering, POWER, ON COM / ON TIME$, error statements |
| 5 | A000H-BFFFH | The rest of the text editor (Find, Save, Exit), DEMOS command shell, RAM-disk file commands, OS messages, LCD fonts, and the overlay of BASIC and variable-table code that runs from RAM |

SHA1 hashes of the six images used:

| EPROM | SHA1 |
|------:|------|
| 0 | `fe8bcad60d4a0dc94cc6756d9132743f27fbb65d` |
| 1 | `4235b4483ea8a091d332248074f72f220692c05e` |
| 2 | `02a0ce58405e95b48f7ac8aa291cb836a6927375` |
| 3 | `73fc7f953b56d491ad4fcfe80636db0150a718dc` |
| 4 | `6667fbd5583217ea7ba9b4b4fc9dc56240b0e14e` |
| 5 | `bd8f5a37e5f16511623dc128e2b95b4866b4297a` |

Dumps of these EPROMs are archived in
[TheEPROM9/Husky-Computer-ROM-Images](https://github.com/TheEPROM9/Husky-Computer-ROM-Images).

## Chapters

| Chapter | Contents |
|---------|----------|
| [1. The machine](01_MACHINE.md) | Memory map and paging, the RAM copy of the ROM, the two overlays, the call gates, start-up, interrupts, power save, the automatic switch-off and switching off |
| [2. DEMOS](02_DEMOS.md) | The command shell and its commands (including four missing from the manual's DEMOS list), the built-in programs and .SYS files, the text editor, the RAM disk, CONT mode, the CP/M system calls and BIOS vector |
| [3. Hunter BASIC](03_BASIC.md) | How lines are stored, the statement loop, numbers and variables, strings, errors, event traps, files, editing programs, character input and the wand |
| [4. Display, keyboard and serial](04_IO.md) | The LCD, its virtual screen and fonts, the keyboard and key table, the RS-232 port and file transfer, the clock, sound, the low-battery warning, the I/O ports |
| [5. Useful ROM locations](05_LOCATIONS.md) | Grouped tables of entry points, data tables and RAM variables, and the full BASIC keyword map |
| [6. What the ROM tells us](06_FINDINGS.md) | Features the manual does not mention, where the two disagree, what the firmware adds, where the manual is borne out, readings corrected along the way, open questions |
| [7. Status](07_STATUS.md) | How much of the ROM is understood so far, in broad terms |

Chapters 5 and 7 are generated from the analysis, so they always match its current state.

## Conventions

- Addresses are hexadecimal with an `H` suffix: `2F08H`.
- Names in code style, such as `PUTCHAR`, are the names used for routines, tables and variables in
  this reference and the analysis notes. A name reflects the current understanding; where something
  is inferred rather than confirmed, the text says so.
- "ROM" means 0000H-BFFFH. "Paged RAM" means E000H-EFFFH, where the boot sequence places a copy of
  the first 4 KB of the ROM and where overlays are loaded; code there often has a "live" address in
  RAM and a "source" address in the ROM.
