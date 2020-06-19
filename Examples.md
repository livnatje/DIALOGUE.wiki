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
summary(R$scores)
            Length Class      Mode
TA1         9      data.frame list
TA2         9      data.frame list
Macrophages 9      data.frame list
CD8         9      data.frame list
CD4         9      data.frame list

head(R$scores$TA1)
                               C1        C2         C3         C4         C5 samples                  cells         clin cell.types
N7.EpiA.AAACATACACACTG -1.1288913 3.2947767  0.2124507  0.4765293 -1.4574177 N7_EpiA N7.EpiA.AAACATACACACTG Non-inflamed        TA1
N7.EpiA.AAACCGTGCATCAG -0.1295127 0.4371834 -0.8801359  0.3117643 -4.2544408 N7_EpiA N7.EpiA.AAACCGTGCATCAG Non-inflamed        TA1
N7.EpiA.AAATCAACATCACG  0.5814078 0.8341126 -3.3536474 -0.2204177 -0.2991987 N7_EpiA N7.EpiA.AAATCAACATCACG Non-inflamed        TA1
N7.EpiA.AACACTCTGCAGTT -1.1391075 2.2052046 -2.3965736 -0.7867144 -0.8388350 N7_EpiA N7.EpiA.AACACTCTGCAGTT Non-inflamed        TA1
N7.EpiA.AACTCGGATGAGGG  1.8352301 1.8820815 -3.0104458 -0.8588318 -1.6670377 N7_EpiA N7.EpiA.AACTCGGATGAGGG Non-inflamed        TA1
N7.EpiA.AAGGTGCTGTTTGG -2.0550829 1.5275690 -2.6675841 -1.1840525 -5.6798697 N7_EpiA N7.EpiA.AAGGTGCTGTTTGG Non-inflamed        TA1
``
