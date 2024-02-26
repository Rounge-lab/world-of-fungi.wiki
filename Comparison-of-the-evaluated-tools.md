A comparison of the evaluated tools with their corresponding database(s), prequisites and user notes. 


Tool | Database size (last updated) | Prerequisites | User notes
-- | -- | -- | --
FindFungi (version 0.23.3) | Fungal Genome BLAST Database: 7.5 GB Fungal Genome Kraken Databases: 32 files, 16 GB each (February 2017) | gcc version 4.4.4 20100726 (Red Hat 4.4.4-13) (Tested with version 10.3.0) coreutils 8.27 (Tested with version 8.32) python 2.7.13 (Tested with version 3.9.5) skewer 0.2.2  kraken 0.10.5-beta (Tested with version 1.1.1) ncbi blast 2.2.30 (Tested with BLAST+ version 2.2.31) Rscript 3.3.3 (packages: wordcloud) (Tested with version 4.1.0) graphviz 2.40.1 (Tested with version 2.47.2) | Major storage requirementsExecution requires downloading a number of softwaresScript needs to be amended to remove bsub command that limits memory usage
FunOMIC | FunOMIC-T: (January 2022)FunOMIC-P: (January 2022)BacterialDB: | bowtie2 (Tested with version 2.4.4) Samtools (Tested with version 1.13) FLASH2 (Tested with version 2.2.0)DIAMOND (Tested with version 2.0.15) R – KEGGREST package (Tested with version 4.1.0) |  
HumanMycobiomeScan | 26.3 GB (January 2023) | bowtie2 (Tested with version 2.4.2) Samtools (Tested with version 1.11) R (Tested with version 4.0.3) BLAST+ (Tested with 2.11.0) |  
Kraken 2 | PlusPF: 74 GB (October 2023)KrakenFungi: (February 2023)Custom50: (February 2023) | here we need to provide prerequisites i think | conda packageDoes not have fungal genomes in the standard reference database
MetaPhlAn 3 (version 3.0.7) | 15 GB (January 2019) |   | conda package
MetaPhlAn 4 (version 4.0.6) | 22.3 GB (December 2022) |   | conda package

