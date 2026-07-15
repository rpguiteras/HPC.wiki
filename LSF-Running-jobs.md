> **Archived: LSF-era instructions.** NCSU is retiring LSF by Dec 16-17, 2026 in favor of Slurm (both schedulers run in parallel until then). This page is preserved for users still working with LSF during the transition. For current instructions, see [Running jobs](Running-jobs). For the migration timeline and guidance on which scheduler to use, see [LSF to Slurm transition](LSF-to-Slurm-Transition).

# Overview

The important thing to understand is that you do not run jobs directly at your login prompt. Rather, you write an LSF batch script to handle running your job and then submit that script to the cluster.

The script contains certain parameters affect the amount of memory you are requesting from the cluster, etc. 

For an overview of how these scripts work, see ["Running Jobs on the HPC"](https://hpc.ncsu.edu/Documents/LSF.php) at [https://hpc.ncsu.edu/Documents/LSF.php](https://hpc.ncsu.edu/Documents/LSF.php).

For more detailed explanations of the elements of .csh scripts, see ["Template for creating an LSF batch script"](https://hpc.ncsu.edu/Documents/lsf_template.php) at [https://hpc.ncsu.edu/Documents/lsf_template.php](https://hpc.ncsu.edu/Documents/lsf_template.php).

For example scripts for specific applications, see the [software page](https://hpc.ncsu.edu/Software/Software.php) and click through to the particular program.

Some examples: [MATLAB](https://hpc.ncsu.edu/Software/Apps.php?app=MATLAB),   [R](https://hpc.ncsu.edu/Software/Apps.php?app=R),   [Python](https://hpc.ncsu.edu/Software/Apps.php?app=Python)

How to use Stata on the HPC:

* [LSF-Stata-on-the-HPC](LSF-Stata-on-the-HPC) (archived)

* [LSF-Using-parallel-and-cmd_list-on-HPC-(Stata)](LSF-Using-parallel-and-cmd_list-on-HPC-(Stata)) (archived)

For advice on LSF queues and resources, see ["LSF Resources"](https://hpc.ncsu.edu/Documents/LSFResources.php) at [https://hpc.ncsu.edu/Documents/LSFResources.php](https://hpc.ncsu.edu/Documents/LSFResources.php).   Useful pages with additional details include:

> [https://hpc.ncsu.edu/Documents/lsf_monitor_faq.php](https://hpc.ncsu.edu/Documents/lsf_monitor_faq.php) 

> [https://hpc.ncsu.edu/Documents/memory.php](https://hpc.ncsu.edu/Documents/memory.php)

# Advice 

* Figure out how much time, how many cores, how much memory, etc., you will need, and then request a reasonable upper bound. Jobs requesting more resources (time, cores, memory) will wait longer in the queue. All HPC machines have at least 32 cores, 64GB of memory and allow jobs of up to 48 hours. If you request more cores, memory or time, your task will not be eligible for all HPC machines and may have to wait longer. 

    You should request slightly _less_ than the maximum capacity of a machine just to be on the safe side. For example, as noted [here](https://hpc.ncsu.edu/Documents/memory.php), the OS uses some memory so, for example, if you want to be sure your job will fit on a 128GB machine you should request no more than 120GB. If you are going to be using close to the full capacity of a machine you should use the `-x` ("exclusive") option in your csh file -- see ["When to use -x"](https://hpc.ncsu.edu/Documents/memory.php).

* Be sure you are using Unix-style EOL. GitHub usually handles this conversion pretty well. Or, in Notepad++, switch `Windows (CR LF)` to `Unix (LF)` (Edit - EOL Conversion - Unix (LF))


* You can reduce turnaround time by breaking up jobs into small pieces. That is, it is easier for the cluster to schedule many small jobs rather than a few large jobs. For example, rather than request one block of 32 cores for 24 hours, you will find your jobs scheduled more quickly if you request 64 separate blocks of 4 cores for 4 hours each.
 LSF [arrays](https://www.hpc.dtu.dk/?page_id=1434) can help you accomplish this. See the [LSF-Using-arrays-to-speed-up-multiple-jobs](LSF-Using-arrays-to-speed-up-multiple-jobs) page on this wiki (archived).

## Interactive sessions (only when necessary)

You may occasionally want or need to log in to an interactive prompt. For instructions, see "Interactive jobs" on https://hpc.ncsu.edu/Documents/LSF.php. Note that you are requested to keep these infrequent and brief.
