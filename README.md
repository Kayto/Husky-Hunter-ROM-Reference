# Husky Hunter ROM Reference

A readable guide to the firmware of the 1983 **Husky Hunter** handheld computer: **DEMOS 2.2**
(build 9G06) and **Hunter BASIC**, held in six 8 KB EPROMs. It explains what the parts of the
firmware do, where they are, and what they reveal about the machine, including the things the ROM
does that the manual never mentions.

It is written for vintage-computing enthusiasts, collectors, and anyone programming or emulating a
Hunter today.

**Start here: [the reference](reference/README.md).**

## Chapters

| Chapter | Contents |
|---------|----------|
| [1. The machine](reference/01_MACHINE.md) | Memory map and paging, start-up, interrupts, power save and switching off |
| [2. DEMOS](reference/02_DEMOS.md) | The command shell and its commands, .SYS files, the editor, the RAM disk, CONT mode, the system calls |
| [3. Hunter BASIC](reference/03_BASIC.md) | How programs are stored and run, numbers and strings, errors, event traps, files |
| [4. Display, keyboard and serial](reference/04_IO.md) | The LCD and fonts, the keyboard, the RS-232 port, the clock, sound, the I/O ports |
| [5. Useful ROM locations](reference/05_LOCATIONS.md) | Entry points, data tables and RAM variables, and the BASIC keyword map |
| [6. What the ROM tells us](reference/06_FINDINGS.md) | Where the firmware and the manual differ, what it adds, and the open questions |
| [7. Status](reference/07_STATUS.md) | How much of the ROM is understood so far |

## What is not here

- **No ROM images.** Dumps of the six EPROMs are archived at
  [TheEPROM9/Husky-Computer-ROM-Images](https://github.com/TheEPROM9/Husky-Computer-ROM-Images).
- **No disassembly.** The analysis behind this reference was done on a private working disassembly
  that reassembles byte for byte to the original EPROMs. The original source code of DEMOS and
  Hunter BASIC exists but is not public, and out of respect for its authors and holders the
  working disassembly is not distributed. What is published here is commentary.

## Status

This is a work in progress. The names given to routines, tables and variables are the analysis's
own, not Husky's, and change when better evidence turns up. Chapter 7 shows how much of the ROM is
understood. Corrections, and observations from anyone with a working Hunter, are welcome: please
open an issue.

## Related

- [Husky-Hunter](https://github.com/Kayto/Husky-Hunter): programs, notes and tools for the Hunter.
- [Husky-Hunter-Emulator](https://github.com/Kayto/Husky-Hunter-Emulator): patches and build
  scripts for the Hunter driver in MAME.

## License

The text and images in this repository are licensed under CC BY 4.0; see [LICENSE](LICENSE). The
Husky Hunter firmware is not included and is not covered by that license. This is an independent,
unofficial project, not affiliated with Husky Computers Ltd or its successors.
