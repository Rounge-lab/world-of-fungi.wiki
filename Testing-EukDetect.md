We tested the bioinformatic tool [EukDetect](https://microbiomejournal.biomedcentral.com/articles/10.1186/s40168-021-01015-y#Sec21) for its ability to taxonomically classify simulated fungal reads.

EukDetect was installed as described at https://github.com/allind/EukDetect.

A SLURM job script ([eukdetect_script.sh](https://github.com/Rounge-lab/world-of-fungi/blob/54db1ee36bdc82fb5269349921845406aecfb3b6/eukdetect_script.sh)) was created to run the tool.

The output generated was as follows:


Species | Read count | Percent identity
-- | -- | --
Saccharomyces cerevisiae S288C | 36905 | 98.78%
Kluyveromyces lactis | 42334 | 97.87%
[Candida] glabrata | 36332 | 98.08%
Ascoidea rubescens DSM 1968 | 25351 | 98.71%
Candida orthopsilosis Co 90-125 | 37607 | 98.14%
Candida parapsilosis | 37117 | 98.18%
Debaryomyces hansenii CBS767 | 39719 | 98.48%
Encephalitozoon cuniculi GB-M1 | 38881 | 91.37%
Pichia kudriavzevii | 44002 | 97.83%
Malassezia restricta | 73200 | 96.83%
Kuraishia capsulata CBS 1993 | 47395 | 97.90%
[Candida] auris | 45201 | 98.12%
Brettanomyces bruxellensis | 34870 | 97.60%
Bipolaris sorokiniana ND90Pr | 10427 | 99.90%
Acaromyces ingoldii | 26025 | 98.48%
Ascochyta rabiei | 9314 | 99.72%
Fonsecaea nubica | 9792 | 99.89%
Pseudozyma hubeiensis SY62 | 22615 | 99.77%
Pneumocystis murina B123 | 23867 | 97.50%
Chaetomium globosum CBS 148.51 | 11530 | 99.37%
Cladophialophora bantiana CBS 173.52 | 11449 | 99.87%
Endocarpon pusillum Z07020 | 14635 | 99.15%
Botrytis porri | 6063 | 99.91%
Aspergillus lentulus | 7742 | 99.91%
Penicillium chrysogenum | 8805 | 99.92%
Beauveria bassiana ARSEF 2860 | 4029 | 99.91%
Phialemoniopsis curvata | 13197 | 99.25%
Verticillium alfalfae VaMs.102 | 4069 | 99.84%
Blastomyces dermatitidis ER-3 | 445 | 99.66%
Alternaria alternata | 604 | 99.43%
Penicillium flavigenum | 117 | 98.32%
Botryotinia convoluta | 6 | 97.53%
Emergomyces orientalis | 5 | 96.56%