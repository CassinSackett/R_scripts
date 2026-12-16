# R_scripts
These scripts currently support two main papers, and data and rationale are contained within:

#### (1) L.C. Sackett, S.K. Collinge, A.P. Martin 2013.  Do pathogens reduce genetic diversity of their hosts?  Variable effects of sylvatic plague in black-tailed prairie dogs. Molecular Ecology 22: 2441-2555. http://www.colorado.edu/eeb/sackett/LorenSackett/Publications_files/Sackett_recolonization_final.pdf 

These scripts were written to simulate a population of heterozygosity estimates for analysis of very small sample sizes. 

The first (Heterozygosity_randomization.txt) is a script for heterozygosity randomization procedures:
In this case, pre-plague vs. post-recolonization heterozygosity in each population separately
Ho = average observed heterozygosity across loci for each individual

The second (Heterozygosity_Simulation.txt) is a script for simulating heterozygosity in a hypothetical population by drawing from values in real populations
preplague3 are the real heterozygosity values in 3 populations


#### (2) Watts et al. in prep:  Asymmetric gene flow across a subspecies contact zone with implications for evolution under climate change

This is a single script primarily designed to make several plots: 
1. Structure-based ancestry pie charts (population means) on a map
2. PCA of genotypes
3. Relative migration plotted on top of the map with Structure-based ancestry pie charts (using a zoomed-in portion of the original map)
4. Heat maps of asymmetric gene flow


