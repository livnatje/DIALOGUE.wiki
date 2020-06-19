To run a toy example, download the data from
[Single Cell Portal](https://singlecell.broadinstitute.org/single_cell/study/SCP958/dialogue#study-download)

After downloading and uncompressing the package to the DIALOGUE directory

```
rA<-readRDS(system.file("extdata", "toy.example.rds", package = "DIALOGUE"))
```

`rA` is a list of three cell types, denoted as A, B, and C.
```summary(rA)
  Length Class     Mode
A 1      cell.type S4  
B 1      cell.type S4  
C 1      cell.type S4  
```

Find multicellular programs:
```
R<-DIALOGUE.run(rA = rA,main = "toy.example",k = 2,results.dir = "DIALOGUE.results/")
```

You can also reproduce the colon MCPs reported in our paper using the following code 
```
# Download the data
rA<-readRDS(system.file("extdata", "IBD.data.rds", package = "DIALOGUE"))

# Find MCPs
R<-DIALOGUE.run(rA = rA,main = "IBD",k = 2,results.dir = "DIALOGUE.results/")
```

The output will include the gene sets in each of the MCPs

The `scores` of each MCP in each cell type 
```
head(R$scores$Malignant)
                 C1        C2 samples     cells cell.type
SS2P2_F01 4.6534059 2.1940889     SS2 SS2P2_F01 Malignant
SS2P2_E06 3.8361958 0.2014033     SS2 SS2P2_E06 Malignant
SS2P2_A01 2.8171032 0.9772161     SS2 SS2P2_A01 Malignant
SS2P2_H07 3.0262561 1.1795224     SS2 SS2P2_H07 Malignant
SS2P2_B05 3.2764217 0.6112553     SS2 SS2P2_B05 Malignant
SS2P2_B09 0.9529938 1.9198622     SS2 SS2P2_B09 Malignant
``
