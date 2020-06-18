The data for testing is provided in the 
[Single Cell Portal](https://singlecell.broadinstitute.org/single_cell/study/SCP958/dialogue#study-download)
(download and uncompress the package to the DIALOGUE directory).

To run a toy example, download the toy example data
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
`k` denotes the number of multicellular programs (MCPs) that will be identified. The different MCPs are not correlated with one another, and the cross-cell-type correlations observed within an MCP usually decreases with k, such that the first few MCPs depict most of the multicellular co-expression. DIALOGUE will always find the same MCPs or a subset of them, no matter which k is used.

You can also reproduce the colon/IBD MCPs reported in our paper using the following code 
```
rA<-readRDS(system.file("extdata", "IBD.data.rds", package = "DIALOGUE"))
R<-DIALOGUE.run(rA = rA,main = "IBD",k = 2,results.dir = "DIALOGUE.results/")
```

## Output

DIALOGUE will identify multicellular programs (MCPs), such that each MCP will have different cell-type-specific components. The output `R` consists of the following components:

`sig` - the multicellular programs (MCPs), given as a list of signatures;

`scores` - the MCPs' scores in each cell;

`gene.pval` - the cross-cell-type p-values of each gene in the MCP;

`pref` - the correlation (R) and association (mixed-effects p-value) between the cell-type-specific components of each MCP.

DIALOGUE will generate figures to depict the association between the MCP components, as shown here for the ulcerative colitis MCP we identified

<img src="https://github.com/livnatje/DIALOGUE/blob/master/Images/UCprogram.png" width=400 />

And show the composition of the MCPs


See ```?DIALOGUE::DIALOGUE.run``` for more information.