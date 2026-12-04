# MEK6802D5

Hardware, software and documentation for the Motorola MEK6802D5 and XK-300 development board.

<a href="./images/XK-300-mek6802d5.png">
  <img src="./images/XK-300-mek6802d5.png" alt="Color image of the MEK6802D5 board" width="640" height="480">
</a>

# Description

# 1980 - Motorola MEK6802D5

The MEK6802D5 is a single-board microcomputer evaluation and training kit introduced by Motorola around 1980 for learning and prototyping with the 8-bit MC6802 microprocessor. Built as a successor to the earlier MEK6800/D2 boards, it features a hexadecimal keypad, a six-digit hex LED display, and the D5BUG ROM monitor for entering, inspecting, and debugging machine code.

## Key Hardware & Firmware

- CPU: Motorola MC6802 (8-bit MPU with an internal clock oscillator and 128 bytes of on-chip RAM).
- Memory: 256 bytes total base RAM (128 bytes internal to the MC6802 plus 128 bytes in an MCM6810 static RAM), with provision for expanding by an additional 1 KB (2114).
 Firmware: D5BUG monitor stored in factory mask ROM (such as an MC68A316E or +5v only 2716/2732).
- I/O & Peripherals: Hexadecimal keypad, 6-digit seven-segment hex display, MC6821 Peripheral Interface Adapter (PIA) handling keypad/display/cassette/single-step trace logic, optional serial/ACIA support, and expansion/wire-wrap prototyping area.

# Elenco Electronics XK-300

This is a trainer that contains a MEK6802D5 Board.

# MEK6802D5 Board

<a href="./images/mek6802d5-board.png">
  <img src="./images/mek6802d5-board.png" alt="Image of the IC placement on the board" width="640" height="480">
</a>

## IC information

| ID    | Part    | Addr  | Description                     |
|-------|---------|-------|---------------------------------|
| U5    | MC6802  | $0000 | CPU, 128 Bytes of RAM           |
| U12   | D5BUG   | $F000 | 2716 equivalent, mirrored $F800 |
| U23   | MC6821  | $E484 | System PIA (Display/Keypad)     |
| U9    | MC6821  | $E480 | User PIA                        |
| U11   | MC6810  | $E400 | 128 Bytes of RAM                |
| U7/U8 | MC2114  | $E000 |                                 |
| U13   | 2716    | $E800 | User ROM (Can be moved around)  |
| U14   | PIA Out |       | User PIA breakout header        |
| U33   | ACIA    | $E700 | UART                            |

## Memory Map

| Addr        | Description                           |
|-------------|---------------------------------------|
| $0000-$007F | User RAM (128 B Internal to the 6802) |
| $0080-$DFFF | Unused      <-                        |
| $E000-$E3FF | Optional User RAM (1 KB - 2114 RAM)   |
| $E400-$E47F | System RAM (128 B - 6810)             |
| $E480-$E483 | User PIA (6821)                       |
| $E484-$E487 | System PIA                            |
| $E488-$E6FF | Reserved    <-                        |
| $E700-$E701 | System ACIA (not supported by D5BUG)  |
| $E702-$E800 | Reserved    <-                        |
| $E800-$EFFF | User ROM  (1 KB or2 KB)               |
| $F000-$F7FF | D5BUG ROM (2 KB)                      |
| $F800-$FFFF | D5BUG ROM (or optional ROM)           |


## Exorbus

<a href="./images/Exorbus.png">
  <img src="./images/Exorbus.png" alt="Break down of the Exorbus pins" width="640" height="480">
</a>

# D5BUG - Monitor ROM

D5BUG is the monitor ROM that came with the MEK6802D5. It usese a keypad to issue commands.

## Keys

| Key | Description                |
|-----|----------------------------|
| RS  | Reset                      |
| FS  | Offset calculation (Set)   |
| FC  | Offset calculation (Clear) |
| P/L | Tape Punch/Load            |
| T/B | Single step Trace/Break    |
| M   | Memory Display/Change      |
| EX  | Escape                     |
| RD  | Register Begin (?)         |
| GO  | Execute user program       |

## Commands

# Files

| File               | Description                          |
|--------------------|--------------------------------------|
| mek6802.asm        | asl compatible D5BUG source          |
| mek6802.def        | asl compatible D5BUG defintion file  |
| mek6802.lst        | asl generated D5BUG listing          |
| mek6802d5-F000.asm | Motorola as0 compatible D5BUG source |
| mek6802d5-F000.bin | Original D5BUG binary                |
| mek6802d5-F000.lst | as0 generated D5BUG listing          |
| mek6802d5-F000.s19 | as0 generated D5BUG S19 file         |
| mek6802d5.pdf      | D5BUG User manual                    |
| mek6802.list       | Modified D5BUG listing               |
| nikbug.asm         | Neil's modified MIKBUG for the D5    |
| asl.inc            |                                      |
| nikbug.def         |                                      |

# Assembling

## mek6802d5-F000.asm (Motorola as0 assembler)

To assemble the D5BUG binary using as0 make sure you have the mek6802d5-F000.asm file. Then use the following command:

```
as0 ../mek6802d5-F000.asm -l cre |& tee mek6802d5-F000.lst
```

[Motorola as assemblers](https://github.com/linuxha/motorola-6800-assembler)

## mek6802.asm (asl assembler)

To assemble the D5BUG binary using asl make sure you have the mek6802.asm and mek6802.def files. Then use the following commands:

```
asl -L mek6802.lst mek6802.asm
p2bin -v mek6802.p
```

[Alfred Arnold's as (asl) macro-assembler](https://github.com/linuxha/asl)

# NIKBUG - Monitor ROM (WIP - Work in Progress)

Neil's MIKBUG :-), a modified MIKBUG ROM for the MEK6802D5 and the ACIA. D5BUG doesn't support the ACIA directly and one of my 2 MEK6802D5 has an ACIA but doesn't have a keypad. So I've taken MIKBUG and modified it (a work in progress). This source code needs the asl macro assembler.

# Links

- [BitBoffer - Cassette Tape Emulator](https://github.com/linuxha/cassette-tape-emulator)
- [Motorola as assemblers](https://github.com/linuxha/motorola-6800-assembler)
- [Alfred Arnold's as (asl) macro-assembler](https://github.com/linuxha/asl)
- [f9dasm](https://github.com/linuxha/f9dasm)
- [Motorola MIKBUG (6800)](https://github.com/linuxha/mikbug)
- [Exorsim 68xx software emulator](https://github.com/linuxha/exorsim)
- [MODBUG](https://github.com/linuxha/modbug)
- [Microware's RT68/MX](https://github.com/linuxha/RT68mx)
- [Motorola LILBUG (6801)](https://github.com/linuxha/lilbug)
- [MC6800 code](https://github.com/linuxha/6800)
- [Motorola MIKBUG v9 (6800)](https://github.com/linuxha/MIKBUG)
- [Motorola MIKBUG 2.0 (6800)](https://github.com/linuxha/MIKBUG2) (with cassette interface)
- [Motorola MEK6800D2](https://github.com/linuxha/mek6800d2)
