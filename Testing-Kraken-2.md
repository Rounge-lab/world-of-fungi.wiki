# The process of mapping raw reads from the simulated dataset using Kraken 2


The standard Kraken 2 database does not include fungal genomes. So we curated two custom databases: PlusPF and KrakenFungi.

## PlusPF
PlusPF was downloaded from https://benlangmead.github.io/aws-indexes/k2 and the contents of the downloaded file were extracted with the command

`$ tar -xvzf filename.tar.gz -C ~/directory`


## Curating KrakenFungi

KrakenFungi was built in February 2023 using the following commands:

`kraken2-build --download-taxonomy --db $DBNAME`

`kraken2-build --download-library fungi --db $DBNAME`

The library fungi contains RefSeq complete fungal genomes/proteins as mentioned in https://github.com/DerrickWood/kraken2/blob/master/docs/MANUAL.markdown.

`kraken2-build --build --db $DBNAME --threads 24`

No custom k-mer length (k) or minimizer length (l) were specified. The default values of k and l are 35 and 31, respectively. 


## Curating Custom
A custom database was also curated to act as a positive control. This database contained all of the fifty genomes from the mock community. The database was curated in a similar manner as described above.

## Mapping the raw reads
The raw reads from the simulated datasets were mapped to the curated databases using the command

`$ kraken2 --db $databasename --threads 16 --unclassified-out filename#.fq --classified-out filename#.fq --output filename.txt --report filename.txt --paired --use-names ~/filename1.fq ~/filename2.fq`