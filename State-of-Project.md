# State of Project

Currently exists as separate programs to extract files from an existing disk image and to create a new disk image with given files.

Works well.  Can extract files from disk images and create disk images.  Created disk images can be written to and files read back in BeebEm.

Can edit BASIC source files (detokenised using `*SPOOL filename`
`LIST`
`*SPOOL`) in an editor on the host side.  The harmless but ugly >LIST and >*SPOOL lines can be removed.  It is possible to strip out line numbers with `sed 's/^[0-9 ]//'` and put an AUTO command at the beginning of the file, to force renumbering.  Read the file back using `*EXEC filename` -- lines read from the file will be treated as though typed on the keyboard and so merged in with any program already in memory.  You may need to use `NEW` first.

Can detokenise BASIC programs saved with `SAVE` for host-side editing.