> **Archived: LSF-era instructions.** NCSU is retiring LSF by Dec 16-17, 2026 in favor of Slurm (both schedulers run in parallel until then). This page is preserved for users still working with LSF during the transition. For current instructions, see [Using parallel and cmd_list on HPC (Stata)](Using-parallel-and-cmd_list-on-HPC-(Stata)). For the migration timeline and guidance on which scheduler to use, see [LSF to Slurm transition](LSF-to-Slurm-Transition).

User-written `parallel` and `cmd_list` are convenient ways to take advantage of HPC's parallel computing capacity in Stata.

Vega Yon GG, Quistorff B. parallel: A command for parallel computing. The Stata Journal. 2019;19(3):667-684. doi:10.1177/1536867X19874242

Note that all this is preliminary and could be incorrect, we are learning-by-doing.

Combining `parallel` with LSF arrays is likely the most effective way to take advantage of the HPC's capacity. See the [Wiki page on arrays](https://github.com/rpguiteras/HPC/wiki/LSF-Using-arrays-to-speed-up-multiple-jobs) (archived).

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

4. Figure out how much time, how many cores, how much memory, etc., you will need, and then request a reasonable upper bound. Jobs requesting more resources (time, cores, memory) will wait longer in the queue. All HPC machines have at least 16 cores, most have at least 32, and the maximum is 64. All HPC machines have at least 125 GB of memory. All HPC queues allow jobs of up to 96 hours. Jobs of more than 96 hours are assigned to the "long" queue and may get lower priority. 

    You should request slightly _less_ than the maximum capacity of a machine just to be on the safe side. For example, as noted [here](https://hpc.ncsu.edu/Documents/memory.php), the OS uses some memory so, for example, if you want to be sure your job will fit on a 128GB machine you should request no more than 120GB. If you are going to be using close to the full capacity of a machine you should use the `-x` ("exclusive") option in your csh file -- see ["When to use -x"](https://hpc.ncsu.edu/Documents/memory.php).

5. Edit your do-file to use `parallel` or `cmd_list`. `parallel` and `cmd_list` will usually run fastest using one core per task. As a simple example using `cmd_list` to divide many versions of the same simulation with different parameters across 32 tasks (`parallel initialize 32`), using one core per task (`processors(1)` argument of `cmd_list`):

~~~~
parallel initialize 32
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
cmd_list run, parallel processors(1)
~~~~

In fact, the `processors(1)` argument of `cmd_list` is often not necessary since that is the default and is usually fastest. 

If, for example, you were on a 32-core machine and knew that you only had 16 tasks, you could specify:

~~~~
parallel initialize 16
.....
cmd_list run, parallel processors(2)
~~~~

This would run 16 instances of 2-core Stata-MP, using all 32 cores. The default of 1 core per task would only use 16 of the 32 available cores.

6. Edit your .csh file accordingly.

See point #1 under "General" below about the need for consistency between the resources (esp., number of processors) you request in your .csh file and the parameters you pass to `parallel` in your do-file.


# Example .csh file 

For a do-file that creates 32 parallel tasks using 1 core each, or 16 parallel tasks using 2 cores each, etc.:

~~~~

#!/bin/tcsh
## use *two* hashes (##) for comments
## one hash (#) will be read as a bsub parameter
#BSUB -W 600                   ## maximum runtime MMMM (minutes) or HH:MM (hours:minutes)
## number of cores -n must be >= num tasks * processors per task in do-file
#BSUB -n 32                    ## number of cores 
#BSUB -R "span[hosts=1]"       ## all cores on same node
#BSUB -J simulation            ## convenient name for .out and .err
#BSUB -R "rusage[mem=16GB]"   ## Specify maximum memory required

#BSUB -o %J.out
#BSUB -e %J.err

module load stata-are/18.5

nohup stata-mp -b do code/sim-twostep-simulate.do 

~~~~



# Notes and comments

## General

1. You need to check that the way you set up `parallel` in your do-file is consistent with your .csh file. As noted in the example `.csh` file above, it is especially important that your .csh file requests as many cores (`#BSUB -n [num_cores]`) as the number of tasks (`parallel initialize [num_tasks]`) times number of nodes per task (`processors([proc_per_task])` argument of `cmd_list` or `parallel`) specified in your do-file.

2. You _should_ set the number of child processes explicitly in the do-file, through a call to `parallel initialize`. Using `parallel`'s default value of max(floor(num_processors*0.75),1) is not appropriate on a cluster machine.

3. It's a good idea to test simplified mini-examples locally (i.e., not on the HPC), then test the same simplified mini-example on the HPC, and only then run your full-fledged task.

    However, keep in mind that your local PC's specs are not the same as the HPC, so you will need to make sure that, when you are testing locally, you are setting the parameters for `parallel` in a way that works with your PC. (For example, probably your PC has fewer cores than the HPC.) You might be able to handle this using the `cret` locals so that Stata can figure out where it is, and then some if-then statements to define the parameters for parallel. 

4. When deciding on the maximum runtime to request, the tradeoffs are 

  - If you ask for too little time and run out of time, your job stops in whatever incomplete state it is at that moment and you may lose _all_ your results.

  - The more time you ask for, the longer you will have to wait in the queue for your job to be run.

  - All HPC machines allow jobs of up to 96 hours (5760 minutes). If you request more time, your job will be assigned to the `long` queue and have access to fewer machines. This will usually make your wait time longer.

5. It's a good idea to keep a copy of one of the child log-files generated by `parallel`, just so you can check if needed, for example if you get an error or strange result. For example:

~~~~
loc child_num 1

cap copy "`c(tmpdir)'/__pll`r(pll_id)'_do000`child_num'.log" ///
   "archive/log/`name_log' - child`child_num' `archive_suff'.log" ///
   , replace
~~~~

## Distributed memory

  It is also possible to allow your tasks to be assigned to different nodes, using what is called "distributed memory." This should make your wait shorter. However, as of October 2023 this is not advised when using Stata with `parallel` and `cmd_list`. Essentially, Stata will not realize that it should look for the other nodes and will start all tasks on the first node. This will take up more memory / CPU than the node is expecting and can slow down other users.


# More examples 

## Relatively short cmd_list job (20 minutes)

.csh file `submit-simulation-onehost-test.csh`:
~~~~
#!/bin/tcsh

## use *two* hashes (##) for comments
## one hash (#) will be read as a bsub parameter

## previous runs of 16 tasks, 2 cores each, 100 reps, 300-350 groups, 30-35 n_g:
##   requested 32 cores, 10 hours, without specifying memory 
##     waited 27 minutes in queue, took 28 minutes to run, max memory 7 GB
##   requested 32 cores, 1 hour, 12 GB memory
##     waited 5 minutes in queue, took 20 minutes to run, max memory 7 GB

#BSUB -W 1:00                   ## maximum runtime HH:MM (hours:minutes) or MM (minutes)
                                ## most queues have limit of 96H (96:00, or 5760 minutes)
#BSUB -n 32                     ## number of cores 
#BSUB -R "span[hosts=1]"        ## all cores on same node
#BSUB -J simulationOneHostTest  ## recognizable name for bjobs queries
#BSUB -R "rusage[mem=12GB]"     ## Specify maximum memory required

#BSUB -o hpc_out/%J.out
#BSUB -e hpc_out/%J.err


module load stata-are/18.5

nohup stata-mp -b do code/sim-twostep-simulate-test.do 

~~~~

Key parts of do-file `sim-twostep-simulate-test.do`:
~~~~
// number of parallel processes
loc numParallelTasks 16 
loc numCoresPerTask 2

parallel initialize `numParallelTasks'

// clear any leftover cmd_list
cmd_list clear

// accumulate commands for cmd_list
forvalues num_groups = `num_groups_levels' {
  forvalues rho_10 = `rho_10_values' {
    forvalues pi1_10 = `pi1_10_values' {
      forvalues n_g = `n_g_levels' {
        loc rho = `rho_10'/10 
        loc pi1 = `pi1_10'/10
        cmd_list add: simulate_twostep,  num_reps(`num_reps') ///
                           num_groups(`num_groups') n_g(`n_g') ///
                           rho(`rho') ///
                           beta1(`beta1') beta2(`beta2') ///
                           pi1(`pi1') ///
                           `testing'                   
      } // end loop over n_g 
    } // end loop over pi1  
  } // end loop over rho                  
} // end loop over num_groups 

cmd_list view 

// cmd_list executes in parallel 
cmd_list run , parallel processors(`numCoresPerTask') 

~~~~

## Longer cmd_list job (8 hours)


.csh file `submit-simulation-onehost.csh`:
~~~~
#!/bin/tcsh

## use *two* hashes (##) for comments
## one hash (#) will be read as a bsub parameter

## previous runs: 
##  36 different simulations, 500 reps each
##   in -cmd_list-: 8 parallel tasks, 4 cores per task
##  num groups: 300, 350, 400; hh per group 30, 35, 40
##   requested 24H, 32 cores, memory not specified 
##     waited 25 minutes, ran in 7 hours, max memory 7GB

#BSUB -W 23:59                  ## maximum runtime (minutes or HH:MM)
#BSUB -n 32                     ## number of cores 
#BSUB -R "span[hosts=1]"        ## all cores on same node
#BSUB -J simulationOneHost      ## recognizable name for bjobs queries
#BSUB -R "rusage[mem=16GB]"     ## Specify maximum memory required
#BSUB -o hpc_out/%J.out
#BSUB -e hpc_out/%J.err

module load stata-are/18.5

nohup stata-mp -b do code/sim-twostep-simulate.do 
~~~~

Key parts of do-file `sim-twostep-simulate.do`:
~~~~
// number of parallel processes
loc numParallelTasks 8 
loc numCoresPerTask 4

parallel initialize `numParallelTasks'

// clear any leftover cmd_list
cmd_list clear

// accumulate commands for cmd_list
forvalues num_groups = `num_groups_levels' {
  forvalues rho_10 = `rho_10_values' {
    forvalues pi1_10 = `pi1_10_values' {
      forvalues n_g = `n_g_levels' {
        loc rho = `rho_10'/10 
        loc pi1 = `pi1_10'/10
        cmd_list add: simulate_twostep,  num_reps(`num_reps') ///
                           num_groups(`num_groups') n_g(`n_g') ///
                           rho(`rho') ///
                           beta1(`beta1') beta2(`beta2') ///
                           pi1(`pi1') ///
                           `testing'                   
      } // end loop over n_g 
    } // end loop over pi1  
  } // end loop over rho                  
} // end loop over num_groups 

cmd_list view 

// cmd_list executes in parallel 
cmd_list run , parallel processors(`numCoresPerTask') 

~~~~


# Troubleshooting and common errors 

`parallel` creates some temporary files and directories in your system `TMPDIR`. These can accumulate and cause errors, for example if you use all the disk space available to you in your `TMPDIR`. If this occurs, `parallel` may exit without alerting you to an error:

~~~~
file [tempdir path]/__pllmqbfjc9nz1_tmpdir0001/St17064.000017 could not be opened

captured error running (myTwoStepBootstrap, num_boot_reps(1000) num_groups(300) n_g(40) 
rho(.2) beta1(4) beta2(1) pi1(.6) bconly), posting missing values   
~~~~

To check the location of your system `TMPDIR` you can type

    echo $TMPDIR

at the terminal prompt or add

    di "`c(tmpdir)'"

to your Stata do-file and inspect the results in your log-file.

To erase these temporary files, use `parallel clean` as discussed in the `parallel` help files. For example, adding 

    parallel clean, event(`r(pll_id)')

to your do-file after the call to `parallel` will remove the temporary files from this particular call to `parallel`. To remove all temporary files from all previous calls to `parallel`, enter

    parallel clean, all

See the `parallel` helpfile for a more detailed discussion.
