Welcome to the ARE-HPC wiki. This page collects basic information on using ARE's node on the NCSU HPC cluster.

# Getting started

The three most important things to note when getting started are

1. only faculty / PIs have automatic access. Students will need to request access through their advisor / PI, and this can take a little time. See [https://hpc.ncsu.edu/Accounts/GetAccess.php](https://hpc.ncsu.edu/Accounts/GetAccess.php)

2. base storage on the cluster is fairly limited (1GB). See [https://hpc.ncsu.edu/Documents/Storage.php](https://hpc.ncsu.edu/Documents/Storage.php) for information on storage. There is a lot of "scratch" space (10TB per project), but this is not backed up. You can link to OIT Research Storage (2TB for faculty by default), but this takes a little time and effort to set up. 

3. ARE users have access to an ARE-only node, in addition to the general resources provided by HPC. *After you have set up your HPC account* (see item 1 above), you can use the [HPC (ARE) Access Form](https://forms.gle/FCNomEpv7Q1i5aUt7) to submit your request for access to the `are` node.

    Note -- the `are` node has 64 cores, and users on the `are` node are limited to 16 cores at a time. If you require or would benefit from more cores, use the general HPC resources (limit of 1,024 cores at a time, although you may never hit this limit since your jobs will typically not all be given highest priority at the same time unless overall HPC use is low).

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

The important thing to note is that you do not run jobs directly at your login prompt. Rather, you write an LSF batch script (a.k.a. .csh) to handle running your job and then submit that script to the cluster. The script contains certain parameters affect the amount of memory you are requesting from the cluster, etc.

See [Running jobs](Running-jobs) for more information on LSF / .csh scripts and submitting jobs.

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

8. [Stata-specific material](Stata-on-the-HPC)

9. [Using arrays to speed up multiple jobs](Using-arrays-to-speed-up-multiple-jobs)










