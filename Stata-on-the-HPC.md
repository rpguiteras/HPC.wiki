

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
module load stata-are/18.5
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
module load stata-are/18.5

nohup stata-mp -b do code/dataprep.do 

nohup stata-mp -b do code/logitfe-robustness-estimation.do 

nohup stata-mp -b do code/logitfe-robustness-tabfig.do 

~~~


# Parallel jobs in Stata

See [Using parallel and cmd_list on HPC (Stata)](Using-parallel-and-cmd_list-on-HPC-(Stata)) on this wiki.


# Versions of Stata

As of October 2024, ARE users have access to Stata 17, 18.0 and 18.5 (a.k.a. "StataNow"). All are 4-core MP.

Stata is reasonably "backwards-compatible," i.e., code written in earlier versions should run fine in newer versions. This is especially true if you start your do-files and programs (ado-files) with a `version` statement. There may be minor numerical differences in results, for example if a bug has been fixed. You may also get a warning message that you are using an outdated command or syntax, it is a good idea to look into this carefully to see if you really want to do things the old way or if it would be better to update your code. A great example of this is how the syntax for `merge` has evolved over the years.

If you want to call Stata 18.0 specifically, you should include the following in your csh-file:

~~~~
module is-loaded stata-are/18.5 && module unload stata-are/18.5
module is-loaded stata-are/17 && module unload stata-are/17
module load stata-are/18

nohup stata-mp -b do myDoFile.do 
~~~~

If you want to call Stata 17.0 specifically, you should include the following in your csh-file:

~~~~
module is-loaded stata-are/18.5 && module unload stata-are/18.5
module is-loaded stata-are/18 && module unload stata-are/18
module load stata-are/17

nohup /usr/local/apps/stata-are/stata17/stata-mp -b do myDoFile.do 
~~~~

# User-written commands 

Because HPC Stata "lives" in a place where you do not have write permissions, you will need to install user-written ado files (e.g., the incomparable `estout`) in a place where you *do* have write permissions, and tell Stata where to look.

Suppose that your "top-level" directory is

`/rs1/researchers/u/username` 

you are working in a `myProject` subdirectory,

`/rs1/researchers/u/username\myProject`,

and you want to install `estout` so that it is accessible to myProject and your other projects.

