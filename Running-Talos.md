To run the software on a particular dataset it is needed to have nextflow in your $PATH.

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