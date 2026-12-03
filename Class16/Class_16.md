# Class 16: Analyzing Sequencing Data in the Cloud
Amanda Collins (A17767170)

## Background

In this cloud we will learn how to analyze sequencing data in the cloud
using AWS (Amazon Web Services).

To start a new instance, we visit https://awsed.ucsd.edu/

> Q1. Can I build and connect to a AWS instance?

The connection instructions from the AWS webpage:

    chmod 400 "a6collins.pem"
    ssh -i "a6collins.pem" ubuntu@ec2-35-95-22-51.us-west-2.compute.amazonaws.com

I will save the KEY and SERVER address as variables for use later.

``` bash
KEY=~/Downloads/a6collins.pem
SERVER=ubuntu@ec2-35-95-22-51.us-west-2.compute.amazonaws.com

echo $KEY $SERVER
```

Load instance into R.

    ssh -i $KEY $SERVER

First move or `cd` to where my keyfile is: `cd ~/Downloads`

Check this cd worked: `pwd`

Then run the `ssh` connection command:
`ssh -i "a6collins.pem" ubuntu@ec2-35-95-22-51.us-west-2.compute.amazonaws.com`

> Q2. Can we transfer a file from our new AWS computer back to my
> laptop?

In a new terminal on my laptop, I will:

First move or `cd` to where my keyfile is: `cd ~/Downloads`

Check this cd worked: `pwd`

Then run the `scp` connection command:
`scp -i $KEY $SERVER:remote_file local_file`

`scp -i "a6collins.pem" ubuntu@ec2-35-95-22-51.us-west-2.compute.amazonaws.com:test.md .`

> Q3. Can I copy or transfer a local file to my remote AWS instance?

Go to where the file is `cd ~/Downloads` Then check the file is there
with `ls` Now I can run `scp` to the remote machine:
`scp -i "$KEY local.md $SERVER.`
`scp -i "a6collins.pem" local.md ubuntu@ec2-35-95-22-51.us-west-2.compute.amazonaws.com:.`

> Q4. Can I transfer a local file to my remote AWS instance and name it
> `torture.md`?
> `scp -i "a6collins.pem" local.md ubuntu@ec2-35-95-22-51.us-west-2.compute.amazonaws.com:torture.md`

------------------------------------------------------------------------

## !! Remember to STOP your AWS instance !!

- On \< https://awsed.ucsd.edu/
- Find your running instance
- Click *Instance State* \> *Stop*

This will “suspend” so we stop being charged for resources.

------------------------------------------------------------------------

# GitHub CoPilot Play

``` r
# Make a vector x with 1:5
x <- 1:5
x
```

    [1] 1 2 3 4 5

``` r
# Add 10 to x
x <- x + 10
x
```

    [1] 11 12 13 14 15

Plot x

``` r
plot(x)
```

![](Class_16_files/figure-commonmark/unnamed-chunk-2-1.png)

``` r
# Q: What is the definition of variance?
# A: Variance is a measure of how far a set of numbers are spread out from
```

Q: What is the definition of variance? Variance is a measure of how far
a set of numbers are spread out from their average value. It quantifies
the degree of dispersion or variability in a dataset. A higher variance
indicates that the data points are more spread out from the mean, while
a lower variance indicates that they are closer to the mean.

## Practice: Calculate GC content with CoPilot

> Q. Write an R function called gc_content() with the help of GitHub
> Copilot.

First, make a test nucleotide sequence where I know what the answer
should be.

``` r
s1 <- "ATGC"
```

Now, we can calculate the GC content of this sequence. The GC content is
the percentage of nucleotides in a DNA sequence that are either guanine
(G) or cytosine (C).

``` r
gc_content <- function(sequence) {
  # Convert the sequence to uppercase to ensure consistency
  sequence <- toupper(sequence)
  
  # Count the number of G and C nucleotides
  g_count <- sum(strsplit(sequence, "")[[1]] == "G")
  c_count <- sum(strsplit(sequence, "")[[1]] == "C")
  
  # Calculate the total length of the sequence
  total_length <- nchar(sequence)
  
  # Calculate GC content as a percentage
  gc_percentage <- ((g_count + c_count) / total_length) * 100
  
  return(gc_percentage)
}
```

Now we can test the function with our test sequence: s1 \<- “ATGC”

``` r
gc_content(s1)
```

    [1] 50

Let’s test the function on a longer sequence that is 30 nucleotides
long:

``` r
s2 <- "ATGCGTAGCTAGCTAGCTAGCTAGCTAGCGC"
gc_content(s2)
```

    [1] 54.83871
