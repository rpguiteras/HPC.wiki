[https://hpc.ncsu.edu/Software/Software.php](https://hpc.ncsu.edu/Software/Software.php)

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

# Notes on installing software

Set pip and conda installation directories to share, home will fill up quickly

https://hpc.ncsu.edu/Software/Apps.php?app=Conda



https://hpc.ncsu.edu/Software/python_cache_directory.php

~~~
mkdir -p /share/$GROUP/$USER/pip/cache
pip config set global.cache-dir "/share/$GROUP/$USER/pip/cache"
~~~

https://hpc.ncsu.edu/Storage/Quotas.php

Even so some programs may try to cache files in `$HOME`

For Rust cache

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