> NCSU Hazel is transitioning from LSF to Slurm (all nodes move to Slurm by Dec 16-17, 2026). This page now describes **Slurm**. If you still need the previous LSF instructions, see [LSF-Running-jobs](LSF-Running-jobs) (archived). For the migration timeline and guidance on which scheduler to use, see [LSF to Slurm transition](LSF-to-Slurm-Transition).

# Overview

The important thing to understand is that you do not run jobs directly at your login prompt. Rather, you write a Slurm batch script to handle running your job and then submit that script to the cluster.

The script contains directives (`#SBATCH` lines) that affect the amount of memory, time, and cores you are requesting from the cluster, etc.

For an overview of how these scripts work, see ["Running Jobs on the HPC"](https://hpc.ncsu.edu/RunningJobs/RunningJobs.php) at [https://hpc.ncsu.edu/RunningJobs/RunningJobs.php](https://hpc.ncsu.edu/RunningJobs/RunningJobs.php).

For more detailed explanations of the elements of `.sh` scripts, see the HPC's [Slurm Batch Script Template](https://hpc.ncsu.edu/RunningJobs/Batch.php) at [https://hpc.ncsu.edu/RunningJobs/Batch.php](https://hpc.ncsu.edu/RunningJobs/Batch.php).

For a nice explanation of how the cluster reads and interprets `.sh` scripts, see [What the Cluster Does Automatically](https://hpc.ncsu.edu/RunningJobs/Lifecycle.php) at [https://hpc.ncsu.edu/RunningJobs/Lifecycle.php](https://hpc.ncsu.edu/RunningJobs/Lifecycle.php).

For example scripts for specific applications, see the [software page](https://hpc.ncsu.edu/Software/Software.php) and click through to the particular program (note the `-slurm` suffix used on some MPI/compiler modules to distinguish Slurm-era builds).

Some examples: [MATLAB](https://hpc.ncsu.edu/Software/Apps.php?app=MATLAB),   [R](https://hpc.ncsu.edu/Software/Apps.php?app=R),   [Python](https://hpc.ncsu.edu/Software/Apps.php?app=Python)

How to use Stata on the HPC:

* [Stata-on-the-HPC](Stata-on-the-HPC)

* [Using-parallel-and-cmd_list-on-HPC-(Stata)](Using-parallel-and-cmd_list-on-HPC-(Stata))

For advice on Slurm partitions, QOS, and resources, see the [Running Jobs](https://hpc.ncsu.edu/RunningJobs/RunningJobs.php) pages at [https://hpc.ncsu.edu/RunningJobs/RunningJobs.php](https://hpc.ncsu.edu/RunningJobs/RunningJobs.php).   Useful pages with additional details include:

> [https://hpc.ncsu.edu/RunningJobs/Status.php](https://hpc.ncsu.edu/RunningJobs/Status.php) (migration timeline / node status)

> [https://hpc.ncsu.edu/Documents/memory.php](https://hpc.ncsu.edu/Documents/memory.php)

A basic Slurm script:

~~~
#!/bin/bash
#SBATCH --job-name=myjob
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=4
#SBATCH --nodes=1
#SBATCH --time=02:00:00
#SBATCH --mem=8G
#SBATCH --partition=compute
#SBATCH --output=%x_%j.out
#SBATCH --error=%x_%j.err

module load stata-are/19
stata-mp -b do code/myanalysis.do
~~~

Submit it with:

~~~
sbatch myjob.sh
~~~

(no `<` redirect, unlike the old `bsub < script.csh`). Monitor with `squeue -u $USER` or the NCSU wrapper `sj JOBID`.

# Advice

* Figure out how much time, how many cores, how much memory, etc., you will need, and then request a reasonable upper bound. Jobs requesting more resources (time, cores, memory) will wait longer in the queue. The `compute` partition's `normal` QOS allows jobs of up to 96 hours (4 days); jobs needing more time can use the `long` QOS (up to 240 hours / 10 days) at possibly lower priority. See `sqos -v` for the full breakdown of partitions and QOS, and `si` for current node/architecture availability.

    You should request slightly _less_ than the maximum capacity of a machine just to be on the safe side. For example, as noted [here](https://hpc.ncsu.edu/Documents/memory.php), the OS uses some memory so, for example, if you want to be sure your job will fit on a 128GB machine you should request no more than 120GB. If you are going to be using close to the full capacity of a machine you should use `--exclusive` in your `.sh` script.

* Be sure you are using Unix-style EOL. GitHub usually handles this conversion pretty well. Or, in Notepad++, switch `Windows (CR LF)` to `Unix (LF)` (Edit - EOL Conversion - Unix (LF)). A `.sh` script with Windows line endings will fail with a `bad interpreter` error since the shebang line (`#!/bin/bash`) won't be parsed correctly.

* You can reduce turnaround time by breaking up jobs into small pieces. That is, it is easier for the cluster to schedule many small jobs rather than a few large jobs. For example, rather than request one block of 32 cores for 24 hours, you will find your jobs scheduled more quickly if you request 64 separate blocks of 4 cores for 4 hours each.
 Slurm [array jobs](https://hpc.ncsu.edu/RunningJobs/Arrays.php) can help you accomplish this -- and unlike LSF, Slurm arrays support a `%K` throttle to cap how many run at once. See the [Using-arrays-to-speed-up-multiple-jobs](Using-arrays-to-speed-up-multiple-jobs) page on this wiki.

* If you're requesting resources on the ARE-specific node, note that its Slurm partition/QOS name is not yet published by NCSU as of 2026-07. Don't guess a name -- run `sa` (or `sqos -v`) to see the partitions available to you, or ask HPC support (`help@ncsu.edu`) if it's unclear.

## Interactive sessions (only when necessary)

You may occasionally want or need to log in to an interactive prompt. Use `salloc` or `srun --pty bash`, e.g.:

~~~
srun --pty --ntasks=1 --cpus-per-task=4 --time=00:20:00 --partition=compute bash
~~~

For more detail, see "Interactive jobs" on https://hpc.ncsu.edu/RunningJobs/RunningJobs.php. Note that you are requested to keep these infrequent and brief.
