To run a toy example, use the `test.example.rds` data


```R
# Installing DIALOGUE 
setwd("~/Desktop/") # use the path to where the DIALOGUE package is 
devtools::install("DIALOGUE")
library(DIALOGUE)
# Run a toy example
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

Run DIALOGUE to find multicellular programs (MCPs):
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

# The gene sets in MCP1 and MCP2
> summary(unlist(R$MCPs,recursive = F))
            Length Class  Mode     
MCP1.A.up   96     -none- character
MCP1.B.up   87     -none- character
MCP1.C.up   98     -none- character
MCP1.A.down 96     -none- character
MCP1.B.down 92     -none- character
MCP1.C.down 98     -none- character
MCP2.A.up   75     -none- character
MCP2.B.up   22     -none- character
MCP2.C.up   99     -none- character
MCP2.A.down 88     -none- character
MCP2.B.down 91     -none- character
MCP2.C.down 99     -none- character

# The genes up-regulated in cell type A in MCP1
> R$MCPs$MCP1$A.up
 [1] "AGR3"      "APLP2"     "ATP10B"    "ATP1B1"    "ATP8B1"    "B3GALT5"   "B3GNT7"    "C14orf2"   "CAPZA1"    "CD2AP"    
[11] "CDC42"     "CDH1"      "CERS6"     "CHP1"      "COX7B"     "CTNNB1"    "CTTN"      "DDX17"     "DSG2"      "EDEM3"    
[21] "EPB41L4B"  "EPPK1"     "EXPH5"     "FABP2"     "FAM120A"   "FRYL"      "GALNT7"    "GNAQ"      "GOLIM4"    "HIGD1A"   
[31] "HK2"       "HNF4A"     "HNRNPH1"   "INSR"      "IQGAP1"    "ITGA6"     "KTN1"      "LCN2"      "LGR4"      "LINC00657"
[41] "LPP"       "LRRC16A"   "LSM5"      "MAN2A1"    "MARCKS"    "MDM4"      "MGEA5"     "MGST2"     "MT-ATP6"   "MT-CO2"   
[51] "MT-CO3"    "MT-ND2"    "MT-ND3"    "MT-ND4L"   "MT-ND5"    "MT-ND6"    "MTRNR2L12" "MTRNR2L13" "MTRNR2L3"  "MTRNR2L8" 
[61] "N4BP2L2"   "PDCD4"     "PIGR"      "PKP2"      "PPP1CB"    "PPP3CA"    "PRAC1"     "RBM47"     "RPL34"     "RPL37A"   
[71] "RPL39"     "RPS21"     "RPS29"     "SBF2"      "SEC61G"    "SET"       "SLC12A2"   "SLC26A2"   "SLC38A1"   "SLC4A4"   
[81] "SPINK1"    "SPINK5"    "SPON1"     "SRSF6"     "SULT1B1"   "TBL1XR1"   "TM9SF3"    "TMEM30B"   "TNRC6B"    "TSPAN8"   
[91] "TSPYL1"    "UQCRB"     "USMG5"     "WFDC2"     "XIST"      "YWHAZ"    
> 
```

MCP scores across the cell types

```R
hist(R$scores$A$MCP1,100,xlab = "MCP1 (cell type A)",main = "MCP1")
```
<img src="https://github.com/livnatje/DIALOGUE/blob/master/Images/MCP1.png" width=300 />

The MCPs' association with a specific phenotype of interest, given as `phenoZ` in `DIALOGUE.run`. The magnitude of the value is  -log<sub>10</sub>(p-value) and its sign denotes whether the association is positive or negative.

```R
> print(round(R$phenoZ,2))
    MCP1   MCP2
A   3.63 -11.92
B   3.15  -0.91
C   5.72  -2.46
All 4.63  -5.85
```

In this toy example, MCP2 shows a strong inverse association with the phenotype, particularly in cell type A, while MCP1 shows a positive association with the phenotype across all cell types and particularly in cell type C. 

A file with the plots will be at `"~/Desktop/DIALOGUE.results/test.pdf"` and the results will be saved to `"~/Desktop/DIALOGUE.results/DIALOGUE_test.rds"`.
