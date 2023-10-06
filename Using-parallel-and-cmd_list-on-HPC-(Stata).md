User-written `parallel` and `cmd_list` are convenient ways to take advantage of HPC's parallel computing capacity in Stata.

Vega Yon GG, Quistorff B. parallel: A command for parallel computing. The Stata Journal. 2019;19(3):667-684. doi:10.1177/1536867X19874242

Note that all this is preliminary and could be incorrect, we are learning-by-doing.

# Basic steps

1. Read the [readme](https://github.com/gvegayon/parallel#readme) for parallel to get familiar with it. The [paper](https://doi.org/10.1177/1536867X19874242) is helpful if you want more details.

2. Install the latest version of `parallel`, which includes `cmd_list`. 

~~~~
    net install parallel, from(https://raw.github.com/gvegayon/parallel/master/) replace
    mata mata mlib index
~~~~

  Note that earlier versions of `parallel`, such as the version available through SSC, do not include `cmd_list` and do not incorporate many bug fixes.

3. Learn generally about parallel jobs on the HPC:

    https://hpc.ncsu.edu/Documents/paralleljobs.php and the documentation linked there.

    Especially useful are

    The [video](https://www.youtube.com/watch?v=0kGMP3JJkSw) from the Parallel Jobs module of the Basic HPC Workshop: https://www.youtube.com/watch?v=0kGMP3JJkSw

    Quickstart Tutorial Step 6: https://hpc.ncsu.edu/Guide/step6.php

    [Template for creating an LSF batch script](https://hpc.ncsu.edu/Documents/lsf_template.php): https://hpc.ncsu.edu/Documents/lsf_template.php

4. Figure out how many cores, how much memory, etc., you will need. Note that each instance of ARE's Stata-MP uses 4 cores, so to run P processes in parallel you will need Px4 cores. This may affect which HPC node you can use, etc.

5. Edit your do-file to use `parallel` or `cmd_list`. As a simple example using `cmd_list` to divide many versions of the same simulation with different parameters among 8 instances of Stata:

~~~~
parallel initialize 8
forvalues n_g = 20(5)40 {
  forvalues num_groups = 200(50)400 {
    forvalues rho = 0.0(0.1)0.5 {
      forvalues pi1 = 0.2(0.2)1.0 {
        cmd_list add: simulate_twostep,  num_reps(`num_reps') ///
                           num_groups(`num_groups') n_g(`n_g') ///
                           rho(`rho') ///
                           beta1(`beta1') beta2(`beta2') ///
                           pi1(`pi1')  
      } // end loop over pi1  
    } // end loop over rho
  } // end loop over num_groups
} // end loop over n_g
cmd_list run, parallel
~~~~

6. Edit your .csh file accordingly.

    Note that the Super Quick-Start Guide says: 

    "If you know your job is multithreaded or takes a lot of memory, make sure the job is confined to a single node that is not being shared with others. This can be done by specifying hosts=1 and using the exclusive option:"

~~~~
#BSUB -R span[hosts=1]
#BSUB -x
~~~~

  This was also the advice of the HPC help desk when asking about a job using 8 instances of 4-core Stata-MP, i.e., 32 cores total.

  However, you may have to wait a while in the HPC queue before your job runs, since you will be asking for many cores to be available on one node (`-R span[hosts=1]`) and if you specify `-x` you will take the whole node. If, while your job is pending, you check the expected wait time (`bjobs -l JOBID`) it may tell you to expect to wait several days. This has not turned out to be the case, usually the wait is less than an hour.

# Example .csh file 

For a do-file that creates 8 parallel tasks in 4-core Stata-MP

~~~~

#!/bin/tcsh
## use *two* hashes (##) for comments
## one hash (#) will be read as a bsub parameter
#BSUB -W 600                   ## maximum runtime (minutes)
#BSUB -n 32                    ## number of cores (4-core stata-mp uses 4 *per instance*)
#BSUB -R "span[hosts=1]"       ## all cores on same node
#BSUB -x                       ## Per HPC QSG 6, use exclusive option
#BSUB -J simulation            ## convenient name for .out and .err
##BSUB -R "rusage[mem=??GB]"   ## Specify maximum memory required

#BSUB -o %J.out
#BSUB -e %J.err

module load stata-are/18

nohup stata-mp -b do code/sim-twostep-simulate.do 

~~~~



# Notes and comments

## General

1. You need to check that the way you set up `parallel` in your do-file is consistent with your .csh file.

2. It's a good idea to test simplified mini-examples locally (i.e., not on the HPC), then test the same simplified mini-example on the HPC, and only then run your full-fledged task.

    However, keep in mind that your local PC's specs are not the same as the HPC, so you will need to make sure that, when you are testing locally, you are setting the parameters for `parallel` in a way that works with your PC. (For example, probably your PC has fewer cores than the HPC.) You might be able to handle this using the `cret` locals so that Stata can figure out where it is, and then some if-then statements to define the parameters for parallel. 

3. When deciding on the maximum runtime to request, the tradeoffs are 

  - If you ask for too little time and run out of time, your job stops in whatever incomplete state it is at that moment.

  - The more time you ask for, the longer you will have to wait in the queue for your job to be run.


## Distributed memory

  It is also possible to allow your tasks to be assigned to different nodes, using what is called "distributed memory." This should make your wait shorter. 

HPC support advises against this and the HPC help has a couple of notes of caution:

https://hpc.ncsu.edu/Documents/LSF.php#sample

> Verify that an application can be run in distributed memory (across multiple nodes) before leaving out this [instruction that says only use one node].

https://hpc.ncsu.edu/Documents/lsf_submit_faq.php#nprocs

> Distributed memory jobs: If a program is documented to be able to run in distributed memory or to be using MPI, it may be run with many cores and distributed over several nodes. The optimal number of cores and nodes is highly dependent on not only the software but the problem size.

The reasoning is explained at around 11:45 of this tutorial video: https://youtu.be/0kGMP3JJkSw?si=xhVtw8oeKfU75ooY&t=705

I (rpg) don't really understand why HPC recommends against distributed memory for Stata-MP, because with `cmd_list` each instance of Stata is running completely independently, it should not be a problem if they are on different nodes. 

To allow the tasks to be assigned to different nodes, use the `BSUB -R span[ptile=coresPerNode]`.

See the discussion under "Script for specifying threads per MPI task for high core-count jobs" here: https://hpc.ncsu.edu/Documents/hybridjobs.php

  Below is a .csh file for the simple `cmd_list` example above using distributed memory. Again, this is *not* recommended by HPC.

~~~~
#!/bin/tcsh
## use *two* hashes (##) for comments
## one hash (#) will be read as a bsub parameter
#BSUB -W 600                   ## maximum runtime (minutes)
#BSUB -n 32                    ## number of cores (each instance of stata-mp uses 4)
#BSUB -R span[ptile=4]         ## use 4 cores for each thread (8 threads requested by parallel) 
## ptile * number of instances requested by parallel must equal number of cores (-n)
#BSUB -J simulation            ## convenient name for .out and .err
##BSUB -R "rusage[mem=??GB]"   ## Specify maximum memory required
#BSUB -o %J.out
#BSUB -e %J.err

module load stata-are/18

nohup stata-mp -b do code/sim-twostep-simulate.do 

~~~~

