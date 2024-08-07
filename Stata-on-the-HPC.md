As of August 5, 2024, only Stata 18.5 is available through HPC. Stata 17 and 18 should be returning within a few weeks.

The Stata 18.5 module is loaded in your `.csh` file with:

`module load stata-are/18.5`

Scripts written for Stata 17 or 18 should run fine as long as you update the module load line.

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

