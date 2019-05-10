# DFS Catalogue Format
The first two sectors  (=512 bytes)  of a disk are reserved for the Catalogue.  This contains one "disk" entry and up to 31 "file" entries.  Each entry occupies eight bytes in the first sector and eight bytes in the second sector.

* The disc title (12 characters) is stored in bytes 0-7 and 256-259.
* The number of write cycles is stored in byte 260, but as a binary-coded decimal number.
* The number of files on the disc is stored in the upper five bits of byte 261.
* Bits 4 and 5 of byte 262 store the boot mode  (q.v.)
* Bits 1 and 0 of byte 262 are the high-order bits of the number of sectors available for files and the catalogue.
* Byte 263 is the low-order bits of the number of sectors.

## Write Cycle Count
Files are not dated in any way  (this means the BBC Micro is, by happy accident, Y2038-compliant!)  but changes to the disk contents are tracked by means of a "write cycle count".  This is a BCD number.  Any program wanting to know if a file has been changed since it was last read from, can read the disk's write cycle count and compare it to the last known value.  If the same, its own copy in memory will still be valid; if different, it needs to reload it.

## Number of Files
The number of files on the disk / entries in the catalogue.

## Boot Mode
The boot mode may be 00 = not bootable, 01 = LOAD, 10 = RUN or 11 = EXEC.

## Number of Sectors
The number of sectors is stored because some disk drives used with the BBC Micro supported 40 tracks; others supported 80 tracks, and therefore twice as much information before a disk was full.  This prevents you trying to step the head past the end of its travel and instead just end up overwriting the last track written.  If part of a disk is damaged, it's possible to format just as far as the damage and mark only the successfully-formatted sectors as usable.

## File Entries
Each file on the disk has an entry in the catalogue, which occupies 8 bytes in sector 0 and 8 bytes in sector 1.

The eight bytes in sector 0 are the filename and directory character.  The high bit of the directory character is set to 1 if the file is locked.

The eight bytes in sector 1 are the file attributes as follows:
* The load address is in bytes 0, 1 and bits 2 and 3 of byte 6.
* The execute address is in bytes 2, 3 and bits 6 and 7 of byte 6.
* The length is in bytes 4, 5 and bits 4 and 5 of byte 6.
* The starting sector number is in byte 7 and bits 0 and 1 of byte 6.
Load and execution addresses can be in the range &00000 to &3FFFF, though the BBC's I/O processor and the 8-bit second processors only support a 16-bit address range.  The high order bits are used to indicate whether the file belongs to the I/O processor or the second processor, and will be extended to &FFFF or&0000 as appropriate.


(*) In practice, since a sector once read from disk has to be copied in memory which takes at least as long as reading it, but the disk carries on turning while the processor is doing its stuff, the sectors might actually be ordered 0, 7, 4, 1, 8, 5, 2, 9, 6, 3 around the disk; so the next sector to be read is just coming up to the head once the last sector has been dealt with.  Sectors are given their logical order number when the disk is formatted; that is then set in stone, and as far as DFS is concerned all references to sector numbers are logical, as opposed to physical, sectors.