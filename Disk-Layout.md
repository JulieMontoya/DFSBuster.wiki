# Disk Layout
Disks are divided into 40 or 80 tracks, each of which is subdivided into 10 sectors.  Each sector holds 256 bytes.  Sectors are numbered consecutively from 0 to 9 around each track*, and tracks are numbered from 0 to 39  (or 79).  As there are 10 sectors per track, we can give each sector a unique number by thinking of the track number as the hundreds and tens, and the sector number as the units.

One of the fields in the catalogue entry for a file is its starting sector number.



(*) In practice, since a sector once read from disk has to be copied in memory -- which takes at least as long as reading it -- but the disk carries on turning while the processor is doing its stuff, the sectors might actually be ordered 0, 7, 4, 1, 8, 5, 2, 9, 6, 3 around the disk; so the next sector to be read is just coming up to the head once the last sector has been dealt with. Sectors are given their logical order number when the disk is formatted; that is then set in stone, and as far as DFS is concerned all references to sector numbers are _logical_, as opposed to physical, sectors.