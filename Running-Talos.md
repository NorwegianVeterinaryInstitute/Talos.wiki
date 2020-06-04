To run the workflow on a particular dataset it is needed to have nextflow in your $PATH.
The instructions below are for running TALOS on High Performance Computing cluster (e.g. SAGA) with SLURM scheduling.

Before you are able to run this script the following actions need to be taken.

1. create a directory where you want to store the results of this pipeline: e.g. Talos_output
2. copy the nextflow scripts  (`00_set_up_environments.nf`, `01_run_quality_check.nf`, `02_simple_run.nf`) to your output directory.
3. copy the 



### Setting up the conda environments 
In order to set-up the temporary conda environments (for the time you want to keep your temporary workfiles) it is needed to run the script: `00_set_up_environments.nf`. 

The script is run in the following way:

```
nextflow run 00_set_up_environments.nf -c configuration_files/user_config_file -profile slurm
```



### Running quality control of a metagenomic dataset
The command to run the script `01_run_quality_check.nf` is:

`nextflow run 01_run_quality_check.nf -c configuration_files/user_config_file -profile local -resume`

let's debunk this command to understand what is done.

* `nextflow run`: The main command to execute a pipeline of choice
* `01_run_quality_check.nf` : The nextflow script with the instructions to run the pipeline.
* `-c configuration_files/user_config_file` : indicates which user configuration file to use.
* `-profile local` : specificies if the script is run via a `local` computer, or via a cluster using `slurm`.
* `-resume` : This tells nextflow to check if the job has already been run before, so it will not redo all steps in the pipeline if that is the case.

In the same way we can also run the second script:

`nextflow run 02_simple_run.nf -c configuration_files/user_config_file -profile local -resume`