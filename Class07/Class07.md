# Class 7: Machine Learning 1
Amanda Collins (A17767170)

## Background

Today we will explore some core machine learning methods that are very
popular in bioinformatics. These include **clustering** and
**dimensionallity reduction**.

## K-means

The main function in “base R” for K-means clustering is called
‘kmeans()’

Before we go too deep let’s make up some “simple” data that we can
cluster and know if we are getting good results or not. To do this we
can use the ‘rnorm()’ function:

``` r
rnorm(10)
```

     [1] -0.7330588  0.7486173  0.9727282 -1.5356538 -0.6418036 -0.4511070
     [7] -0.9677261 -0.1917954  1.1676985  0.2709568

``` r
hist(rnorm(1000))
```

![](Class07_files/figure-commonmark/unnamed-chunk-2-1.png)

Give me 30 points centered at +3

``` r
tmp <- c(rnorm(30,mean=-3), rnorm(30,mean=+3) )

x <- cbind(x=tmp, y=rev(tmp))
x
```

                   x          y
     [1,] -3.0142988  3.2668757
     [2,] -2.9589576  2.0321813
     [3,] -3.6929902  4.0510989
     [4,] -2.6138289  2.3194294
     [5,] -2.4421654  2.6087606
     [6,] -4.4943167  5.5544138
     [7,] -3.8766780  3.1705055
     [8,] -3.4094035  3.4693503
     [9,] -4.3412034  3.9263297
    [10,] -3.4445268  3.1871458
    [11,] -2.7899773  4.2235510
    [12,] -2.6815331  2.8019429
    [13,] -2.3052711  1.6104934
    [14,] -2.4673677  2.6817551
    [15,] -2.0680933  2.8227529
    [16,] -2.7939285  2.1163556
    [17,] -3.7290488  3.0611019
    [18,] -3.4076071  3.3648019
    [19,] -2.8648903  0.7190187
    [20,] -2.0744818  3.1685070
    [21,] -4.1313311  3.8513199
    [22,] -4.5638889  3.7017676
    [23,] -3.5515623  1.2653822
    [24,] -2.0711866  2.5715032
    [25,] -3.9803395  1.1033708
    [26,] -4.4870227  3.3050041
    [27,] -2.2503614  3.6232054
    [28,] -2.2032598  3.3870824
    [29,] -2.9698038  3.2924474
    [30,] -2.0511286  2.8809639
    [31,]  2.8809639 -2.0511286
    [32,]  3.2924474 -2.9698038
    [33,]  3.3870824 -2.2032598
    [34,]  3.6232054 -2.2503614
    [35,]  3.3050041 -4.4870227
    [36,]  1.1033708 -3.9803395
    [37,]  2.5715032 -2.0711866
    [38,]  1.2653822 -3.5515623
    [39,]  3.7017676 -4.5638889
    [40,]  3.8513199 -4.1313311
    [41,]  3.1685070 -2.0744818
    [42,]  0.7190187 -2.8648903
    [43,]  3.3648019 -3.4076071
    [44,]  3.0611019 -3.7290488
    [45,]  2.1163556 -2.7939285
    [46,]  2.8227529 -2.0680933
    [47,]  2.6817551 -2.4673677
    [48,]  1.6104934 -2.3052711
    [49,]  2.8019429 -2.6815331
    [50,]  4.2235510 -2.7899773
    [51,]  3.1871458 -3.4445268
    [52,]  3.9263297 -4.3412034
    [53,]  3.4693503 -3.4094035
    [54,]  3.1705055 -3.8766780
    [55,]  5.5544138 -4.4943167
    [56,]  2.6087606 -2.4421654
    [57,]  2.3194294 -2.6138289
    [58,]  4.0510989 -3.6929902
    [59,]  2.0321813 -2.9589576
    [60,]  3.2668757 -3.0142988

``` r
plot(x)
```

![](Class07_files/figure-commonmark/unnamed-chunk-4-1.png)

Now try ‘kmeans()’ on this input data ‘x’

``` r
k <- kmeans(x, centers=2)
k
```

    K-means clustering with 2 clusters of sizes 30, 30

    Cluster means:
              x         y
    1  2.971281 -3.124348
    2 -3.124348  2.971281

    Clustering vector:
     [1] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 1 1 1 1 1 1 1 1
    [39] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1

    Within cluster sum of squares by cluster:
    [1] 48.06055 48.06055
     (between_SS / total_SS =  92.1 %)

    Available components:

    [1] "cluster"      "centers"      "totss"        "withinss"     "tot.withinss"
    [6] "betweenss"    "size"         "iter"         "ifault"      

To get to the results we can use ‘k\$size’ etc. to access each component
result:

> Q. How many point are in each cluster?

``` r
k$size
```

    [1] 30 30

> Q. What “component” of your results object details cluster membership?

``` r
k$cluster
```

     [1] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 1 1 1 1 1 1 1 1
    [39] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1

> Q. What “component” of your results object details cluster centers?

``` r
k$centers
```

              x         y
    1  2.971281 -3.124348
    2 -3.124348  2.971281

> Q. Make a results figure of our data with points colored by cluster
> along with cluster centers.

``` r
plot(x, col=c("pink","black"))
```

![](Class07_files/figure-commonmark/unnamed-chunk-9-1.png)

``` r
plot(x,col=k$cluster)
points(k$centers, col="blue", pch=15)
```

![](Class07_files/figure-commonmark/unnamed-chunk-10-1.png)

> Q. Run kmeans again and cluster into 4 clusters producing a results
> figure colored by cluster and showing the cluster centers.

``` r
k2 <- kmeans(x, centers=4)
plot(x, col=k2$cluster)
points(k2$centers, col="purple", pch=15)
```

![](Class07_files/figure-commonmark/unnamed-chunk-11-1.png)

> **N.B.** You need to tell K-means the number of clusters(i.e. set
> ‘centers=2’)!!

One approach is to try different values for ‘centers’ and then pick the
best one:

``` r
ans <- NULL

for(i in 1:10) {
  #cat(i,"\n")
  km <- kmeans(x, centers=i)
  ans <- c(ans, km$tot.withinss)
}
```

``` r
plot(ans, typ="o", col="lightblue",
     xlab="Number of Clusters", ylab="Total sum of Squares Distance")
```

![](Class07_files/figure-commonmark/unnamed-chunk-13-1.png)

## Hierarchical Clustering

The main function in “base” R functions for Hierarchical Clustering is
called ‘hclust()’.

This function does not take your “raw” data for clustering. You must
first build a “dtance matrix” from your data and pass this as an input
for ‘hclust()’.

``` r
d <- dist(x)
hc <- hclust(d)
hc
```

    Call:
    hclust(d = d)

    Cluster method   : complete 
    Distance         : euclidean 
    Number of objects: 60 

``` r
plot(hc)
abline(h=8, col="magenta")
```

![](Class07_files/figure-commonmark/unnamed-chunk-15-1.png)

Once we have our ‘hclust’ object (our “tree” or “clusterign dendrogram”)
we can “cut” the tree to reveal the clustering pattern:

``` r
cutree(hc, h=8)
```

     [1] 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 1 2 2 2 2 2 2 2 2
    [39] 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2 2

You can use either ‘h=’ or ‘k=’ arguments to ‘cutree()’

``` r
cutree(hc,k=4)
```

     [1] 1 2 1 2 2 1 1 1 1 1 1 2 2 2 2 2 1 1 2 2 1 1 2 2 2 1 2 2 1 2 3 4 3 3 4 3 3 3
    [39] 4 4 3 3 4 4 3 3 3 3 3 4 4 4 4 4 4 3 3 4 3 4

> Q. Make a plot of input data ‘x’ with your clusters from ‘hclust()’
> (i.e. colored by clustering membership from cutting the tree).

``` r
grps <- cutree(hc, h=8)
plot(x, col=grps)
```

![](Class07_files/figure-commonmark/unnamed-chunk-18-1.png)

## Principal Component Analysis (PCA)

PCA is a dimensionallity reduction method that is popular for revealing
patterns in complex datasets.

## Analysis of UK food data

Let’s look at some data on eating habits of folks from the UK to see if
there are patterns and trends that have some regions being distinct from
others.

## Data import

The dataset is made available in CSV format so we can use the
‘read.csv()’:

``` r
x <- read.csv("https://tinyurl.com/UK-foods", row.names=1)
x 
```

                        England Wales Scotland N.Ireland
    Cheese                  105   103      103        66
    Carcass_meat            245   227      242       267
    Other_meat              685   803      750       586
    Fish                    147   160      122        93
    Fats_and_oils           193   235      184       209
    Sugars                  156   175      147       139
    Fresh_potatoes          720   874      566      1033
    Fresh_Veg               253   265      171       143
    Other_Veg               488   570      418       355
    Processed_potatoes      198   203      220       187
    Processed_Veg           360   365      337       334
    Fresh_fruit            1102  1137      957       674
    Cereals                1472  1582     1462      1494
    Beverages                57    73       53        47
    Soft_drinks            1374  1256     1572      1506
    Alcoholic_drinks        375   475      458       135
    Confectionery            54    64       62        41

> **Q1** How many rows and columns are in your new data frame named x?
> What R functions could you use to answer this questions?

``` r
nrow(x)
```

    [1] 17

``` r
ncol(x)
```

    [1] 4

Some plots:

``` r
barplot(as.matrix(x),beside=T, col=rainbow(nrow(x)))
```

![](Class07_files/figure-commonmark/unnamed-chunk-21-1.png)

> **Q2** Which approach to solving the ‘row-names problem’ mentioned
> above do you prefer and why? Is one approach more robust than another
> under certain circumstances?

I prefer read.csv(url, row.names = 1). It sets the row names in a single
step when the data is read in, so re-running it always produces the same
correct result. The first approach (x \<- x\[,-1\]) is fragile: each
time it is re-run it removes another column of data, so running the code
block more than once silently destroys the dataset.

> **Q3** Changing what optional argument in the above barplot() function
> results in the following plot?

``` r
barplot(as.matrix(x),beside=F, col=rainbow(nrow(x)))
```

![](Class07_files/figure-commonmark/unnamed-chunk-22-1.png)

``` r
library(tidyr)

# Convert data to long format for ggplot with `pivot_longer()`
x_long <- x |> 
          tibble::rownames_to_column("Food") |> 
          pivot_longer(cols = -Food, 
                       names_to = "Country", 
                       values_to = "Consumption")

dim(x_long)
```

    [1] 68  3

``` r
library(ggplot2)
ggplot(x_long) +
  aes(x = Country, y = Consumption, fill = Food) +
  geom_col(position = "dodge") +
  theme_bw()
```

![](Class07_files/figure-commonmark/unnamed-chunk-24-1.png)

``` r
ggplot(x_long) +
  aes(x = Country, y = Consumption, fill = Food) +
  geom_col(position = "stack") +
  theme_bw()
```

![](Class07_files/figure-commonmark/unnamed-chunk-25-1.png)

> **Q4** Changing what optional argument in the above ggplot() code
> results in a stacked barplot figure?

You must change ’geom_col(position=“***“)’ and put stack in the*** .

## Pairs plots and heatmaps

> **Q5** We can use the pairs() function to generate all pairwise plots
> for our countries. Can you make sense of the following code and
> resulting figure? What does it mean if a given point lies on the
> diagonal for a given plot?

The ‘pairs()’ plot shows a scatter plot for every pair of countries,
with each point representing one of the categories (of food). A point on
the diagonal means that food is consumed in roughly equal amounts by the
two countries in that plot.

One plot that can be useful for relatively small data sets is a
‘pairs()’ plot:

``` r
pairs(x, col=rainbow(nrow(x)), pch=16)
```

![](Class07_files/figure-commonmark/unnamed-chunk-26-1.png)

> **Q6** Q6. Based on the pairs and heatmap figures, which countries
> cluster together and what does this suggest about their food
> consumption patterns? Can you easily tell what the main differences
> between N. Ireland and the other countries of the UK in terms of this
> data-set?

England, Wales and Scotland show most points near the diagonal,
demonstrating similar diets, while plots involving N. Ireland show more
points off the diagonal. This tells us N. Ireland’s food consumption is
the most different from the other countries. Some foods stand out
including higher fresh potato and lower fresh fruit consumption in N.
Ireland.

> **Key-point**: Even relatively small datasets can prove challenging to
> interpret Given that it is quite difficult to make sense of even this
> relatively small data set. Hopefully, we can clearly see that a
> powerful analytical method is absolutely necessary if we wish to
> observe trends and patterns in larger datasets.

## PCA to the rescue!

The main function in “base” R form PCA is called ‘prcomp()’:

This function will require the transpose of our dataset:

``` r
pca <- prcomp(t(x))
```

We can see how well our PCA results are doing in terms of *variance
captured* from the original data in each PC.

``` r
summary(pca)
```

    Importance of components:
                                PC1      PC2      PC3       PC4
    Standard deviation     324.1502 212.7478 73.87622 2.921e-14
    Proportion of Variance   0.6744   0.2905  0.03503 0.000e+00
    Cumulative Proportion    0.6744   0.9650  1.00000 1.000e+00

I can see what is in my ‘pca’ result object by:

``` r
attributes(pca)
```

    $names
    [1] "sdev"     "rotation" "center"   "scale"    "x"       

    $class
    [1] "prcomp"

Of these ‘pca\$x’ is our main result. We can use it to make a results
figure often called a PCA plot (or score-plot).

``` r
pca$x
```

                     PC1         PC2        PC3           PC4
    England   -144.99315   -2.532999 105.768945 -9.152022e-15
    Wales     -240.52915 -224.646925 -56.475555  5.560040e-13
    Scotland   -91.86934  286.081786 -44.415495 -6.638419e-13
    N.Ireland  477.39164  -58.901862  -4.877895  1.329771e-13

> **Q7** Complete the code below to generate a plot of PC1 vs PC2. The
> second line adds text labels over the data points.

``` r
library(ggplot2)

ggplot(pca$x) +
  aes(x=PC1, y=PC2,label = rownames(pca$x)) +
  geom_point(size = 3,col=c("blue","pink","purple","lightgreen")) +
  geom_text(vjust = -0.5) +
  xlim(-270, 500) +
  xlab("PC1") +
  ylab("PC2") +
  theme_bw()
```

![](Class07_files/figure-commonmark/unnamed-chunk-31-1.png)

> **Q8** Customize your plot so that the colors of the country names
> match the colors in our UK and Ireland map and table at start of this
> document.

``` r
ggplot(pca$x) +
  aes(x=PC1, y=PC2,label = rownames(pca$x)) +
  geom_point(size = 3,col=c("yellow","red","blue","lightgreen")) +
  geom_text(vjust = -0.5) +
  xlim(-270, 500) +
  xlab("PC1") +
  ylab("PC2") +
  theme_bw()
```

![](Class07_files/figure-commonmark/unnamed-chunk-32-1.png)

A “loadings plot” can show us how the orginal dimensions/variables
contribute to our new PC axis. This is detailed in the ‘pca\$rotation’
component of our result object:

``` r
pca$rotation
```

                                 PC1          PC2         PC3          PC4
    Cheese              -0.056955380  0.016012850  0.02394295 -0.409382587
    Carcass_meat         0.047927628  0.013915823  0.06367111  0.729481922
    Other_meat          -0.258916658 -0.015331138 -0.55384854  0.331001134
    Fish                -0.084414983 -0.050754947  0.03906481  0.022375878
    Fats_and_oils       -0.005193623 -0.095388656 -0.12522257  0.034512161
    Sugars              -0.037620983 -0.043021699 -0.03605745  0.024943337
    Fresh_potatoes       0.401402060 -0.715017078 -0.20668248  0.021396007
    Fresh_Veg           -0.151849942 -0.144900268  0.21382237  0.001606882
    Other_Veg           -0.243593729 -0.225450923 -0.05332841  0.031153231
    Processed_potatoes  -0.026886233  0.042850761 -0.07364902 -0.017379680
    Processed_Veg       -0.036488269 -0.045451802  0.05289191  0.021250980
    Fresh_fruit         -0.632640898 -0.177740743  0.40012865  0.227657348
    Cereals             -0.047702858 -0.212599678 -0.35884921  0.100043319
    Beverages           -0.026187756 -0.030560542 -0.04135860 -0.018382072
    Soft_drinks          0.232244140  0.555124311 -0.16942648  0.222319484
    Alcoholic_drinks    -0.463968168  0.113536523 -0.49858320 -0.273126013
    Confectionery       -0.029650201  0.005949921 -0.05232164  0.001890737

``` r
ggplot(pca$rotation) +
  aes(PC1, row.names(pca$rotation)) +
  geom_col()
```

![](Class07_files/figure-commonmark/unnamed-chunk-34-1.png)

## Digging Deeper

> **Q9** Generate a similar ‘loadings plot’ for PC2. What two food
> groups feature prominantely and what does PC2 maninly tell us about?

``` r
ggplot(pca$rotation) +
  aes(PC2, row.names(pca$rotation)) +
  geom_col()
```

![](Class07_files/figure-commonmark/unnamed-chunk-35-1.png)

The two groups that feature the most prominently are “Fresh_potatoes”
and “Soft_drinks”. PC2 is what tells us the second largest source of
variation in our data.
