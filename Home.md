# **Welcome to the DIALOGUE!**

DIALOGUE is a dimensionality reduction method that uses cross-cell-type associations to identify multicellular programs (MCPs) and map the cell transcriptome as a function of its environment. Given single-cell data, it combines penalized matrix decomposition with multilevel modeling to identify generalizable MCPs and examines their association with specific phenotypes of interest. By doing so it also robustly recovers spatial information and can characterize the cell environment based only based on its transcriptome.

<img src="https://github.com/livnatje/DIALOGUE/blob/master/Images/DIALOGUEoverview.png" width=400 />

# **Requirements**

* R (tested in R version 3.4.0).
* R libraries: lme4, lmerTest, PMA, plyr, matrixStats, psych, stringi, RColorBrewer, unikn, reshape2, ggplot2

# **Quick start**

To install you can either use ```devtools::install_github("DIALOGUE",your_user_name)``` or just download tha package and use ```devtools::install("DIALOGUE")```

Here you can find simple step-by-step examples on [**existing data**](https://github.com/livnatje/DIALOGUE/wiki/Example) and [**new data**](https://github.com/livnatje/DIALOGUE/wiki/Find-Multicellular-Programs-in-Your-Data!).

# General notes

DIALOGUE will identify multicellular programs, such that each program will have different cell-type-specific components. It will generate figures to depict the association between the different cell-type-components of each multicellular program.

# Citation

Jerby-Arnon and Regev _**Mapping multicellular programs from single-cell transcriptomes**_.

