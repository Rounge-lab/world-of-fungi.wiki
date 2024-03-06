## Contents of the mock community

This mock community consists of 50 fungal genomes (1.3 GB). The FASTA (.fna) files for the genomes were downloaded from [NCBI](https://www.ncbi.nlm.nih.gov/genome/ ) on 07th February 2023.

Species | NCBI Taxonomy ID | RefSeq ID | Genome length, Mbp | Found in KrakenFungi | Found in PlusPF (version October 2023)
-- | -- | -- | -- | -- | --
Acaromyces ingoldii | 215250 | GCF_003144295.1 | 19.33 | Yes | No
Alternaria burnsii | 1187904 | GCF_013036055.1 | 32.96 | Yes | No
Alternaria ethzedia | 181014 | GCF_023757985.1 | 36.02 | Yes | No
Alternaria postmessia | 1187938 | GCF_024291825.1 | 34.41 | Yes | No
Alternaria rosae | 1187941 | GCF_020736505.1 | 33.83 | Yes | No
Alternaria triticimaculans | 297637 | GCF_023758025.1 | 36.79 | Yes | No
Arthroderma uncinatum | 74035 | GCF_011692745.1 | 23.56 | Yes | No
Ascochyta rabiei | 5454 | GCF_004011695.1 | 40.92 | Yes | Yes
Ascoidea rubescens | 1344418 | GCF_001661345.1 | 17.5 | Yes | No
Aspergillus aculeatinus | 1448322 | GCF_003184765.1 | 36.47 | Yes | No
Aspergillus lentulus | 293939 | GCF_010724455.1 | 30.23 | Yes | No
Beauveria bassiana | 655819 | GCF_000280675.1 | 33.7 | Yes | No
Bipolaris sorokiniana | 665912 | GCF_000338995.1 | 34.41 | Yes | No
Blastomyces dermatitidis | 559297 | GCF_000003525.1 | 66.61 | Yes | No
Blastomyces gilchristii | 559298 | GCF_000003855.2 | 75.4 | Yes | No
Boeremia exigua | 749465 | GCF_020726555.1 | 35.32 | Yes | No
Botrytis porri | 87229 | GCF_014898465.1 | 46.79 | Yes | No
Brettanomyces bruxellensis | 5007 | GCF_011074885.1 | 13.15 | Yes | Yes
Candida albicans | 237561 | GCF_000182965.3 | 14.28 | Yes | Yes
Candida auris | 498019 | GCF_002775015.1 | 12.74 | Yes | No
Candida haemuloni | 45357 | GCF_002926055.2 | 13.31 | Yes | No
Candida orthopsilosis | 1136231 | GCF_000315875.1 | 12.66 | Yes | Yes
Candida parapsilosis | 5480 | GCF_000182765.1 | 13.03 | Yes | No
Candida subhashii | 561895 | GCF_019202705.1 | 15.41 | Yes | No
Candida tropicalis | 294747 | GCF_000006335.3 | 14.63 | Yes | No
Chaetomium globosum | 306901 | GCF_000143365.1 | 34.89 | Yes | No
Cladophialophora bantiana | 1442370 | GCF_000835475.1 | 36.72 | Yes | No
Clavispora lusitaniae | 306902 | GCF_000003835.1 | 12.11 | Yes | No
Daldinia caldariorum | 326644 | GCF_022478825.1 | 35.56 | Yes | No
Debaryomyces hansenii | 284592 | GCF_000006445.2 | 12.18 | Yes | Yes
Encephalitozoon cuniculi | 284813 | GCF_000091225.2 | 2.5 | Yes | Yes
Endocarpon pusillum | 1263415 | GCF_000464535.1 | 37.13 | Yes | No
Filobasidium floriforme | 5210 | GCF_021052385.1 | 27.47 | Yes | No
Fonsecaea nubica | 856822 | GCF_001646965.1 | 33.79 | Yes | No
Gamsiella multidivaricata | 101098 | GCF_025024155.1 | 37.67 | Yes | No
Halteromyces radiatus | 101107 | GCF_025201355.1 | 26.22 | Yes | No
Kluyveromyces lactis | 28985 | GCF_000002515.2 | 10.73 | Yes | Yes
Kuraishia capsulata | 1382522 | GCF_000576695.1 | 11.37 | Yes | No
Malassezia globosa | 425265 | GCF_000181695.1 | 8.96 | Yes | No
Malassezia restricta | 76775 | GCF_003290485.1 | 7.37 | Yes | Yes
Nakaseomyces glabratus | 5478 | GCF_000002545.3 | 12.34 | Yes | No
Penicillium rubens | 1108849 | GCF_000226395.1 | 32.22 | Yes | No
Pichia kudriavzevii | 4909 | GCF_003054445.1 | 10.81 | Yes | Yes
Pneumocystis murina | 1069680 | GCF_000349005.2 | 7.5 | Yes | No
Pseudozyma hubeiensis | 1305764 | GCF_000403515.1 | 18.44 | Yes | No
Saccharomyces cerevisiae | 559292 | GCF_000146045.2 | 12.16 | Yes | Yes
Thyridium curvatum | 1093900 | GCF_004353045.1 | 40.37 | Yes | No
Trichosporon asahii | 1186058 | GCF_000293215.1 | 24.54 | Yes | No
Verticillium alfalfae | 526221 | GCF_000150825.1 | 32.86 | Yes | No
Westerdykella ornata | 318751 | GCF_010094085.1 | 26.98 | Yes | No


## Generating the mock community

An Illumina (HiSeq 2500) simulated dataset was generated from the mock community using ART (10.1093/bioinformatics/btr708) version ART-MountRainier-2016-06-05. 

FASTA files for the fifty genomes were downloaded from https://www.ncbi.nlm.nih.gov/genome/. The FASTA files were decompressed using gunzip

`gzip file.fna.gz`

The FASTA files were then concatenated using the python script prepare_fasta.py

Following specifications for the dataset were chosen: HiSeq 2500 (125bp, 150bp), 150 bp, paired-end, mean frag size 500, std.dev 50, #of reads 1 000 000, paired-end. The command used to generate the simulated dataset from the concatenated FASTA file:

`./art_illumina -ss HS25 -i ./mock_fungal.fna -l 150 -p -m 500 -s 50 -c 1000000 -o mock_fungal_paired`

An explanation of the [options]: -ss <sequencing system> -i <seq_ref_file> -l <read_length> -p <paired> -m <mean_fragment_size> -s <std_dev> -c <num_reads_per_sequences> -o <output_file_prefix> 


