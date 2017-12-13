Lab directories which are mounted by PI's desktop PC's are stored in MCIT storage, which is not directly accessible from the phoenix HPC. The only location which can mount both HPC and MCIT storage locations is `hpc-vm0`. To transfer data between these two, the following steps must be taken:

- contact HPC admins to get an account on hpc-vm0

- make sure the public ssh key from the system you wish to log in from is included in the `~/.ssh/authorized_keys` file for your account on hpc-vm0. Thus, if you want to log in from phoenix, you need to have your phoenix public ssh key in the `authorized_keys` file on hpc-vm0. The same goes for desktop login.

- log from the terminal using ssh:

```
$ ssh ${USER}@hpc-vm0.med.nyu.edu -A
``` 

- mount the desired MCIT storage location

```
$ mount mnt/research.nyumc.org/research/smith-research-lab/
```

Now, the `mnt` directory at the location where you ran the command will contain the path to the MCIT storage

# MCIT Location Paths

Note that the path to a location on MCIT storage can be written different ways, depending on the protocol being used to access it. The following are equivalent:

- `smb://research.nyumc.org/research/smith-research-lab`: The Windows & Mac desktop shared directory path

- `\\research.nyumc.org\research\smith-research-lab`: Windows domain path (??)

- `mnt/research.nyumc.org/research/smith-research-lab/`: Linux mount path