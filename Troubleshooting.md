# Slurm-era issues

~~~~
/bin/bash^M: bad interpreter: No such file or directory
~~~~

Change EOL to Unix (LF)

~~~~
stata-mp: error while loading shared libraries: libtinfo.so.5: cannot open shared object file: No such file or directory
~~~~

# Archived LSF-era issues

The following applied under the old LSF scheduler (see [LSF to Slurm transition](LSF-to-Slurm-Transition)). Kept here for reference since some of this history is instructive, but these specific issues may no longer apply.

~~~~
/bin/tcsh^M: bad interpreter: No such file or directory
~~~~

Change EOL to Unix (LF)

The issue below has been fixed, leaving it here as an example of selecting nodes with or without certain characteristics. It likely no longer applies at all under Slurm, since Slurm nodes are standardized on RHEL9.

RHEL9 nodes were having an issue with Stata. In your .csh, request a non-RHEL9 node:

`#BSUB -R "select[!rhel9]"       ## not RHEL`

Unfortunately this limited the number of available nodes.
