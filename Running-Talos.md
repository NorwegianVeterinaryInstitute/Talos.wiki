To run the workflow on a particular dataset it is needed to have nextflow in your $PATH.
The instructions below are for running TALOS on High Performance Computing cluster (e.g. SAGA) with SLURM scheduling.

Before you are able to run this script and analyze your data the following actions need to be taken.

1. Create a directory where you want to store the results of this pipeline: e.g. Talos_output
2. Copy the nextflow scripts  (`01_set_up_environments.nf`, `02_run_quality_check.nf`, `03_simple_run.nf`) to your output directory for the TALOS directory you installed on your computer.
3. Copy the file `nextflow.config` to your result directory. This file contains the path to your working directory. Modify that is needed. On our cluster it is `$USERWORK/Talos_temp`. The folder will be created when not present.
4. Copy the folder with the configurations files (folder: `configuration_files`) to your output directory. 
5. Modify the file `user_config_file` which can be found in the folder copied in step 3. 
   * Make sure you call your sequences correctly (variable `params.reads`). Specify the location and how the forward /reverse reads are specified (e.g. R1/ R2). 
   * Further check the locations of the Trimmomatic adapters (`params.adapter_dir`).
   * The locations of Phix and the Human genome sequences on your system. 
   * The location of the Kraken2 database that you want to use for classification.

### Setting up the conda environments 
In order to set-up the temporary conda environments (for the time you want to keep your temporary workfiles) it is needed to run the script: `01_set_up_environments.nf`. 

The script is run in the following way:

```
nextflow run 01_set_up_environments.nf -c configuration_files/user_config_file -profile slurm
```
let's debunk this command to understand what is done.

* `nextflow run`: The main command to execute a pipeline of choice
* `01_run_quality_check.nf` : The nextflow script with the instructions to run the pipeline.
* `-c configuration_files/user_config_file` : indicates which user configuration file to use.
* `-profile local` : specificies if the script is run via a `local` computer, or via a cluster using `slurm`.
* `-resume` : This tells nextflow to check if the job has already been run before, so it will not redo all steps in the pipeline if that is the case.


### Running quality control of a metagenomic dataset
The command to run the script `02_run_quality_check.nf` is:

`nextflow run 02_run_quality_check.nf -c configuration_files/user_config_file -profile slurm -resume`

Here an extra option is added to the command to run the script.

* `-resume` : This tells nextflow to check if the job has already been run before, so it will not redo all steps in the pipeline if that is the case.


### Processing of a metagenomic dataset
The main script of Talos pipeline takes the sequences of a metagenomic dataset, and processes them to remove low quality bases and sequence, removes contamination, and then uses the clean reads to calculate the Average genome sizes, the sequencing depth (based on the observed diversity of the sequences), calculates distances between the datasets, and does metagenomic classification with Kraken2.

We can run that script in the following way.

`nextflow run 03_simple_run.nf -c configuration_files/user_config_file -profile local -resume`

The output can then be further analyzed using your own tools.