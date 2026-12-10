This page collects examples of real work done on Hazel's GPUs. They are meant to be adapted or learned from, not used as-is. For how to request a GPU in the first place, see [Running GPU jobs](Running-GPU-jobs).

# Converting PDFs to Markdown with marker

**What it is for.** [marker](https://github.com/datalab-to/marker) converts PDF documents to Markdown, a plain-text format that is easy to search, edit, or give to a language model. We use it on academic economics papers, where it keeps the headings, equations, tables, and figures that simple text extraction tends to garble or drop. It uses machine-learning models to read each page, which is why it needs a GPU.

We built this with a focus on "born-digital" PDFs (files created on a computer, such as a journal article or a working paper) and on getting the text and math right. It might not be the right tool for true scans of paper documents, or if your priority is extracting data from tables.

**How it works.**

1. A setup script, run once on a login node, installs marker and downloads its models. The compute nodes have no internet access, so everything has to be in place before a job starts.
2. To convert a paper, you run a wrapper script on a login node and give it the PDF. It counts the pages to estimate the time and memory needed, picks a partition and a type of GPU, and submits a Slurm job. Given several PDFs, it submits one job for each.
3. The job runs marker on the GPU, checks that the conversion really worked, and saves the Markdown file next to the original PDF.

**Scripts and details.** See [README_marker_hpc.md](https://github.com/rpguiteras/HPC/blob/main/gpu-marker/README_marker_hpc.md) in the HPC repository. It describes each script, what to change for your own account or a different program, and the lessons we learned along the way, most of which apply to any GPU job on Hazel.
