See HPC page: [https://hpc.ncsu.edu/Documents/CopyFiles.php](https://hpc.ncsu.edu/Documents/CopyFiles.php)

# Windows

## File transfer to OIT Research Storage

This is much easier because you can mount this as a windows drive, you just have to be on the NCSU physical network (not wireless) or use the NCSU VPN.

https://research.oit.ncsu.edu/docs/storage/access/mount/windows/

I have had success with "SMB mount path" provided in the Research Storage Manager

https://research.oit.ncsu.edu/research-storage#allocations

For example
`\\rs.oit.ncsu.edu\rs1\researchers\r\rpguiter` 

You can get to this from the HPC CLI with 

`cd /rs1/researchers/j/jbdoe`

for example

`cd /rs1/researchers/r/rpguiter`

see https://research.oit.ncsu.edu/docs/storage/access/hpc/

## File transfer to HPC storage

### GUIs

HPC recommends Globus: [https://hpc.ncsu.edu/Documents/CopyFiles.php#globus](https://hpc.ncsu.edu/Documents/CopyFiles.php#globus)

You can also use WinSCP, but HPC demands that you re-authenticate repeatedly, so this is not so convenient.

[https://oit.ncsu.edu/campus-it/web-services/unity-file-space/winscp/](https://oit.ncsu.edu/campus-it/web-services/unity-file-space/winscp/)

### Terminal

See [https://hpc.ncsu.edu/Documents/CopyFiles.php#sftp](https://hpc.ncsu.edu/Documents/CopyFiles.php#sftp) 

# Mac

Have not tested with Mac.
