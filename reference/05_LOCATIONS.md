# 5. Useful ROM locations

<!-- Generated from the analysis; do not edit by hand. -->

This chapter is generated from the analysis, so it always matches the current state of the names and descriptions.

Addresses are hexadecimal. 0000H-BFFFH is the 48 KB ROM (six 8 KB EPROMs); C000H and above is RAM. E000H-EFFFH is paged RAM holding a boot-time copy of the first 4 KB of the ROM, and E72AH-EE29H inside it holds a loaded overlay, so an E-address routine is the live copy of ROM code (see [the machine chapter](01_MACHINE.md)). "In / Out" is given where the register contract has been worked out; "Callers" counts distinct CALL sites in the ROM.

## Reset, interrupt and restart vectors

Fixed Z80/NSC800 entry points in EPROM0. Most hand straight on to code that the boot sequence copied into paged RAM at E000H.

| Address | Name | What it is | In / Out | Callers |
|--------:|------|------------|----------|--------:|
| 0000H | `RESET` | CPU reset, cold-boot entry point |  | 1 |
| 0005H | `BDOS` | The system-call entry, as in CP/M: a program puts the function number in register C and calls here. |  | - |
| 0008H | `RST_08` | Restart vector 08: passes control to a handler in paged RAM (E03FH) |  | - |
| 0010H | `RST_10` | Restart vector 10: joins the warm/cold boot decision at 0135H |  | - |
| 0018H | `RST_18` | Restart vector 18: main BIOS call gate (inline target address) |  | - |
| 0020H | `RST_20` | Restart vector 20: paged-RAM (RAM-disk) service call gate |  | - |
| 0028H | `RST_28` | Restart vector 28: jumps to the address in HL (used by the RST 18H call gate) |  | - |
| 0030H | `RST_30` | Restart vector 30: disables interrupts and passes control to paged RAM (E3C9H) |  | - |
| 0038H | `INT_IM1` | Z80 IM 1 interrupt vector slot. |  | - |
| 003CH | `RSTA_VEC` | NSC800 RSTA interrupt vector |  | - |
| 0066H | `NMI` | Non-maskable interrupt: passes control to the RAM NMI hook (F814H) used for serial transmit bit timing |  | - |

## Paging, overlays and call gates

How code in one bank reaches code in another. Addresses E000H-EFFFH are paged-RAM copies of ROM; E72AH-EE29H holds whichever overlay is loaded (see the machine chapter).

| Address | Name | What it is | In / Out | Callers |
|--------:|------|------------|----------|--------:|
| E373H | `RST18_DISPATCH` | RST 18H inline-address trampoline (body at ROM 0373H-038EH). |  | - |
| E38FH | `RST20_DISPATCH` | RST 20H inline-address dispatcher (body at ROM 038FH-03C6H). |  | - |
| E49AH | `PAGE_RESTORE` | Restore paging reg |  | - |
| E4A9H | `PAGE_SELECT_0` | Select page 0 |  | - |
| 02BDH | `PAGE_SELECT_A` | Select a memory page |  | - |
| E5B4H | `PRAM_PAGE_POKE` | Write A to (HL) in RAM page RAM_BASE_PAGE (80H + base page): save the page register, select the page (PRAM_BASE_PAGE_SEL), store, restore the page... |  | - |
| E5C0H | `PRAM_PAGE_PEEK` | Read A from (HL) in RAM page RAM_BASE_PAGE (80H + base page), restoring the page afterwards. |  | - |
| E72AH | `PRAM_RST20_OVERLAY` | Base of the 0x700-byte RST 20H paged-RAM overlay window (E72AH-EE29H). |  | - |
| A9E0H | `OVERLAY_RELOAD_BA60` | Load the EPROM5 font / BASIC overlay (0700H bytes from BA60H) into the overlay window at PRAM_RST20_OVERLAY (E72AH). |  | 5 |
| 0E3BH | `OVERLAY_RESTORE_E72A` | Paged-RAM overlay-restore primitive |  | 3 |
| BA60H | `FONT_OVR_MARKER` | Font-overlay marker byte (=AAH). |  | - |

## Start-up and power

Cold and warm start, power save, the power key and auto switch-off, and the switch-off path.

| Address | Name | What it is | In / Out | Callers |
|--------:|------|------------|----------|--------:|
| 0120H | `COLD_START` | Cold start: clear RAM and jump into the OS init |  | - |
| 0135H | `WARM_START_CHK` | Decide whether this boot is warm or cold |  | - |
| 04DDH | `PAGED_COLD_INIT` | Paged RAM cold initialisation: Sets FCF0H:FCF1H = E0H:80H (default display vector ptr) |  | - |
| 4859H | `WARM_INIT` | Main application init: clear FDFAH, reset SP to RAM_STACK_TOP, init RAM flags, screen set-up, contrast, and set RAM_POWER_VEC to POWER_OFF_DEFAULT... |  | - |
| 8B17H | `BASIC_WARM_START` | BASIC interpreter warm-start / full context restore (EPROM4) restores SP from (0FE37H); calls L_8BE3H (env init) |  | - |
| 7662H | `INPUT_WAIT_LOOP` | The wait for a key. 16 x KEY_POLL (NZ with a key, which propagates back through CHAR_INPUT_DISP's JP to the caller); then, with no key: port 02H bi... |  | 2 |
| 767EH | `POWER_SAVE_TRY` | Go into power save if nothing needs the processor; A = the clock-chip interrupt period for the wake-up |  | 3 |
| 76CCH | `POWER_SAVE_SLEEP` | Power save, the sleep (manual section 2.8: the Hunter enters power save whenever it waits for a key). |  | - |
| 7875H | `AUTO_OFF_RESTART` | Restart the automatic switch-off countdown (POWER n) after activity: RAM_AUTO_OFF_ROUNDS = 0AH when console input is on the serial port (RAM_IOBYTE... |  | 9 |
| 784EH | `AUTO_OFF_TICK` | One step of the automatic switch-off (POWER n). |  | 1 |
| 7466H | `POWER_KEY_ACTION` | Power key pressed (RAM_POWER_KEY_FLAG set by the key handler at 4E7CH): flush the key buffer and call POWER_VEC_JUMP, i.e. |  | 2 |
| E4D1H | `POWER_VEC_JUMP` | Select page 0 (RAM_PAGE_REG = 0) and jump through RAM_POWER_VEC. |  | - |
| 4969H | `POWER_OFF_DEFAULT` | Default power-key / time-out handler (RAM_POWER_VEC): if POWER CONT is set (RAM_POWER_CONT) -> POWER_OFF_RESUME_HDL (ignored) |  | - |
| 8B0CH | `POWER_OFF_RESUME_HDL` | RAM_POWER_VEC handler after ON POWER RESUME: if POWER CONT is set, clear RAM_POWER_KEY_FLAG and ignore; else WARM_SENTINEL_SET (FA8DH = 55H), save... |  | - |
| 8A77H | `STMT_POWER` | POWER statement (token 9CH) |  | - |
| 8AF2H | `CONTEXT_SAVE` | Save ALL registers + SP to stack (full Z80 context snapshot) |  | - |
| 8ACFH | `BASIC_HALT_LOOP` | Main BASIC idle |  | - |

## Console and display output

| Address | Name | What it is | In / Out | Callers |
|--------:|------|------------|----------|--------:|
| 2F08H | `PUTCHAR` | Primary character-output dispatch (most-called routine). | In: B = char code. Out: char emitted to current output device. | 46 |
| 2F3CH | `PUTCHAR_GATE` | Output gate: drops output when RAM_OUTPUT_SUPPRESS (F7A7H) != 0. | In: B = char; reads F7A7H. Out: char emitted unless suppressed. | 30 |
| 5492H | `SERIAL_OUT_CHAR` | Serial output, waiting until sent (BDOS functions 4 and 5). | In: E = char code. Out: char sent; returns when transmitted (F7E0H = 0). | 1 |
| 7073H | `PRINT_STR` | Print a $-terminated string (BDOS function 9). | In: DE = $-terminated string (EX DE,HL at entry). Out: string printed (each char via CHAR_OUT). | - |
| 7086H | `IOBYTE_GET` | Get the CP/M I/O byte (BDOS function 7). | In: none. Out: A = I/O byte (F780H). | - |
| 708AH | `IOBYTE_SET` | Set the CP/M I/O byte (BDOS function 8). | In: A = I/O byte. Out: I/O byte (F780H) set. | - |
| 717DH | `CONSOLE_DIRECT_IO` | Direct console I/O (BDOS function 6). | In: E = char code, or FFH to poll the keyboard. Out: char output, or A = key / 0. | - |
| 71D5H | `CHAR_OUT` | Character-output dispatcher; lower-level than PUTCHAR (BDOS function 2). | In: E = char code. Out: char emitted. | 29 |
| B43AH | `LCD_FONT` | Small 7 x 5 graphics-mode font (CHAR 0), chars 20H-7FH. | In: glyph = B43AH + 7*(ASCII-20H). Out: 7 bytes. | - |
| B6DAH | `LCD_FONT2` | Standard 9 x 7 graphics-mode font (CHAR 1, scaled for CHAR 2-4), chars 20H-7FH. | In: glyph = B6DAH + 9*(ASCII-20H). Out: 9 bytes. | - |
| 70A0H | `LCD_WRITE` | HD61830 write: poll busy, OUT cmd->21H, data->20H called 31 times across all EPROMs |  | 31 |
| 71EEH | `DISP_CHAR` | LCD side of CHAR_OUT (character in C). |  | 1 |
| 7285H | `DISP_CTRL_DISPATCH` | LCD output char classifier |  | - |
| 715BH | `VSCREEN_SCROLL_UP` | Scroll the virtual screen (D800H, 80 x 24) up one line: move rows 1-23 up a row and fill row 23 with spaces |  | 1 |
| 7503H | `WINDOW_FOLLOW_CURSOR` | Keep the cursor visible on the LCD: with a redraw pending (FA30H bit 7) redraw the window; when the cursor has left the window (WIN_POS_OUTSIDE_CHK... |  | 4 |
| 7BF2H | `LCD_WINDOW_REDRAW` | Redraw the LCD from the virtual screen; text mode only. |  | 2 |
| 8C28H | `LCD_TEXT_MODE` | Switch the screen to text mode: program the HD61830 for its own character generator (LCD_HD61830_INIT), clear it (LCD_CLR_SCREEN), RAM_LCD_GFX_MODE... |  | 4 |
| 8C66H | `LCD_GRAPHICS_MODE` | Switch the screen to graphics mode: character set 0 (RAM_CHAR_SET) and normal video (RAM_INV_VIDEO = 0), RAM_LCD_GFX_MODE = 1, program the HD61830... |  | 1 |
| 86D9H | `SCREEN_STMT_HDL` | SCREEN n (token FE 85H): 0 switches to text mode (LCD_TEXT_MODE), 1 to graphics mode (LCD_GRAPHICS_MODE), anything else is a MAG error, as the manu... |  | - |
| 9424H | `CHAR_SET_SELECT` | CHAR n[,I] in graphics mode (CHAR_STMT_HDL comes here only in graphics mode and otherwise skips the statement, as the manual says CHAR has no effec... |  | - |
| 8C95H | `SCREEN_CLEAR` | Clear the screen in either mode: in text mode output control code 01H (clear screen) through PUTCHAR; in graphics mode clear the display memory (GF... |  | 3 |
| 77A9H | `BATT_LOW_WARN` | Low-battery warning (manual section 2.8): show "* Warning-batteries are low *" (BATT_LOW_STR) on the top line and beep twice (BEEP_PAUSE). |  | 2 |
| FA56H | `RAM_LCD_GFX_MODE` | Screen mode: 0 text (the HD61830 draws characters from its own character generator, and output goes through the 80 x 24 virtual screen at D800H), 1... |  | - |
| FA55H | `RAM_CHAR_SET` | Graphics character set, the manual's CHAR n (0-4): 0 small 7 x 5 (LCD_FONT), 1 standard 9 x 7 (LCD_FONT2), 2 double width, 3 double height, 4 doubl... |  | - |
| F78EH | `RAM_CURSOR_ADDR_STATE` | Cursor-addressing state for the text screen: 0 normal; 83H after control code 0FH (column byte next); 81H after the column (row byte next). |  | - |
| FA18H | `RAM_WIN_LEFT` | Left column of the LCD window onto the 80 x 24 virtual screen (also added as the column offset by EDIT_STATUS_GOTO). |  | - |
| FA38H | `RAM_VIEW_LEFT` | Left column of the 40-column LCD view as kept by character output: 0 while the cursor stays in columns 0-39, moved with the cursor beyond that (DIS... |  | - |

## Keyboard and line input

| Address | Name | What it is | In / Out | Callers |
|--------:|------|------------|----------|--------:|
| 50E5H | `KBD_KEY_FIND` | Search the key table (FEF2H, 112 entries) for code in A via CPIR. | In: A = key code. Out: match index. | 3 |
| 73C5H | `GETCHAR_ECHO` | Get a char from keyboard/serial with echo, skipping DEL (BDOS function 1). | In: none. Out: A = char (also echoed via CHAR_OUT). | 2 |
| 79B0H | `INPUT_LINE` | Line input with editing (backspace 08H, CR 0DH) (BDOS function 10). | In: DE = line buffer pointer (EX DE,HL at entry). Out: line in buffer. | 2 |
| F799H | `RAM_KBD_MATRIX` | 7-byte keyboard matrix state (F799H-F79FH). | In: n/a. Out: live matrix bits. | - |
| FEF2H | `RAM_KEY_CHAR_TBL` | 112-byte key character table. | In: index. Out: char. | - |
| 4C5EH | `KBD_SCAN_ALL` | All-rows keyboard scan |  | 2 |
| 748AH | `KEY_POLL` | Poll the communication timers (COMMS_TIMER_POLL), then take a key from the keyboard buffer (KEY_BUF_DEQUEUE): NZ and A = key, or Z if there is none. |  | 15 |

## Serial and clock

| Address | Name | What it is | In / Out | Callers |
|--------:|------|------------|----------|--------:|
| 47B4H | `SYNC_TX_BIT` | Synchronous (bisync) transmit, one bit per NMI. Do not call from user code. | In: NMI context, A = character. Out: one bit sent. | 1 |
| 539EH | `SERIAL_IN_STATUS` | Serial receive status (BDOS function 42). | In: none. Out: A = FFH if a serial character is waiting, 0 if none (Z set). | 10 |
| 53A8H | `SERIAL_IN_CHAR` | Read the next serial character, waiting if none (BDOS function 3). | In: none. Out: A = received character (waits for one). | - |
| 54A8H | `SERIAL_TX_CHAR` | Send one character out of the serial port, applying the COMS LF and NULL options. | In: E = char code. Out: char sent, with LF after CR and NULL padding per the COMS settings. | 6 |
| 661AH | `BISYNC_SEND_CTRL` | Send a one-character bisync control message (pad, SYN, SYN, A, turnaround) and wait. | In: A = control character (EBCDIC). Out: sent; returns when the transmission ends. | 3 |
| 819CH | `V24_POWER_ON` | Power the RS-232 converter (INVCON) |  | 11 |
| 5FF4H | `SERIAL_SETUP` | The serial set-up, from WARM_INIT and SERIAL_RESET_REDRAW (through SERIAL_IO_RESET), CMD_SEND_HDL, 8C22H and BISYNC_ENQ_ABORT |  | 2 |
| 62EAH | `SERIAL_BAUD_TABLE` | 11 x 16-bit LE Timer-0 reload counts, indexed by baud byte 0-10 |  | - |
| 0188H | `ASYNC_RX_START_BIT` | Asynchronous receive, the start bit: the RSTB handler for the asynchronous protocols (SERIAL_MODE_SETUP sets the jump at F848H to E188H). |  | - |
| 61B6H | `BISYNC_SETUP` | Set-up for the IBM 2780 bisync protocol: RTS from the handshake setting (V24_RTS_FROM_MODE), NMI_HOOK_TMPL_A at F814H for the synchronous transmitt... |  | - |
| 06CCH | `BISYNC_RX_SYNC_HUNT` | Bit-level receive state, the hunt for synchronisation: shifts each bit into RAM_RX_SHIFT until the last eight form SYN (32H), then clears RAM_BISYN... |  | - |
| 6465H | `BISYNC_PUT_CHAR` | Bisync output of the character in C from the program (SERIAL_TX_CHAR for protocols 5 and up). |  | - |
| 659EH | `BISYNC_LINE_BID` | Bids for the line (manual section 6.7.5, Fig 6.2): 10 tries (RAM_BISYNC_TRIES = 0BH), then BISYNC_BID_RETRY. |  | 1 |
| 6669H | `BISYNC_SEND_BLOCK` | Sends the full block (manual Fig 6.1): stops the receiver, takes the block's start and length from RAM_BISYNC_TX_PTR and RAM_BISYNC_TX_LEN, keeps t... |  | - |
| 698DH | `BISYNC_WAIT_BID` | Message state with no exchange under way, set by BISYNC_SETUP, BISYNC_ABANDON and BISYNC_ACK_OK. |  | - |
| 69B7H | `BISYNC_RX_GOOD` | A received block has passed its check (manual Figs 6.1 and 6.5). |  | - |
| 6A71H | `BISYNC_GET_CHAR` | The next received bisync character for the program, in ASCII (SERIAL_VEC_DISPATCH for protocols 5 and up): waits, running COMMS_TIMER_POLL, until R... |  | - |
| 65AFH | `BISYNC_ABANDON` | Gives up a bisync exchange when its tries (RAM_BISYNC_TRIES) run out, with the communication error already in RAM_COMERR: the manual's bisync error... |  | 5 |
| B2CBH | `BISYNC_SYS_FIND` | Looks for BISYNC.SYS on the RAM disk: copies the name from B2ACH (in OS_DRV_OVERLAY_TBL) to PRAM_FCB and searches (FILE_SEARCH_FIRST); NZ if found. |  | 1 |
| 5D52H | `COMS_OPTION_TEXT` | The choices the COMS screens show, one list per kind of field: a width, column and row, then the choices at that width, ending 00H. |  | - |
| 115CH | `CRT_CONSOLE_SET` | CRT command body: make the RS-232 port the console (RAM_IOBYTE = C0H: input and output on the port) and turn serial echo on (RAM_ECHO = 1), so that... |  | - |
| 73DAH | `COMMS_TIMER_POLL` | Poll the communication timers against the clock's units-of-seconds digit (RTC_SEC_UNITS_READ). |  | 14 |
| 6FF8H | `RX_TIMEOUT_START` | Start the receive time-out: RAM_RX_DEADLINE = the seconds value RAM_RX_TIMEOUT x 10 seconds from now (TIMEOUT_DEADLINE), or 0FFH if the time-out is... |  | 5 |
| 568AH | `COMMS_ERROR_PROMPT` | Show the communication-error screen: clear it, print "*** Communication Failure ***" and "-- Error nn --" (COMMS_ERR_MSG) with RAM_COMERR written i... |  | - |
| 6DE3H | `HEX_SEND` | BDOS function 45 (a Hunter addition, not in the manual's list): send memory from IX to DE in the execution page over RS-232 as Intel hex. |  | - |
| 6F03H | `INTEL_HEX_LOAD` | Receive Intel hex over RS-232 into the execution page (PRAM_PAGE_POKE), below the limit in IX. |  | 2 |
| 59DCH | `RTC_READ` | If 0F7F7H = 0AAH, read the RTC registers (via 5A26H, port C = 41H/42H) into the time buffer at 0F7E8H, then range-check. |  | 5 |
| 7034H | `RTC_SECONDS_READ` | A = the clock's seconds (0-59): 10 x the tens digit (RTC_SEC_TENS_READ, port 43H) + the units digit (RTC_SEC_UNITS_READ, port 42H). |  | 3 |
| 7938H | `RTC_YEAR_UPDATE` | Read the clock (RTC_READ); when the month last seen (FCDDH) is 12 and the clock's month is no longer 12, advance the year digits in RAM (F7F3H unit... |  | 1 |
| F7F8H | `RAM_TX_SPEED` | Transmit speed (TXSPEED in the manual's memory map): 1 75, 2 110, 3 150, 4 300, 5 600, 6 1200, 7 1800, 8 2400, 9 4800, 10 CLK (the external clock,... |  | - |
| F801H | `RAM_TX_PROTOCOL` | Transmit protocol (TXPROT in the manual's memory map): 0 none, 1 XON/XOFF, 2 ETX/ACK, 3 ACK/NAK, 4 SYSTIME, 5 bisync (BISYNC_PROT_CHK; SERIAL_TX_CH... |  | - |
| F804H | `RAM_ECHO` | Serial output echo (ECHOF in the manual's memory map, section 9.7): 0 full duplex, 1 characters sent are also shown on the screen (SERIAL_TX_CHAR). |  | - |
| F85DH | `RAM_RX_TIMEOUT` | Receive time-out (RXTOAF in the manual's memory map): 0 off, 1-6 for 10-60 seconds. |  | - |
| F7BCH | `RAM_COMERR` | Communication error number as two BCD digits (COMERR in the manual's memory map, section 9.7): 01-05 bisync errors, 08 receive time-out, 09 transmi... |  | - |
| F7E8H | `RAM_TIME` | Date and time, one BCD digit a byte, copied from the clock by RTC_READ: F7E8H tenths of seconds, then seconds, minutes, hours, days, months and yea... |  | - |
| F985H | `RAM_TX_BUF_END` | End of the queued serial output: SERIAL_TX_QUEUE stores the next character here (a ring within one page); the block protocols build their block fro... |  | - |
| F987H | `RAM_TX_BUF_PTR` | The next character to send: SERIAL_BUF_ADV moves it into RAM_TX_CHAR. |  | - |
| F989H | `RAM_RX_BUF_END` | End of the received characters: the receive handler stores each one here (527CH), in a ring within page F1H from F100H; when the ring is full the o... |  | - |
| F98BH | `RAM_RX_BUF_PTR` | The next received character for the program (read at 53D6H). |  | - |

## CP/M interface

The BDOS entry at 0005H, the function table and the console and serial handlers it reaches. The table entry for function n is at 02C3H + 3n (live copy E2C3H).

| Address | Name | What it is | In / Out | Callers |
|--------:|------|------------|----------|--------:|
| 003FH | `BDOS_DISPATCH` | SP = F6FFH, clear FA37H unless C = 6, HL = E2C3H + 3 x C (the BDOS_FN_TBL entry for function C), then BDOS_FN_JUMP. |  | - |
| 02C3H | `BDOS_FN_TBL` | A call-gate opcode, DFH (RST 18H, handler in ROM) or E7H (RST 20H, RAM-disk service), then the handler address. |  | - |
| 036BH | `BDOS_FN_JUMP` | End of BDOS dispatch: carry into H, RST 28H into the BDOS_FN_TBL entry (its call gate runs the handler and returns here), then SP = (RAM_BDOS_SP) a... |  | - |
| 6F77H | `PAGED_JUMP_TBL` | Paged-RAM jump table |  | - |
| 706DH | `BDOS_VERSION` | BDOS 12, return version number |  | - |
| 7992H | `CONSOLE_STATUS` | BDOS 11, get console status: if the power key is pending (RAM_POWER_KEY_FLAG) act on it (POWER_KEY_ACTION) and return 0; else A = 1 if the key buff... |  | - |
| 779CH | `GETCHAR_NOECHO` | BDOS 47 (Hunter), fetch a key without echo: GETCHAR_ECHO without the CHAR_OUT echo (CHAR_INPUT_DISP, AUTO_OFF_RESTART, shared exit 73D6H). |  | 8 |
| 5631H | `SERIAL_SEND_LAST` | Send the last, partly filled block of a block protocol: system call 50, and protocol timer 2 running out for the protocols other than bisync (COMMS... |  | 1 |
| 5367H | `SERIAL_TX_QUEUE` | Queue the character in E for sending with no protocol handling: system call 51, and the output of the plain protocols (54F6H, and 550DH for the ETX... |  | 2 |
| E4D9H | `COMMS_TIMER_RUN` | Live copy of ROM 04D9H. COMMS_TIMER_POLL stores the handler and calls here, so the handler returns to the poll. |  | - |
| 51BBH | `SERIAL_READ_LINE` | Read a line from the serial port into RAM_TOKEN_BUF (F403H): system call 53, with no other caller. |  | - |
| 643EH | `SERIAL_OUT_STATUS` | Serial output status, system call 54, with no other caller: A = FFH (NZ) while output is waiting, 0 (Z) when everything has gone. |  | - |
| A8D6H | `CMD_CRT_HDL` | CRT command (not in the manual): make a terminal on the serial port the console. |  | - |
| E5D6H | `BIOS_WBOOT` | Back to the DEMOS screen. |  | - |
| F780H | `RAM_IOBYTE` | Console routing byte (IPFLAG in the manual's memory map: 0 = Hunter keyboard and LCD), also the CP/M I/O byte of BDOS 7 and 8 (IOBYTE_GET / IOBYTE_... |  | - |
| F7A3H | `RAM_BDOS_SP` | Caller's stack pointer, saved by the BDOS entry trampoline (E005H) and restored by BDOS_FN_JUMP. |  | - |

## DEMOS shell and RAM-disk files

The command shell and the file system. RST 20H services run with the dispatch overlay loaded.

| Address | Name | What it is | In / Out | Callers |
|--------:|------|------------|----------|--------:|
| 075EH | `BDOS_READ_SEQ` | Read sequential (BDOS function 20). | In: C = 20; DE -> open FCB; DMA address set. Out: next record at the DMA address; A = 0 OK, 1 end of file. | - |
| 0766H | `BDOS_WRITE_SEQ` | Write sequential (BDOS function 21). | In: C = 21; DE -> open FCB; 128 bytes at the DMA address. Out: record written; A = 0 OK, FFH disk full. | - |
| 0771H | `BDOS_READ_RAND` | Read random (BDOS function 33). | In: C = 33; DE -> open FCB with r0-r2 set; DMA address set. Out: record at the DMA address; A = 0 OK, 1 / 4 / 6 errors. | - |
| 0789H | `BDOS_WRITE_RAND` | Write random (BDOS function 34). | In: C = 34; DE -> open FCB with r0-r2 set; 128 bytes at the DMA address. Out: record written; A = 0 OK, FFH disk full. | - |
| 079EH | `BDOS_OPEN_FILE` | Open a file (BDOS function 15). | In: C = 15; DE -> FCB (name). Out: A = 0 opened, FFH not found. | - |
| 07A6H | `BDOS_MAKE_FILE` | Make a file (BDOS function 22). | In: C = 22; DE -> FCB (name). Out: new directory entry; A = FFH if it exists or the directory is full. | - |
| 4439H | `FILE_CHAR_OUT` | Write one character to a BASIC file channel (PRINT #); raises FOI / DSK. | In: A = channel, E = char. Out: char buffered; full record written. | 2 |
| 4647H | `FILE_NUM_OPEN_REQ` | Validate a BASIC file number and require the file open. | In: A = BASIC file number. Out: A = file mode (01H = input), DE/HL = channel fields; raises FNO / FCL. | 3 |
| A5BCH | `FILE_WRITE_FROM_MEM` | Write memory to a file, 128 bytes at a time (the SAVE body). | In: HL = record count; file open in PRAM_FCB. Out: records from 0100H of the execution page written; Z on error. | 2 |
| A5E2H | `FILE_READ_TO_MEM` | Read a whole file into memory (the LOAD body). | In: file name in PRAM_FCB (E05CH). Out: file read into the execution page from 0100H; Z if not found. | 2 |
| A6BCH | `BDOS_SET_DMA` | Set the DMA address, where record reads and writes go (BDOS function 26). | In: C = 26; DE = buffer address. Out: DMA address set (FCEFH); A = 0. | - |
| A808H | `CMD_PROMPT` | DEMOS shell REPL (prints >, reads a line, dispatches). | In: none. Out: runs the shell. | - |
| A83BH | `CMD_DISPATCH_TBL` | DEMOS command table (22 entries: name + 2-byte handler). | In: scanned by CMD_TABLE_SCAN. Out: name + 2-byte handler address per entry. | - |
| A9F6H | `CMD_TABLE_SCAN` | Match tokenised input at HL against command table at DE. | In: DE = table, HL = input. Out: matched handler. | 1 |
| B173H | `TOUPPER` | Convert the character in A to upper case (a-z -> A-Z, by clearing bit 5). | In: A = char. Out: A = uppercased. | 8 |
| B188H | `OS_MSG_STRINGS` | DEMOS message/label strings (B188H-B2CAH, 00-separated). | In: n/a (read sequentially). Out: 00-separated message strings. | - |
| E356H | `SYS_FILE_RUN_GATE` | Load and run a .SYS file (system call 49) through its call gate. | In: DE -> 12-byte entry: ID byte, then the 11-character name. Out: the .SYS file run from E72CH; error SFE if missing... | - |
| A7E2H | `DEMOS_RESTART` | Restart DEMOS at its command prompt: reset SP, DEMOS_SCREEN_INIT (banner), flush the keys, DEMOS_LABELS_ON and LABEL_LINE_DRAW, list the system men... |  | - |
| AE0BH | `CMD_RUN_FILE` | A command not in CMD_DISPATCH_TBL is taken as a file to run. |  | - |
| B14FH | `OS_SYS_MENU_LIST` | Display the system app menu, walks OS_SYS_NAMES_TBL: copies each 11-byte filename to E081H, calls DIR_ENTRY_DISP (A769H) to print it as "name.ext",... |  | 1 |
| ED71H | `SYS_FILE_RUN` | Load a .SYS file into the overlay window and run it: system call 49, also reached through SYS_FILE_RUN_GATE. |  | - |
| A4DFH | `CMD_DO_HDL` | Undocumented /DO command: open the named BASIC file (FILE_FIND_OPEN), point BASIC's program text (RAM_PAGED_CTX) at the file's first block + 1, mak... |  | - |
| AFE7H | `CMD_FILE_LOCK_HDL` | Undocumented DEMOS command "^ PKT@$ " (the 22nd CMD_DISPATCH_TBL entry): toggle the file lock in page 81H. |  | - |
| B097H | `CMD_FORMAT_HDL` | FORMAT command handler |  | - |
| B0C5H | `FORMAT_RAMDISK` | FORMAT worker. |  | 1 |
| B144H | `RAM_PROBE_55` | Write 55H to (HL) in the base RAM page (PRAM_PAGE_POKE), read it back (PRAM_PAGE_PEEK); Z if it reads 55H, i.e. |  | 2 |
| 0F05H | `CONT_ESC_RESET` | Copy the default escape code (CONT_ESC_DFLT) into RAM_CONT_ESC_CODE. |  | 2 |
| EAC8H | `PRAM_REC_SEARCH` | Search RAM banks (page 81H+, via 0E7EFH/0E7F5H switch + 0E887H next-page) for a record whose 13-byte name matches the key in the E05C buffer. |  | - |
| EAF3H | `PRAM_REC_MATCH` | Per-bank match: scan 32-byte (BC=0020H) records from HL=0100H; first byte 0E5H = empty/end slot (hit); else compare 13-byte name at (DE) vs (HL) wi... |  | - |
| E890H | `PRAM_REC_FIND_OPEN` | Open file (BDOS 15 body, called from BDOS_OPEN_FILE): find the directory entry (PRAM_REC_SEARCH), then load it and check its checksum (PRAM_OPEN_VE... |  | - |
| EB25H | `PRAM_REC_CHECKSUM` | 8-bit sum of every byte in the record's allocated blocks: walk the 8 PRAM_FCB_ALLOC words, for each nonzero block PRAM_BLOCK_ADDR + PRAM_PAGE_SET_H... |  | - |
| EC5EH | `PRAM_BLOCK_ALLOC` | Allocate a 2 KB data block: scan the 0040H bitmap (80 bytes / 640 bits, across banks) for a free bit, set it, flush; returns the block index, CARRY... |  | - |
| ECA7H | `PRAM_BLOCK_FREE` | Free a 2 KB data block: clear its bit in the allocation bitmap at CPU 0040H of the block's RAM bank (page-switched via 0E7F5H/0E7EFH), then PRAM_BI... |  | - |
| EC9EH | `PRAM_BLOCK_ADDR` | Data-block index -> byte address (index x 0800H; blocks are 2 KB). |  | - |
| EC48H | `PRAM_BITMAP_FLUSH` | Copy the 80-byte block-allocation bitmap from CPU 0040H to its D780H shadow (persist after each alloc/free). |  | - |
| E55DH | `PRAM_BITMAP_BUILD` | Rebuild the block-allocation bitmap after FORMAT (E = last page + 80H, D = bitmap bytes used in the last page): record the top page at 0091H of pag... |  | - |
| E5DFH | `PRAM_FREE_BLOCKS` | Count the free 2K blocks: select page 81H, then for the 80 bitmap bytes at 0040H count the clear bits. |  | - |
| E601H | `PRAM_FILES_LOCK` | Lock the files now in page 81H: for each directory entry from 0100H up to the first free one (E5H), set bit 7 of byte 9 (read-only); store the firs... |  | - |
| E5AFH | `PRAM_SEL_PAGE81` | Select RAM page 81H (the first file page, which holds the bitmap and the top-page byte). |  | - |
| F861H | `RAM_TOP_PAGE` | Highest RAM page fitted (81H upwards; TOPAGE in the manual's memory map), copied at start-up from 0091H of page 81H, where FORMAT records it. |  | - |
| F80EH | `RAM_CONT_ESC_CODE` | CONT escape code, 5 ASCII digits (default 56580 from CONT_ESC_DFLT). |  | - |

## Text editor and label line

The built-in editor (9600H-A4DEH), used by EDIT from DEMOS and from BASIC, and the function-key label line on the bottom row of the screen.

| Address | Name | What it is | In / Out | Callers |
|--------:|------|------------|----------|--------:|
| 9677H | `EDITOR_MODE_ENTER` | Editor entry, from the DEMOS EDIT command (A = 1) and the BASIC EDIT statement (A = 0). |  | 2 |
| A939H | `EDIT_FILE_LOAD` | Load the named file into the editor's work area in page 80H from 0100H, after forcing Cont mode (SERIAL_RESET_POWER_VEC). |  | 2 |
| 95A1H | `EDIT_PROG_DETOKENISE` | BASIC EDIT with no file name: turn the tokenised program in page 80H into editable text. |  | 1 |
| 9618H | `LOADED_TEXT_TIDY` | Tidy text just read from a file into page 80H (HL = end of the data): find the 1AH end marker in the last 256 bytes (writing CR and 1AH if there is... |  | 1 |
| 9929H | `EDITOR_START` | Editor start (EDITOR_MODE_ENTER returns here): flush the key buffer, draw the status fields (EDIT_STATUS_INIT), then run EDIT_KEY_LOOP. |  | - |
| 992FH | `EDIT_KEY_LOOP` | Editor main loop, and the return address of every key handler: LABEL_LINE_DRAW, EDIT_ROW_LENS_UPDATE, EDIT_CURSOR_CLAMP, EDIT_STATUS_COL, wait for... |  | - |
| 997CH | `EDIT_KEY_TBL` | Editor key table, 31 three-byte entries (key code, handler address) ending in 00H, searched by EDIT_KEY_LOOP. |  | - |
| 9D39H | `EDIT_LINE_COMMIT` | Write the edited screen row back into the text in page 80H. |  | 7 |
| A224H | `EDIT_KEY_FIND` | Ask "Find ?" on the bottom row and search forward from the cursor for the string typed, up to 68 characters. |  | - |
| A3C3H | `EDIT_KEY_SAVE` | Ask "Save filename" on the bottom row. |  | - |
| 9865H | `EDIT_KEY_EXIT` | Commit the cursor row and ask "Exit Y/N ?" on the bottom row. |  | - |
| 98A6H | `EDIT_LEAVE` | Common editor exit: clear RAM_EDITOR_ACTIVE and RAM_EDIT_LINE_DIRTY, label line on, clear the screen (01H), clear RAM_EDIT_BASIC_PROG and RAM_CAPS_... |  | - |
| 70FFH | `EDITOR_ACTIVE_CHK` | NZ while the editor is active (RAM_EDITOR_ACTIVE). |  | 7 |
| 49D7H | `LABEL_SET_SELECT` | Select label set A for the label line: RAM_LABEL_SET = A, then copy the set's eight label texts into the FE6DH table (STR_TABLE_BUILD). |  | 4 |
| 7F07H | `LABEL_LINE_DRAW` | Draw the label line: if RAM_LABEL_LINE_ON is set (and LCD_GFX_MODE_CHK and F793H allow it), write the eight function-key labels from the FE6DH tabl... |  | 11 |
| 7068H | `LABEL_LINE_OFF` | Turn the label line off (RAM_LABEL_LINE_ON = 0). |  | 2 |
| 4BB6H | `LBL_KEY_TOGGLE` | LBL key (code 8FH): toggle RAM_LABEL_LINE_ON, unless FA30H bit 7 is set. |  | - |
| 9F48H | `EDIT_LABEL_TBL` | The editor's eight function-key labels, six bytes each with a 00H terminator: Caps, Find, Cins, (blank), (blank), Save, Ldel, Exit. |  | - |
| FA35H | `RAM_EDITOR_ACTIVE` | Editor active (1) or not (0): set on entry to the editor, cleared on exit and while one of its prompts is open. |  | - |
| FA2CH | `RAM_EDIT_TOP` | Text address (page 80H) of the first character shown on the top text row. |  | - |
| FA23H | `RAM_EDIT_ROW_LEN` | Lengths of the six text rows (FA23H-FA28H), counted from the display buffer by EDIT_ROW_LENS_SCAN; 01H marks a row beyond the end of the text. |  | - |
| F9E8H | `RAM_EDIT_LINE_DIRTY` | The cursor row has been changed on screen and not yet written back to the text (EDIT_LINE_COMMIT clears it). |  | - |
| FA36H | `RAM_EDIT_INSERT` | Editor insert mode: 1 = INS:on (typed characters are inserted), 0 = overtype. |  | - |
| FA47H | `RAM_LABEL_SET` | Label set on the label line: 1 BASIC, 2 DEMOS file commands, 3 DEMOS main, 4 TERM, 5 Editor (see LABEL_SET_SELECT). |  | - |
| F7E5H | `RAM_LABEL_LINE_ON` | Label line shown (1) or not (0). |  | - |

## BASIC interpreter core

| Address | Name | What it is | In / Out | Callers |
|--------:|------|------------|----------|--------:|
| 205BH | `TOKENIZE_LINE` | ASCII BASIC line -> stored token form. | In: HL = ASCII source line. Out: token form in the F403H buffer. | 2 |
| 246DH | `DETOKENIZE_LINE` | Token bytes -> ASCII (used by LIST). | In: HL = token bytes, DE = ASCII output buffer. Out: ASCII in the DE output buffer. | 3 |
| 265FH | `KWD_HANDLER_TBL` | Statement-keyword handler jump table (2-byte LE addresses). | In: index = token-80H; tokens A6H-AEH via base-adjusted 264DH. Out: 2-byte LE handler address per entry. | - |
| 269FH | `FN_DISPATCH_TBL` | Numeric function dispatch (3-byte entries). | In: via FN_DISPATCH when F9C2H==0. Out: 3-byte entry {prec/flag, handler addr}. | - |
| 272FH | `OP_DISPATCH_TBL` | Operator precedence/dispatch (23 x 3 bytes). | In: reached via FN_DISPATCH. Out: 3-byte entry {prec, handler addr}. | - |
| 27D7H | `FE_FN_DISPATCH_TBL` | String-function dispatch (3-byte entries). | In: index = token-B0H. Out: 3-byte entry {flag, handler addr}. | - |
| 13ADH | `BASIC_STMT_LOOP` | Interpreter statement loop. |  | - |
| 1413H | `BASIC_STMT_EXEC` | Execute one statement: push BASIC_STMT_DONE, fall into BASIC_PEEK |  | - |
| 1473H | `KWD_DISPATCH` | Keyword jump-table dispatcher |  | - |
| 1813H | `EXPR_DISPATCH` | Expression evaluator token dispatcher |  | - |
| 1F9FH | `FN_DISPATCH` | BASIC function-token dispatcher (FE-prefix 2-byte tokens, 2nd byte >= B0H): fetch the 2nd byte |  | - |
| 1EBCH | `EVAL_EXPR` | Enter main expression evaluator loop ; primary BASIC expression evaluation entry point |  | 13 |
| 2BE8H | `PARSE_EXPR` | Expression parse entry: clear F7CFH context |  | 17 |
| 0F56H | `PROG_END_HDL` | BASIC program end |  | - |
| 1AA8H | `STMT_END` | END (token 8DH) |  | - |

## BASIC variables, numbers, errors and files

Variable table (RAM page 80H, reached through the overlay window), floating-point heap, control stack, error raising and file channels.

| Address | Name | What it is | In / Out | Callers |
|--------:|------|------------|----------|--------:|
| E740H | `OVL_VAR_FIND` | Live copy of `FONT_VAR_FIND` (BA76H): Find BASIC variable BC in the table at RAM_VAR_TBL (FF65H, RAM page 80H, descending, 7-byte records: DE = 0FF... |  | - |
| E75FH | `OVL_VAR_FIND_CREATE` | Live copy of `FONT_VAR_FIND_CREATE` (BA95H): Falls into FONT_VAR_FIND_CREATE_HL. |  | - |
| EC86H | `OVL_VAR_GET5` | Live copy of `FONT_VAR_GET5` (BFBCH): Load a variable record's 5 value bytes descending from HL on RAM page 80H: DE, HL, A (A from the lowest byte)... |  | - |
| EC64H | `OVL_VAR_PUT5` | Live copy of `FONT_VAR_PUT5` (BF9AH): Store a variable's 5 value bytes descending from HL on RAM page 80H: E, D, C, B, A at HL..HL-4 (AF preserved... |  | - |
| 2CF0H | `FP_PUSH_HL` | Push the float at HL (page A) onto the FP heap |  | 1 |
| 2D06H | `FP_POP_TO_DE` | Pop the top float into the 9-byte buffer ending at DE (page A): FP_HEAP_DROP, then copy 9 bytes backward (OVL_COPY_9_BACK_B). |  | 5 |
| 2D0CH | `FP_HEAP_DROP` | Remove the top float: HL = RAM_FP_HEAP (address of the top entry's last byte), then RAM_FP_HEAP += 9. |  | 2 |
| 2D19H | `FLOAT_COPY` | Copy 9 bytes from (HL) to (DE), reverse decrement direction |  | 11 |
| 2D23H | `CSTK_RESERVE` | Reserve -DE bytes on the BASIC control stack (FOR/WHILE frames): RAM_CTRL_STK_PTR += DE |  | 4 |
| 106EH | `BASIC_ERROR` | Raise a BASIC error. HL -> ERR table entry [code][3-char mnemonic]. |  | - |
| 1070H | `BASIC_ERROR_CODE` | BASIC_ERROR entry with the code already in A (HL -> mnemonic); used by the ERROR statement for codes >= 1DH (mnemonic "???"). |  | - |
| 0FFDH | `ERR_STX` | Raise BASIC error 01H "STX" (syntax) |  | - |
| 2D4EH | `ERR_MEM` | Raise BASIC error 0BH "MEM": Storage overflow: variables or arrays exceed available memory. |  | - |
| 4551H | `FILE_CLOSE_ALL` | FILE_CLOSE_N for files 15 down to 1. |  | 3 |

## Graphics

| Address | Name | What it is | In / Out | Callers |
|--------:|------|------------|----------|--------:|
| 8D8AH | `CIRCLE_STMT_HDL` | BASIC CIRCLE statement handler (secondary token 87H). | In: parsed coords. Out: circle drawn. | - |
| 9412H | `CHAR_STMT_HDL` | BASIC CHAR n[,I] statement handler (secondary token 84H): character set 0-4 and inverse video, graphics mode only. | In: parsed args. Out: character set and inverse video set. | - |
| 94CAH | `CUR_STMT_HDL` | BASIC CUR ON/OFF cursor control (secondary token 81H). | In: parsed arg. Out: cursor state. | - |

## Sound

| Address | Name | What it is | In / Out | Callers |
|--------:|------|------------|----------|--------:|
| 83CAH | `SOUND_STMT_HDL` | BASIC SOUND tone,duration statement handler. | In: evaluates tone + duration from the BASIC stream. Out: tone played on port 86H. | - |
| 83DEH | `SOUND_BITBANG_LOOP` | Speaker bit-bang loop on port 86H bit 0 (CPU-bound for the tone). | In: HL = half-period, DE = cycle count. Out: tone on speaker. | 1 |
| 83F6H | `DELAY_HL_CYCLES` | Pure CPU-cycle busy delay. | In: HL = loop count. Out: none (delay). | 2 |
| 8394H | `SYS_BEEP` | System beep: a short fixed tone on the speaker (port 86H bit 0). |  | 15 |

## Data tables

Tables and text in the ROM that are worth knowing about.

| Address | Name | What it is | In / Out | Callers |
|--------:|------|------------|----------|--------:|
| 2156H | `EPROM1_TOKEN_TBL` | BASIC keyword table (data, not code): entries are the first letter with bit 7 set, the token byte, then the remaining letters. |  | - |
| 264DH | `KWD_HANDLER_TBL_A6` | KWD_DISPATCH indexes these at base - 12H. |  | - |
| 2795H | `SEC_KWD_DISPATCH_TBL` | FEH-prefixed (secondary) statement handlers, tokens 80H-A0H |  | - |
| 2783H | `SEC_KWD_HANDLER_TBL_A6` | FEH-prefixed statement handlers for tokens A6H-AEH (SAVE, LOAD, EDIT, then unused slots) |  | - |
| 264BH | `CTRL_STK_LIMIT` | Data word 0FAC9H: lowest address of the BASIC control stack, compared by CSTK_RESERVE (overflow raises ERR_CSK). |  | - |
| 2502H | `BASIC_ERR_TBL` | Entry 00H "ARG" (argument error). |  | - |
| 24E2H | `MSG_BASIC_BANNER` | The BASIC start-up banner "Hunter Basic Interpreter", with a leading 01H and a closing quote as terminator; printed at 0E22H. |  | - |
| 24FCH | `MSG_READY` | "READY" '"'-terminated (0F7BH). |  | - |
| B243H | `OS_SYS_NAMES_TBL` | Startup-menu display list, 5 x 11-byte names with lowercase "sys" extension (BAS/COMS/CLCK/TERM/EDIT) terminated by FF. |  | - |
| B27BH | `OS_DRV_OVERLAY_TBL` | Registry of real loadable .sys overlays, 5 x 12-byte CP/M FCB headers (drive/type byte + 11-char 8.3 uppercase filename) |  | - |
| 0F00H | `CONT_ESC_DFLT` | Default CONT escape code "56580" (5 ASCII digits), the number the manual says must be typed to leave CONT mode. |  | - |
| 6C40H | `ASCII_TO_EBCDIC` | 128-byte ASCII-to-EBCDIC table, indexed by ASCII ('A' -> C1H, '0' -> F0H, space -> 40H); read by ASCII_TO_EBCDIC_CHR. |  | - |
| 6CC0H | `EBCDIC_TO_ASCII` | 256-byte EBCDIC-to-ASCII table, indexed by EBCDIC (C1H -> 'A', F0H -> '0'); codes with no ASCII equivalent give 20H. |  | - |
| BDF7H | `FONT_PI_VALUE` | Built-in PI record, 5-byte float value 31 41 59 00 81 (3.14159) ending at BDFBH, name bytes 49H 50H ("IP", stored reversed) above it. |  | - |

## Key RAM variables

Working storage that explains a lot of the code. FCB fields live in the E05CH work slot.

| Address | Name | What it is | In / Out | Callers |
|--------:|------|------------|----------|--------:|
| F7D5H | `RAM_CUR_LINE` | Current BASIC line number (saved as RAM_ERR_LINE on an error; DE for the line search). |  | - |
| F403H | `RAM_TOKEN_BUF` | Tokenized line buffer |  | - |
| FF65H | `RAM_VAR_TBL` | Base of the BASIC variable table on RAM page 80H (descending 7-byte records: name 2, value 5). |  | - |
| F841H | `RAM_VAR_LIMIT` | Lower bound of the variable table on page 80H = text end + 1 (EXPR_STK_RESET); FONT_VAR_CREATE raises ERR_MEM if a new record would cross it. |  | - |
| FFC6H | `RAM_FP_HEAP` | BASIC floating-point heap pointer : descending from 0FCE5H, 9 bytes per float, points at the top entry's last byte. |  | - |
| FFC4H | `RAM_CTRL_STK_PTR` | BASIC control-stack pointer (FOR/WHILE/GOSUB frames), descending from 0FB2CH (reset at 114DH) to the 0FAC9H limit; reserved by CSTK_RESERVE. |  | - |
| FA7FH | `RAM_ERR_CODE` | Last BASIC error code (set by BASIC_ERROR; read by ERR_FN_HDL, ON ERROR). |  | - |
| FA8EH | `RAM_ERR_LINE` | Line number of the last error (BASIC_ERROR); read by ERL_FN_HDL, RESUME. |  | - |
| FA80H | `RAM_ON_ERR_LINE` | ON ERROR GOTO target line (0 = no trap); set at 8993H, cleared by ON_ERROR_CLEAR / RESUME. |  | - |
| FCF9H | `RAM_CHAR_ROUTE` | PUTCHAR routing: 0 = screen, 1-15 = PRINT# file number (FILE_CHAR_OUT), bit 7 = SERIAL_TX_CHAR path (LLIST sets 80H) |  | - |
| FDE8H | `RAM_MAXFILES` | MAXFILES value: file numbers above it raise ERR_FNO (4306H). |  | - |
| FFB4H | `RAM_PROG_RUNNING` | BASIC program running flag (non-zero = program executing) |  | - |
| F7B9H | `RAM_POWER_VEC` | Switch-off request handler, jumped through by POWER_VEC_JUMP when the power key is pressed (POWER_KEY_ACTION) or the auto switch-off time-out expir... |  | - |
| FE3BH | `RAM_POWER_KEY_FLAG` | Power key pending: set to 88H (the power key code) by the key handler (4E7CH), acted on by POWER_KEY_ACTION and polled in BASIC_STMT_LOOP; cleared... |  | - |
| F7B8H | `RAM_POWER_CONT` | 0FFH after POWER CONT, 0 otherwise (NYMPHO in the manual's memory map: non-zero disables the power-off key). |  | - |
| F7BBH | `RAM_AUTO_OFF_INHIBIT` | FOREVER in the manual's memory map: non-zero prevents the automatic switch-off after the time-out (AUTO_OFF_TICK tests it and reloads the count ins... |  | - |
| F78AH | `RAM_AUTO_OFF_TIME` | POWER n setting, the count AUTO_OFF_RESTART reloads: n + 1 for n = 10-254 five-second periods (ERR_ARG for 1-9), 0 for POWER 0 (no timed switch-off... |  | - |
| F7E6H | `RAM_WAND_INPUT` | Non-zero makes DISP_REFRESH_OR_WAND load a |  | - |
| F7C6H | `RAM_PAGE_REG` | Current paging register shadow (written to port E0H by PAGE_RESTORE) |  | - |
| F992H | `RAM_PAGE_SAVE` | Saved page register for the PAGE_RESTORE convention: the "return to this page" value. |  | - |
| F809H | `RAM_PAGE_CTX_HL` | Paged context HL save (address stored at page-select time) |  | - |
| F80BH | `RAM_PAGED_CTX` | Paged context pointer/counter (decremented before PRAM_PAGE_CTRL) |  | - |
| FA3BH | `RAM_DISP_ROW` | Current display row counter |  | - |
| FA39H | `RAM_DISP_COL` | Current display column counter |  | - |
| E05CH | `PRAM_FCB` | Working file control block (E05CH-E07FH, 36 bytes, CP/M layout) in common RAM: PRAM_CTX_SETUP copies the caller's FCB here, the file services work... |  | - |
| E068H | `PRAM_FCB_EX` | Extent number. Set from the random record by PRAM_FCB_RAND_TO_SEQ; swapped by PRAM_EXTENT_SWITCH. |  | - |
| E06CH | `PRAM_FCB_ALLOC` | Work-FCB bytes 16-31: allocation map, 8 x 16-bit block indices (2 KB blocks). |  | - |
| E07CH | `PRAM_FCB_CR` | Work-FCB byte 32: current record within the extent (0-7FH); bits 6-4 select the allocation-map word, bits 3-0 the 128-byte record in the block. |  | - |

## BASIC keyword to handler map

Read directly from the ROM. The keyword table `EPROM1_TOKEN_TBL` has two sections: plain keywords, tokenised as one byte, and from `EPROM1_TOKEN_TBL_FE` the keywords tokenised as an FEH prefix byte plus the token (so `LINE` is FE 80H while `LET` is 80H). Statements dispatch through `KWD_HANDLER_TBL` (tokens 80H-9FH) and `KWD_HANDLER_TBL_A6` (A6H-AEH), or `SEC_KWD_DISPATCH_TBL` and `SEC_KWD_HANDLER_TBL_A6` when prefixed. Functions dispatch through `FN_DISPATCH_TBL`, or `FE_FN_DISPATCH_TBL` when prefixed. Keywords sharing a token are aliases (`PRINT, ?`).

### Statements

| Token | Keyword | Handler | Name |
|------:|---------|--------:|------|
| 80H | `LET` | 1813H | `EXPR_DISPATCH` |
| 81H | `NEXT` | 18E3H | `STMT_NEXT` |
| 82H | `IF` | 1960H | `STMT_IF` |
| 83H | `GOTO` | 1989H | `STMT_GOTO` |
| 84H | `GOSUB` | 19B1H | `STMT_GOSUB` |
| 85H | `RETURN` | 19E6H | `STMT_RETURN` |
| 86H | `READ` | 1AB1H | `STMT_READ` |
| 87H | `DATA` | 2838H | `STMT_DATA` |
| 88H | `FOR` | 187DH | `STMT_FOR` |
| 89H | `LPRINT` | 2774H | not yet named |
| 8AH | `INPUT` | 1C58H | `STMT_INPUT` |
| 8BH | `DIM` | 1A22H | `STMT_DIM` |
| 8CH | `RESUME` | 89D8H | `STMT_RESUME` |
| 8DH | `END` | 1AA8H | `STMT_END` |
| 8EH | `RESTORE` | 24C4H | `STMT_RESTORE` |
| 8FH | `REM` | 283BH | `SCAN_TO_CR` |
| 90H | `CLEAR` | 113EH | `EXPR_STK_RESET` |
| 91H | `PUSH` | 1E1CH | `STMT_PUSH` |
| 92H | `POKE` | 1E49H | `STMT_POKE` |
| 93H | `LOCATE` | 9462H | not yet named |
| 94H | `ERROR` | 89AEH | `STMT_ERROR` |
| 95H | `PRINT, ?` | 277BH | `STMT_PRINT` |
| 96H | `INCHR` | 1C78H | `INCHR_WORKER` |
| 97H | `OPCHR` | 36BFH | `PRINT_CHR_LOOP` |
| 98H | `LINPUT` | 1C51H | `LINPUT_STMT_HDL` |
| 99H | `LINCHR` | 1C65H | `STMT_LINCHR` |
| 9AH | `LOPCHR` | 36B1H | not yet named |
| 9BH | `HELP` | 1252H | not yet named |
| 9CH | `POWER` | 8A77H | `STMT_POWER` |
| 9DH | `WINCHR` | 3943H | `STMT_WINCHR` |
| 9EH | `BEEP` | 8394H | `SYS_BEEP` |
| 9FH | `ON` | 127EH | not yet named |
| A6H | `RUN` | 137BH | `STMT_RUN` |
| A7H | `LLIST` | 126CH | `STMT_LLIST` |
| A8H | `CONT` | 1167H | `STMT_CONT` |
| A9H | `NEW` | 0F33H | `STMT_NEW` |
| AAH | `SYSTEM` | 35DDH | `STMT_SYSTEM` |
| ABH | `LIST` | 11CCH | `STMT_LIST` |
| ACH | `LLOAD` | A525H | `STMT_LLOAD` |
| AEH | `CRT` | 115CH | `CRT_CONSOLE_SET` |
| FE 80H | `LINE` | 8EADH | not yet named |
| FE 81H | `CUR` | 94CAH | `CUR_STMT_HDL` |
| FE 82H | `KILL` | 455CH | not yet named |
| FE 83H | `CLS` | 8C95H | `SCREEN_CLEAR` |
| FE 84H | `CHAR` | 9412H | `CHAR_STMT_HDL` |
| FE 85H | `SCREEN` | 86D9H | `SCREEN_STMT_HDL` |
| FE 86H | `PSET` | 8D11H | not yet named |
| FE 87H | `CIRCLE` | 8D8AH | `CIRCLE_STMT_HDL` |
| FE 88H | `PRESET` | 8D41H | not yet named |
| FE 89H | `SOUND` | 83CAH | `SOUND_STMT_HDL` |
| FE 8AH | `SWAP` | 8709H | `SWAP_STMT_HDL` |
| FE 8BH | `COM` | 8182H | `STMT_COM` |
| FE 8CH | `STOP` | 1A9CH | `STOP_STMT_HDL` |
| FE 8DH | `WEND` | 813AH | `WEND_STMT_HDL` |
| FE 8EH | `WHILE` | 802EH | `WHILE_STMT_HDL` |
| FE 8FH | `'` | 283BH | `SCAN_TO_CR` |
| FE 90H | `ELSE` | 7FF6H | `ELSE_STMT_HDL` |
| FE 91H | `KEY` | 7DE1H | `KEY_STMT_HDL` |
| FE 92H | `DELETE` | EADEH | not yet named |
| FE 93H | `TRON` | 1B40H | not yet named |
| FE 94H | `TROFF` | 1B4EH | not yet named |
| FE 95H | `OPEN` | 42B8H | `STMT_OPEN` |
| FE 96H | `LTRON` | 1B4AH | not yet named |
| FE 97H | `FILES` | A670H | not yet named |
| FE 98H | `DEFSEG` | 4272H | not yet named |
| FE 99H | `OUT` | 1E66H | not yet named |
| FE 9AH | `CLOSE` | 44F4H | not yet named |
| FE 9BH | `WRITE` | 44A2H | not yet named |
| FE 9CH | `WINPUT` | 3951H | `STMT_WINPUT` |
| FE 9DH | `MAXFILES` | 4292H | `STMT_MAXFILES` |
| FE 9EH | `INKEY` | 397BH | not yet named |
| FE 9FH | `NAME` | 457BH | not yet named |
| FE A0H | `WAND` | 2831H | not yet named |
| FE A6H | `SAVE` | A549H | not yet named |
| FE A7H | `LOAD` | A615H | not yet named |
| FE A8H | `EDIT` | 1186H | not yet named |

### Functions

| Token | Keyword | Handler | Name |
|------:|---------|--------:|------|
| B0H | `EOF` | 45F4H | `EOF_FN_HDL` |
| B1H | `POS` | 2B9DH | `POS_FN_HDL` |
| B4H | `SQR` | 29D6H | `SQR_FN_HDL` |
| B6H | `INT` | 27ECH | `INT_FN_HDL` |
| B7H | `ASC` | 38E3H | `ASC_FN_HDL` |
| B8H | `LOC` | 4618H | `LOC_FN_HDL` |
| BCH | `ARG` | 2AEBH | not yet named |
| BDH | `CALL` | 2AF9H | not yet named |
| BEH | `RND` | 2A28H | `RND_FN_HDL` |
| C0H | `SRCH` | 4234H | `SRCH_FN_HDL` |
| C1H | `VARPTR` | 284CH | `VARPTR_FN_HDL` |
| C2H | `SGN` | 2954H | `SGN_FN_HDL` |
| C3H | `SIN` | 296EH | `SIN_FN_HDL` |
| C4H | `ATN` | 3F94H | `ATN_FN_HDL` |
| C7H | `TAN` | 29BAH | `TAN_FN_HDL` |
| C8H | `DAY$` | 85E7H | not yet named |
| C9H | `TIME$` | 85C6H | not yet named |
| CAH | `DATE$` | 8595H | not yet named |
| CBH | `SPACE$(` | 8670H | not yet named |
| CCH | `STRING$(` | 869CH | `EVAL_ARG_COMMA` |
| CDH | `INKEY$` | 8638H | not yet named |
| CEH | `LEFT$(` | 16A2H | `LEFT_FN_HDL` |
| CFH | `RIGHT$(` | 16B5H | `RIGHT_FN_HDL` |
| D0H | `MID$(` | 16BEH | `MID_FN_HDL` |
| D1H | `LEN` | 383CH | `LEN_FN_HDL` |
| D2H | `STR$(` | 3870H | `STR_FN_HDL` |
| D3H | `VAL` | 388FH | `VAL_FN_HDL` |
| D4H | `CHR$(` | 38F6H | `CHR_FN_HDL` |
| DDH | `EXP` | 3C25H | `EXP_FN_HDL` |
| DEH | `LN` | 3DC9H | `LN_FN_HDL` |
| DFH | `LOG` | 3DC1H | `LOG_FN_HDL` |
| FE B0H | `INSTR` | 88D6H | not yet named |
| FE B1H | `ERR` | 89C8H | `ERR_FN_HDL` |
| FE B2H | `ERL` | 89D0H | `ERL_FN_HDL` |
| FE B6H | `FIX` | 2BC7H | `FLOAT_NORMALISE` |
| FE C8H | `COS` | 29AFH | `COS_FN_HDL` |
| FE C9H | `POP` | 2B60H | not yet named |
| FE CAH | `PEEK` | 2B91H | not yet named |
| FE CBH | `INP` | 2BBFH | not yet named |
| FE CCH | `ABS` | 294FH | not yet named |
| FE CDH | `FRE` | 36A8H | not yet named |

Keywords whose dispatch slot holds `ERR_STX` (using them in that position gives `STX Error`). Most are parsed directly by the statement or expression code that uses them (for example `USING` by PRINT, `JSR$` by the expression evaluator); the rest are reserved words with no implementation in this ROM: `@`, `APPEND`, `BREAK`, `COMMS`, `JSR$(`, `OFF`, `OUTPUT`, `USING`.

## DEMOS commands

From `CMD_DISPATCH_TBL`: the command name as typed at the DEMOS prompt and its handler.

| Command | Handler | Name |
|---------|--------:|------|
| `DIR` | ADBBH | `CMD_DIR` |
| `KEYS` | B087H | `CMD_KEYS_HDL` |
| `ERA` | AB23H | `CMD_ERA_HDL` |
| `INP` | ACC3H | `CMD_INP_HDL` |
| `SAVE` | AC43H | `CMD_SAVE_HDL` |
| `REN` | AC1FH | `CMD_REN_HDL` |
| `TYPE` | ABB7H | `CMD_TYPE_HDL` |
| `/DO` | A4DFH | `CMD_DO_HDL` |
| `EXECUTE` | AE9EH | `CMD_EXECUTE_HDL` |
| `STAT` | AEE2H | `CMD_STAT_HDL` |
| `LOAD` | ADD5H | `CMD_LOAD_HDL` |
| `SEND` | B011H | `CMD_SEND_HDL` |
| `BAS` | AB18H | `CMD_BAS_HDL` |
| `CLCK` | 704FH | `CMD_CLCK_HDL` |
| `MON` | A9ECH | `CMD_MON_HDL` |
| `TERM` | 704AH | `CMD_TERM_HDL` |
| `COMS` | 7057H | `CMD_COMS_HDL` |
| `FORMAT` | B097H | `CMD_FORMAT_HDL` |
| `CRT` | A8D6H | `CMD_CRT_HDL` |
| `CONT` | ADDFH | `CMD_CONT_HDL` |
| `EDIT` | A907H | `CMD_EDIT_HDL` |
