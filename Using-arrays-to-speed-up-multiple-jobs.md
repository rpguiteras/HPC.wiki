# Basics

You will likely reduce turnaround time if you can break up jobs into small pieces. That is, it is easier for the cluster to schedule many small jobs rather than a few large jobs. For example, rather than request one block of 32 cores for 24 hours, you will find your jobs scheduled more quickly if you request 96 separate blocks of 4 cores for 2 hours each.

LSF [arrays](https://www.hpc.dtu.dk/?page_id=1434) can help you accomplish this. 

Here are two useful help pages:

https://hpc.ncsu.edu/Documents/lsf_scripts.php

https://www.hpc.dtu.dk/?page_id=1434

# Stata example

See the files in [`HPC/arrays`](https://github.com/rpguiteras/HPC/tree/6fc69169ab518fe941a838dbc907fa798f6ba56a/arrays): https://github.com/rpguiteras/HPC/tree/6fc69169ab518fe941a838dbc907fa798f6ba56a/arrays

In this example, we run 27 simulations with different parameters. Each simulation is split up into 64 pieces.

First, `sim-menzel-bsbc-create-index.do` creates an index file, `sim-menzel-bsbc-index.dta`, with 64 rows per simulation, with the variables containing the parameter values for that simulation including a randomization seed. We use the same set of 64 seeds for all simulations. We obtained these from https://www.random.org/integers/, drawing uniformly from integers in the range 1 to 1,000,000,000. Because these are drawn with replacement, there is a small (6.556e-07 [?](https://en.wikipedia.org/wiki/Birthday_problem)) chance of a repeat, so quickly check that the seeds are unique. (Why do we do it this way? To avoid the errors mentioned here: [R - set seed](https://www.stata.com/manuals/rsetseed.pdf).)

Second, we write simulation do-file [`simulate-index.do`](https://github.com/rpguiteras/HPC/raw/refs/heads/main/arrays/sim-menzel-simulate-index.do) to be called with an argument "`index`", which indicates which row of `index.dta` to be read for the parameters for that particular simulation.

Third, we write the `.csh` files [`array-index.csh`](https://raw.githubusercontent.com/rpguiteras/HPC/refs/heads/main/arrays/sim-Menzel-array-index.csh) and [`array-index-item.csh`](https://github.com/rpguiteras/HPC/raw/refs/heads/main/arrays/sim-Menzel-array-index-item.csh). The first sets the parameters for each simulation (here, 4 cores on one host, up to 3 hours, up to 4 gb memory) and calls the second. The second contains the actions for the simulation.

We submit this array of jobs on the cluster as usual:

`bsub < array-index.csh`

# Note on using arrays in Stata with `parallel`

The fact that many jobs may be run at the same instant (within the same second) can cause errors when using `parallel`. See this issue on the `parallel` GitHub page:

https://github.com/gvegayon/parallel/issues/113

An ado-file with suitably modified code is here: [`sim_menzel_wrapper_parallel.ado`](https://raw.githubusercontent.com/rpguiteras/HPC/refs/heads/main/arrays/sim_menzel_wrapper_parallel.ado)


