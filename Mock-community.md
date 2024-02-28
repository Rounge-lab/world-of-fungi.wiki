## Contents of the mock community

This mock community consists of 50 fungal genomes (1.3 GB). The FASTA (.fna) files for the genomes were downloaded from [NCBI](https://www.ncbi.nlm.nih.gov/genome/ ) on 07th February 2023.


Species | RefSeq ID | Genome length, Mbp
-- | -- | --
Acaromyces ingoldii | GCF_003144295.1 | 19.33
Alternaria burnsii | GCF_013036055.1 | 32.96
Alternaria ethzedia | GCF_023757985.1 | 36.02
Alternaria postmessia | GCF_024291825.1 | 34.41
Alternaria rosae | GCF_020736505.1 | 33.83
Alternaria triticimaculans | GCF_023758025.1 | 36.79
Arthroderma uncinatum | GCF_011692745.1 | 23.56
Ascochyta rabiei | GCF_004011695.1 | 40.92
Ascoidea rubescens | GCF_001661345.1 | 17.50
Aspergillus aculeatinus | GCF_003184765.1 | 36.47
Aspergillus lentulus | GCF_010724455.1 | 30.23
Beauveria bassiana | GCF_000280675.1 | 33.70
Bipolaris sorokiniana | GCF_000338995.1 | 34.41
Blastomyces dermatitidis | GCF_000003525.1 | 66.61
Blastomyces gilchristii | GCF_000003855.2 | 75.40
Boeremia exigua | GCF_020726555.1 | 35.32
Botrytis porri | GCF_014898465.1 | 46.79
Brettanomyces bruxellensis | GCF_011074885.1 | 13.15
Candida albicans | GCF_000182965.3 | 14.28
Candida auris | GCF_002775015.1 | 12.74
Candida haemuloni | GCF_002926055.2 | 13.31
Candida orthopsilosis | GCF_000315875.1 | 12.66
Candida parapsilosis | GCF_000182765.1 | 13.03
Candida subhashii | GCF_019202705.1 | 15.41
Candida tropicalis | GCF_000006335.3 | 14.63
Chaetomium globosum | GCF_000143365.1 | 34.89
Cladophialophora bantiana | GCF_000835475.1 | 36.72
Clavispora lusitaniae | GCF_000003835.1 | 12.11
Daldinia caldariorum | GCF_022478825.1 | 35.56
Debaryomyces hansenii | GCF_000006445.2 | 12.18
Encephalitozoon cuniculi | GCF_000091225.2 | 2.50
Endocarpon pusillum | GCF_000464535.1 | 37.13
Filobasidium floriforme | GCF_021052385.1 | 27.47
Fonsecaea nubica | GCF_001646965.1 | 33.79
Gamsiella multidivaricata | GCF_025024155.1 | 37.67
Halteromyces radiatus | GCF_025201355.1 | 26.22
Kluyveromyces lactis | GCF_000002515.2 | 10.73
Kuraishia capsulata | GCF_000576695.1 | 11.37
Malassezia globosa | GCF_000181695.1 | 8.96
Malassezia restricta | GCF_003290485.1 | 7.37
Nakaseomyces glabratus | GCF_000002545.3 | 12.34
Penicillium rubens | GCF_000226395.1 | 32.22
Pichia kudriavzevii | GCF_003054445.1 | 10.81
Pneumocystis murina | GCF_000349005.2 | 7.50
Pseudozyma hubeiensis | GCF_000403515.1 | 18.44
Saccharomyces cerevisiae | GCF_000146045.2 | 12.16
Thyridium curvatum | GCF_004353045.1 | 40.37
Trichosporon asahii | GCF_000293215.1 | 24.54
Verticillium alfalfae | GCF_000150825.1 | 32.86
Westerdykella ornata | GCF_010094085.1 | 26.98


## Generating the mock community

An Illumina (HiSeq 2500) simulated dataset was generated from the mock community using ART (10.1093/bioinformatics/btr708) version ART-MountRainier-2016-06-05. 

FASTA files for the fifty genomes were downloaded from https://www.ncbi.nlm.nih.gov/genome/. The FASTA files were decompressed using gunzip

`gzip file.fna.gz`

The FASTA files were then concatenated using the python script prepare_fasta.py

Following specifications for the dataset were chosen: HiSeq 2500 (125bp, 150bp), 150 bp, paired-end, mean frag size 500, std.dev 50, #of reads 1 000 000, paired-end. The command used to generate the simulated dataset from the concatenated FASTA file:

`./art_illumina -ss HS25 -i ./mock_fungal.fna -l 150 -p -m 500 -s 50 -c 1000000 -o mock_fungal_paired`

An explanation of the [options]: -ss <sequencing system> -i <seq_ref_file> -l <read_length> -p <paired> -m <mean_fragment_size> -s <std_dev> -c <num_reads_per_sequences> -o <output_file_prefix> 


