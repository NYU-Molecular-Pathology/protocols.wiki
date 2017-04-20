Next-Gen Sequencing outputs raw base call files (.bcl) for each lane in the flow cell. These need to be converted into [FASTQ format](https://en.wikipedia.org/wiki/FASTQ_format) (.fastq) and the reads for each sample separated. This process is called 'demultiplexing'. 

# Setup

If you don't already have an HPC account, refer to the [New User's Page](New-Users-Start-Here.md).

You will first need to have an account on the NYULMC HPC cluster as per the instructions here: 

https://genome.nyumc.org/hpcf/wiki/Manual:Cluster_User_Guide#Setting_Up 

If you are using Windows, you can log into the cluster over [ssh](https://en.wikipedia.org/wiki/Secure_Shell) using [PuTTY](http://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html). 

You should also be familiar with accessing the phoenix server from your system using either Terminal (Mac/Linux) or PuTTY (Windows).