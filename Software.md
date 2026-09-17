Start here: [https://hpc.ncsu.edu/Software/Software.php](https://hpc.ncsu.edu/Software/Software.php)

If you want to install software, go here next: [https://hpc.ncsu.edu/Software/install_faq.php](https://hpc.ncsu.edu/Software/install_faq.php) 

# Software available by default

[https://hpc.ncsu.edu/Software/Software.php#staff](https://hpc.ncsu.edu/Software/Software.php#staff)

Popular economics programs include Julia, Mathematica, MATLAB, Python, R and SAS. Many of these have pages with program-specific advice and templates, for example:

* Matlab: https://hpc.ncsu.edu/Software/Apps.php?app=MATLAB

* R: https://hpc.ncsu.edu/Software/Apps.php?app=R

* Python: https://hpc.ncsu.edu/Software/Apps.php?app=Python

Stata 18.5 and 19.5 are available to ARE - access can be requested through an [access form](https://docs.google.com/forms/d/e/1FAIpQLScApRlOKLNAXAceAmeRzMEHZWjOjWucI2-hEtYZE7oMQZoWAg/viewform). See [https://github.com/rpguiteras/HPC/wiki/Stata-on-the-HPC](https://github.com/rpguiteras/HPC/wiki/Stata-on-the-HPC) for Stata-specific advice.

# User-installed software

Overview: [https://hpc.ncsu.edu/Software/Software.php#user](https://hpc.ncsu.edu/Software/Software.php#user)

More detailed guidance for installing software: [https://hpc.ncsu.edu/Software/install_faq.php](https://hpc.ncsu.edu/Software/install_faq.php)

Conda is an open source package management system that can be used on HPC:

[https://hpc.ncsu.edu/Software/Apps.php?app=Conda](https://hpc.ncsu.edu/Software/Apps.php?app=Conda)

# Adding modules and packages 

HPC software may "live" in a place where you do not have write permissions. This can make it difficult to add non-standard modules or packages.

For an example of how to address this in Stata, see [User-Written Commands](https://github.com/rpguiteras/HPC/wiki/Stata-on-the-HPC#user-written-commands) on the [Stata on the HPC](https://github.com/rpguiteras/HPC/wiki/Stata-on-the-HPC) page. Similar workarounds may be necessary for other programs -- examples would be welcome.

Be sure to check the HPC resource page for the program you are using. For example, the [HPC R page](https://hpc.ncsu.edu/Software/Apps.php?app=R) discusses installing R packages through Conda (the method they recommend) or `install.packages`.

# Do not use your home directory for applications or modules

Your `home` directory has constraints on space (15 GB) *and* number of files (10,000). It is very easy to run into either or both of these constraints. See [Home Directory Quota](https://hpc.ncsu.edu/Storage/Quotas.php) for a more detailed explanation: https://hpc.ncsu.edu/Storage/Quotas.php

There are two key things you need to do to avoid this problem:

First, install software to `usrapps`. See [https://hpc.ncsu.edu/Storage/Storage.php#usrapps](https://hpc.ncsu.edu/Storage/Storage.php#usrapps)

Second, set your pip and conda caches to `share`.

Conda: see ["Loading and initializing Conda"](https://hpc.ncsu.edu/Software/Apps.php?app=Conda#loading) at https://hpc.ncsu.edu/Software/Apps.php?app=Conda#loading

Pip: see ["Prevent pip and Python from filling up your home directory"](https://hpc.ncsu.edu/Software/Apps.php?app=Python#pip-cache) at https://hpc.ncsu.edu/Software/Apps.php?app=Python#pip-cache

https://hpc.ncsu.edu/Software/python_cache_directory.php

~~~
mkdir -p /share/$GROUP/$USER/pip/cache
pip config set global.cache-dir "/share/$GROUP/$USER/pip/cache"
~~~


Even so, some programs may try to cache files in `$HOME` and these may require some searching for a solution.

For example, Rust cache

https://stackoverflow.com/a/62801744

Before installing rust

~~~
export CARGO_HOME=/path/to/your/custom/location
export RUSTUP_HOME=/path/to/your/custom/location
export PATH=$PATH:$CARGO_HOME/bin
source ~/.bashrc
~~~

for `puccinialin `

`export XDG_CACHE_HOME="/path/to/your/large/storage/dir"`