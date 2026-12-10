> This page describes GPU jobs under **Slurm**. There is no archived LSF version -- this wiki never documented GPU jobs before the migration. For ordinary CPU jobs, see [Running jobs](Running-jobs). For the migration timeline, see [LSF to Slurm transition](LSF-to-Slurm-Transition).

# Overview

Most work on Hazel uses only CPUs, and the scripts on [Running jobs](Running-jobs) are all you need. Some work -- running or training a machine-learning model, some image and text processing, some simulation -- runs much faster on a GPU. Hazel has GPUs, but you have to ask for one explicitly, and asking correctly is fussier than asking for CPUs.

This page provides an introduction, see HPC's [GPU Jobs with Slurm](https://hpc.ncsu.edu/RunningJobs/Gpu.php) page for more details: [https://hpc.ncsu.edu/RunningJobs/Gpu.php](https://hpc.ncsu.edu/RunningJobs/Gpu.php).

If you are already familiar with the basics of GPU jobs but want to see some examples, go to [Examples of GPU tasks on the HPC](Examples-of-GPU-tasks-on-the-HPC).

**The one thing to know before you start:** a GPU job has four settings that all have to be consistent with each other.

| Setting | What it means |
| --- | --- |
| `--account` | Which of your accounts is charged. GPU work uses a *separate* account from your CPU work. |
| `--partition` | Which group of machines the job runs on. |
| `--qos` | The rule set ("quality of service") applied to the job -- how long it may run, how much it may use. |
| `--gres` | The GPU itself. "GRES" is Slurm's term for a *generic resource*, meaning any hardware that isn't a CPU or memory. You must name the **model** of GPU, not just ask for "a GPU". |

If any two of these disagree, Slurm **rejects the job immediately at submission**. It does not quietly substitute something that would have worked. That is the single biggest difference from asking for CPUs, and most of this page is about getting these four right.

In practice you do not have to weigh all four settings independently. For ordinary GPU work there are only two combinations worth knowing, and this page calls them **lanes**: the **partner lane** and the **general lane**. A lane is a matched set -- a partition, the QOS that goes with it, and the GPU models that QOS allows. Pick the lane first and the rest follows; `--account` is the same either way. What decides the choice is almost always how long your job needs to run: the partner lane is capped at 2 hours, the general lane at 3 days. The next section gives a complete, working script for each.

("Lane" is our own shorthand for that combination, not official Slurm or NCSU terminology -- you will not find it in NCSU's documentation.)

# Two scripts that work

Start from one of these rather than writing a GPU script from scratch. Replace `UNITYID` with your Unity ID (so the account looks like `jsmith_gpu`).

**If your job takes 2 hours or less**, use the partner lane. This is usually the better choice: there is less competition for these machines, and nothing in this QOS marks its jobs as preemptable, so a job that starts should run to completion.

~~~
#!/bin/bash
#SBATCH --job-name=mygpujob
#SBATCH --account=UNITYID_gpu
#SBATCH --partition=gpu_partners
#SBATCH --qos=short_gpu
#SBATCH --gres=gpu:l40s:1
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=8
#SBATCH --nodes=1
### keep time under 02:00:00 for partner lane
#SBATCH --time=01:30:00
#SBATCH --mem=32G
#SBATCH --output=%x.%j.out
#SBATCH --error=%x.%j.err

# Print the GPU you were given. Useful for confirming things worked.
nvidia-smi

# Load your software here -- see the Software page.
# Then run it, e.g.:
#   python myscript.py
~~~

**If your job takes longer than 2 hours** (up to 3 days), use the general lane. Note that the GPU model has to change too -- see the next section for why.

~~~
#!/bin/bash
#SBATCH --job-name=mygpujob
#SBATCH --account=UNITYID_gpu
#SBATCH --partition=gpu
#SBATCH --qos=gpu
#SBATCH --gres=gpu:h100:1
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=8
#SBATCH --nodes=1
#SBATCH --time=12:00:00
#SBATCH --mem=32G
#SBATCH --output=%x.%j.out
#SBATCH --error=%x.%j.err

nvidia-smi

# Load and run your software here.
~~~

Submit either one the same way as any other Slurm job:

~~~
sbatch mygpujob.sh
~~~

The `gpu:l40s:1` in `--gres` reads as "one GPU, of model `l40s`". Change the trailing `1` if you need more than one GPU, up to a limit of 4 (see [Other limits](#other-limits) below).

# Which GPU models you are allowed to ask for

This is the part that catches people out, and it is not covered in NCSU's own documentation.

**Each lane allows a different set of GPU models, and the two lanes are close to opposites.** An `l40s` works only in the partner lane. An `h100` works only in the general lane. So you cannot pick a lane and a GPU model independently -- **choose the lane first (based on how long your job needs to run), then pick a GPU model that lane allows.**

## Reading the limits yourself

Run this at the login prompt:

~~~
sqos -v
~~~

Look at the `GrpTRES` column for the `gpu` and `short_gpu` rows. You will see entries like this:

~~~
QOS        Partitions        MaxWall  ...  GrpTRES
gpu        gpu               3 days        gpu:a10=4
                                           gpu:a30=4
                                           gpu:h100=8
                                           gpu:h200=0
                                           gpu:l40=8
                                           gpu:l40s=0
                                           gpu:rtx_2080=4
short_gpu  gpu_partners      2 hrs         gpu:a100=0
                                           gpu:h100=0
                                           gpu:h200=0
                                           gpu:l40s=20
~~~

Read each line this way:

* **A number above zero means you may use that model**, up to that many at once across everyone sharing the QOS. `gpu:l40s=20` means the partner lane has 20 `l40s` GPUs available to this QOS.
* **A zero means that model is blocked, not unlimited.** This is the counterintuitive one and it is worth reading twice. `gpu:h100=0` in the `short_gpu` row means you may *not* ask for an `h100` in the partner lane. A job that asks for one is rejected.
* **A model that isn't listed at all** has no limit set for that QOS, which is not the same as being available. Stick to models with a number above zero -- those are the ones known to work.

Checking with `sqos -v` yourself is the durable skill here. The specific numbers change as NCSU buys and retires hardware, so treat the table below as a snapshot rather than a permanent fact.

## Snapshot (checked 2026-08-27)

| Lane (partition + QOS) | Max wall time | GPU models you may request | Blocked (`=0`) |
| --- | --- | --- | --- |
| `gpu_partners` + `short_gpu` | 2 hours | `l40s` (20 available) | `a100`, `h100`, `h200` |
| `gpu` + `gpu` | 3 days | `h100` (8), `l40` (8), `a10` (4), `a30` (4), `rtx_2080` (4) | `h200`, `l40s` |

Both lanes require `--account=UNITYID_gpu`. Your ordinary CPU account will not reach either one.

# Seeing what is free right now

Asking for a model that is allowed but currently busy doesn't cause a rejection -- your job just waits. To see what is actually idle before you submit:

~~~
sinfo -N -h -p gpu,gpu_partners -O StateLong:30,Gres:120,GresUsed:120
~~~

That prints one line per GPU machine: its state, the GPUs it has (`Gres`), and the GPUs already in use (`GresUsed`). Nodes listed as `idle` or `mixed` can take a new job; nodes listed as `allocated`, `down`, or `drained` cannot. NCSU also provides a friendlier wrapper, `si --gpus`.

You can do something a bit fancier where you write a wrapper script that checks which GPU type has the most free GPUs at that moment, and then feeds that into your batch script. See [gpu-marker](https://github.com/rpguiteras/HPC/tree/main/gpu-marker) for an example, especially: [convert_pdf_marker.sh](https://raw.githubusercontent.com/rpguiteras/HPC/refs/heads/main/gpu-marker/convert_pdf_marker.sh), which is the wrapper script; [pick_gpu_type.py](https://github.com/rpguiteras/HPC/blob/main/gpu-marker/pick_gpu_type.py) which checks GPU capacity; and [run_marker.sh](https://github.com/rpguiteras/HPC/blob/main/gpu-marker/run_marker.sh), which is the actual `SBATCH` script.

# You get the whole GPU to yourself

You do **not** need to do anything special to avoid sharing a GPU with another user. Asking for `--gres=gpu:l40s:1` hands you one entire physical GPU, isolated from everyone else on that machine.

This is worth stating plainly because it differs from LSF, where GPUs were shared by default and jobs could fail by running out of GPU memory when another user's job landed on the same card. Under Slurm:

* There is no equivalent of LSF's `-gpu "mode=exclusive_process"`, and none is needed.
* You do **not** need `--exclusive`. That flag reserves an entire machine, which for a GPU job means a much longer wait for no benefit.
* **Do not set `CUDA_VISIBLE_DEVICES` yourself.** Slurm sets it for you to point at the GPU you were allocated. Overriding it is a good way to end up pointing at a GPU you don't have.

If you want to confirm this for your own job, the `nvidia-smi` line in the example scripts prints the GPU's memory use and any processes running on it. A clean card shows near-zero memory used and no other processes.

# Other limits

From the same `sqos -v` output, for both GPU lanes:

* At most **4 GPUs per job**.
* At most **12 GPUs at once** across all of your running jobs.
* **One machine per job** (`node=1`). A single job cannot spread across GPUs on two different machines.
* Wall time: **2 hours** in the partner lane, **3 days** in the general lane. Ask for what you need with `--time` -- see [Running jobs](Running-jobs#advice) for how to size requests.

# When a job is rejected

A GPU job that is going to be rejected is rejected *instantly*, at the moment you run `sbatch`, with an error printed to your terminal and no job ID. This is different from a job that submits fine and then sits in the queue -- that one is just waiting for hardware.

If `sbatch` refuses your job, check the four settings against the snapshot table above, in this order:

1. Is `--account` set to `UNITYID_gpu`? It is easy to forget, and your default account will not work.
2. Do `--partition` and `--qos` match a row in the table? `gpu_partners` goes with `short_gpu`; `gpu` goes with `gpu`. They cannot be mixed.
3. Is the GPU model in `--gres` allowed in *that* lane? This is the most common mistake -- most often asking for `l40s` in the general lane, or `h100` in the partner lane.
4. Does `--time` fit under the lane's maximum? Asking for 6 hours in the 2-hour partner lane is a rejection, not a truncation.

The messages Slurm prints are terse. `Invalid account or account/partition combination specified` usually means item 1 or 2; `Requested node configuration is not available` usually means item 3. Either way, the fix is almost always one of the four settings above.

To see which accounts and QOS combinations you personally can use:

~~~
sa --tree
~~~

# After the job runs

Check what your job actually used, so you can size the next one better:

~~~
seff JOBID
~~~

This prints how much of your requested time, memory, and CPU the job used. See [Running jobs](Running-jobs#advice) for more on right-sizing requests. Note that `seff` reports CPU and memory on the host machine -- it does not report how heavily you used the GPU. For that, add `nvidia-smi` calls to your script, or check your software's own logs.

# See also

* [Running jobs](Running-jobs) -- ordinary CPU jobs, `#SBATCH` basics, filename specifiers, and general advice.
* [Examples of GPU tasks on the HPC](Examples-of-GPU-tasks-on-the-HPC) -- worked examples, with links to the scripts.
* [Software](Software) -- loading modules and setting up your own environments.
* [LSF to Slurm transition](LSF-to-Slurm-Transition) -- timeline and the LSF-to-Slurm directive mapping.
* NCSU's [Running Jobs documentation](https://hpc.ncsu.edu/RunningJobs/RunningJobs.php) at [https://hpc.ncsu.edu/RunningJobs/RunningJobs.php](https://hpc.ncsu.edu/RunningJobs/RunningJobs.php).
