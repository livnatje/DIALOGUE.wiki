The code to reproduce the spatial MCPs and figures for the lung cancer data (He et al., 2022) is provided [here](https://github.com/livnatje/DIALOGUE/blob/master/Scripts/DLG_repro_SMI.R).

Download the data from the [single cell portal](  https://singlecell.broadinstitute.org/single_cell/data/public/SCP958/dialogue?filename=DLG.input_LungCancer.SMI.rds.zip). Place the zip file in a "Data" folder in your work directory (`workdir`) and unzip.

Second, change the `workdir` to a path to the work directory where the data
```R
DLG.get.file<-function(file1){
  workdir<-"change.to.your.work.directory"
  return(paste0(workdir,file1))
}
```

Run DLG.set.wd() to make sure all the subdirectories in `workdir` exist.

Run `DLG_LungCancer.SMI_run()` or follow the steps below:

1. Download the spatial transcriptomics data

``rA<-readRDS(file = DLG.get.file("Data/DLG.input_LungCancer.SMI.rds"))``

2. Run DIALOGUE to identify the MCPs reported

```R
param<-DLG.get.param(k = 3,seed1 = 1234,
                       frm = "y ~ (1 | fov:slides) + (1 | slides) + x + cellQ + tme.qc",
                       averaging.function = colMeans,
                       center.flag = T,extra.sparse = F,
                       conf = c("cellQ"),covar = c("cellQ","tme.qc"),
                       results.dir = DLG.get.file("/Results/"),
                       plot.flag = F,n.genes = 50,
                       PMD2 = F,spatial.flag = T)
R<-DIALOGUE.run(rA = rA,main = "LungCancer.SMI",param = param)
```

3. Write the results to a Table
```R
DLG_LungCancer.SMI_TableS1C(R)
```

4. Regenerate the figures

```R
DLG_LungCancer.SMI_Figure3(rA = rA)
```

The Figures and Tables subdirectories in `workdir` will include the PDF and csv files at the end of the run. 

