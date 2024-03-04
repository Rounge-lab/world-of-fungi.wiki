## Contents of the mock community

This mock community consists of 50 fungal genomes (1.3 GB). The FASTA (.fna) files for the genomes were downloaded from [NCBI](https://www.ncbi.nlm.nih.gov/genome/ ) on 07th February 2023.




## Generating the mock community

An Illumina (HiSeq 2500) simulated dataset was generated from the mock community using ART (10.1093/bioinformatics/btr708) version ART-MountRainier-2016-06-05. 

FASTA files for the fifty genomes were downloaded from https://www.ncbi.nlm.nih.gov/genome/. The FASTA files were decompressed using gunzip

`gzip file.fna.gz`

The FASTA files were then concatenated using the python script prepare_fasta.py

Following specifications for the dataset were chosen: HiSeq 2500 (125bp, 150bp), 150 bp, paired-end, mean frag size 500, std.dev 50, #of reads 1 000 000, paired-end. The command used to generate the simulated dataset from the concatenated FASTA file:

`./art_illumina -ss HS25 -i ./mock_fungal.fna -l 150 -p -m 500 -s 50 -c 1000000 -o mock_fungal_paired`

An explanation of the [options]: -ss <sequencing system> -i <seq_ref_file> -l <read_length> -p <paired> -m <mean_fragment_size> -s <std_dev> -c <num_reads_per_sequences> -o <output_file_prefix> 


