
This function generates a cell.type object for DIALOGUE.

Run ```make.cell.type(name,tpm,samples,cellQ,X,conf)``` to generate a cell.type object for each cell type or cell subtype in your data (see `?DIALOGUE::make.cell.type` for more information). 

`name` cell type name (e.g., macrophages, DCs, etc.)

`tpm (m x n)` gene expression or any type of single-cell profiling (mxn)

`samples (nx1)` the sample identify of each cell; if the data has spatial coordinates then niches within the tissue can be defined as different samples, giving more statistical power to identify multicellular programs (MCPS)

`cellQ (nx1)` cell quality measures as the number of reads/genes detected, as well as additional covariates 

`X (kxn)` features matrix that will be used as the "original feature space"; these can be PCs, NMF components, the gene expression matrix or any other representation. 