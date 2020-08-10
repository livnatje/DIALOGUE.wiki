To run a toy example, use the `test.example.rds` data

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
hist(R$scores$A$MCP1,100,xlab = "MCP1 (cell type A)",main = "MCP1")
```
<img src="https://github.com/livnatje/DIALOGUE/blob/master/Images/MCP1.png" width=300 />

The MCPs' association with a specific phenotype of interest, given as `phenoZ` in `DIALOGUE.run`. The magnitude of the value is  -log<sub>10</sub>(p-value) and its sign denotes whether the association is positive or negative.

```R
> R$phenoZ
        MCP1        MCP2
A   3.626137 -11.9200993
B   3.148409  -0.9112712
C   5.715693  -2.4599937
All 4.634966  -5.8536281
```

In this toy example, MCP2 shows a strong inverse association with the phenotype, particularly in cell type A, while MCP1 shows a positive association with the phenotype across all cell types and particularly in cell type C. 

A file with the plots will be at `"~/Desktop/DIALOGUE.results/test.pdf"` and the results will be saved to `"~/Desktop/DIALOGUE.results/DIALOGUE_test.rds"`.
