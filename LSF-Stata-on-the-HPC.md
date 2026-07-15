> **Archived: LSF-era instructions.** NCSU is retiring LSF by Dec 16-17, 2026 in favor of Slurm (both schedulers run in parallel until then). This page is preserved for users still working with LSF during the transition. For current instructions, see [Stata on the HPC](Stata-on-the-HPC). For the migration timeline and guidance on which scheduler to use, see [LSF to Slurm transition](LSF-to-Slurm-Transition).

To access Stata on the HPC, make a request through the [access form](https://docs.google.com/forms/d/e/1FAIpQLScApRlOKLNAXAceAmeRzMEHZWjOjWucI2-hEtYZE7oMQZoWAg/viewform)

# Stata examples

## Basic stata example 

File called `submit.csh` : 

~~~
#!/bin/tcsh
#BSUB -W 120                   # amount of time (minutes)
#BSUB -n 4                     # number of cores (are stata18 mp has 4)
#BSUB -R "span[hosts=1]"       # all 4 cores on same node
#BSUB -R "rusage[mem=8GB]"     # Specify maximum memory required
##BSUB -x                      # Use exclusive only if necessary 
#BSUB -J logitfe               # helpful name 
#BSUB -o %J.out
#BSUB -e %J.err
module load stata-are/19
nohup stata-mp -b do code/logitfe-robustness.do &
~~~

At HPC prompt:

`bsub < submit.csh`

Then you can check progress with `bjobs`

## Example running three do-files consecutively

Note no ampersand at end of nohup line so that the cluster will wait until each batch job is completed before starting the next one. (With an ampersand, the cluster will submit the first batch job, then immediately submit the next one without waiting for the first one to complete, and continue through all three jobs.)

File `submit3.csh`

~~~
#!/bin/tcsh
#BSUB -W 120
#BSUB -n 4                     # number of cores (stata-mp has 4)
#BSUB -R "span[hosts=1]"       # all 4 cores on same node
#BSUB -J logitfe
#BSUB -R "rusage[mem=8GB]"     # Specify maximum memory required
##BSUB -x                      # Use exclusive only if necessary 
#BSUB -o %J.out
#BSUB -e %J.err
module load stata-are/19

nohup stata-mp -b do code/dataprep.do 

nohup stata-mp -b do code/logitfe-robustness-estimation.do 

nohup stata-mp -b do code/logitfe-robustness-tabfig.do 

~~~


# Parallel jobs in Stata

See [LSF-Using-parallel-and-cmd_list-on-HPC-(Stata)](LSF-Using-parallel-and-cmd_list-on-HPC-(Stata)) (archived) on this wiki.


# Versions of Stata

As of August 2025, ARE users have access to Stata 18.5 and 19.5. Both are 4-core MP.

Stata is reasonably "backwards-compatible," i.e., code written in earlier versions should run fine in newer versions. This is especially true if you start your do-files and programs (ado-files) with a `version` statement. There may be minor numerical differences in results, for example if a bug has been fixed. You may also get a warning message that you are using an outdated command or syntax, it is a good idea to look into this carefully to see if you really want to do things the old way or if it would be better to update your code. A great example of this is how the syntax for `merge` has evolved over the years.

If you want to call Stata 18.5 specifically, you should include the following in your csh-file:

~~~~

module is-loaded stata-are/19 && module unload stata-are/19
module load stata-are/18

nohup stata-mp -b do myDoFile.do 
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

  2.b Start a short interactive session on a compute node, following the instructions under "Interactive job" here: https://hpc.ncsu.edu/Documents/LSF.php

`bsub -Is -n 4 -R "span[hosts=1]" -W 20 bash`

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
