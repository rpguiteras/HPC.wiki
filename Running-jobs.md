> NCSU Hazel is transitioning from LSF to Slurm (all nodes move to Slurm by Dec 16-17, 2026). This page now describes **Slurm**. If you still need the previous LSF instructions, see [LSF-Running-jobs](LSF-Running-jobs) (archived). For the migration timeline and guidance on which scheduler to use, see [LSF to Slurm transition](LSF-to-Slurm-Transition).

# Overview

The important thing to understand is that you do not run jobs directly at your login prompt. Rather, you write a Slurm batch script to handle running your job and then submit that script to the cluster.

The script contains directives (`#SBATCH` lines) specifying the resources (memory, time, number of cores, etc.) you are requesting from the cluster.

For an overview of how these scripts work, see ["Running Jobs on Slurm"](https://hpc.ncsu.edu/RunningJobs/RunningJobs.php) at [https://hpc.ncsu.edu/RunningJobs/RunningJobs.php](https://hpc.ncsu.edu/RunningJobs/RunningJobs.php).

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
#SBATCH --output=%x.%j.out
#SBATCH --error=%x.%j.err

module load stata-are/19
stata-mp -b do code/myanalysis.do
~~~

Most of those lines explain themselves, but two are worth spelling out, because LSF had a single setting where Slurm has two:

* `--ntasks` is how many *separate copies* of your program to run.
* `--cpus-per-task` is how many cores *each copy* may use.

For almost all work in economics -- Stata MP, R, Python, MATLAB -- you are running **one** program that uses several cores, so you want `--ntasks=1` together with `--cpus-per-task=N`, exactly as in the example above. You only want `--ntasks` above 1 if your program uses MPI to run as several communicating processes, which is uncommon outside large simulation code.

This distinction matters beyond the core count. If your script sets `OMP_NUM_THREADS`, set it from `$SLURM_CPUS_PER_TASK` and not from `$SLURM_NTASKS` -- the latter is 1 for an ordinary threaded job, which would quietly confine your work to one core while the cores you reserved sit idle.

One other line deserves a note: `--mem=8G` is a hard limit under Slurm rather than a request, and a job that exceeds it is killed. See [Memory is now enforced](LSF-to-Slurm-Transition#memory-is-now-enforced).

Submit it with:

~~~
sbatch myjob.sh
~~~

(no `<` redirect, unlike the old `bsub < script.csh`). Monitor a running job with `squeue -u $USER` or the NCSU wrapper `sj JOBID`. Once it has finished, `seff JOBID` summarises what it actually used -- see [Advice](#advice) below.

# Common Slurm filename specifiers

Slurm expands a few `%` symbols in the `--output` and `--error` filenames, which is handy for keeping each job's logs distinct:

| Specifier | What it expands to | Example |
| --- | --- | --- |
| `%x` | Job name | `slurm_test_are` |
| `%j` | Job ID | `12345` |
| `%u` | User name | `johndoe` |
| `%A` | Job array master allocation ID | `12340` |
| `%a` | Job array index / task ID | `3` |
| `%N` | Main node name | `node001` |

For example:

~~~
#SBATCH --job-name=slurm_test_are
#SBATCH --output=%x.%j.out
#SBATCH --error=%x.%j.err
~~~

When this job runs (say it gets job ID `12345`), Slurm writes `slurm_test_are.12345.out` and `slurm_test_are.12345.err`. If you are using [arrays](Using-arrays-to-speed-up-multiple-jobs), use `%A` and `%a` instead of `%j` so each task in the array gets its own log -- see [Using arrays to speed up multiple jobs](Using-arrays-to-speed-up-multiple-jobs) for an example.

# Advice

* Figure out how much time, how many cores, how much memory, etc., you will need, and then request a reasonable upper bound. Jobs requesting more resources (time, cores, memory) will wait longer in the queue. The `compute` partition's `normal` QOS allows jobs of up to 96 hours (4 days); jobs needing more time can use the `long` QOS (up to 240 hours / 10 days) at possibly lower priority. See `sqos -v` for the full breakdown of partitions and QOS, and `si` for current node/architecture availability.

    The easiest way to find out what to request is to look at what a job actually used. After a job finishes, run:

    ~~~
    seff 123456
    ~~~

    on its job ID. It prints, in a few lines, how much wall time the job used against what it asked for, how efficiently it used its cores, and its peak memory. Resubmit with numbers a comfortable margin above those. Two cautions: measure from a **full-length** run, since a short test is dominated by fixed start-up costs and will make the job look far less efficient than it really is; and be less aggressive about trimming memory than time, because a job that runs over its memory limit is killed outright (see [Memory is now enforced](LSF-to-Slurm-Transition#memory-is-now-enforced)) whereas one that finishes early simply releases the node. The longer form, `sacct -j 123456 --format=JobID,State,ExitCode,Elapsed,MaxRSS,ReqMem`, gives the same information per job step.

    You should request slightly _less_ than the maximum capacity of a machine just to be on the safe side. For example, as noted [here](https://hpc.ncsu.edu/Documents/memory.php), the OS uses some memory so, for example, if you want to be sure your job will fit on a 128GB machine you should request no more than 120GB. If you are going to be using close to the full capacity of a machine you should use `--exclusive` in your `.sh` script. (That advice is for CPU jobs only -- do **not** use `--exclusive` for a GPU job, where it buys you nothing but a longer wait. See [Running GPU jobs](Running-GPU-jobs).)

* Be sure you are using Unix-style EOL. A `.sh` script with Windows line endings will fail with a `bad interpreter` error since the first line (`#!/bin/bash`) won't be parsed correctly. In Notepad++, switch `Windows (CR LF)` to `Unix (LF)` (Edit - EOL Conversion - Unix (LF)). Other text editors (e.g., VS Code) have similar options.

    Git will fix this for you, but only if you `git clone` **on the cluster**. If instead you clone on Windows and then copy the files across -- a mapped drive, WinSCP, `scp` -- you get Windows line endings, because Git's usual Windows setting (`core.autocrlf=true`) deliberately puts CRLF in the files on your PC. This is the most common way to hit `bad interpreter` despite doing everything else right. To check a script and fix it once it is on the cluster:

    ~~~
    file myjob.sh              # says "CRLF line terminators" if it needs fixing
    sed -i 's/\r$//' myjob.sh  # strips them, editing the file in place
    ~~~

* You can reduce turnaround time by breaking up jobs into small pieces. That is, it is easier for the cluster to schedule many small jobs rather than a few large jobs. For example, rather than request one block of 32 cores for 24 hours, you will find your jobs scheduled more quickly if you request 64 separate blocks of 4 cores for 4 hours each. Jobs scheduled for under 2 hours additionally get access to `compute_partners` nodes.
 Slurm [array jobs](https://hpc.ncsu.edu/RunningJobs/Arrays.php) can help you accomplish this -- and unlike LSF, Slurm arrays support a `%K` throttle to cap how many run at once. See the [Using-arrays-to-speed-up-multiple-jobs](Using-arrays-to-speed-up-multiple-jobs) page on this wiki.

# GPU jobs

Everything above describes ordinary CPU jobs, which is what almost all work in ARE needs. If you are running something that requires a GPU -- a machine-learning model, a document-extraction tool, anything built on PyTorch or TensorFlow -- the script needs four extra settings that have to agree with each other, and getting any one of them wrong means the job is refused at submission rather than queued. That is a short topic of its own: see [Running GPU jobs](Running-GPU-jobs).

# ARE node

The ARE-only node is now on Slurm, where it is named `p_are`. If you've been granted access to the `are` node, send a job there by adding `#SBATCH --partition=compute_partners` to your script -- the ARE node is reached through the shared `compute_partners` partition for partner/departmental hardware. See NCSU's [Using partner nodes](https://hpc.ncsu.edu/RunningJobs/PartnerJobs.php) for details. To confirm your access, the accompanying code repo has two minimal test scripts in [`test-scripts-slurm`](https://github.com/rpguiteras/HPC/tree/main/test-scripts-slurm): [`test_slurm.sh`](https://github.com/rpguiteras/HPC/blob/main/test-scripts-slurm/test_slurm.sh) (general Slurm access) and [`test_slurm_are.sh`](https://github.com/rpguiteras/HPC/blob/main/test-scripts-slurm/test_slurm_are.sh) (ARE node via `compute_partners`).

# Interactive sessions (only when necessary)

You may occasionally want or need to log in to an interactive prompt. Use `salloc` or `srun --pty bash`, e.g.:

~~~
srun --pty --ntasks=1 --cpus-per-task=4 --time=00:20:00 --partition=compute bash
~~~

For more detail, see "Interactive jobs" on https://hpc.ncsu.edu/RunningJobs/RunningJobs.php. Note that you are requested to keep these infrequent and brief.
