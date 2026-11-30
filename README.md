ColiFilmDatabase

The ColiFilmDatabase is a curated database of biofilm-associated genes in Escherichia coli, formatted for screening genome assemblies with ABRicate.
The database comprises 321 nucleotide sequenses encoding various biofilm-associated genes and can be used as a research tool to investigate biofilm related genotypes.

Requirements:
    • ABRicate (with BLAST+ and any2fasta, which are installed with it) 
    • git (or download the ColiFilmDatabase repository containing sequences as a ZIP) 
      
1. Download and Installation:
Make sure to download and install ABRicate (https://github.com/tseemann/ABRICATE). 
Download the ColiFilmDatabase «sequences» file 

2. Build the database:
ABRicate looks for databases in a data directory, where each database is a folder that holds a FASTA file named sequences. You can build ColiFilmFinder easy by making a folder in ABRicates db repository named «ColiFilmDatabase» and add the seqences file.

makeblastdb -in sequences -title ColiFilmDatabase -dbtype nucl -hash_index

test to see if the ColiFilmDatabase is called correctly in ABRicate by

abricate --list

3. Data analysation:
Screen a single genome

abricate --db ColiFilmFinder your_input.fasta > your_input_ColiFilmDatabase.tsv

you can also loop ABRicate if you have multiple input fasta
for file in *.fasta ; do abricate --db ColiFilmDatabase $file > ${file}_ColiFilmDatabase.tsv ; done

Summarise results

abricate --summary *ColiFilmDatabase.tsv > ColiFilmDatabase_summary.tsv

ColiFilmDatabase_summary.tsv is a genome × gene table that gives % coverage for each hit, ready for presence/absence analyses.
Useful options
Option	Purpose
--minid <n>	Minimum % nucleotide identity to report a hit
--mincov <n>	Minimum % coverage of the reference gene
--threads <n>	Number of CPU threads
--nopath	Remove file paths from the #FILE column
--csv	Write output as CSV instead of TSV

Output:
ABRicate writes one row per hit. The most relevant columns are:
    • GENE: the ColiFilmDatabase gene name 
    • %COVERAGE / %IDENTITY: how complete and how similar the hit is 
      
Citation:
If you use ColiFilmFinder, please cite:
To be updated :) 
Please also cite ABRicate:
Seemann T. ABRicate. GitHub: https://github.com/tseemann/abricate
