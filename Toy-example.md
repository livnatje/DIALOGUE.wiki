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

You can also reproduce the colon/IBD MCPs reported in our paper using the following code 
```
# Download the data
rA<-readRDS(system.file("extdata", "IBD.data.rds", package = "DIALOGUE"))
# Call DIALOGUE
R<-DIALOGUE.run(rA = rA,main = "IBD",k = 2,results.dir = "DIALOGUE.results/")
```