Welcome to the GWAS wiki!

**Input:**

.bed/.fam/.bim files to input into PLINK

.genome file to output into R Studio

**Output:**

IBD relatedness estimates

IBD plots

commands for how to filter results without related individuals

**Articles:**

https://github.com/WheelerLab/GWAS_QC/tree/master/review_articles

https://www.ncbi.nlm.nih.gov/pmc/articles/PMC1950838/

Laurie, Cathy C. et al. “Quality Control and Quality Assurance in Genotypic Data for Genome-Wide Association Studies.” Genetic epidemiology 34.6 (2010): 591–602. PMC. Web. 15 Mar. 2018.

Ellingson, Sally R., and David W. Fardo. “Automated Quality Control for Genome Wide Association Studies.” F1000Research 5 (2016): 1889. PMC. Web. 15 Mar. 2018.

Browning, Sharon R. “Estimation of Pairwise Identity by Descent From Dense Genetic Marker Data in a Population Sample of Haplotypes.” Genetics, Genetics, 1 Apr. 2008.

**QC of Sample:**

Check Gender

Determine relatedness (PCA)? IMD plot?

call rate

check heterozygosity


**QC of individual SNPs**

Remove SNPs that are not in HW Equilibrium

call rate (remove in less than 99%)

set minor allele frequency



# Tentative Schedule

| Week          | Aashaka       | Alex          |Vidya          |
| ------------- | ------------- | ------------- | ------------- |
| March 5       |intro presentation slides, read articles|intro presentation slides, read articles|intro presentation slides, read articles|
| March 12 (intro presentation March 13)|Work of presentation/research plotting via ggplot2|Work on presentation/research PLINK filtering               |Work on presentation/look for articles              |
| March 19 (repo check #2 March 22)|Get .genomes file and start R studio plot               |Run PLINK commands by hand               |Get .genomes file and start R studio plot               |
| March 26 (progress presentation March 29)|Run R studio tests               |Python wrapping of Plink commands               |Run R studio tests               |
| April 2 (repo check #3 April 5)|Work on Application Note Rough Draft (Documentation)               |Work on Application Note Rough Draft (Documentation)               |Work on Application Note Rough Draft (Documentation)               |
| April 9 (progress presentation April 12)|Compare manual process to python wrapping|Compare manual process to python wrapping|Begin Working on Final Presentation|
| April 16 (repo check #4 April 19)|Final Presentation/Documentation|Final Presentation/Documentation|Final Presentation/Documentation|
| April 23      |Final Presetations |Final Presetations|Final Presetations|

**Update on 04/19/18: Although the schedule was not followed accurately on time, all task were completed. The pipeline has been complete and everything has been wrapped up in Python. We are currently working on finalizing edits with the application note and are working on the final presentation. This should all be done by next week. 