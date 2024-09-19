Welcome to the TGFM wiki! TGFM is a package to fine-map causal tissues and genes at disease-associated loci based on the integration of GWAS dat and multi-tissue-eQTL data. **At the moment, TGFM only works on Linux**. TGFM can be run on a single disease/trait in five steps:

**1. [Estimating causal eQTL effect size distributions](https://github.com/BennyStrobes/TGFM/wiki/1.-Estimating-causal-eQTL-effect-size-distributions)** for gene-tissue pairs with SuSiE from external eQTL data. This can be done from individual genotypes and expression data, or alternatively eQTL summary statistics and in-sample genotype data.

**2. [Preparing input data for TGFM](https://github.com/BennyStrobes/TGFM/wiki/2.-Preparing-input-data-for-TGFM)** This steps prepares the input data for TGFM. It integrates GWAS data with the causal eQTL effect size distributions (estimated in step 1). It also randomly samples 100 cis-predicted expression models for each gene-tissue pair (i.e. sample from the causal eQTL effect size distributions in step 1)

**3. [Run TGFM without sampling](https://github.com/BennyStrobes/TGFM/wiki/3.-Run-TGFM-without-sampling)** We must first run TGFM (without sampling) across all windows in the genome. The output of this run is used to infer the tissue-specific prior (step 4).

**4. [Learn TGFM tissue-specific prior](https://github.com/BennyStrobes/TGFM/wiki/4.-Learn-TGFM-tissue%E2%80%90specific-prior)** Leverage genome-wide information to learn the contribution of each tissue on the disease/trait and the contribution of non-mediated variants on the disease/trait.

**5. [Run TGFM](https://github.com/BennyStrobes/TGFM/wiki/5.-Run-TGFM)** We can now run TGFM on any region of the genome and calculate TGFM PIP inclusion probabilities for gene-tissue pairs, genes, and non-mediated genetic variants.
