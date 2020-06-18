make.cell.type

Description

This function generates a cell.type object for DIALOGUE.

Usage

make.cell.type(
  name,
  tpm,
  samples,
  cellQ,
  X = NULL,
  conf = NULL,
  tpmAv = t(average.mat.rows(t(tpm), samples))
)
Arguments

name	
cell type name
tpm	
gene expression or any type of single-cell profiling (mxn)
samples	
the sample of each cell (1xn)
cellQ	
cell quality measures, e.g., number of reads/genes detected (1xn)
X	
features matrix (kxn), e.g., PCs, NMF components, tpm etc.; these features will be used to identify the multicellular programs.
Fields

cell.type
a representation of a specific type of cells
