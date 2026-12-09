# The Stanford RNA 3D Folding Part 2 Competition

[Stanford RNA 3D Folding Kaggle Competition ](https://www.kaggle.com/competitions/stanford-rna-3d-folding-2/overview)

## Objective: given the sequence of RNA predict its 3D coordinates.
### Features: Sequence identity, evolutionary co-variation, and homologous 3D templates are used by  AI model to predict 3D coordinates.
### Limitations: computationally predicted RNA structures does not inform function. The 3D model of RNA still needs to be annotated to determine its function.
### Assumptions:


### Dataset [Competition Dataset](https://www.kaggle.com/competitions/stanford-rna-3d-folding-2/data)

## Analysis Pipeline
	- Step 1: Use the following models
		- TBM
		- Boltz2
		- RNAPro
		- DRFold2
		- ProteniX
	-   to categorized sequences by their length and and allocate prediction slots  for them in the models to prevent models encountering out-of-memory errors.
	- Step 2: Run the TBM model and improve structures
		- normalize alignments and keep top 30 normalized templates.
		- take the top-scoring template as is.
		- fill in gaps using linear interpolation.
		- apply Laplacian smoothing to remove sharp edges and steric self-avoidance for chains of lengths greater than 25.
	- Step 3: Run DRFold2 on Short Sequences
		- Compute energy score per output, normalize and keep the top-5 scoring structures.
	- Step 4: Run RNAPro for Sequences Under 1000 nt
	- Step 5: Run Boltz2 for Short and Mid-Range Sequences
	- Step 6: Run ProteniX with a sliding-window chunking for sequences greater than 512 nucleotides.

### References
#### https://www.kaggle.com/code/qamarmath/beginner-to-advanced-rna-3d-structure-predicti
