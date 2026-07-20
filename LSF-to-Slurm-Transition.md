NCSU's Hazel HPC cluster is transitioning its job scheduler from **LSF** to **Slurm**. This page explains the timeline, what it means for you, and how to decide which scheduler to use in the meantime.

# Timeline

Per NCSU's own migration status page ([https://hpc.ncsu.edu/RunningJobs/Status.php](https://hpc.ncsu.edu/RunningJobs/Status.php)):

* **Feb 2026** -- HPC committee approved the migration.
* **Apr-May 2026** -- Early/general user testing on Slurm.
* **Jun-Aug 2026** -- Partner hardware moves to Slurm; production ramp-up. **This is the current phase (as of 2026-07-15).** Roughly half the compute nodes now run Slurm and half still run LSF.
* **Aug-Dec 2026** -- Production operation on Slurm continues to expand.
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

# See also

* [Archived LSF material](Archived-LSF-Material) -- the preserved pre-Slurm wiki pages.
* [https://hpc.ncsu.edu/RunningJobs/RunningJobs.php](https://hpc.ncsu.edu/RunningJobs/RunningJobs.php) -- NCSU's current Slurm documentation.
* [https://hpc.ncsu.edu/RunningJobs/Status.php](https://hpc.ncsu.edu/RunningJobs/Status.php) -- live migration status.
