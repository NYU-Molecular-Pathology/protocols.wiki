First, change to the directory holding the IonTorrent analysis reporting pipeline

```
cd /ifs/data/molecpathlab/IonTorrent_reporter/pipeline
```

Check for the latest runs

```
code/get_server_run_list.sh
```

### Sample Sheet Method
If you want to process several runs easily, you can make a sample sheet. Paired analyses should go on the same line (tab-separated), unpaired analyses go on separate lines. 

For example, to make a sample sheet for the pair of analyses `Auto_user_SN2-269-IT17-18-1_325_353` and `Auto_user_SN2-270-IT17-18-2_326_354`, you can use this command:
```
echo -e "Auto_user_SN2-269-IT17-18-1_325_353\tAuto_user_SN2-270-IT17-18-2_326_354" > samplesheets/IT17-18.tsv
```

Check that it looks correct with the `cat` command:
```
$ cat samplesheets/IT17-18.tsv
Auto_user_SN2-269-IT17-18-1_325_353	Auto_user_SN2-270-IT17-18-2_326_354
```

To run the sample sheet, you would next do the following, replacing `samplesheets/IT17-18.tsv` with the path to your sample sheet file:

- download the files for the analyses
```
code/run_samplesheet.py samplesheets/IT17-18.tsv -d
```
- annotate the VCF's and make variant tables (submit job to the cluster)
```
code/run_samplesheet.py samplesheets/IT17-18.tsv -aq
```
- generate paired-analysis snapshots and reports (submit job to the cluster)
```
code/run_samplesheet.py samplesheets/IT17-18.tsv -pq
```



-----

# Notes
File download steps are always run in the current terminal session and may take several minutes to complete. Output messages may not immediately be visible. As such, it is a good idea to run in `screen`, or be sure that you do not terminate the current session or process while the download is running. 

-----
[Full reporting pipeline documentation is found [here](https://github.com/NYU-Molecular-Pathology/reportIT)]