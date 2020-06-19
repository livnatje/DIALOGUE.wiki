As input DIALOGUE gets single-cell transcriptomes of different cell types (see `tpm (m x n)`, below).

It is usually recommended to also provide a more compact representation of the gene expression (`X (k1 x n)`, below); for example, the first Principle Components (PCs) based on the PCA of each cell type.

The input is provided as `cell.type` objects, each representing a specific cell type or subtype. You can generate these objects with

```
make.cell.type(name = "Cell.type.name",tpm,samples,X,metadata)
```

Where `name` is the cell type name (e.g., "macrophage", "DC", etc.);

`tpm (m x n)` is the single-cell gene expression;

`samples (n x 1)` is the sample identity of each cell; if the data has spatial coordinates then niches within the tissue can be defined as different samples, giving more statistical power to identify multicellular programs (MCPs);

`X (k<sub>1</sub> x n)` the "original feature space"; these can be PCs, NMF components, the gene expression matrix, or any other representation. It is recommended to use a representation with `k1 << n`, and perform the initial dimensionality reduction when using only cells of a specific type or subtype to capture the variation within that specific subset.

`metadata (n x k<sub>2</sub>)` includes any other features of the cells that you might want to include as potential confounders or as biologically meaningful properties. DIALOGUE can then control for the former (see `conf` below) and examine the association of the resulting MCPs with the latter. It will always control for technical variability using the scaled log-transformed number of reads/genes detected, which you can also provide as a `cellQ` column on the `metadata`.

See `?DIALOGUE::make.cell.type` for more information.

Generate a list of the `cell.type` objects you want to include in the analysis (see this as an example). Decide how many MCPs you want to identify (k), and call:

```
R<-DIALOGUE.run(rA = rA,main = "My.data",k = 3,results.dir = "DIALOGUE.results/", conf = c("gender","sample.quality"))
```

`k` specifies the number of multicellular programs (MCPs) that will be identified, but DIALOGUE will always find the same MCPs or a subset of them, no matter which k is used.

If there are any potential confounders that you want DIALOGUE to account for, specify them with `conf`. By default it will just use the cellQ 

See ```?DIALOGUE::DIALOGUE.run``` for more information.

## Output

DIALOGUE will identify sets of co-regulated genes across the different cell types, which we call multicellular programs (MCPs). Each MCP consists of cell-type-specific gene subsets.

The output `R` includes:

`sig` - the multicellular programs (MCPs), given as a list of signatures;

`scores` - the MCPs' scores in each cell;

`gene.pval` - the cross-cell-type p-values of each gene in the MCP;

`pref` - the correlation (R) and association (mixed-effects p-value) between the cell-type-specific components of each MCP.

# Visualization 

In the `results.dir` we can also find plots showing the expression of each MCP across the different cell types

<img src="https://github.com/livnatje/DIALOGUE/blob/master/Images/UCprogram.png" width=400 />

and the MCP composition 

as shown here for the ulcerative colitis MCP we identified with DIALOGUE (Jerby-Arnon and Regev, bioRxiv 2020).


