# C128 D71 burst writer

This is a Commodore 128/1571 BASIC 7.0 plus machine-language outline for
writing a raw `.D71` image from a sequential file on drive 8 to a real 1571 disk
in drive 9. BASIC owns the user interface, D71 geometry, interleave schedule,
and state machine. The machine-language helper owns only disk I/O operations.

## I/O model

- Source image: logical file 1, device 8, secondary address 2, sequential read.
  The logical file number stays `1`; secondary address `2` is used because disk
  secondary addresses `0` and `1` are special LOAD/SAVE channels rather than
  normal sequential data channels.
- Target buffer channel: logical file 2, device 9, secondary address 2, file
  name `#`.
- Target command channel: logical file 16, device 9, secondary address 15.
- Write path: 1571 burst command 2 (`U0`, command byte `$02`) plus burst data
  handshaking. Sector data is not written to the target through normal
  `PRINT#`/`CHRIN` byte transfers.
- BASIC calls fixed ML entry points:
  - `SYS $1300`: open channels.
  - `SYS $1303`: read one track into the host track buffer.
  - `SYS $1306`: burst-write one sector from the track buffer.
  - `SYS $1309`: close channels.

The target disk should already be formatted as a 1571/D71-compatible disk. This
program writes raw sectors and does not create a filesystem or validate that
the target disk is blank.

## D71 geometry

A D71 image stores 70 logical tracks, 256 bytes per sector, in track/sector
order:

| Tracks | Sectors per track |
| ------ | ----------------- |
| 1-17   | 21                |
| 18-24  | 19                |
| 25-30  | 18                |
| 31-35  | 17                |
| 36-52  | 21                |
| 53-59  | 19                |
| 60-65  | 18                |
| 66-70  | 17                |

The largest track is 21 sectors, so the host-side track buffer is 5376 bytes.

## Memory placement

The track buffer is in bank 0 at `$2B00-$3FFF`. This was chosen instead of bank
1 because the burst write loop must read sector bytes and touch the fast-serial
I/O registers in a tight loop. In BASIC's normal BANK 15 configuration, bank 0
RAM below `$4000`, KERNAL, and I/O are visible together. Bank 1 would require
extra banking or indirect access during the timing-sensitive burst transfer.

The BASIC program sets the bank-0 BASIC program limit to `$2B00` on startup and
checks that the controller itself fits below that address. Do not allocate C128
graphics memory while using this buffer; graphics modes also use low bank-0 RAM.

## Transfer strategy

For each track:

1. Read the whole track from the source D71 file into a page-aligned host RAM
   buffer in normal D71 sector order.
2. Choose an interleave table for the track's sector count.
3. For each sector in that order, point the burst write routine at the
   corresponding 256-byte page in the track buffer.
4. Send a one-sector burst write command for the target track and sector.
5. Check the burst status byte before continuing.

The supplied tables use a sector gap of 6, matching the usual 1571 DOS
interleave guidance for data files:

```text
17: 0,6,12,1,7,13,2,8,14,3,9,15,4,10,16,5,11
18: 0,6,12,1,7,13,2,8,14,3,9,15,4,10,16,5,11,17
19: 0,6,12,18,5,11,17,4,10,16,3,9,15,2,8,14,1,7,13
21: 0,6,12,18,3,9,15,1,7,13,19,4,10,16,2,8,14,20,5,11,17
```

Using one-sector burst writes keeps the mapping explicit: the D71 source file
is read in logical order, while target writes happen in rotational order.

## Entering and running

No cross-assembler is required. Enter `MONITOR` on the C128 and type the clear
text monitor commands from `d71_io_monitor.txt`. The listing starts at `$1300`
and contains only monitor `A` commands with fixed numeric addresses.

After the ML helper is resident, exit the monitor and enter or load
`d71_writer_basic7.bas`. The BASIC program prompts for the D71 image filename,
fills the ML API bytes at `$1312-$1333`, opens the channels, reads each track,
and calls the one-sector burst writer in interleave order.

If state 2 appears to hang, the source drive is not delivering bytes to the ML
`CHRIN` loop. Check the filename without a forced file type suffix first. A raw
D71 file on SD2IEC or another mass-storage device may not be a SEQ file, so
`IMAGE.D71` is safer than `IMAGE.D71,S,R` unless the directory explicitly shows
the file as SEQ.
