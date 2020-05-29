## Disclaimer

This software is not by any means production ready. It has been tested on the Saga compute cluster and on MacOS Sierra. It may break in spectacular ways without any warning. The author appreciates reports of successes and failures, but may not have the capacity to assist with figuring out failures.

Prerequisites
The following software is needed to run the Talos pipeline:

Pipeline prerequisites
Java 7 (necessary for Nextflow.io)
Nextflow.io

Software that the pipeline uses is installed automatically using conda inside the workflow.
Fastqc
Multiqc
Trimmomatic
BBMap
Non-Pareil 3
Microbcencus
R-statistics
Hulk
Kraken 2

Note: the software will be installed inside the work directory, which is specified in the `nextflow.config` file, in a folder called conda. Once installed, it only needs to be installed when the work directory is deleted or cleaned. 