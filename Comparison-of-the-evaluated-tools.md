A comparison of the evaluated tools with their corresponding database(s), prequisites and user notes. 


Tool | Publication date | Citations | Database size (last updated) | Prerequisites | Container/packaging | User notes
-- | -- | -- | -- | -- | -- | -- | 
EukDetect | March 2021 | 23 |  
FindFungi (version 0.23.3) | February 2018 | 23 | <li>Fungal Genome BLAST Database: 7.5 GB</li><li>Fungal Genome Kraken Databases: 32 files, 16 GB each (February 2017)</li> | <li> gcc version 4.4.4 20100726 (Red Hat 4.4.4-13) (Tested with version 10.3.0)</li><li>coreutils 8.27 (Tested with version 8.32)</li><li>python 2.7.13 (Tested with version 3.9.5)</li><li>skewer 0.2.2</li><li>kraken 0.10.5-beta (Tested with version 1.1.1)</li><li>ncbi blast 2.2.30 (Tested with BLAST+ version 2.2.31)</li><li>Rscript 3.3.3 (packages: wordcloud) (Tested with version 4.1.0)</li><li>graphviz 2.40.1 (Tested with version 2.47.2)</li> | | <li> Major storage requirements</li><li>Execution requires downloading a number of softwares</li><li>Script needs to be amended to remove bsub command that limits memory usage
FunOMIC |  July 2022 | 2 | <li>FunOMIC-T: (January 2022)</li><li>FunOMIC-P: (January 2022)</li><li>BacterialDB: </li> | <li>bowtie2 (Tested with version 2.4.4)</li><li>Samtools (Tested with version 1.13)</li><li>FLASH2 (Tested with version 2.2.0)</li><li>DIAMOND (Tested with version 2.0.15)</li><li>R – KEGGREST package (Tested with version 4.1.0)   
HumanMycobiomeScan | June 2019 | 6 | 26.3 GB (January 2023) | bowtie2 (Tested with version 2.4.2) Samtools (Tested with version 1.11) R (Tested with version 4.0.3) BLAST+ (Tested with 2.11.0) |  
Kraken 2 | November 2019 | 1597 | <li>PlusPF: 74 GB (October 2023)</li><li>KrakenFungi: 3.96 GB (February 2024)</li><li>Custom50: (February 2024) | h | conda | 
MetaPhlAn 3 (version 3.0.7) | May 2021 | 463 | 15 GB (January 2019) |   | conda | 
MetaPhlAn 4 (version 4.0.6) | February 2023 | 58 | 22.3 GB (December 2022) |   | conda |

