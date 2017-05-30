# Check for Available Runs
```
ls -ltr /ifs/data/molecpathlab/quicksilver
```

Example output:

```bash
drwxrws--- 18 kellys04 molecpathlab   576 Mar  6 13:17 NS17-01-35154137
lrw-rw----  1 kellys04 molecpathlab    31 Mar 20 20:20 ArcherRun -> 170308_NB501073_0004_AHHFKYBGX2
drwxrws---  9 pinnej01 molecpathlab   549 Mar 20 20:33 170308_NB501073_0004_AHHFKYBGX2
drwxrws---  3 pinnej01 molecpathlab  7761 Mar 28 15:35 NS17-02
drwxrws---  2 kellys04 molecpathlab  9824 Apr 14 15:30 NS17-03
drwxrws---  2 kellys04 molecpathlab 13209 Apr 26 15:28 NS17-04_2
drwxrws---  3 pinnej01 molecpathlab    49 Apr 26 16:17 NS17-05
```
The directory names shown here will be used as the 'project ID' for subsequent steps (e.g. `NS17-03`)

# Start a new WES Analysis

```bash
/ifs/data/molecpathlab/scripts/NGS580/start_NGS580_WES_analysis.sh <project ID>
```

For example:

```bash
/ifs/data/molecpathlab/scripts/NGS580/start_NGS580_WES_analysis.sh NS17-03
```

This will run the Whole Exome Sequencing pipeline on the run. Please wait (several minutes) while the pipeline submits all sample jobs to the compute cluster. 

# Downstream Analysis

Once the initial analysis is done, some further downstream analysis can be done. Use this script:

```bash
/ifs/data/molecpathlab/scripts/NGS580/downstream_NGS580_WES_analysis.sh <project ID>/<analysis results directory>
```

For example:

```bash
/ifs/data/molecpathlab/scripts/NGS580/downstream_NGS580_WES_analysis.sh NS17-03/RUN_4
```