Welcome to the ARE-HPC wiki. This page collects basic information on using the NCSU HPC cluster.

# Getting started

The five most important things to keep in mind when getting started are:

1. only faculty / PIs have automatic access. Students will need to request access through their advisor / PI, and this can take a little time. See [https://hpc.ncsu.edu/Accounts/GetAccess.php](https://hpc.ncsu.edu/Accounts/GetAccess.php)

2. base storage on the cluster is fairly limited (1GB). See [https://hpc.ncsu.edu/Documents/Storage.php](https://hpc.ncsu.edu/Documents/Storage.php) for information on storage. There is a lot of "scratch" space (10TB per project), but this is not backed up. You can link to OIT Research Storage (2TB for faculty by default), but this takes a little time and effort to set up. 

3. ARE users have access to an ARE-only node, in addition to the general resources provided by HPC. *After you have set up your HPC account* (see item 1 above), you can use the [HPC (ARE) Access Form](https://forms.gle/FCNomEpv7Q1i5aUt7) to submit your request for access to the `are` node.

    Note -- the `are` node has 64 cores, and users on the `are` node are limited to 16 cores at a time. If you require or would benefit from more cores, use the general HPC resources (limit of 1,024 cores at a time, although you may never hit this limit since your jobs will typically not all be given highest priority at the same time unless overall HPC use is low).

4. To make most effective use of the cluster, it's important to understand (a) the processors on the cluster are not all *that* powerful or fast, the main benefit of using the cluster is that you can use a lot of them and (b) it is easier to access the cluster's resources by requesting many small (in terms of time, memory and especially number of cores) jobs rather than a few large jobs. If your software supports parallelization / distributed memory (for example, R with the [Rmpi](https://cran.r-project.org/web/packages/Rmpi/index.html) package), use the HPC's built-in parallel job features described [here](https://hpc.ncsu.edu/Guide/step6.php) and [here](https://hpc.ncsu.edu/Documents/paralleljobs.php). If not (for example, Stata), you can replicate some features of distributed memory using Slurm [array jobs](https://hpc.ncsu.edu/RunningJobs/Arrays.php). See [Using arrays to speed up multiple jobs](Using-arrays-to-speed-up-multiple-jobs) for an example in Stata. Check the [program-specific HPC page](https://hpc.ncsu.edu/Software/Software.php) for more information on parallelization with your software.

5. You do not run jobs directly at your login prompt. Rather, you write a Slurm batch script (a `.sh` script with `#SBATCH` directives) to handle running your job and then submit that script to the cluster with `sbatch`. The script contains certain parameters affect the resources you are requesting from the cluster (number of cores, amount of memory, time, etc.).

> **Scheduler transition:** Previously, the HPC used a scheduler called LSF, but is transitioning from LSF to slurm. Resources available through LSF are diminishing over time, and LSF will be retired completely by the end of calendar year 2026. This wiki's pages cover Slurm. If you specifically need old LSF instructions, or want to know which scheduler to use during the transition, see [LSF to Slurm transition](LSF-to-Slurm-Transition) and [Archived LSF material](Archived-LSF-Material). New users are advised to start with slurm, and legacy users of LSF are encouraged to switch over as soon as possible.

## Users unfamiliar with cluster computing

If you are not so familiar with cluster computing, we recommend starting by working through OIT's excellent [Quick Start Tutorial](https://hpc.ncsu.edu/Guide/): [https://hpc.ncsu.edu/Guide/](https://hpc.ncsu.edu/Guide/)

Before you do the tutorial, you will need to know some basic Linux. Here are some recommendations from OIT:

* [recommended links for learning Linux](https://hpc.ncsu.edu/Documents/hpc_links.php#Linux), click the box to expand the learning paths, and choose a set of learning materials based on use case. 

* [Linux tutorial](https://hpc.ncsu.edu/Documents/unixtut/).

This tutorial may be sufficient for you to get up to speed. For a more thorough training module, see the [HPC Workshop](https://reporter.ncsu.edu/link/courseview?courseID=OIT-HPCHen-Basic&deptName=OIT) on REPORTER. This workshop starts with a review of basic Linux and continues through submitting parallel jobs. 

OIT also has some [nice video tutorials on YouTube](https://www.youtube.com/@OITHPC/videos) 

## Users with some experience with cluster computing

If you are already familiar with cluster computing, linux, etc., you may want to skip to the "Links to more detailed information" section below.

However, the OIT [Quick Start Tutorial](https://hpc.ncsu.edu/Guide/) and the REPORTER [HPC Workshop](https://reporter.ncsu.edu/link/courseview?courseID=OIT-HPCHen-Basic&deptName=OIT) referenced above are nice refreshers.

If you are used to running jobs directly at a login prompt, job scheduling may take some getting used to. See Point 5 above, then see [Running jobs](Running-jobs) for more information on Slurm / .sh scripts and submitting jobs.

# Links to more detailed information

ARE-specific information: https://areit.wordpress.ncsu.edu/hpc-high-performance-computing/

Overview from OIT: [Getting Started on Hazel](https://hpc.ncsu.edu/Documents/GetStarted.php)

Specific topics

1. [Basics (access, tutorials)](Basics)

2. [Managing users](Managing-users)

3. [Logging in](Logging-in)

4. [Storage](Storage)

5. [Managing files](Managing-files)

6. [Software](Software)

7. [Running jobs](Running-jobs)

8. [Running GPU jobs](Running-GPU-jobs)

9. [Examples of GPU tasks on the HPC](Examples-of-GPU-tasks-on-the-HPC)

10. [Stata-specific material](Stata-on-the-HPC)

11. [Using arrays to speed up multiple jobs](Using-arrays-to-speed-up-multiple-jobs)

12. [LSF to Slurm transition](LSF-to-Slurm-Transition)

13. [Archived LSF material](Archived-LSF-Material)










