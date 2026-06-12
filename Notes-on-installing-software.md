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
