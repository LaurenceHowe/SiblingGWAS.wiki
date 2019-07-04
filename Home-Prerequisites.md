INPUT FILES required: 
Imputed genotype data in PLINK binary format (.bed .bim .fam). 

a) The first two columns of the .fam file must contain the Family ID (FID), common between sibling pairs and distinct between non-sibling pairs, and a unique Individual ID (IID) for each participant. 

For example, the following IIDs are not unique: 
Family1 Sibling1 
Family1 Sibling2 
Family2 Sibling1 
Family2 Sibling2 

b) Siblings are defined as follows: 
c) SNPS should be in CHR:BP format. 
d) Genotype data should be on build 37. 
e) Genotype data should be merged into one file across chromosomes. 
f) Chromosomes should be numbered 1-23 in .bim file. 
g) Filtered variants such that INFO > 0.3 & MAF > 0.01. 
Covariate file in tab delimited format. 
a) First column should be IID. 
b) Second or third column should contain Age (years), labelled as "Age". 
c) Second or third column should contain Sex, labelled as "Sex". Males should be coded as 1 and females as 0. 
Phenotype file in tab delimited format. 
a) First column should be IID. 
b) Rest of columns should contain available phenotypes labelled as follows: "Height" "BMI". 
SNP INFO file in tab delimited format. 
a) First column should be SNP id. 
b) Second column should be minor allele frequency. 
c) Third column should be INFO score. 