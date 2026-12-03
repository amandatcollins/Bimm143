# Class 10: Candy Mini-Project
Amanda Collins (A17767170)

## Objectives

Building on your work with PCA in the previous labs (UK Foods, RNA-seq
and beast cancer biopsy analysis), this mini-project gives you the
opportunity to apply your data analysis skills to a new, tastier
dataset.

## Background

In this mini-project, you will explore FiveThirtyEight’s Halloween Candy
dataset. FiveThirtyEight, sometimes rendered as just 538, is an American
website that focuses mostly on opinion poll analysis, politics,
economics, and sports blogging. They recently ran a rather large poll to
determine which candy their readers like best.

## Importing the data

First, we will use the ‘read.csv’ function to read our downloaded candy
file.

``` r
candy_file <- "candy-data.csv"

candy = read.csv(candy_file, row.names=1)
head(candy)
```

                 chocolate fruity caramel peanutyalmondy nougat crispedricewafer
    100 Grand            1      0       1              0      0                1
    3 Musketeers         1      0       0              0      1                0
    One dime             0      0       0              0      0                0
    One quarter          0      0       0              0      0                0
    Air Heads            0      1       0              0      0                0
    Almond Joy           1      0       0              1      0                0
                 hard bar pluribus sugarpercent pricepercent winpercent
    100 Grand       0   1        0        0.732        0.860   66.97173
    3 Musketeers    0   1        0        0.604        0.511   67.60294
    One dime        0   0        0        0.011        0.116   32.26109
    One quarter     0   0        0        0.011        0.511   46.11650
    Air Heads       0   0        0        0.906        0.511   52.34146
    Almond Joy      0   1        0        0.465        0.767   50.34755

## What’s in the dataset?

The dataset includes all sorts of information about different kinds of
candy. For example, is a candy chocolaty? Does it have nougat? How does
its cost compare to other candies? How many people prefer one candy over
another?

**Q1** How many different candy types are in this dataset?

``` r
nrow(candy)
```

    [1] 85

**Q2** How many fruity candy types are in the dataset?

``` r
sum(candy$fruity)
```

    [1] 38

## What is your favorite candy?

One of the most interesting variables in the dataset is ‘winpercent’.
For a given candy this value is the percentage of people who prefer this
candy over another randomly chosen candy from the dataset (what 538 term
a matchup). Higher values indicate a more popular candy.

``` r
candy["Twix", ]$winpercent
```

    [1] 81.64291

An alternative to ‘winpercent’ is to use the dplyr package we have
previously used.

``` r
library(dplyr)
```

    Attaching package: 'dplyr'

    The following objects are masked from 'package:stats':

        filter, lag

    The following objects are masked from 'package:base':

        intersect, setdiff, setequal, union

``` r
candy |> 
  filter(row.names(candy)=="Twix") |> 
  select(winpercent)
```

         winpercent
    Twix   81.64291

**Q3** What is your favorite candy (other than Twix) in the dataset and
what is it’s winpercent value?

My favorite candy is probably Reese’s Peanut Butter cup.

``` r
candy["Reese's Peanut Butter cup", ]$winpercent
```

    [1] 84.18029

**Q4** What is the winpercent value for “Kit Kat”?

``` r
candy["Kit Kat", ]$winpercent
```

    [1] 76.7686

**Q5** What is the winpercent value for “Tootsie Roll Snack Bars”?

``` r
candy["Tootsie Roll Snack Bars", ]$winpercent
```

    [1] 49.6535

## Side-note: the skimr::skim() function

There is a useful skim() function in the skimr package that can help
give you a quick overview of a given dataset. Let’s install this package
and try it on our candy data.

``` r
# install.packages("skimr")
library("skimr")
skim(candy)
```

|                                                  |       |
|:-------------------------------------------------|:------|
| Name                                             | candy |
| Number of rows                                   | 85    |
| Number of columns                                | 12    |
| \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_   |       |
| Column type frequency:                           |       |
| numeric                                          | 12    |
| \_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_\_ |       |
| Group variables                                  | None  |

Data summary

**Variable type: numeric**

| skim_variable | n_missing | complete_rate | mean | sd | p0 | p25 | p50 | p75 | p100 | hist |
|:---|---:|---:|---:|---:|---:|---:|---:|---:|---:|:---|
| chocolate | 0 | 1 | 0.44 | 0.50 | 0.00 | 0.00 | 0.00 | 1.00 | 1.00 | ▇▁▁▁▆ |
| fruity | 0 | 1 | 0.45 | 0.50 | 0.00 | 0.00 | 0.00 | 1.00 | 1.00 | ▇▁▁▁▆ |
| caramel | 0 | 1 | 0.16 | 0.37 | 0.00 | 0.00 | 0.00 | 0.00 | 1.00 | ▇▁▁▁▂ |
| peanutyalmondy | 0 | 1 | 0.16 | 0.37 | 0.00 | 0.00 | 0.00 | 0.00 | 1.00 | ▇▁▁▁▂ |
| nougat | 0 | 1 | 0.08 | 0.28 | 0.00 | 0.00 | 0.00 | 0.00 | 1.00 | ▇▁▁▁▁ |
| crispedricewafer | 0 | 1 | 0.08 | 0.28 | 0.00 | 0.00 | 0.00 | 0.00 | 1.00 | ▇▁▁▁▁ |
| hard | 0 | 1 | 0.18 | 0.38 | 0.00 | 0.00 | 0.00 | 0.00 | 1.00 | ▇▁▁▁▂ |
| bar | 0 | 1 | 0.25 | 0.43 | 0.00 | 0.00 | 0.00 | 0.00 | 1.00 | ▇▁▁▁▂ |
| pluribus | 0 | 1 | 0.52 | 0.50 | 0.00 | 0.00 | 1.00 | 1.00 | 1.00 | ▇▁▁▁▇ |
| sugarpercent | 0 | 1 | 0.48 | 0.28 | 0.01 | 0.22 | 0.47 | 0.73 | 0.99 | ▇▇▇▇▆ |
| pricepercent | 0 | 1 | 0.47 | 0.29 | 0.01 | 0.26 | 0.47 | 0.65 | 0.98 | ▇▇▇▇▆ |
| winpercent | 0 | 1 | 50.32 | 14.71 | 22.45 | 39.14 | 47.83 | 59.86 | 84.18 | ▃▇▆▅▂ |

**Q6** Is there any variable/column that looks to be on a different
scale to the majority of the other columns in the dataset?

The column “winpercent” is on a percentage scale of 0-100% meanwhile the
majority of the other columns in the dataset are on a 0-1 scale.

**Q7** What do you think a zero and one represent for the
candy\$chocolate column?

A zero means not chocolate and a one means chocolate as this is a binary
column of either it IS or IS NOT chocolate.

## Exploratory Anaylsis

A good place to start any exploratory analysis is with a histogram. You
can do this most easily with the base R function hist(). Alternatively,
you can use ggplot() with geom_hist(). Either works well in this case
and (as always) its your choice

**Q8** Plot a histogram of winpercent values using both base R and
ggplot2.

``` r
hist(candy$winpercent)
```

![](Class10_files/figure-commonmark/unnamed-chunk-10-1.png)

``` r
library(ggplot2)

ggplot(candy) +
  aes(winpercent) +
  geom_histogram(bins=12,fill="orange")
```

![](Class10_files/figure-commonmark/unnamed-chunk-11-1.png)

**Q9** Is the distribution of winpercent values symmetrical?

The distribution of winpercent values is not symmetrical. It is
definitely skewed to the left (lower percentages)

**Q10** Is the center of the distribution above or below 50%?

``` r
summary(candy$winpercent)
```

       Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
      22.45   39.14   47.83   50.32   59.86   84.18 

According to this, the center of distribution is below 50%.

**Q11** On average is chocolate candy higher or lower ranked than fruit
candy?

``` r
#Winpercents of chocolate candy
choc.inds <- candy$chocolate ==1
choc.win <- candy[choc.inds,]$winpercent

summary(choc.win)
```

       Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
      34.72   50.35   60.80   60.92   70.74   84.18 

``` r
#Winpercents of fruity candy
fruit.inds <- candy$fruity ==1
fruit.win <- candy[fruit.inds,]$winpercent

summary(fruit.win)
```

       Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
      22.45   39.04   42.97   44.12   52.11   67.04 

Above is calculating one way and below is a seoncd method.

``` r
mean(candy$winpercent[as.logical(candy$chocolate)])
```

    [1] 60.92153

``` r
mean(candy$winpercent[as.logical(candy$fruity)])
```

    [1] 44.11974

Ultimately, the chocolate candy is ranked higher than the fruit candy.

**Q12** Is this difference statistically significant?

``` r
t.test(choc.win, fruit.win)
```

        Welch Two Sample t-test

    data:  choc.win and fruit.win
    t = 6.2582, df = 68.882, p-value = 2.871e-08
    alternative hypothesis: true difference in means is not equal to 0
    95 percent confidence interval:
     11.44563 22.15795
    sample estimates:
    mean of x mean of y 
     60.92153  44.11974 

Yes, the different is definitely significant as the p-value is very very
small.

## Overall Candy Rankings

Let’s use the base R order() function together with head() to sort the
whole dataset by a variable/column of interest. Or if you have been
getting into the tidyverse and the dplyr package you can use the
arrange() function together with head() to do the same thing.

**Q13** What are the five least liked candy types in this set?

``` r
head(candy[order(candy$winpercent, decreasing = TRUE), ], n = 5)
```

                              chocolate fruity caramel peanutyalmondy nougat
    Reese's Peanut Butter cup         1      0       0              1      0
    Reese's Miniatures                1      0       0              1      0
    Twix                              1      0       1              0      0
    Kit Kat                           1      0       0              0      0
    Snickers                          1      0       1              1      1
                              crispedricewafer hard bar pluribus sugarpercent
    Reese's Peanut Butter cup                0    0   0        0        0.720
    Reese's Miniatures                       0    0   0        0        0.034
    Twix                                     1    0   1        0        0.546
    Kit Kat                                  1    0   1        0        0.313
    Snickers                                 0    0   1        0        0.546
                              pricepercent winpercent
    Reese's Peanut Butter cup        0.651   84.18029
    Reese's Miniatures               0.279   81.86626
    Twix                             0.906   81.64291
    Kit Kat                          0.511   76.76860
    Snickers                         0.651   76.67378

**Q14** What are the top 5 all time favorite candy types out of this
set?

``` r
head(candy[order(desc(candy$sugarpercent)),], n=5)
```

                                chocolate fruity caramel peanutyalmondy nougat
    Reese's stuffed with pieces         1      0       0              1      0
    Milky Way Simply Caramel            1      0       1              0      0
    Sugar Babies                        0      0       1              0      0
    Skittles original                   0      1       0              0      0
    Skittles wildberry                  0      1       0              0      0
                                crispedricewafer hard bar pluribus sugarpercent
    Reese's stuffed with pieces                0    0   0        0        0.988
    Milky Way Simply Caramel                   0    0   1        0        0.965
    Sugar Babies                               0    0   0        1        0.965
    Skittles original                          0    0   0        1        0.941
    Skittles wildberry                         0    0   0        1        0.941
                                pricepercent winpercent
    Reese's stuffed with pieces        0.651   72.88790
    Milky Way Simply Caramel           0.860   64.35334
    Sugar Babies                       0.767   33.43755
    Skittles original                  0.220   63.08514
    Skittles wildberry                 0.220   55.10370

**Q15** Make a first barplot of candy ranking based on winpercent
values.

``` r
library(ggplot2)

ggplot(candy) + 
  aes(winpercent, rownames(candy)) +
  geom_col()
```

![](Class10_files/figure-commonmark/unnamed-chunk-19-1.png)

**Q16** This is quite ugly, use the reorder() function to get the bars
sorted by winpercent?

``` r
library(ggplot2)

ggplot(candy) + 
  aes(winpercent, reorder(rownames(candy),winpercent)) +
  geom_col()
```

![](Class10_files/figure-commonmark/unnamed-chunk-20-1.png)

## Time to add some useful color

Let’s setup a color vector (that signifies candy type) that we can then
use for some future plots. We start by making a vector of all black
values (one for each candy). Then we overwrite chocolate (for chocolate
candy), brown (for candy bars) and red (for fruity candy) values.

``` r
my_cols=rep("black", nrow(candy))
my_cols[as.logical(candy$chocolate)] = "chocolate"
my_cols[as.logical(candy$bar)] = "brown"
my_cols[as.logical(candy$fruity)] = "pink"
```

Now let’s try our barplot with these colors. Note that we use
fill=my_cols for geom_col(). Experiment to see what happens if you use
col=mycols.

``` r
ggplot(candy) + 
  aes(winpercent, reorder(rownames(candy),winpercent)) +
  geom_col(fill=my_cols) +
  ylab("")
```

![](Class10_files/figure-commonmark/unnamed-chunk-22-1.png)

``` r
ggplot(candy) + 
  aes(winpercent, reorder(rownames(candy),winpercent)) +
  geom_col(col=my_cols) +
  ylab("")
```

![](Class10_files/figure-commonmark/unnamed-chunk-23-1.png)

Using the plot, answer the following questions.

**Q17** What is the worst ranked chocolate candy?

The worst ranked chocolate candy is Sixlets.

**Q18** What is the best ranked fruity candy?

The best ranked fruity candy is Starburst.

## Taking a look at pricepercent

What about value for money? What is the best candy for the least money?
One way to get at this would be to make a plot of winpercent vs the
pricepercent variable. The pricepercent variable records the percentile
rank of the candy’s price against all the other candies in the dataset.
Lower values are less expensive and higher values are more expensive.

``` r
# install.packages("ggrepel")
library(ggrepel)

# How about a plot of win vs price
ggplot(candy) +
  aes(x=winpercent, y=pricepercent, label=rownames(candy)) +
  geom_point(col=my_cols) + 
  geom_text_repel(col=my_cols, size=3.3, max.overlaps = 5)
```

![](Class10_files/figure-commonmark/unnamed-chunk-24-1.png)

**Q19** Which candy type is the highest ranked in terms of winpercent
for the least money - i.e. offers the most bang for your buck?

``` r
candy |> filter(winpercent > 70, pricepercent < 0.5) |> 
  select(winpercent, pricepercent)
```

                       winpercent pricepercent
    Reese's Miniatures   81.86626        0.279

**Q20** What are the top 5 most expensive candy types in the dataset and
of these which is the least popular?

``` r
ord <- order(candy$pricepercent, decreasing = TRUE)
head( candy[ord,c(11,12)], n=5 )
```

                             pricepercent winpercent
    Nik L Nip                       0.976   22.44534
    Nestle Smarties                 0.976   37.88719
    Ring pop                        0.965   35.29076
    Hershey's Krackel               0.918   62.28448
    Hershey's Milk Chocolate        0.918   56.49050

**Q21** Make a barplot again with geom_col() this time using
pricepercent and then improve this step by step, first ordering the
x-axis by value and finally making a so called “dot chat” or “lollipop”
chart by swapping geom_col() for geom_point() + geom_segment().

``` r
ggplot(candy) +
  aes(pricepercent, reorder(rownames(candy), pricepercent)) +
  geom_segment(aes(yend = reorder(rownames(candy), pricepercent), 
                   xend = 0), col="gray40") +
    geom_point()
```

![](Class10_files/figure-commonmark/unnamed-chunk-27-1.png)

## Exploring the correlation structure

Before we dive into PCA in the next section, it’s worth pausing to look
more closely at the correlations between all pairs of variables. We have
already seen that being a chocolate candy tends to imply being
relatively expensive and popular - in other words, these variables are
positively correlated with one another. Here we will examine the
magnitude and direction of all variable pair combinations to see how
they relate to each other more broadly.

The code below calculates the pairwise correlation between all variables
and views the results with the corrplot package to plot a correlation
matrix.

``` r
# install.packages("corrplot")
library(corrplot)
```

    corrplot 0.95 loaded

``` r
cij <- cor(candy)
corrplot(cij)
```

![](Class10_files/figure-commonmark/unnamed-chunk-28-1.png)

**Q22** Examining this plot what two variables are anti-correlated
(i.e. have minus values)?

``` r
library(corrplot)
cij <- cor(candy)
corrplot(cij)
```

![](Class10_files/figure-commonmark/unnamed-chunk-29-1.png)

``` r
cij["chocolate", "fruity"]
```

    [1] -0.7417211

The chocolate and fruity are anti-correlated.

**Q23** Use your corrplot result to make a prediction: which variables
do you expect will have the largest contributions (i.e. loadings) to PC1
(i.e., drive the most separation between candies along the first
principal component)?

I’d expect chocolate and fruity to have the largest loadings on PC1,
pulling in opposite directions, because they’re the most strongly
anti-correlated pair on the corrplot.

## Principal Component Analysis

``` r
pca <- prcomp(candy, scale=T)
summary(pca)
```

    Importance of components:
                              PC1    PC2    PC3     PC4    PC5     PC6     PC7
    Standard deviation     2.0788 1.1378 1.1092 1.07533 0.9518 0.81923 0.81530
    Proportion of Variance 0.3601 0.1079 0.1025 0.09636 0.0755 0.05593 0.05539
    Cumulative Proportion  0.3601 0.4680 0.5705 0.66688 0.7424 0.79830 0.85369
                               PC8     PC9    PC10    PC11    PC12
    Standard deviation     0.74530 0.67824 0.62349 0.43974 0.39760
    Proportion of Variance 0.04629 0.03833 0.03239 0.01611 0.01317
    Cumulative Proportion  0.89998 0.93832 0.97071 0.98683 1.00000

``` r
my_cols[as.logical(candy$fruity)]="pink"

ggplot(pca$x)+
  aes(PC1, PC2, label=rownames(candy))+
  geom_point(col=my_cols)+
  geom_text_repel(col=my_cols, size=3.3, max.overlaps = 8)
```

![](Class10_files/figure-commonmark/unnamed-chunk-31-1.png)

``` r
pca$rotation
```

                            PC1         PC2         PC3          PC4          PC5
    chocolate        -0.4019466  0.21404160  0.01601358 -0.016673032  0.066035846
    fruity            0.3683883 -0.18304666 -0.13765612 -0.004479829  0.143535325
    caramel          -0.2299709 -0.40349894 -0.13294166 -0.024889542 -0.507301501
    peanutyalmondy   -0.2407155  0.22446919  0.18272802  0.466784287  0.399930245
    nougat           -0.2268102 -0.47016599  0.33970244  0.299581403 -0.188852418
    crispedricewafer -0.2215182  0.09719527 -0.36485542 -0.605594730  0.034652316
    hard              0.2111587 -0.43262603 -0.20295368 -0.032249660  0.574557816
    bar              -0.3947433 -0.22255618  0.10696092 -0.186914549  0.077794806
    pluribus          0.2600041  0.36920922 -0.26813772  0.287246604 -0.392796479
    sugarpercent     -0.1083088 -0.23647379 -0.65509692  0.433896248  0.007469103
    pricepercent     -0.3207361  0.05883628 -0.33048843  0.063557149  0.043358887
    winpercent       -0.3298035  0.21115347 -0.13531766  0.117930997  0.168755073
                             PC6         PC7         PC8          PC9         PC10
    chocolate        -0.09018950 -0.08360642 -0.49084856 -0.151651568  0.107661356
    fruity           -0.04266105  0.46147889  0.39805802 -0.001248306  0.362062502
    caramel          -0.40346502 -0.44274741  0.26963447  0.019186442  0.229799010
    peanutyalmondy   -0.09416259 -0.25710489  0.45771445  0.381068550 -0.145912362
    nougat            0.09012643  0.36663902 -0.18793955  0.385278987  0.011323453
    crispedricewafer -0.09007640  0.13077042  0.13567736  0.511634999 -0.264810144
    hard             -0.12767365 -0.31933477 -0.38881683  0.258154433  0.220779142
    bar               0.25307332  0.24192992 -0.02982691  0.091872886 -0.003232321
    pluribus          0.03184932  0.04066352 -0.28652547  0.529954405  0.199303452
    sugarpercent      0.02737834  0.14721840 -0.04114076 -0.217685759 -0.488103337
    pricepercent      0.62908570 -0.14308215  0.16722078 -0.048991557  0.507716043
    winpercent       -0.56947283  0.40260385 -0.02936405 -0.124440117  0.358431235
                            PC11        PC12
    chocolate         0.10045278  0.69784924
    fruity            0.17494902  0.50624242
    caramel           0.13515820  0.07548984
    peanutyalmondy    0.11244275  0.12972756
    nougat           -0.38954473  0.09223698
    crispedricewafer -0.22615618  0.11727369
    hard              0.01342330 -0.10430092
    bar               0.74956878 -0.22010569
    pluribus          0.27971527 -0.06169246
    sugarpercent      0.05373286  0.04733985
    pricepercent     -0.26396582 -0.06698291
    winpercent       -0.11251626 -0.37693153

``` r
ggplot(pca$rotation)+
  aes(PC1,rownames(pca$rotation))+
  geom_col()
```

![](Class10_files/figure-commonmark/unnamed-chunk-33-1.png)

``` r
# Make a new data-frame with our PCA results and candy data
my_data <- cbind(candy, pca$x[,1:3])
```

``` r
p <- ggplot(my_data) + 
        aes(x=PC1, y=PC2, 
            size=winpercent/100,  
            text=rownames(my_data),
            label=rownames(my_data)) +
        geom_point(col=my_cols)

p
```

![](Class10_files/figure-commonmark/unnamed-chunk-35-1.png)

``` r
library(ggrepel)

p + geom_text_repel(size=3.3, col=my_cols, max.overlaps = 7)  + 
  theme(legend.position = "none") +
  labs(title="Halloween Candy PCA Space",
       subtitle="Colored by type: chocolate bar (dark brown), chocolate other (light brown), fruity (red), other (black)",
       caption="Data from 538")
```

![](Class10_files/figure-commonmark/unnamed-chunk-36-1.png)

``` r
library(plotly)
```

    Attaching package: 'plotly'

    The following object is masked from 'package:ggplot2':

        last_plot

    The following object is masked from 'package:stats':

        filter

    The following object is masked from 'package:graphics':

        layout

``` r
#ggplotly(p)
```

Let’s finish by taking a quick look at PCA our loadings. Do these make
sense to you? Notice the opposite effects of chocolate and fruity and
the similar effects of chocolate and bar (i.e. we already know they are
correlated).

``` r
ggplot(pca$rotation) +
  aes(PC1, reorder(rownames(pca$rotation), PC1)) +
  geom_col()
```

![](Class10_files/figure-commonmark/unnamed-chunk-38-1.png)

**Q24** Complete the code to generate the loadings plot above. What
original variables are picked up strongly by PC1 in the positive
direction? Do these make sense to you? Where did you see this
relationship highlighted previously?

For the positive direction, PC1 picks up “fruity”, “pluribus” and “hard”
most strongly in the positive direction. Together they describe a
typical fruity candy. They are hard and sold many to a bag or box, like
Skittles, Nerds or Jolly Ranchers. On the opposite “negative” side are
chocolate, bar, winpercent and pricepercent, which describe a chocolate
bar like Twix or Kit Kat. So PC1 is basically a “fruity candy
vs. chocolate bar” axis, and it shows that chocolate bars also tend to
be more popular and more expensive. In the correlation plot, fruity,
pluribus and hard were positively correlated with each other and
negatively correlated with chocolate and bar, and chocolate vs. fruity
was the strongest negative correlation. The same grouping also shows in
the PCA score plot, where fruity candies sit on one side of PC1 and
chocolate candies on the other.

## Summary

**Q25** Based on your exploratory analysis, correlation findings, and
PCA results, what combination of characteristics appears to make a
“winning” candy? How do these different analyses (visualization,
correlation, PCA) support or complement each other in reaching this
conclusion?

A “winning” combination would be a chocolate candy, perhaps with
nuts/crispy rice, and in bar form. *Visualization* showed the result
directly. Chocolate candies averaged ~61% winpercent vs. ~44% for
fruity. *Correlation* explained which features go together. Winpercent
is positively correlated with chocolate, bar and peanutyalmondy, and
negatively correlated with fruity, hard and pluribus. *PCA* confirmed
that this split is the main structure in the whole dataset. PC1
separates fruity/hard/pluribus from
chocolate/bar/winpercent/pricepercent. The score plot shows chocolate
candies clustering on one side and fruity candies on the other, with the
most popular candies in the chocolate cluster.
