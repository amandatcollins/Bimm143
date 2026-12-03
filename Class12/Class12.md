# Class 12
Amanda Collins (A17767170)

## Background

Today we will do our first RNASeq analysis of a dataset from a study of
a common synthetic glucorticoid, called dexamethasone, on airway smooth
myscle cells.

## Data Import

There are two input CSV files to read, the first is so-called “counts”
data and the second is metadata about the design of the experiment
(i.e. the column in “counts”):

``` r
counts <- read.csv("airway_scaledcounts.csv", row.names=1)
metadata <-  read.csv("airway_metadata.csv")
```

> Q1. How many genes are in this dataset?

``` r
head(counts)
```

                    SRR1039508 SRR1039509 SRR1039512 SRR1039513 SRR1039516
    ENSG00000000003        723        486        904        445       1170
    ENSG00000000005          0          0          0          0          0
    ENSG00000000419        467        523        616        371        582
    ENSG00000000457        347        258        364        237        318
    ENSG00000000460         96         81         73         66        118
    ENSG00000000938          0          0          1          0          2
                    SRR1039517 SRR1039520 SRR1039521
    ENSG00000000003       1097        806        604
    ENSG00000000005          0          0          0
    ENSG00000000419        781        417        509
    ENSG00000000457        447        330        324
    ENSG00000000460         94        102         74
    ENSG00000000938          0          0          0

``` r
nrow(counts)
```

    [1] 38694

> Q2. How many `control` cell lines do we have?

``` r
head(metadata)
```

              id     dex celltype     geo_id
    1 SRR1039508 control   N61311 GSM1275862
    2 SRR1039509 treated   N61311 GSM1275863
    3 SRR1039512 control  N052611 GSM1275866
    4 SRR1039513 treated  N052611 GSM1275867
    5 SRR1039516 control  N080611 GSM1275870
    6 SRR1039517 treated  N080611 GSM1275871

``` r
sum(metadata$dex == "control")
```

    [1] 4

## Analysis

``` r
head(counts)
```

                    SRR1039508 SRR1039509 SRR1039512 SRR1039513 SRR1039516
    ENSG00000000003        723        486        904        445       1170
    ENSG00000000005          0          0          0          0          0
    ENSG00000000419        467        523        616        371        582
    ENSG00000000457        347        258        364        237        318
    ENSG00000000460         96         81         73         66        118
    ENSG00000000938          0          0          1          0          2
                    SRR1039517 SRR1039520 SRR1039521
    ENSG00000000003       1097        806        604
    ENSG00000000005          0          0          0
    ENSG00000000419        781        417        509
    ENSG00000000457        447        330        324
    ENSG00000000460         94        102         74
    ENSG00000000938          0          0          0

### Our plan

We want to compare “control” vs “treated” (i.e. no-drug vs drug
experiments). We can calculate the mean count value for every gene
(rows) in all 4 “control” experiments and compare it to the mean “count”
value in all “treated” experiments (columns).

1.  Extract all “control” columns
2.  Calculate the mean for each gene (row) of these columns

``` r
control.inds <- metadata$dex == "control"
```

``` r
control.counts <- counts[,control.inds]
dim(control.counts)
```

    [1] 38694     4

``` r
head(control.counts)
```

                    SRR1039508 SRR1039512 SRR1039516 SRR1039520
    ENSG00000000003        723        904       1170        806
    ENSG00000000005          0          0          0          0
    ENSG00000000419        467        616        582        417
    ENSG00000000457        347        364        318        330
    ENSG00000000460         96         73        118        102
    ENSG00000000938          0          1          2          0

`library(dplyr) control <- metadata %>% filter(dex=="control") control.counts <- counts %>% select(control$id)  control.mean <- rowSums(control.counts)/4 head(control.mean)`

> Q3. How would you make the above code in either approach more robust?
> Is there a function that could help here?

Use the `rowMeans()` function.

``` r
control.mean <- rowMeans(control.counts)
```

> Q4. Follow the same procedure for the treated samples (i.e. calculate
> the mean per gene across drug treated samples and assign to a labeled
> vector called treated.mean)

``` r
treated.mean <- rowMeans(counts[,metadata$dex == "treated"])
```

For easy book-keeping, let’s store these two mean values together in one
data.frame called `meancounts`

``` r
meancounts <- data.frame(control.mean, treated.mean)
```

> Q5. Make a plot with base R or ggplot2 of treated vs control mean
> values.

``` r
plot(meancounts)
```

![](Class12_files/figure-commonmark/unnamed-chunk-13-1.png)

``` r
library(ggplot2)

ggplot(meancounts)+
  aes(control.mean,treated.mean)+
  geom_point(alpha=0.2)
```

![](Class12_files/figure-commonmark/unnamed-chunk-14-1.png)

> Q6. Try plotting both axes on a log scale. What is the argument to
> plot() that allows you to do this? (Re-draw or re-plot these on a
> log-log axis scale)

``` r
plot(meancounts, log="xy")
```

    Warning in xy.coords(x, y, xlabel, ylabel, log): 15032 x values <= 0 omitted
    from logarithmic plot

    Warning in xy.coords(x, y, xlabel, ylabel, log): 15281 y values <= 0 omitted
    from logarithmic plot

![](Class12_files/figure-commonmark/unnamed-chunk-15-1.png)

``` r
ggplot(meancounts)+
  aes(control.mean,treated.mean)+
  geom_point(alpha=0.2) +  
scale_x_log10() +
 scale_y_log10()
```

    Warning in scale_x_log10(): log-10 transformation introduced infinite values.

    Warning in scale_y_log10(): log-10 transformation introduced infinite values.

![](Class12_files/figure-commonmark/unnamed-chunk-16-1.png)

We can compare the mean values of treated and control in terms of “log
fold change values”. Typically we use log2 units of “treated/control”:

``` r
# No change = 0
log2(20/20)
```

    [1] 0

``` r
# Up x2 = 1
log2(40/20)
```

    [1] 1

``` r
# Down x2 = -1
log2(20/40)
```

    [1] -1

Let’s add our Log2 Fold Change `log2fc` values to our `meancounts` data
frame

``` r
meancounts$log2fc <- log2(meancounts$treated.mean / meancounts$control.mean)
```

``` r
head(meancounts)
```

                    control.mean treated.mean      log2fc
    ENSG00000000003       900.75       658.00 -0.45303916
    ENSG00000000005         0.00         0.00         NaN
    ENSG00000000419       520.50       546.00  0.06900279
    ENSG00000000457       339.75       316.50 -0.10226805
    ENSG00000000460        97.25        78.75 -0.30441833
    ENSG00000000938         0.75         0.00        -Inf

A common threshold for calling a gene “up regulated” is a log2fc value
of +2. For “down regulated” it is -2.

First filter out zero count genes - as we cannot say anything about them
if we don’t have any count data for them.

``` r
zero.vals <- which(meancounts[,1:2]==0, arr.ind=TRUE)

to.rm <- unique(zero.vals[,1])
mycounts <- meancounts[-to.rm,]
head(mycounts)
```

                    control.mean treated.mean      log2fc
    ENSG00000000003       900.75       658.00 -0.45303916
    ENSG00000000419       520.50       546.00  0.06900279
    ENSG00000000457       339.75       316.50 -0.10226805
    ENSG00000000460        97.25        78.75 -0.30441833
    ENSG00000000971      5219.00      6687.50  0.35769358
    ENSG00000001036      2327.00      1785.75 -0.38194109

> Q7. What is the purpose of the arr.ind argument in the which()
> function call above? Why would we then take the first column of the
> output and need to call the unique() function?

The arr.ind = TRUE argument makes which() return the row and column
positions of every TRUE value. We take the first column because it holds
the row numbers, and rows are genes. We want to know which genes to
remove.

``` r
up.ind <- mycounts$log2fc > 2
down.ind <- mycounts$log2fc < (-2)
```

> Q8. How many up regulated genes we have at the greater than 2 fc
> level?

``` r
sum(mycounts$log2fc >= 2)
```

    [1] 314

## DESeq2 Analysis

Let’s do this properly and put a P-value on these differences to keep
our inner stats nerd happy!

``` r
library(DESeq2)
```

To use DESeq2, we need to have our input data (our `counts` and
`metadata`) stored together in a specific format that DESeq uses.

``` r
# Set up DESeq
dds <- DESeqDataSetFromMatrix(countData=counts,
                              colData=metadata,
                              design=~dex)
```

    converting counts to integer mode

    Warning in DESeqDataSet(se, design = design, ignoreRank): some variables in
    design formula are characters, converting to factors

``` r
dds <- DESeq(dds)
```

    estimating size factors

    estimating dispersions

    gene-wise dispersion estimates

    mean-dispersion relationship

    final dispersion estimates

    fitting model and testing

``` r
res <- results(dds)
head(res)
```

    log2 fold change (MLE): dex treated vs control 
    Wald test p-value: dex treated vs control 
    DataFrame with 6 rows and 6 columns
                      baseMean log2FoldChange     lfcSE      stat    pvalue
                     <numeric>      <numeric> <numeric> <numeric> <numeric>
    ENSG00000000003 747.194195      -0.350703  0.168242 -2.084514 0.0371134
    ENSG00000000005   0.000000             NA        NA        NA        NA
    ENSG00000000419 520.134160       0.206107  0.101042  2.039828 0.0413675
    ENSG00000000457 322.664844       0.024527  0.145134  0.168996 0.8658000
    ENSG00000000460  87.682625      -0.147143  0.256995 -0.572550 0.5669497
    ENSG00000000938   0.319167      -1.732289  3.493601 -0.495846 0.6200029
                         padj
                    <numeric>
    ENSG00000000003  0.163017
    ENSG00000000005        NA
    ENSG00000000419  0.175937
    ENSG00000000457  0.961682
    ENSG00000000460  0.815805
    ENSG00000000938        NA

``` r
2000*0.05
```

    [1] 100

``` r
38600*0.05
```

    [1] 1930

## Summary Figure

A common plot in this type of work combines log2fc values and adjusted
P-values together into one figure to highlight genes to focus on that
both change a lot in expression values and that change is significant.
Some folks call this a volcano plot.

``` r
ggplot(res)+
  aes(log2FoldChange,padj)+
  geom_point()
```

    Warning: Removed 23549 rows containing missing values or values outside the scale range
    (`geom_point()`).

![](Class12_files/figure-commonmark/unnamed-chunk-30-1.png)

``` r
ggplot(res)+
  aes(log2FoldChange, log(padj))+
  geom_point()
```

    Warning: Removed 23549 rows containing missing values or values outside the scale range
    (`geom_point()`).

![](Class12_files/figure-commonmark/unnamed-chunk-31-1.png)

``` r
ggplot(res)+
  aes(log2FoldChange, -log(padj))+
  geom_point() +
  geom_vline(xintercept=-2,col="red") +
   geom_vline(xintercept=2,col="red") +
   geom_hline(yintercept=2,col="red")
```

    Warning: Removed 23549 rows containing missing values or values outside the scale range
    (`geom_point()`).

![](Class12_files/figure-commonmark/unnamed-chunk-32-1.png)

Add color to our volcano plot to more clearly highlight the subset of
genes that we will take forward next class to further analysis.

``` r
# Setup our custom point color vector 
mycols <- rep("gray", nrow(res))
mycols[ abs(res$log2FoldChange) > 2 ]  <- "pink" 

inds <- (res$padj < 0.01) & (abs(res$log2FoldChange) > 2 )
mycols[ inds ] <- "lightblue"

# Volcano plot with custom colors 
plot( res$log2FoldChange,  -log(res$padj), 
 col=mycols, ylab="-Log(P-value)", xlab="Log2(FoldChange)" )

# Cut-off lines
abline(v=c(-2,2), col="gray", lty=2)
abline(h=-log(0.1), col="gray", lty=2)
```

![](Class12_files/figure-commonmark/unnamed-chunk-33-1.png)

## Save our results so far.

``` r
write.csv(res, file="my_results.csv")
```

## Adding Annotation

Our main results to date are in the object called `res`. It has only
EMSEMBLE IDs at the moment `rownames(res)`.

``` r
head(res)
```

    log2 fold change (MLE): dex treated vs control 
    Wald test p-value: dex treated vs control 
    DataFrame with 6 rows and 6 columns
                      baseMean log2FoldChange     lfcSE      stat    pvalue
                     <numeric>      <numeric> <numeric> <numeric> <numeric>
    ENSG00000000003 747.194195      -0.350703  0.168242 -2.084514 0.0371134
    ENSG00000000005   0.000000             NA        NA        NA        NA
    ENSG00000000419 520.134160       0.206107  0.101042  2.039828 0.0413675
    ENSG00000000457 322.664844       0.024527  0.145134  0.168996 0.8658000
    ENSG00000000460  87.682625      -0.147143  0.256995 -0.572550 0.5669497
    ENSG00000000938   0.319167      -1.732289  3.493601 -0.495846 0.6200029
                         padj
                    <numeric>
    ENSG00000000003  0.163017
    ENSG00000000005        NA
    ENSG00000000419  0.175937
    ENSG00000000457  0.961682
    ENSG00000000460  0.815805
    ENSG00000000938        NA

We will use two bioconductor packages to add gene symbols and entrez IDs
to our results. **AnntationDbi** and **org.Hs.eg.db**

To install these we need to use BiocManager `BiocManager::install()`

``` r
library(AnnotationDbi)
library(org.Hs.eg.db)
```

Let’s first have a peak at the different database formats we can “map”
between:

``` r
columns(org.Hs.eg.db)
```

     [1] "ACCNUM"       "ALIAS"        "ENSEMBL"      "ENSEMBLPROT"  "ENSEMBLTRANS"
     [6] "ENTREZID"     "ENZYME"       "EVIDENCE"     "EVIDENCEALL"  "GENENAME"    
    [11] "GENETYPE"     "GO"           "GOALL"        "IPI"          "MAP"         
    [16] "OMIM"         "ONTOLOGY"     "ONTOLOGYALL"  "PATH"         "PFAM"        
    [21] "PMID"         "PROSITE"      "REFSEQ"       "SYMBOL"       "UCSCKG"      
    [26] "UNIPROT"     

We can use the `mapIds()` function to translate or map our “EMSEMBL”
format rownames to gene “SYMBOL” or any other database listed here.

``` r
res$symbol <- mapIds(org.Hs.eg.db,
       keys=rownames(res), # Our current IDs
       keytype = "ENSEMBL", # Their current format
       column = "SYMBOL") # The format we want!
```

    'select()' returned 1:many mapping between keys and columns

``` r
head(res)
```

    log2 fold change (MLE): dex treated vs control 
    Wald test p-value: dex treated vs control 
    DataFrame with 6 rows and 7 columns
                      baseMean log2FoldChange     lfcSE      stat    pvalue
                     <numeric>      <numeric> <numeric> <numeric> <numeric>
    ENSG00000000003 747.194195      -0.350703  0.168242 -2.084514 0.0371134
    ENSG00000000005   0.000000             NA        NA        NA        NA
    ENSG00000000419 520.134160       0.206107  0.101042  2.039828 0.0413675
    ENSG00000000457 322.664844       0.024527  0.145134  0.168996 0.8658000
    ENSG00000000460  87.682625      -0.147143  0.256995 -0.572550 0.5669497
    ENSG00000000938   0.319167      -1.732289  3.493601 -0.495846 0.6200029
                         padj      symbol
                    <numeric> <character>
    ENSG00000000003  0.163017      TSPAN6
    ENSG00000000005        NA        TNMD
    ENSG00000000419  0.175937        DPM1
    ENSG00000000457  0.961682       SCYL3
    ENSG00000000460  0.815805       FIRRM
    ENSG00000000938        NA         FGR

We can also add “GENENAME” and “ENTREZID”. can you add these in the same
way resulting in a `res$genename` and `res$entrez` columns in our main
`res` results object:

``` r
res$symbol <- mapIds(org.Hs.eg.db,
       keys=rownames(res), # Our current IDs
       keytype = "ENSEMBL", # Their current format
       column = "SYMBOL") # The format we want!
```

    'select()' returned 1:many mapping between keys and columns

``` r
res$genename <- mapIds(org.Hs.eg.db,
       keys=rownames(res), 
       keytype = "ENSEMBL", 
       column = "GENENAME") 
```

    'select()' returned 1:many mapping between keys and columns

``` r
res$entrez <- mapIds(org.Hs.eg.db,
       keys=rownames(res), 
       keytype = "ENSEMBL", 
       column = "ENTREZID") 
```

    'select()' returned 1:many mapping between keys and columns

``` r
head(res)
```

    log2 fold change (MLE): dex treated vs control 
    Wald test p-value: dex treated vs control 
    DataFrame with 6 rows and 9 columns
                      baseMean log2FoldChange     lfcSE      stat    pvalue
                     <numeric>      <numeric> <numeric> <numeric> <numeric>
    ENSG00000000003 747.194195      -0.350703  0.168242 -2.084514 0.0371134
    ENSG00000000005   0.000000             NA        NA        NA        NA
    ENSG00000000419 520.134160       0.206107  0.101042  2.039828 0.0413675
    ENSG00000000457 322.664844       0.024527  0.145134  0.168996 0.8658000
    ENSG00000000460  87.682625      -0.147143  0.256995 -0.572550 0.5669497
    ENSG00000000938   0.319167      -1.732289  3.493601 -0.495846 0.6200029
                         padj      symbol               genename      entrez
                    <numeric> <character>            <character> <character>
    ENSG00000000003  0.163017      TSPAN6          tetraspanin 6        7105
    ENSG00000000005        NA        TNMD            tenomodulin       64102
    ENSG00000000419  0.175937        DPM1 dolichyl-phosphate m..        8813
    ENSG00000000457  0.961682       SCYL3 SCY1 like pseudokina..       57147
    ENSG00000000460  0.815805       FIRRM FIGNL1 interacting r..       55732
    ENSG00000000938        NA         FGR FGR proto-oncogene, ..        2268

## Pathways Analysis

For this analysis we need 3 more packages that I can install with
`BiocManager::install( c("pathview","gage","gageData"))`

``` r
library(pathview)
```

    ##############################################################################
    Pathview is an open source software package distributed under GNU General
    Public License version 3 (GPLv3). Details of GPLv3 is available at
    http://www.gnu.org/licenses/gpl-3.0.html. Particullary, users are required to
    formally cite the original Pathview paper (not just mention it) in publications
    or products. For details, do citation("pathview") within R.

    The pathview downloads and uses KEGG data. Non-academic uses may require a KEGG
    license agreement (details at http://www.kegg.jp/kegg/legal.html).
    ##############################################################################

``` r
library(gage)
```

``` r
library(gageData)
```

As input gage wants a simple vector of importance (e.g. our
log2fold-change values) that has the correct gene IDs set as the
`names()`.

``` r
x <- c(barry=1,kris=5,amanda=10)
x
```

     barry   kris amanda 
         1      5     10 

``` r
names(x) <- c("student1", "student2", "student3")
x
```

    student1 student2 student3 
           1        5       10 

``` r
foldchanges = res$log2FoldChange
names(foldchanges) <- res$entrez
```

``` r
# Load my gene-sets/pathways
data(kegg.sets.hs)
keggres=gage(foldchanges, gsets=kegg.sets.hs)
```

What is in our gage results?

``` r
attributes(keggres)
```

    $names
    [1] "greater" "less"    "stats"  

Look at the top 3 “down regulated” KEGG pathways

``` r
head(keggres$less, 3)
```

                                          p.geomean stat.mean        p.val
    hsa05332 Graft-versus-host disease 0.0004250607 -3.473335 0.0004250607
    hsa04940 Type I diabetes mellitus  0.0017820379 -3.002350 0.0017820379
    hsa05310 Asthma                    0.0020046180 -3.009045 0.0020046180
                                            q.val set.size         exp1
    hsa05332 Graft-versus-host disease 0.09053792       40 0.0004250607
    hsa04940 Type I diabetes mellitus  0.14232788       42 0.0017820379
    hsa05310 Asthma                    0.14232788       29 0.0020046180

We can take any of these “pathways” via their KEGG hsa ID and our
`foldchanges` vector and see how our genes map to the pathway.

``` r
pathview(gene.data=foldchanges, pathway.id="hsa05310")
```

    'select()' returned 1:1 mapping between keys and columns

    Info: Working in directory /Users/amandacollins/Desktop/BIMM 143/BImm_143_github/Class12

    Info: Writing image file hsa05310.pathview.png

![](hsa05310.pathview.png)

``` r
pathview(gene.data=foldchanges, pathway.id="hsa04940")
```

    'select()' returned 1:1 mapping between keys and columns

    Info: Working in directory /Users/amandacollins/Desktop/BIMM 143/BImm_143_github/Class12

    Info: Writing image file hsa04940.pathview.png

![](hsa04940.pathview.png)

``` r
pathview(gene.data=foldchanges, pathway.id="hsa05332")
```

    'select()' returned 1:1 mapping between keys and columns

    Info: Working in directory /Users/amandacollins/Desktop/BIMM 143/BImm_143_github/Class12

    Info: Writing image file hsa05332.pathview.png

![](hsa05332.pathview.png)
