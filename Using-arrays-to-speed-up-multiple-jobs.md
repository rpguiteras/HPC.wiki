> NCSU Hazel is transitioning from LSF to Slurm (all nodes move to Slurm by Dec 16-17, 2026). This page now describes **Slurm**. If you still need the previous LSF instructions, see [LSF-Using-arrays-to-speed-up-multiple-jobs](LSF-Using-arrays-to-speed-up-multiple-jobs) (archived). For the migration timeline and guidance on which scheduler to use, see [LSF to Slurm transition](LSF-to-Slurm-Transition).

# Basics

You can reduce turnaround time by breaking up jobs into small pieces. That is, it is easier for the cluster to schedule many small jobs rather than a few large jobs. For example, rather than request one block of 32 cores for 24 hours, you will find your jobs scheduled more quickly if you request 64 separate blocks of 4 cores for 4 hours each.

Slurm [array jobs](https://hpc.ncsu.edu/RunningJobs/Arrays.php) can help you accomplish this. Unlike LSF arrays, a Slurm array can also be throttled with a `%K` suffix (e.g. `--array=1-1728%50`) so that no more than `K` tasks run at once -- useful for being a good citizen on a shared queue.

Here are two useful help pages:

https://hpc.ncsu.edu/RunningJobs/Arrays.php

https://hpc.ncsu.edu/RunningJobs/RunningJobs.php

# Stata example

See the files in [`HPC/arrays-slurm`](https://github.com/rpguiteras/HPC/tree/main/arrays-slurm): https://github.com/rpguiteras/HPC/tree/main/arrays-slurm

In this example, we run 27 simulations with different parameters. Each simulation is split up into 64 pieces, with each piece using 4 cores. (ARE has 4-core Stata on the HPC so a minimum "block size" of 4 cores seems sensible.)

First, `sim-menzel-bsbc-create-index.do` creates an index file, `sim-menzel-bsbc-index.dta`, with 64 rows per simulation, with the variables containing the parameter values for that simulation including a randomization seed. We use the same set of 64 seeds for all simulations. We obtained these from https://www.random.org/integers/, drawing uniformly from integers in the range 1 to 1,000,000,000. Because these are drawn with replacement, there is a small (6.556e-07 [?](https://en.wikipedia.org/wiki/Birthday_problem)) chance of a repeat, so quickly check that the seeds are unique. (Why do we do it this way? To avoid the errors mentioned here: [R - set seed](https://www.stata.com/manuals/rsetseed.pdf).)

Second, we write our simulation do-file `sim-menzel-bsbc-simulate-index.do` to be called with an argument "`index`", which indicates which row of `sim-menzel-bsbc-index.dta` to read for the parameters and the seed for that particular simulation. Under Slurm, this index arrives via `$SLURM_ARRAY_TASK_ID` (this replaces LSF's `$LSB_JOBINDEX` one-for-one), passed as the do-file's first argument (`` `1' ``).

Third, we write the `.sh` files `sim-Menzel-bsbc-array.sh` and `sim-Menzel-bsbc-array-item.sh`. The first sets the parameters for each simulation (here, 4 cores on one host, up to 24 hours, up to 4 GB memory) and calls the second. The second contains the actions for the simulation.

`sim-Menzel-bsbc-array.sh`:

~~~
#!/bin/bash
#SBATCH --job-name=bsbcBeta4
#SBATCH --array=1-1728%50        ## total rows in index file; %50 throttles concurrency
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=4
#SBATCH --nodes=1
#SBATCH --time=24:00:00
#SBATCH --mem=4G
#SBATCH --partition=compute      ## general resources; this array's concurrency (up to 50 x 4 = 200 cores) far exceeds the ARE node's 16-core limit, so keep it on 'compute' rather than routing to '--partition=compute_partners'
#SBATCH --output=hpc_out/bsbcBeta4_%A_%a.out
#SBATCH --error=hpc_out/bsbcBeta4_%A_%a.err

module load stata-are/19

bash ./sim-Menzel-bsbc-array-item.sh $SLURM_ARRAY_TASK_ID
~~~

`sim-Menzel-bsbc-array-item.sh` (bash port of the old tcsh per-item script). It still copies the shared do-file to a per-task temp copy before running Stata, and moves the resulting log into `batch_logs/` afterward -- Stata's `-b do file.do` always logs to `file.log`, so without a unique per-task copy, concurrently-running array tasks (up to 50 at once, per the `%50` throttle above) would race on the same log file:

~~~
#!/bin/bash
IDX="$1"
DONAME="sim-Menzel-bsbc-simulate-index"

cp "$DONAME.do" "temp/$DONAME-$IDX.do"
stata-mp -b do "temp/$DONAME-$IDX.do" "$IDX"
mv "$DONAME-$IDX.log" "batch_logs/$DONAME-$IDX.log"
rm "temp/$DONAME-$IDX.do"
~~~

We submit this array of jobs on the cluster as usual:

`sbatch sim-Menzel-bsbc-array.sh`

Finally, after all 64 pieces of a simulation are done, we will need to combine the 64 `.dta`-files. This is easy to do in Stata with an `append` loop, see `sim-menzel-bsbc-compile-index.do`.

# Note on using arrays in Stata with `parallel`

The fact that many jobs may be run at the same instant (within the same second) can cause errors when using `parallel`. See this issue on the `parallel` GitHub page:

https://github.com/gvegayon/parallel/issues/113

An ado-file with suitably modified code is here: [`bootstrap_bias_correction.ado`](https://github.com/rpguiteras/HPC/raw/refs/heads/main/arrays-slurm/bootstrap_bias_correction.ado). 

# Other issues 

Occasionally a job in an array will crash even if the code is sound and 99%+ of the other jobs in the array complete successfully. Usually this is just gremlins, e.g., some kind of I/O error or file conflict.

This will not always be flagged as an error to the HPC, i.e., your job's `.err` file will be empty. So, at the end of each array, you should check a few things (in addition to any non-empty `.err` files, and `sacct -j ARRAYJOBID --format=JobID,State,ExitCode,Elapsed,MaxRSS` to see task-level status directly):

1. you have the expected number of output files, that they are the expected size, etc. 

2. Sort your HPC `.out` files by size, often the ones that crash will be slightly shorter than the successful ones. 

3. Check that the `.do` and `-TEMP.scml` files in the `temp` directory have been erased - old copies lingering can be a sign that a job crashed.

4. Check that as many of the batch `.log` files were created as expected, and see if there are any that are noticeably shorter than the rest.

If you find that a handful of jobs have crashed, you can create a "cleanup" version of your `.sh` file that runs just those items in the array. So, if items 103 and 1112 from `sim-Menzel-bsbc-array.sh` crashed, copy `sim-Menzel-bsbc-array.sh` to `sim-Menzel-bsbc-array-cleanup.sh` and replace 

`#SBATCH --array=1-1728%50   ## job array`

with 

`#SBATCH --array=103,1112   ## rerun only these two indices`

then

`sbatch sim-Menzel-bsbc-array-cleanup.sh`
