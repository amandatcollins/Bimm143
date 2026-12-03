# Class17_P2
Amanda Collins (A17767170)

``` r
url <- "https://bioboot.github.io/bimm143_F26/class-material/rs8067378_ENSG00000172057.6.txt"
expr <- read.table(url)
head(expr)
```

       sample geno      exp
    1 HG00367  A/G 28.96038
    2 NA20768  A/G 20.24449
    3 HG00361  A/A 31.32628
    4 HG00135  A/A 34.11169
    5 NA18870  G/G 18.25141
    6 NA11993  A/A 32.89721

## Q13. Sample Size and Median Expression per genotype

# Sample size per genotype

``` r
table(expr$geno)
```

    A/A A/G G/G 
    108 233 121 

# Median expression per genotype

``` r
tapply(expr$exp, expr$geno, median)
```

         A/A      A/G      G/G 
    31.24847 25.06486 20.07363 

# Same medians from the boxplot object, as the hint suggests

``` r
bp <- boxplot(exp ~ geno, data = expr)
```

![](Class17_P2_files/figure-commonmark/unnamed-chunk-4-1.png)

``` r
bp$stats[3, ]
```

    [1] 31.24847 25.06486 20.07363

## Q14. Boxplot of expression per genotype

``` r
library(ggplot2)
ggplot(expr, aes(geno, exp, fill = geno)) +
  geom_boxplot(notch = TRUE) +
  geom_jitter(width = 0.2, alpha = 0.3) +
  labs(x = "rs8067378 genotype", y = "ORMDL3 expression")
```

![](Class17_P2_files/figure-commonmark/unnamed-chunk-5-1.png)

> Expression of ORMDL3 is clearly higher in A/A individuals than in G/G
> individuals. Therefore, SNP does effect the expression of ORMDL3.
