Raw reads from the simulated dataset were mapped using MetaPhlAn3 with the following commands

MetaPhlAn3 (version 3.0.7) was loaded into the environment

`$ module load MetaPhlAn/3.0.7-foss-2020b`

To map the raw reads (paired-end) of the simulated datasets, the following command was used

`$ metaphlan -input_type fastq ~/inputfile1.fq, ~/inputfile2.fq -o filename1.txt`
