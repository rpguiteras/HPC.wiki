

~~~~
/bin/tcsh^M: bad interpreter: No such file or directory
~~~~

Change EOL to Unix (LF)

~~~~
stata-mp: error while loading shared libraries: libtinfo.so.5: cannot open shared object file: No such file or directory
~~~~

The issue below has been fixed, leaving it here as an example of selecting nodes with or without certain characteristics

RHEL9 nodes are having an issue with Stata. In your .csh, request a non-RHEL9 node:

`#BSUB -R "select[!rhel9]"       ## not RHEL`

Unfortunately this limits the number of available nodes.