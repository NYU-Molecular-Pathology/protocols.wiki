# Start a new WES Analysis

```bash
/ifs/data/molecpathlab/scripts/start_NGS580_WES_analysis.sh <project ID>
```

For example:

```bash
/ifs/data/molecpathlab/scripts/start_NGS580_WES_analysis.sh NS17-03
```

This will run the Whole Exome Sequencing pipeline on the run.

# Downstream Analysis

Once the initial analysis is done, some further downstream analysis can be done. Use this script:

```bash
/ifs/data/molecpathlab/scripts/downstream_NGS580_WES_analysis.sh <project ID>/<analysis results directory>
```

For example:

```bash
/ifs/data/molecpathlab/scripts/downstream_NGS580_WES_analysis.sh NS17-03/RUN_4
```