This page describes the steps to be taken in order to activate the automatic demultiplexing script, which is already running on the phoenix server. 

**NOTE: The details here will change as the automated system is developed further**

For details about what the demultiplexing process entails, see the [[Manual Demultiplexing|Demultiplexing-(Manual)]] section. 

-----
A `cron` job has been set up to run the automatic demultiplexing script:

```bash
scripts$ cat cron/automatic-demultiplex.job
*/15 * * * 4,5,6,7 . /ifs/home/kellys04/.profile; . /ifs/home/kellys04/.bash_profile; /ifs/data/molecpathlab/scripts/automatic-demultiplex.sh >> /ifs/data/molecpathlab/scripts/cron/log/cron.log 2>&1
# run every 15 minutes, 0,15,30,45
# run only on Thurs, Fri, Sat, Sun
```

This will automatically run the script on the days and times described. 

To run the script outside of those timeframes, you should run the command shown there, but point it to your own home directory profile files instead; 


```
. $HOME/.profile; . $HOME/.bash_profile; /ifs/data/molecpathlab/scripts/automatic-demultiplex.sh >> /ifs/data/molecpathlab/scripts/cron/log/cron.log 2>&1

```