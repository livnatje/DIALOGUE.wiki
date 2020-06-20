To run a toy example, download the data from
[Single Cell Portal](https://singlecell.broadinstitute.org/single_cell/study/SCP958/dialogue#study-download)

After downloading and uncompressing the package to the DIALOGUE directory get the cell.type objects

```R
rA<-readRDS(system.file("extdata", "toy.example.rds", package = "DIALOGUE"))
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
R<-DIALOGUE.run(rA = rA,main = "toy.example",k = 2,results.dir = "DIALOGUE.results/")
```

You can also reproduce the colon MCPs reported in our paper using the following code 
```R
# Download the data
rA<-readRDS(system.file("extdata", "IBD.data.rds", package = "DIALOGUE"))

# Find MCPs
R<-DIALOGUE.run(rA = rA,main = "IBD",k = 2,results.dir = "DIALOGUE.results/")
```

The output will include the `MCPs`

```R
> summary(R$MCPs)
     Length Class  Mode
MCP1 10     -none- list
MCP2 10     -none- list
MCP3 10     -none- list
MCP4 10     -none- list
MCP5 10     -none- list

> summary(R$MCPs$MCP1)
                 Length Class  Mode     
TA1.up           87     -none- character
TA2.up           98     -none- character
Macrophages.up   39     -none- character
CD8.up           89     -none- character
CD4.up           76     -none- character
TA1.down         90     -none- character
TA2.down         99     -none- character
Macrophages.down 85     -none- character
CD8.down         81     -none- character
CD4.down         90     -none- character
``
MCP scores across the cell types

```R

```