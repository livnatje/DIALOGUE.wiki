To run a toy example, download the data from
[Single Cell Portal](https://singlecell.broadinstitute.org/single_cell/study/SCP958/dialogue#study-download)

After downloading and uncompressing the package to the DIALOGUE directory get the cell.type objects

```R
rA<-readRDS(system.file("extdata", "test.example.rds", package = "DIALOGUE"))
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
> summary(R$MCPs)
     Length Class  Mode
MCP1 6     -none- list
MCP2 6     -none- list

> summary(R$MCPs$MCP1)
       Length Class  Mode     
A.up   100    -none- character
B.up    86    -none- character
C.up   100    -none- character
A.down  96    -none- character
B.down  60    -none- character
C.down  99    -none- character
```

MCP scores across the cell types

```R
> head(R$scores$A)
                             MCP1       MCP2 samples                  cells cell.type      cellQ gender location clinical.status pathology
N7.EpiA.AGCTGTGAGTAAGA -0.3015941  2.2858550 N7_EpiA N7.EpiA.AGCTGTGAGTAAGA         A 0.04920694 Female      Epi    Non-inflamed      TRUE
N7.EpiA.AGTCTACTTCTCTA  0.1621246  0.8886713 N7_EpiA N7.EpiA.AGTCTACTTCTCTA         A 0.24291245 Female      Epi    Non-inflamed      TRUE
N7.EpiA.ATAGTCCTTAACCG -0.8281742  3.3880793 N7_EpiA N7.EpiA.ATAGTCCTTAACCG         A 0.27126265 Female      Epi    Non-inflamed      TRUE
N7.EpiA.ATGAAACTATGACC  0.6544481 -0.7515894 N7_EpiA N7.EpiA.ATGAAACTATGACC         A 0.03971525 Female      Epi    Non-inflamed      TRUE
N7.EpiA.CAAGAAGAGCGAAG -2.6945369  1.9126081 N7_EpiA N7.EpiA.CAAGAAGAGCGAAG         A 0.04633446 Female      Epi    Non-inflamed      TRUE
N7.EpiA.CAGGTTGACCATGA  2.7037395 -2.8345931 N7_EpiA N7.EpiA.CAGGTTGACCATGA         A 0.04033970 Female      Epi    Non-inflamed      TRUE
```

The MCPs' association with a specific phenotype of interest, given as `pheno` in `DIALOGUE.run`. The magnitude of the value is  -log<sub>10</sub>(p-value) and its sign denotes whether the association is positive or negative.

```R
> print(round(R$pheno,3))
      MCP1   MCP2
A   13.668  0.863
B    6.457 -0.360
C    8.735 -0.337
All 12.099  0.468
```

A file with the plots will be at `"~/Desktop/DIALOGUE.results/test.pdf"` and the results will be saved to `"~/Desktop/DIALOGUE.results/DIALOGUE_test.rds"`.
