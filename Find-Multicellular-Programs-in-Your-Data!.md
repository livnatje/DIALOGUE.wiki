
This function generates a cell.type object for DIALOGUE.

Run ```make.cell.type(name,tpm,samples,cellQ,X,conf)``` to generate a cell.type object for each cell type or cell subtype in your data (see `?DIALOGUE::make.cell.type` for more information). 

`name.` cell type name

`tpm` gene expression or any type of single-cell profiling (mxn)

`samples` the sample identify of each cell; if the data has spatial coordinates then niches within the tissue can be defined as different samples to identify multicellular programs (MCPs) (1xn)

`cellQ` cell quality measures, e.g., number of reads/genes detected, as well as additional covariates (1xn)

`X` features matrix (kxn), e.g., PCs, NMF components, tpm etc.; these features will be used to identify the MCPs.