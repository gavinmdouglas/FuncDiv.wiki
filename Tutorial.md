# FuncDiv Tutorial

This tutorial will highlight the key `FuncDiv` functions. Make sure you [install the R package](https://github.com/gavinmdouglas/FuncDiv/wiki/Installation), if you have not already.


### Read in test files

This tutorial will focus on several example files that are included in the `FuncDiv` GitHub repo.

First, clone the repository (if you did not already download it during installation).

Then open a new `R` session and navigate to the example data folder:

```R
setwd("Path/to/FuncDiv/example_files/")
```

These files are present in the `example_files` folder:

* `func_input.tsv.gz` - Table of gene (KEGG ortholog) copy numbers per taxon (metagenome-assembled genomes)

* `taxa_input.tsv.gz` - Table of taxon abundances per sample

* `contrib_input.tsv.gz` - Table of combined gene copy numbers per taxon and taxon abundance per sample. This is in contributional format (an extremely long file), which is an alternative to inputting the two above tables.

* `taxa.tree` - Phylogenetic tree of all metagenome-assembled genomes


Read in all these files.

```R
func_tab <- read.table("func_input.tsv.gz",
                       header = TRUE, sep = "\t", row.names = 1, check.names = FALSE)

abun_tab <- read.table("taxa_input.tsv.gz",
                       header = TRUE, sep = "\t", row.names = 1, check.names = FALSE)

contrib_tab <- read.table("contrib_input.tsv.gz",
                          header = TRUE, sep = "\t", stringsAsFactors = FALSE, check.names = FALSE)

in_tree <- ape::read.tree("taxa.tree")
```
