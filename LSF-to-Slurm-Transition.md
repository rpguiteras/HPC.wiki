NCSU's Hazel HPC cluster is transitioning its job scheduler from **LSF** to **Slurm**. This page explains the timeline, what it means for you, and how to decide which scheduler to use in the meantime.

# Timeline

Per NCSU's own migration status page ([https://hpc.ncsu.edu/RunningJobs/Status.php](https://hpc.ncsu.edu/RunningJobs/Status.php)):

* **Feb 2026** -- HPC committee approved the migration.
* **Apr-May 2026** -- Early/general user testing on Slurm.
* **Jun-Aug 2026** -- Partner hardware moves to Slurm; production ramp-up.
* **Aug-Dec 2026** -- Production operation on Slurm, with the remaining nodes moved off LSF in batches. **This is the current phase** (last checked 2026-08-27). Most capacity is now on Slurm and the LSF share keeps shrinking. Rather than trusting a node count quoted here, check [Status.php](https://hpc.ncsu.edu/RunningJobs/Status.php) for today's figures.
* **Dec 16-17, 2026** -- All remaining nodes move to Slurm; **LSF is retired**. No nodes ever move back to LSF once switched.

See also NCSU's [migration guide](https://hpc.ncsu.edu/RunningJobs/Migration.php) ([https://hpc.ncsu.edu/RunningJobs/Migration.php](https://hpc.ncsu.edu/RunningJobs/Migration.php)) for the command/directive-level mapping.

# Which scheduler should I use?

NCSU has not published a formal eligibility rule for who must move when. In practice:

* **Start any new work on Slurm.** All of this wiki's primary pages ([Running jobs](Running-jobs), [Stata on the HPC](Stata-on-the-HPC), [Using arrays](Using-arrays-to-speed-up-multiple-jobs), [Using parallel and cmd_list](Using-parallel-and-cmd_list-on-HPC-(Stata))) now describe Slurm.
* **If you have an existing, working LSF pipeline**, it's fine to keep running it in the near term -- both schedulers work side by side until December. See [Archived LSF material](Archived-LSF-Material) for the preserved LSF-era instructions. But plan to port it to Slurm before the Dec 16-17, 2026 retirement date, since after that LSF jobs simply won't run.
* **If your LSF jobs are waiting a long time in the queue**, that's a sign to move to Slurm now rather than later -- NCSU is actively shifting capacity away from LSF, so LSF queue pressure will only increase as the transition proceeds.
* There is no scenario where staying on LSF is a long-term option -- it will be fully retired. Treat "no nodes move back to LSF" as a one-way door.

# Practical notes

* Slurm scripts use `#SBATCH` directives and are typically `bash` (`.sh`) rather than the `tcsh` (`.csh`) scripts LSF used, with `sbatch` in place of `bsub` (no `<` redirect needed).
* NCSU provides convenience wrappers around the raw Slurm commands: `si` (node/architecture availability), `sj JOBID` (job summary, works on array tasks too), `sq --run`/`sq --pend` (your running/pending jobs), `sqos -v` (partitions and QOS limits), and `sa`/`sa --tree` (your available partitions, including partner/departmental ones).
* The ARE department's node has moved to Slurm, where it is named `p_are`. Users with access to the `are` node reach it through the shared `compute_partners` partition -- add `#SBATCH --partition=compute_partners` to your script. See NCSU's [Using partner nodes](https://hpc.ncsu.edu/RunningJobs/PartnerJobs.php). To see all partitions and QOS available to you, run `sa` or `sqos -v`.

# Converting an LSF script to Slurm

NCSU's [migration guide](https://hpc.ncsu.edu/RunningJobs/Migration.php) has the full directive-by-directive mapping, and it is the right place to start. The items below are the ones that catch people out in practice -- either because the change is easy to miss by eye, or because the old script appears to work and then quietly does the wrong thing.

| LSF | Slurm | What to watch out for |
| --- | --- | --- |
| `bsub < script.csh` | `sbatch script.sh` | The `<` is not merely unnecessary now, it is wrong. `sbatch` takes the script as an ordinary argument. |
| `#BSUB -o %J.out` | `#SBATCH --output=%j.out` | **The letter changes case.** LSF used a capital `%J` for the job ID; Slurm uses a lowercase `%j`. A leftover `%J` does not produce an error -- it just writes a file named, literally, `%J.out`. |
| `#BSUB -W 0:59` | `#SBATCH --time=00:59:00` | Slurm reads a **two-part** time as minutes and seconds, so `--time=00:59` means 59 *seconds*, not 59 minutes. Write all three parts. |
| `#BSUB -n 2` | `#SBATCH --cpus-per-task=2` | Usually **not** `--ntasks`. See below. |
| `#BSUB -R "rusage[mem=12GB]"` | `#SBATCH --mem=12G` | Under LSF this was effectively a hint. Under Slurm it is enforced. See below. |
| `#BSUB -gpu "mode=exclusive_process"` | *(nothing needed)* | Slurm gives you an entire GPU already. See [Running GPU jobs](Running-GPU-jobs). |

## Memory is now enforced

Under LSF, `rusage[mem]` was used mainly for scheduling, and a job that quietly used more memory than it asked for usually finished anyway. Slurm treats `--mem` as a hard ceiling and **kills** a job that goes over it. The job stops partway through, with a state of `OUT_OF_MEMORY` and often nothing useful written to the `.err` file.

So if a script that ran reliably for years under LSF starts dying partway through under Slurm, check this first. Run `seff JOBID`: if the memory it reports is at or above what you requested, raise `--mem` and resubmit. Because the penalty for guessing low is losing the whole run, it is worth leaving generous headroom on memory rather than trimming it to the last gigabyte.

## Cores: `--ntasks` vs `--cpus-per-task`

LSF had a single `-n` for "how many cores". Slurm splits this in two, and choosing the wrong one does not produce an error -- it just gives you something other than what you meant.

* **One program using several cores at once** -- Stata MP, R, Python, MATLAB, and almost everything else in economics: `--ntasks=1 --cpus-per-task=N`
* **Several copies of a program communicating with each other** (MPI), which is uncommon outside large simulation code: `--ntasks=N`

If your script sets `OMP_NUM_THREADS`, set it from `$SLURM_CPUS_PER_TASK`, never from `$SLURM_NTASKS`. The latter is 1 for an ordinary threaded job, so using it would quietly confine your work to a single core while the cores you reserved sit idle.

## Log folders are not created for you

Neither scheduler creates the directory your log files go in. If you write `#SBATCH --output=logs/%x.%j.out` and `logs/` does not exist yet, Slurm cannot open the file and the job fails as it starts -- with no log to tell you why, since the log is the thing that failed. Create the folder first (`mkdir -p logs`).

## Your shell environment carries over

`sbatch` copies the environment variables from your login shell into the job by default. That is often convenient, but it also means a job can end up depending on something you happened to have set at the time you submitted it. If a script works for you and not for a colleague, this is worth checking early.

# See also

* [Running GPU jobs](Running-GPU-jobs) -- GPU work is Slurm-only and has its own set of rules.
* [Archived LSF material](Archived-LSF-Material) -- the preserved pre-Slurm wiki pages.
* [https://hpc.ncsu.edu/RunningJobs/RunningJobs.php](https://hpc.ncsu.edu/RunningJobs/RunningJobs.php) -- NCSU's current Slurm documentation.
* [https://hpc.ncsu.edu/RunningJobs/Status.php](https://hpc.ncsu.edu/RunningJobs/Status.php) -- live migration status.
