# 7. Status

<!-- Generated from the analysis; do not edit by hand. -->

This reference is a work in progress. This chapter gives a broad picture of how much of the firmware is understood, as of December 2026.

## Overall

Most of the ROM's bytes lie in routines or tables whose purpose has been worked out. This measures how much has been given a meaning, not that every instruction has been explained, and the names and readings in this reference can still change as evidence turns up.

## By area

| Area | How much is understood |
|------|------------------------|
| DEMOS commands | All, including the four missing from the manual's list |
| BASIC statements and functions | About two-thirds have their handlers located and named |
| BASIC error codes | All, including two the manual does not list |

## By EPROM

| EPROM | Address range | Main contents | Understood |
|------:|---------------|---------------|------------|
| 0 | 0000H-1FFFH | Vectors, the RAM-disk file system, the core of the BASIC interpreter | Most |
| 1 | 2000H-3FFFH | BASIC keyword tables, tokeniser, floating-point maths, messages | About three-quarters |
| 2 | 4000H-5FFFH | Start-up, file channels, keyboard, serial transmit, CLCK / COMS / TERM | About three-quarters |
| 3 | 6000H-7FFFH | LCD driver, serial set-up, bisync, Intel hex, power save | Most |
| 4 | 8000H-9FFFH | BASIC run-time, most of the editor, graphics, fonts, POWER | Most |
| 5 | A000H-BFFFH | Rest of the editor, DEMOS command shell, file commands, fonts, overlays | Most |

A few questions remain open. Those that can be described without the analysis notes are listed in [chapter 6](06_FINDINGS.md#open-questions).
