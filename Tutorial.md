# UNDER CONSTRUCTION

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

It can be helpful to take a look at example input objects if you are unsure how your own files should be formatted.

For instance, you can take a look at the first five rows/columns of the `func_tab` table like this:

```R
func_tab[1:5, 1:5]

#        SRR2912782_bin.17 14207_6_11 ERR688549_bin.7 20298_3_1 ERR1305881_bin.83
# K04749                 0          0               0         0                 0
# K16052                 0          0               0         0                 0
# K01956                 1          1               1         1                 1
# K17218                 0          0               0         0                 0
# K01474                 0          0               0         0                 0
```


### Compute contributional alpha diversity

You can see the default alpha diversity metrics in `FuncDiv` with this command:

```R
names(FuncDiv_alpha_metrics)
```

Some alpha diversity metrics, from the macroecological literature, are only appropriate for absolute counts of individuals. We will focus on this subset, which returns the same values regardless whether the taxa abundances are absolute or relative (the latter being appropriate for sequencing data):

```R
metrics <- c("richness", "shannon_index", "berger_parker_dominance", "ENS_pie",
             "heips_evenness", "pielous_evenness", "gini_simpson_index",
             "simpsons_evenness", "inverse_simpson_index", "faiths_pd")
```

These metrics were largely ported over from the `scikit-bio` Python package, and you can read the metric descriptions [here](http://scikit-bio.org/docs/latest/generated/skbio.diversity.alpha.html#module-skbio.diversity.alpha).

The list contains functions for computing each metric - you can see the function details with a command like this:

```R
FuncDiv_alpha_metrics$richness

# function (x) 
# {
#     length(which(x > 0))
# }
```

Richness is the simplest type of alpha diversity (sometimes referred to as 'observed OTUs' or 'observed taxa', depending on the data type), as it is simply the number of different categories present.




