# General information

OIT's [Running Jobs on the HPC](https://hpc.ncsu.edu/Documents/LSF.php): [https://hpc.ncsu.edu/Documents/LSF.php](https://hpc.ncsu.edu/Documents/LSF.php)

OIT has provided application-specific advice for certain officially supported applications, see the [software page](https://hpc.ncsu.edu/Software/Software.php) and click through to the particular program.

Some examples: [MATLAB](https://hpc.ncsu.edu/Software/Apps.php?app=MATLAB),   [R](https://hpc.ncsu.edu/Software/Apps.php?app=R),   [Python](https://hpc.ncsu.edu/Software/Apps.php?app=Python)

The important thing to note is that you do not run jobs directly at your login prompt. Rather, you write an LSF batch script to handle running your job and then submit that script to the cluster.

The script contains certain parameters affect the amount of memory you are requesting from the cluster, etc. 

For an overview of how these scripts work, see ["Running Jobs on the HPC"](https://hpc.ncsu.edu/Documents/LSF.php) at [https://hpc.ncsu.edu/Documents/LSF.php](https://hpc.ncsu.edu/Documents/LSF.php).

For more detailed explanations of the elements of .csh scripts, see ["Template for creating an LSF batch script"](https://hpc.ncsu.edu/Documents/lsf_template.php) at [https://hpc.ncsu.edu/Documents/lsf_template.php](https://hpc.ncsu.edu/Documents/lsf_template.php).

For example scripts for specific applications, see the [software page](https://hpc.ncsu.edu/Software/Software.php) and click through to the particular program.

For example, the page for [R](https://hpc.ncsu.edu/Software/Apps.php?app=R), [https://hpc.ncsu.edu/Software/Apps.php?app=R](https://hpc.ncsu.edu/Software/Apps.php?app=R), has a generic script for R

For advice on LSF queues and resources, see ["LSF Resources"](https://hpc.ncsu.edu/Documents/LSFResources.php) at [https://hpc.ncsu.edu/Documents/LSFResources.php](https://hpc.ncsu.edu/Documents/LSFResources.php).   Useful pages with additional details include:

> [https://hpc.ncsu.edu/Documents/lsf_monitor_faq.php](https://hpc.ncsu.edu/Documents/lsf_monitor_faq.php) 

> [https://hpc.ncsu.edu/Documents/memory.php](https://hpc.ncsu.edu/Documents/memory.php)

Be sure you are using Unix-style EOL. For example, in Notepad++, switch `Windows (CR LF)` to `Unix (LF)` (Edit - EOL Conversion - Unix (LF))

![image](https://media.github.ncsu.edu/user/29171/files/fc5702dd-49d7-4ec4-84a6-65ff58b31fba)

## Stata example

### Basic stata example 

File called `submit.csh` 

~~~
#!/bin/tcsh
#BSUB -W 120                   # amount of time (minutes)
#BSUB -n 4                     # number of cores (are stata18 mp has 4)
#BSUB -R "span[hosts=1]"       #all 4 cores on same node
##BSUB -R "rusage[mem=??GB]"   #Specify maximum memory required
##BSUB -x                      #Use exclusive only if necessary 
#BSUB -J logitfe               # helpful name 
#BSUB -o %J.out
#BSUB -e %J.err
module load stata-are/18
nohup stata-mp -b do code/logitfe-robustness.do &
~~~

At HPC prompt:

`bsub < submit.csh`

Then you can check progress with `bjobs`

### Example running three do-files consecutively

Note no ampersand at end of nohup line so that the cluster will wait until each batch job is completed before starting the next one. (With an ampersand, the cluster will submit the first batch job, then immediately submit the next one without waiting for the first one to complete, and continue through all three jobs.)

File `submit3.csh`

~~~
#!/bin/tcsh
#BSUB -W 120
#BSUB -n 4                     # number of cores (stata-mp has 4)
#BSUB -R "span[hosts=1]"       #all 4 cores on same node
#BSUB -J logitfe
##BSUB -R "rusage[mem=??GB]"   #Specify maximum memory required
##BSUB -x                      #Use exclusive only if necessary 
#BSUB -o %J.out
#BSUB -e %J.err
module load stata-are/18

nohup stata-mp -b do code/dataprep.do 

nohup stata-mp -b do code/logitfe-robustness-estimation.do 

nohup stata-mp -b do code/logitfe-robustness-tabfig.do 

~~~


## Parallel jobs in Stata

See [Using parallel and cmd_list on HPC (Stata)](Using-parallel-and-cmd_list-on-HPC-(Stata)) on this wiki.

