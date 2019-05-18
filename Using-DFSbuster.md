# Using DFSbuster
## Editing BASIC source on the Host system
It is possible to edit your BBC BASIC programs on the Host system.  To do this, you need to convert your BASIC program from its usual tokenised representation to an ASCII form as follows:

 `*SPOOL <filename>` to begin spooling to a file

 `L.` to list the program

 `*SP.` with no filename to stop spooling

This will create an ASCII text file on the Target system; which can be printed to the screen with `*TYPE <filename>` or read as though typed at the keyboard with `*EXEC <filename>`.  More importantly for us, the contents of this file can be extracted from the disk image on the Host system, being sure to remove the BBC Micro's line endings, and edited using native Host-side tools.

Note that the file will contain `>L.` and `>*SP.` which appeared on the screen when the commands were typed to list the program and stop the spooling.  Normally, when the file is read using `*EXEC <filename>`, these will cause harmless `Mistake` errors; but you must delete these lines if you are going to work without line numbers, for reasons which will be explained below.
## Working Without Line Numbers
If you are using assembly language, or you don't need GOTO and GOSUB in BASIC, you can easily strip out the line numbers from a file before you edit it with the following command:

`sed 's/^[ \t0-9]*//' <filename>` on the Host system
## Restoring the Line Numbers
To restore line numbers, you need to place an `AUTO` command in your file, just before your code.  (There is no way to give the AUTO command and the `*EXEC` command together; `AUTO:*EXEC <filename>` does not work because the first part of the command, `AUTO`, will never finish cleanly but must be interrupted by pressing Escape, and a star command swallows the whole of the rest of the line.)  Note that blank lines in the source will result in gaps in the line numbering.  When the file finishes reading, the AUTO command will still be in effect; you will have to press `Escape` to get back to the BASIC prompt.
## Reading the files back on the Target system
Once you have edited your BASIC / assembler source code to your satisfaction using tools on the Host system, you can now create a disk image with the edited file(s) and mount it on the Target system.  Read your edited files back with

`NEW` to wipe out any existing program

`*EXEC filename`

The program will be read in from the disk image.  If you used an `AUTO` command, you now need to press `Escape` to exit from the `AUTO` line numbering which will still be in effect.