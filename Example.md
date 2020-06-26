To run a toy example, download the data from
[Single Cell Portal](https://singlecell.broadinstitute.org/single_cell/study/SCP958/dialogue#study-download)

After downloading and uncompressing the package to the DIALOGUE directory get the cell.type objects

```R
rA<-readRDS(system.file("Data", "test.example.rds", package = "DIALOGUE"))
```

`rA` is a list of three cell types, denoted as A, B, and C.
```R
summary(rA)
  Length Class     Mode
A 1      cell.type S4  
B 1      cell.type S4  
C 1      cell.type S4  
```

Find multicellular programs (MCPs):
```R
R<-DIALOGUE.run(rA = rA,main = "test",k = 2,results.dir = "~/Desktop/DIALOGUE.results/",
                plot.flag = T,conf = "cellQ",pheno = "pathology")
```

The output will include the `MCPs`

```R
> summary(R)
           Length Class  Mode     
name       1      -none- character
cell.types 3      -none- character
k          4      -none- numeric  
gene.pval  3      -none- list     
pref       3      -none- list     
scores     3      -none- list     
MCPs       2      -none- list     
phenoZ     8      -none- numeric  

> summary(R$MCPs$MCP1)
       Length Class  Mode     
A.up   96     -none- character
B.up   87     -none- character
C.up   98     -none- character
A.down 96     -none- character
B.down 92     -none- character
C.down 98     -none- character
```

MCP scores across the cell types

```R
> head(R$scores$A)
                            MCP1       MCP2 samples                  cells cell.type      cellQ gender location clinical.status
N7.EpiA.ATCTGACTGTCTGA -4.220641 -2.0211509 N7_EpiA N7.EpiA.ATCTGACTGTCTGA         A 0.06331960 Female      Epi    Non-inflamed
N7.EpiA.CATGGCCTTGTTTC -3.455670 -1.2304621 N7_EpiA N7.EpiA.CATGGCCTTGTTTC         A 0.07680779 Female      Epi    Non-inflamed
N7.EpiA.CGAGGAGACGAGTT -1.507673  1.3544239 N7_EpiA N7.EpiA.CGAGGAGACGAGTT         A 0.12576496 Female      Epi    Non-inflamed
N7.EpiA.CGGACTCTTGCCTC -1.128089  1.6536854 N7_EpiA N7.EpiA.CGGACTCTTGCCTC         A 0.21481204 Female      Epi    Non-inflamed
N7.EpiA.CGTCCATGGGTTCA -2.143585 -0.1679126 N7_EpiA N7.EpiA.CGTCCATGGGTTCA         A 0.10041214 Female      Epi    Non-inflamed
N7.EpiA.GAGCTCCTACCACA -3.173330  3.0760196 N7_EpiA N7.EpiA.GAGCTCCTACCACA         A 0.15486449 Female      Epi    Non-inflamed
                       cell.subtypes pathology
N7.EpiA.ATCTGACTGTCTGA           TA2      TRUE
N7.EpiA.CATGGCCTTGTTTC           TA2      TRUE
N7.EpiA.CGAGGAGACGAGTT           TA2      TRUE
N7.EpiA.CGGACTCTTGCCTC           TA2      TRUE
N7.EpiA.CGTCCATGGGTTCA           TA2      TRUE
N7.EpiA.GAGCTCCTACCACA           TA2      TRUE
```

The MCPs' association with a specific phenotype of interest, given as `pheno` in `DIALOGUE.run`. The magnitude of the value is  -log<sub>10</sub>(p-value) and its sign denotes whether the association is positive or negative.

```R
> R$phenoZ
        MCP1        MCP2
A   3.626137 -11.9200993
B   3.148409  -0.9112712
C   5.715693  -2.4599937
All 4.634966  -5.8536281
```

A file with the plots will be at `"~/Desktop/DIALOGUE.results/test.pdf"` and the results will be saved to `"~/Desktop/DIALOGUE.results/DIALOGUE_test.rds"`.
