# Using DFSbuster
## Editing BASIC source on the Host system
It is possible to edit your BBC BASIC programs on the Host system.  To do this, you need to convert your BASIC program from its usual tokenised representation to an ASCII form as follows:

 `*SPOOL <filename>` to begin spooling to a file

 `L.` to list the program

 `*SP.` with no filename to stop spooling

This will create an ASCII text file on the Target system; which can be printed to the screen with `*TYPE <filename>` or read as though typed at the keyboard with `*EXEC <filename>`.  More importantly for us, the contents of this file can be extracted from the disk image on the Host system, being sure to remove the BBC Micro's line endings, and edited using native Host-side tools.

Note that the file will contain `>L.` and `>*SP.` which appeared on the screen when the commands were typed to list the program and stop the spooling.  Normally, when the file is read using `*EXEC <filename>`, these will cause harmless `Mistake` errors; but you must delete these lines if you are going to work without line numbers, for reasons which will be explained below.

Once you have your BBC BASIC or Assembler source code on the Host system, you can use tools available on that system to edit it -- or even to generate entire programs for the Target system, as the output from a program running on the Host system!  For instance, a bunch of DATA statements could be constructed representing pixels in a picture.  Conversely, DATA lines from a BASIC prototype of a program can be turned into EQUB / EQUW / EQUD / EQUS statements to use in its next, assembly language iteration.

What you do will be highly-application dependent, but you will have much greater freedom to use whatever Host-side text processing and scripting tools you have at your disposal.

## Working Without Line Numbers
If you are using assembly language, or you don't need GOTO and GOSUB in BASIC, you can easily strip out the line numbers from a file before you edit it with the following command:

`sed 's/^[ \t0-9]*//' < filename1 > filename2` on the Host system
## Restoring the Line Numbers
To restore line numbers, you can run something like

`awk 'BEGIN{Z=100};{printf "%5d%s\n",Z,$0;Z+=10}' < filename1 > filename2`

on the Host system.  This will number lines starting from 100, and going up in steps of 10.

Or, you can place an `AUTO` command in your file, just before your code.  (There is no way to give the AUTO command and the `*EXEC` command together; `AUTO:*EXEC <filename>` does not work because the first part of the command, `AUTO`, will never finish cleanly but must be interrupted by pressing Escape, and a star command swallows the whole of the rest of the line.)  Note that blank lines in the source will result in gaps in the line numbering.
## Reading the files back on the Target system
Once you have edited your BASIC / assembler source code to your satisfaction using tools on the Host system, you can now create a disk image with the edited file(s) and mount it on the Target system.  Read your edited files back with

`NEW` to wipe out any existing program

`*EXEC filename`

The program will be read in from the disk image.  If you used an `AUTO` command, you now need to press `Escape` to exit from the `AUTO` line numbering which will still be in effect.