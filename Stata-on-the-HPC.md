> NCSU Hazel is transitioning from LSF to Slurm (all nodes move to Slurm by Dec 16-17, 2026). This page now describes **Slurm**. If you still need the previous LSF instructions, see [LSF-Stata-on-the-HPC](LSF-Stata-on-the-HPC) (archived). For the migration timeline and guidance on which scheduler to use, see [LSF to Slurm transition](LSF-to-Slurm-Transition).

To access Stata on the HPC, make a request through the [access form](https://docs.google.com/forms/d/e/1FAIpQLScApRlOKLNAXAceAmeRzMEHZWjOjWucI2-hEtYZE7oMQZoWAg/viewform)

Note: NCSU's general-access Slurm software page (`https://hpc.ncsu.edu/Software/Apps-slurm.php?app=Stata`) states NC State has not funded a general-pool Stata license -- only a UNCG partner project has one there. This does not affect ARE's `stata-are` module below, which is a separate departmental license, but Stata is not generally available to non-ARE HPC users.

The ARE node's specific Slurm partition/QOS name is not yet published by NCSU as of 2026-07. Don't guess a partition name in your scripts -- run `sa` or `sqos -v` to see the partitions available to you, or ask HPC support (`help@ncsu.edu`) if it's unclear. The examples below use `--partition=compute` as a placeholder; substitute the correct partition once you've confirmed it.

# Stata examples

## Basic stata example

File called `submit.sh` :

~~~
#!/bin/bash
#SBATCH --time=02:00:00        # amount of time (HH:MM:SS)
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=4      # number of cores (are stata18 mp has 4)
#SBATCH --nodes=1              # all 4 cores on same node
#SBATCH --mem=8G               # Specify maximum memory required
##SBATCH --exclusive           # Use exclusive only if necessary
#SBATCH --job-name=logitfe     # helpful name
#SBATCH --partition=compute
#SBATCH --output=%x_%j.out
#SBATCH --error=%x_%j.err

module load stata-are/19
stata-mp -b do code/logitfe-robustness.do
~~~

At HPC prompt:

`sbatch submit.sh`

Then you can check progress with `squeue -u $USER` or `sj JOBID`

## Example running three do-files consecutively

A Slurm script simply runs its commands one after another (no ampersand needed) -- each `stata-mp -b do ...` line waits for the previous one to complete before starting the next.

File `submit3.sh`

~~~
#!/bin/bash
#SBATCH --time=02:00:00
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=4      # number of cores (stata-mp has 4)
#SBATCH --nodes=1              # all 4 cores on same node
#SBATCH --job-name=logitfe
#SBATCH --mem=8G               # Specify maximum memory required
##SBATCH --exclusive           # Use exclusive only if necessary
#SBATCH --partition=compute
#SBATCH --output=%x_%j.out
#SBATCH --error=%x_%j.err

module load stata-are/19

stata-mp -b do code/dataprep.do

stata-mp -b do code/logitfe-robustness-estimation.do

stata-mp -b do code/logitfe-robustness-tabfig.do
~~~


# Parallel jobs in Stata

See [Using parallel and cmd_list on HPC (Stata)](Using-parallel-and-cmd_list-on-HPC-(Stata)) on this wiki.


# Versions of Stata

As of August 2025, ARE users have access to Stata 18.5 and 19.5. Both are 4-core MP.

Stata is reasonably "backwards-compatible," i.e., code written in earlier versions should run fine in newer versions. This is especially true if you start your do-files and programs (ado-files) with a `version` statement. There may be minor numerical differences in results, for example if a bug has been fixed. You may also get a warning message that you are using an outdated command or syntax, it is a good idea to look into this carefully to see if you really want to do things the old way or if it would be better to update your code. A great example of this is how the syntax for `merge` has evolved over the years.

If you want to call Stata 18.5 specifically, you should include the following in your `.sh` file:

~~~~

module is-loaded stata-are/19 && module unload stata-are/19
module load stata-are/18

stata-mp -b do myDoFile.do
~~~~

# User-written commands

It is difficult to install user-written ado-files using the usual tools like `ssc install` and `net install` on the HPC (see https://www.stata.com/support/faqs/web/using-stata-with-proxy-server/). Here are some alternatives.

1. My preferred option is to create an ado folder on your local PC, make it a GitHub repo, install the ado-files locally, then use GitHub to sync to your research storage.

2. Alternatively, you can copy over the package manually from your local PC. To be sure that you get all the components and any dependencies, it is best to uninstall and reinstall the package locally, or create a clean directory and install a fresh version there. Be sure to copy over the subfolder structure, i.e. don't just copy over `estout.ado` to ado/plus, you need to be sure it is in ado/plus/e, which is where Stata will expect it to be.

    For user-written files from SSC, you can usually see the full list of files here by finding the corresponding `.pkg` file here http://fmwww.bc.edu/repec/bocode/, for example http://fmwww.bc.edu/repec/bocode/e/estout.pkg, which you can view from your local Stata by entering

    `net describe estout`

Here is an example of suggestion 1 above using GitHub. Suppose you are working in a `myProject` subdirectory,

`/rs1/researchers/u/username/myProject`,

and you want to install `estout` so that it is accessible to myProject. You are using GitHub to sync the myProject folder on your local PC with myProject on the HPC.


1. On your local PC:

  1.a In your myProject folder, create ado, ado/plus, and ado/personal subdirectories

  1.b. In your myProject folder, add a `profile.do` file with the following:

~~~~
sysdir set PLUS ado/plus
sysdir set PERSONAL ado/personal
sysdir set OLDPLACE ado
~~~~

  1.c. Open Stata, go to your myProject directory, and `run profile.do`. Then run `adopath` to confirm that your personal and plus ado folders are now local

~~~
. adopath
  [1]  (BASE)      "C:\Program Files\Stata18\ado\base/"
  [2]  (SITE)      "C:\Program Files\Stata18\ado\site/"
  [3]              "."
  [4]  (PERSONAL)  "code/ado/personal/"
  [5]  (PLUS)      "code/ado/plus/"
  [6]  (OLDPLACE)  "code/ado/"
~~~

  1.d Install `estout` as usual from SSC

  1.e. Commit your changes and push to GitHub

2. On the HPC,

  2.a go to myProject and pull the changes from GitHub

  2.b Start a short interactive session on a compute node, following the instructions under "Interactive jobs" here: https://hpc.ncsu.edu/RunningJobs/RunningJobs.php

`srun --pty --ntasks=1 --cpus-per-task=4 --time=00:20:00 --partition=compute bash`

  2.c Open an interactive Stata session -- the specific version you call should not matter.

~~~~
module load stata-are/19
stata-mp
~~~~

Note that the first thing Stata does is run your `profile`:

`Running /rs1/researchers/u/username/myProject/profile.do ...`

and that your PERSONAL and PLUS ado-paths are now local:

~~~~
. sysdir
   STATA:  /usr/local/apps/stata-are/stata19/
    BASE:  /usr/local/apps/stata-are/stata19/ado/base/
    SITE:  /usr/local/apps/stata-are/ado/
    PLUS:  code/ado/plus/
PERSONAL:  code/ado/personal/
OLDPLACE:  code/ado/
~~~~

  2.d. Check that estout is installed:

~~~~
. which estout
ado/plus/e/estout.ado
*! version 3.31  26apr2022  Ben Jann
~~~~
