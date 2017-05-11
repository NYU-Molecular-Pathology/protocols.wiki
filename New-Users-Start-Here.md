# Getting an HPC Account
All data-processing takes place on phoenix, the NYULMC High Performance Computing cluster. Follow the instructions here in order to get an account: 

https://genome.nyumc.org/hpcf/wiki/Manual:Cluster_User_Guide#Requesting_Access_to_the_Cluster

Email the information specified to the HPC admins at `#hpc_admins@nyumc.org`



# Logging Into the Cluster 

It is advised that all users review the official HPC setup and usage guide:

https://genome.nyumc.org/hpcf/wiki/Manual:Cluster_User_Guide#Setting_Up

## Windows
If you are using Windows, you can log into the cluster over [ssh](https://en.wikipedia.org/wiki/Secure_Shell) using [PuTTY](http://www.chiark.greenend.org.uk/~sgtatham/putty/latest.html). 
- The easiest way to install PuTTY is the [.msi](https://the.earth.li/~sgtatham/putty/latest/w32/putty-0.68-installer.msi) installer. 
  - However, some of the lab computers will not allow this; if that is the case for you, then download the .exe files for the required programs ([putty.exe](https://the.earth.li/~sgtatham/putty/latest/w32/putty.exe) and [puttygen.exe](https://the.earth.li/~sgtatham/putty/latest/w32/puttygen.exe). Or, get them all in the [.zip](https://the.earth.li/~sgtatham/putty/latest/w32/putty.zip)).
- make sure to generate your public and private ssh keys with `puttygen` as described [here](https://genome.nyumc.org/hpcf/wiki/Manual:Cluster_User_Guide#Generating_an_SSH_Key_Pair_Using_PuTTYgen) and save the files to your personal drive.

When you log in with PuTTY, be sure to set your Authentication to use the ssh key you generated, and Save you session configuration for later usage.

![putty_config](https://cloud.githubusercontent.com/assets/10505524/25639851/6e17b1d2-2f5b-11e7-82fe-465689329c7d.PNG)

![putty_auth](https://cloud.githubusercontent.com/assets/10505524/25639857/76ef459a-2f5b-11e7-9465-ec6265542b84.PNG)

Once your logged in, it should look like this:

![putty_terminal](https://cloud.githubusercontent.com/assets/10505524/25639862/7dd519de-2f5b-11e7-8086-c67af1d79e62.PNG)

## Mac
If you are using OS X (macOS), you can use the built-in Terminal. 
- generate your ssh key as described [here](https://genome.nyumc.org/hpcf/wiki/Manual:Cluster_User_Guide#Generating_an_SSH_Key_Pair_on_a_Unix-like_System)
- log in with `ssh`, using the following command in the Terminal:

```bash
ssh <your_username_here>@phoenix.med.nyu.edu
```

<img width="698" alt="screen shot 2017-04-20 at 2 02 54 pm" src="https://cloud.githubusercontent.com/assets/10505524/25245388/39db4538-25d2-11e7-802c-b28445746adb.png">

# Transferring Files to the Cluster
## Windows
### WinSCP
You can use a program like [WinSCP](https://winscp.net/eng/download.php) to easily transfer files to the cluster (download copied [here](https://github.com/stevekm/useful-bins/tree/master/WinSCP) as well). 

Note that you will need to use the ssh key you generated with PuTTY previously.

After installing WinSCP, you can set up your connection to phoenix:
![winscp_login](https://cloud.githubusercontent.com/assets/10505524/25639434/e9bdaf78-2f59-11e7-8a16-019a9cb08832.PNG)
- first, set the Authentication and Directory options under 'Advanced'

![winscp_dirs](https://cloud.githubusercontent.com/assets/10505524/25639509/1fd6d8be-2f5a-11e7-86e8-165da0b08ebe.PNG)

![winscp_auth](https://cloud.githubusercontent.com/assets/10505524/25639523/2ca607f4-2f5a-11e7-9ef8-62e946fe482e.PNG)

- then Save the connection for future use

- if you see a message like this, just click 'Yes'

![winscp_alert](https://cloud.githubusercontent.com/assets/10505524/25639590/749e4558-2f5a-11e7-887c-48675ef795ec.PNG)

If you got it set up right, it should look like this:

![winscp_window](https://cloud.githubusercontent.com/assets/10505524/25639416/d5579c74-2f59-11e7-9c9e-1e0936ac98f9.PNG)

## Mac
### CyberDuck

Assuming you've already got your [HPC account set up](https://genome.nyumc.org/hpcf/wiki/Manual:Cluster_User_Guide#Setting_Up), you should set up your [CyberDuck](https://cyberduck.io/?l=en) with a bookmark to phoenix. This will make it easier for you to access files on the server. It should look like this:

<img width="642" alt="screen shot 2017-03-25 at 5 36 15 pm" src="https://cloud.githubusercontent.com/assets/10505524/24327685/b740cea8-11a5-11e7-981c-ca0331f10d03.png">

## More Download Locations
Some more downloads for commonly used desktop software can be found [here](https://github.com/stevekm/useful-bins).

# Setting up Python
Many of our scripts use Python version 2.7. However, the current default version of Python for users on phoenix is 2.6. In order to ensure that the correct version of Python is being used, users should add the entry `module load python/2.7` to their `~/.bashrc` file (create it if it doesn't already exist), and make sure that `~/.bashrc` is being loaded by the file `~/.bash_profile`. 

Run this simple script to accomplish all of these things:
```
/ifs/data/molecpathlab/scripts/setup_user_python.sh
```
After running the script, you will need to completely exit from your terminal session, and log back in. After you've logged back in, run this command to verify that you're using Python version 2.7 or 2.7.3:
```
python --version
```