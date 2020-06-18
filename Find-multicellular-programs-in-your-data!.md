First, generate a `cell.type` object for each cell type or cell subtype in your data:

```
make.cell.type(name,tpm,samples,cellQ,X,conf)
```

*Input*
`name` cell type name (e.g., macrophages, DCs, etc.)

`tpm (m x n)` gene expression or any type of single-cell profiling (mxn)

`samples (n x r)` the sample identify of each cell; if the data has spatial coordinates then niches within the tissue can be defined as different samples, giving more statistical power to identify multicellular programs (MCPs)

`cellQ (n x 1)` cell quality measures as the number of reads/genes detected, as well as additional covariates 

`X (k1 x n)` features matrix that will be used as the "original feature space"; these can be PCs, NMF components, the gene expression matrix, or any other representation. It is recommended to use a representation with `k1 << n`.

See `?DIALOGUE::make.cell.type` for more information.

Given a list of these `cell.type` objects DIALOGUE will then identify the top k MCPs in the data.

```
R<-DIALOGUE.run(rA = rA,main = "My.data",k = 2,results.dir = "DIALOGUE.results/")
```

