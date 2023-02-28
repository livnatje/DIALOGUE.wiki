Here we will show how to run [DIALOGUE](https://www.nature.com/articles/s41587-022-01288-0) with a Seurat object, using a toy example based on the [PBMC dataset](https://satijalab.org/seurat/articles/pbmc3k_tutorial.html).

Note that this is a rundown on code provided in `DIALOGUE_SeuratExample`. For testing use the code below and make sure you get the same results

```{r}
  R <- DIALOGUE_SeuratExample(outputdir)
  print(R$MCPs$MCP1$A.up)
  [1] "C1orf162" "TMSB10"  
  print(R$MCPs$MCP1$A.down)
  [1] "BLK"      "CD8A"     "CD8B"     "CPNE2"    "CXCR6"    "GZMK"     "HLA-DRB5" "LAG3"     "MT-CYB"   "SLC4A10" 
```


First, we will download the PBMC data and simulate a toy example.

```{r}
  obj<-DIALOGUE_example.initialize(installation.flag = F)
```

Note that we always need to have a cell subtype information in the meta.data field. This information will be used to subset the data per cell type.

```{r}
  obj@meta.data$cell.subtypes<-obj@meta.data$seurat_annotations
```

We also always need to have sample information in the meta.data field. Note that this is not real sample information, but is just generated for this example.

```{r}
  obj@meta.data$samples <- sample(c(paste0("sample",1:16)), size = ncol(pbmc3k), replace =TRUE)
  b1<-is.element(obj@meta.data$cell.subtypes,c("Naive CD4 T","CD14+ Mono"))
  b2<-is.element(obj@meta.data$cell.subtypes,c("Memory CD4 T","FCGR3A+ Mono"))
  b3<-is.element(obj@meta.data$cell.subtypes,c("CD8 T","DC"))
  b4<-is.element(obj@meta.data$cell.subtypes,c("NK","B"))
  obj@meta.data$samples[b1] <- sample(c(paste0("sample",1:5)), size = sum(b1), replace =TRUE)
  obj@meta.data$samples[b2] <- sample(c(paste0("sample",6:10)), size = sum(b2), replace =TRUE)
  obj@meta.data$samples[b3] <- sample(c(paste0("sample",11:12)), size = sum(b3), replace =TRUE)
  obj@meta.data$samples[b4] <- sample(c(paste0("sample",13:16)), size = sum(b4), replace =TRUE)  
```

Next we will generate cell type specific objects compatible with DIALOGUE and will run DIALOGUE to identify MCPs spanning T cells and meyloid cells. Note that here we will use `DIALOGUE_make.cell.type.seurat` instead of `make.cell.type`.

`DIALOGUE_make.cell.type.seurat` gets as input the Seurat object, subsets it to include only the cell type of interest and prepares it as input for DIALOGUE. 

```{r}
  r1<- DIALOGUE_make.cell.type.seurat(obj, cell.subtypes = c("Naive CD4 T","Memory CD4 T","CD8 T","NK"), name = "A")
  r2<- DIALOGUE_make.cell.type.seurat(obj, cell.subtypes = c("CD14+ Mono","FCGR3A+ Mono","DC","B"), name = "B")
  
  rA<- list(A = r1,B = r2)
  
  R <- DIALOGUE.run(rA = rA, # list of cell.type objects
                    main = "ToyExample",
                    k = 2, # number of MCPs to identify
                    results.dir = results.dir,
                    spatial.flag = F,plot.flag = T,
                    conf = "cellQ")
```

Because of the way we simulated the data, we can see that the MCPs in this case mark specific cell subtypes, as expected.

```{r}
  # MCP1 marks CD8 T cells and DCs
  par(mfrow=c(1,2),oma = c(8, 1, 0, 5),xpd = T)
  boxplot(-R$scores$A$MCP1~R$scores$A$cell.subtypes,xlab = "",ylab = "MCP1",las=2)
  boxplot(-R$scores$B$MCP1~R$scores$B$cell.subtypes,xlab = "",ylab = "MCP1",las=2)
```


