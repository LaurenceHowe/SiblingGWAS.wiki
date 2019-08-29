<b> Pipeline Prerequisites & Requirements </b>

<b> Siblings</b>. The analysis pipeline requires data on siblings. We suggest including all siblings from families with one or more pairs of genotyped dizygotic siblings. For example, in a family with a pair of monozygotic twins and an additional sibling, include both MZ twins and the sibling. The inclusion of both MZ twins should (very) modestly improve power by accounting for variation in the phenotypic outcome.  
If siblings have not been previously identified in the dataset, we suggest using KING (http://people.virginia.edu/~wc9c/KING/manual.html) to infer siblings.

To add: a script converting KING format data to new .fam file.

<b> Imputed genotype data</b>. The analysis scripts use best guess genotype data in PLINK binary format. We have provided (in progress) some scripts to help researchers convert different file formats to PLINK binary best guess format satisfying the requirements below. 

a) VCF (Incomplete)  

The following scripts (incomplete) can be adapted to convert vcf data into PLINK binary format data.  
 
https://github.com/LaurenceHowe/SiblingGWAS/blob/master/VCFINFO  

https://github.com/LaurenceHowe/SiblingGWAS/blob/master/VCFBestGuess

b) BGEN  

The following script can be adapted to convert bgen data into PLINK binary format data.  

https://github.com/LaurenceHowe/SiblingGWAS/blob/master/BGEN2BestGuess

c) PLINK binary format (Incomplete).

If you already have imputed data in PLINK binary format, the following script can be adapted to remove multi-allelic variants and change the variant names to the format used for the pipeline. 

https://github.com/LaurenceHowe/SiblingGWAS/blob/master/

<b> Phenotypes</b>. Phenotype data for siblings on outcomes of interest. The list of phenotypes in the first instance is as follows: height, educational attainment, body mass index, systolic blood pressure, LDL cholesterol, coronary heart disease, type 2 diabetes mellitus and stroke.  

<b> INPUT FILES: </b>

<b> Imputed genotype data:</b> <br/>
  
a) PLINK binary format (.bed .bim .fam) with one file containing all 23 chromosomes. <br/>
  
b) The first two columns of the .fam file must contain the Family ID (FID), common between sibling pairs and distinct between non-sibling pairs, and a unique Individual ID (IID) for each participant. <br/>
<br/>
For example, the following IIDs are not unique: <br/>
Family1 Sibling1 <br/>
Family1 Sibling2 <br/>
Family2 Sibling1 <br/>
Family2 Sibling2 <br/>
<br/>
c) The SNP IDs in the second column of the .bim file should be in CHR:BP format with markers labelled as SNP or INDEL.  

For example:  

1       chr1:10177:INDEL        0       10177   AC      A  

1       chr1:10352:INDEL        0       10352   TA      T  

1       chr1:11008:SNP          0       11008   G       C
  
  
d) Genotype data should be on build 37.  

f) Chromosomes should be numbered 1-23 in .bim file.  

g) Filtered variants such that INFO > 0.3 & MAF > 0.01.  


<b>Covariate file in tab delimited format. </b> <br/>
a) First two columns should be FID/IID. <br/>
b) One column should contain Age (years), labelled as "Age". <br/>
c) One column should contain Sex, labelled as "Sex". Males should be coded as 1 and females as 0. <br/>
d) Twenty columns containing the first 20 genomic principal components. <br/>

<b>Phenotype file in tab delimited format. </b> <br/>
a) First two columns should be FID/IID. <br/>
b) Rest of columns should contain available phenotypes, in any order, labelled as follows in " ":
Height "Height" <br/>
Body Mass Index "BMI" <br/>
Duration in full-time education "Education" <br/>
Systolic blood pressure "SBP" <br/>
Coronary heart disease (binary) "CHD" <br/>
Stroke diagnosis (binary) "Stroke" <br/>
Type 2 Diabetes (binary) "T2D" <br/>

<b> INFO file in tab delimited format. </b> <br/>
a) First column should contain variant ID in CHR:BP format described above. <br/>
b) Second column should be minor allele frequency. <br/>
c) Third column should be INFO score. <br/>

To add: more information on extracting INFO files from vcf/bgen