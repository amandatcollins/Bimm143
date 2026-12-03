# Class15
Amanda Collins (A17767170)

Nano is a simple text editor. Some key UNIX commands include:

- pwd: Print Working Dir (where we are)
- cd: Change Directory (move around)
- ls: List files in current Dir
- mkdir: Make a new Dir (new folder)
- less: Pager to display/read text files (q to exit)
- rm: Remove, i.e. delete BE CAREFUL

> Q. Can you list out all PDF files in your Downloads?

ls ~/Downloads?\*.pdf

> Q. Can I create a new dir in my ~/Downloads dir called pdfs?

mkdir ~/Downloads/pdfs

> Q. Cam I move all my Downloads pdf files to my new pdfs dir?
> (i.e. tidy all my PDF files…)

ls ~/Downloads/\*.pdf ~/Downloads/pdfs/.

# Change the permissions on our AWS keyfile:

chmod 400 “~/Downloads/BIMM143_a6collins.pem”

# Save the keyfile to a shell variable \$KEY

KEY=“/Users/amandacollins/Downloads/BIMM143_a6collins.pem”

SERVER=“ubuntu@ec2-18-237-150-10.us-west-2.compute.amazonaws.com”

# Connect to remote machine

ssh -i \$KEY \$SERVER

scp -i \$KEY \$SERVER:/home/ubuntu/work/mm-second.x.zebrafish.tsv .

> Q1. What does the star character accomplish in gunzip \*.faa.gz
> command here? Ask Barry, or your class neighbor, if you are not sure!

The star feature basically means anything after the \* kind of like an
et al vibe.

> Q2. How many sequences are in this mouse.1.protein.faa file? Hint: Try
> using grep to figure this out…

`grep -c ">" mouse.1.protein.faa`

57055

> Q3. What happens if you run the above head command without the \>
> mm-first.fa part?

The first 11 lines, which hold the first two sequences, print on the
screen instead of being saved to a file and no mm-first.fa is created.

> Q4. What happens if you were to use two ‘\>’ symbols (i.e. \>\>
> mm-first.fa)?

“\>\>” adds the output to the end of mm-first.fa instead of
overwriting/replacing its contents.

> Q5. How would you determine how many sequences are in the mm-second.fa
> file?

`grep -c ">" mm-second.fa`

> Q6. From reading your results into R how many alignments did we
> generate statistics for in total?

``` r
res <- read.delim("/Users/amandacollins/Desktop/BIMM 143/Class 15/class15/mm-second.x.zebrafish.tsv", header = FALSE)
colnames(res) <- c("qseqid", "sseqid", "pident", "length", "mismatch", "gapopen",
                   "qstart", "qend", "sstart", "send", "evalue", "bitscore")
nrow(res)
```

    [1] 52447

52477

> Q7. Using the ggplot2 package make a histogram of the bitscore values.
> What do you notice here? Recall that larger bitscores are better. What
> are the 6 number summary statistics of these bitscore values?

Most alignments have low bitscores, with a smaller group of high-scoring
alignments, so the distribution is right-skewed. Since larger bitscores
are better, most hits are weak or partial matches and only some are
strong matches. The six numbers `summary()` prints: Min, 1st Qu.,
Median, Mean, 3rd Qu. and Max.

``` r
library(ggplot2)

ggplot(res, aes(bitscore)) + 
  geom_histogram(bins = 30)
```

![](Class15_files/figure-commonmark/unnamed-chunk-2-1.png)

``` r
summary(res$bitscore)
```

       Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
       26.2   184.0   225.0   223.3   266.0   897.0 

> Q8. From a new plot determine if there is a straightforward
> relationship between percent identity (pident) and bitscore (bitscore)
> for the alignments we generated (i.e. a plot of pident vs bitscore)?

``` r
ggplot(res, aes(pident, bitscore)) + 
  geom_point(alpha = 0.25)
```

![](Class15_files/figure-commonmark/unnamed-chunk-3-1.png)

No, there isn’t a straightforward relationship as the points are widely
scattered.

> Q9. Finally, generate the following plot with associated trend line.

``` r
ggplot(res, aes(pident * length, bitscore)) +
  geom_point(alpha = 0.1) +
  geom_smooth(method = "lm", color = "pink")
```

    `geom_smooth()` using formula = 'y ~ x'

![](Class15_files/figure-commonmark/unnamed-chunk-4-1.png)

Bitscore increases roughly linearly with percent identity × alignment
length.

> Q10. Can you generate a similar plot with -log(evalue) on the y-axis?
> Why do we typically work with -log values in this case? Note that an
> E-value of exactly 0 gives Inf here, so those points will be dropped
> from your plot.

``` r
ggplot(res, aes(pident * length, -log(evalue))) +
  geom_point(alpha = 0.1) +
  geom_smooth(method = "lm", color = "purple")
```

    `geom_smooth()` using formula = 'y ~ x'

    Warning: Removed 284 rows containing non-finite outside the scale range
    (`stat_smooth()`).

![](Class15_files/figure-commonmark/unnamed-chunk-5-1.png)

E-values range over many orders of magnitude, with many very close to 0,
so on a normal scale the points would bunch up. Taking -log spreads them
out, and makes larger values mean better hits, as with bitscore.
E-values of exactly 0 become Inf and get dropped from the plot.
