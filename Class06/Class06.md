# Class06


## Background

All functions in R have at least 3 things:

- a *name* (we pick it and use it to call the function)
- input *arguments* (one or more comma separated inputs that go inside
  the brackets when we call the function)
- the *body* (the lines of R code that do the work of the fucntion)

## A first function

Here we will create a function `add()` to add numbers together

> **Q1a** Your first version of the function should add two input
> numbers together. For example, add(4,7) should return 11.

``` r
add <- function(x, y=0) {
  x+y
}
```

Let’s test our new function

``` r
add(4,12)
```

    [1] 16

How about:

``` r
add(10)
```

    [1] 10

``` r
add <- function(x, y=0, z=0) {
  x+y+z
}
```

``` r
add(4,4,40)
```

    [1] 48

> **Q1b** For you second version, adapt your first function so it can
> take a single input vector or two inputs as before. For example,
> add(4, 7) and add( c(4,7,10) ).

``` r
add <- function(x, y=0) {
  sum(x,y)
}
```

``` r
add(c(4,6,8))
```

    [1] 18

``` r
add(4,8)
```

    [1] 12

> **Q1c** Finally, on your own (outside of class) create a third version
> of your function that can add any number of inputs that the user
> provides. For example, add(1, 2, 3, -4) should return 2. Hint: explore
> the… (dots) argument or the base R function sum().

``` r
add <- function(...) {
  sum(...)
}
```

``` r
add(1,2,3,-4)
```

    [1] 2

## A generate_dna() function

Write a function `genrate_dna()` that returns a random DNA sequence of a
length specified by the user.

> **Q2a** Your first version should return a multi-element vector of
> single character nucleotides. Forexample generate_dna(6) might return
> “A”, “T”, “T”, “G”, “A”, “C”. ’’

Useful base R functions that you may (or may not) find useful for this
lab include: `sample()`, `paste()`, `paste0()`, `if()`, `for()`,
`sapply()`, `nchar()`, and `cat()`.

The `sample()` function looks useful. There are two **required
arguments** (i.e. inputs I must give that don’t have a default value)

``` r
sample(x=1:10, size=4)
```

    [1]  9  1  7 10

We can use this with “A”, “C”, “G”, and “T” as input x to make random
nucleotide sequences.

``` r
sample(x=c("A","C","G","T"), size=8, replace=TRUE)
```

    [1] "C" "T" "G" "T" "T" "C" "C" "C"

Cool! We have a working snipet of code that does something useful! This
can serve as the “body” of our first function

``` r
generate_dna <- function(len) {
    sample(x=c("A","C","G","T"), size=len, replace=TRUE) 
}
```

``` r
generate_dna(6)
```

    [1] "A" "C" "G" "A" "T" "C"

> **Q2b** Your second version should optionally be able to return either
> a multi-element vector of single character nucleotides (as before) or
> a single character string (not a vector of single letters but a singe
> vector of multiple letters). For example “AAGGCTG”.

The functions `paste()`, `paste0()` and `if()` might be useful here…

``` r
paste(c("A","C","A"),collapse="")
```

    [1] "ACA"

``` r
flag <- TRUE
if(flag) {
  cat("Look at me! We are in here!")
} else {
  cat("Noooooooo!")
}
```

    Look at me! We are in here!

``` r
generate_dna <- function(len, collapse=FALSE) {
  
  # Multi-element nucleotide vector
  s <- sample(x=c("A","C","G","T"), size=len, replace=TRUE) 
  
  if(collapse) {
  # Make a single element vector
  s <- paste(s, collapse="")
  #cat("You picked TRUE!!!")
  }
  return(s)
}
```

``` r
generate_dna(6, collapse=T)
```

    [1] "AGCAAA"

``` r
generate_dna(6, collapse=F)
```

    [1] "A" "C" "A" "C" "C" "G"

``` r
generate_dna(6, collapse=T)
```

    [1] "CGGAGT"

``` r
generate_dna(6)
```

    [1] "G" "G" "A" "G" "T" "G"

\< **Q2c** Finally, create a final version of your function that prints
out a FASTA format sequence with an id line indicating the sequence
length.

``` r
len <- 9
paste(">length", len, sep="")
```

    [1] ">length9"

``` r
generate_dna <- function(len, fasta=FALSE) {
  
  # Multi-element nucleotide vector
  s <- sample(x=c("A","C","G","T"), size=len, replace=TRUE) 
  
  if(fasta) {
    # Make a single element vector
    s <- paste(s,collapse="")
    ## Add a FASTA >id line
    id <- paste(">length", len, sep="")
  s <- paste(id, s, sep="\n")
  cat(s)
  }
  return(s)
}
```

``` r
x <- generate_dna(10, fasta=T)
```

    >length10
    CACTAGTCCG

## A new generate protein function

> **Q3** Write a function generate_protein() that returns a random
> peptide/protein sequence of a length specified by the user. For
> example generate_protein(6) might return “WQRTAG”.

``` r
## From page 1 of lab sheet
aa <- c("A", "R", "N", "D", "C", "E", "Q", "G", "H", "I", "L", "K", "M", "F", "P", "S",
"T", "W", "Y", "V")
```

``` r
generate_protein <- function(len, fasta=FALSE) {
## The 20 standard amino acids
  aa <- c("A", "R", "N", "D", "C", "E", "Q", "G", "H", "I", "L", "K", "M", "F", "P", "S",
"T", "W", "Y", "V")
  
  # Multi-element amino acid vector
  s <- sample(x=aa, size=len, replace=TRUE) 
  
  if(fasta){
    # Make a single element vector
    s <- paste(s,collapse="")
    
    #FASTA <id line
    id <- paste(">length", len, sep="")
  s <- paste(id, s,"\n", sep="\n")
  cat(s)
  }
  return(s)
}
```

``` r
x <- generate_protein(10, fasta=T)
```

    >length10
    WRKYGALNLT

> **Q4** Adapt and use your generate_protein() function to generate a
> series of random protein sequences ranging from 6 to 13 amino acids in
> length (one sequence per length). Take advantage of the base R
> function for() or sapply() so that you do not have to call
> generate_protein() eight times by hand.

``` r
x <- generate_protein(6, fasta=TRUE)
```

    >length6
    MCNIIF

``` r
x <- generate_protein(7, fasta=TRUE)
```

    >length7
    IECPTHI

``` r
x <- generate_protein(8, fasta=TRUE)
```

    >length8
    DPWHCWHW

``` r
x <- generate_protein(9, fasta=TRUE)
```

    >length9
    AKGVYMVHF

``` r
x <- generate_protein(10, fasta=TRUE)
```

    >length10
    RCTCCPGEST

``` r
x <- generate_protein(11, fasta=TRUE)
```

    >length11
    VWSFCNYSGGS

``` r
x <- generate_protein(12, fasta=TRUE)
```

    >length12
    FPVWISLCSKHI

``` r
x <- generate_protein(13, fasta=TRUE)
```

    >length13
    YYNIVQWNAHHAW

We can do this with a `for()` loop:

``` r
for(i in 6:10) {
  cat(i, "\n")
}
```

    6 
    7 
    8 
    9 
    10 

``` r
for(len in 6:13) {
  x <- generate_protein(len, fasta=T)
}
```

    >length6
    WWDEWR

    >length7
    CDRQYIR

    >length8
    PFNYNRVP

    >length9
    WPLHSFKQY

    >length10
    KCDYMAMTWE

    >length11
    WHFQKCYYYNF

    >length12
    MYMPIQLKMDSG

    >length13
    HGKCCRQCGIEMT

``` r
sapply(3:13, generate_protein, fasta=T)
```

    >length3
    IGG

    >length4
    KCPE

    >length5
    YTRQE

    >length6
    YFWNPI

    >length7
    VPVERTN

    >length8
    RQQQVSNL

    >length9
    MWKLENSHW

    >length10
    WWPHNDHPKE

    >length11
    LIQHMQWDPNL

    >length12
    SSNQVTFSSDRH

    >length13
    DMRYHWSYSLRHF

     [1] ">length3\nIGG\n\n"            ">length4\nKCPE\n\n"          
     [3] ">length5\nYTRQE\n\n"          ">length6\nYFWNPI\n\n"        
     [5] ">length7\nVPVERTN\n\n"        ">length8\nRQQQVSNL\n\n"      
     [7] ">length9\nMWKLENSHW\n\n"      ">length10\nWWPHNDHPKE\n\n"   
     [9] ">length11\nLIQHMQWDPNL\n\n"   ">length12\nSSNQVTFSSDRH\n\n" 
    [11] ">length13\nDMRYHWSYSLRHF\n\n"

## BLASTp search against nr - are our peptides “unique in nature”?

> **Q5** Take your FASTA-formatted peptides from Q4 and run them as a
> single BLASTp search against the Non-redundant protein sequences (nr)
> database at https://blast.ncbi.nlm.nih.gov/. For this question do not
> restrict the organism (leave the Organism field blank so that the full
> nr database is searched).

| Length (aa) | Best hit % identity | Best hit % coverage | Unique (Y/N) |
|-------------|---------------------|---------------------|--------------|
| 6           | 100%                | 100%                | N            |
| 7           | 85.71%              | 100%                | Y            |
| 8           | 100%                | 100%                | N            |
| 9           | 100%                | 100%                | N            |
| 10          | 100%                | 90%                 | Y            |
| 11          | 100%                | 90.91%              | Y            |
| 12          | 83%                 | 80%                 | Y            |
| 13          | 92%                 | 84.62%              | Y            |

Peptide sequences used for table \>length6: RRFGET, \>length7: CKYQLWH,
\>length8: GLYQKKHY, \>length9: TWEYSYLED, \>length10: NLFDNQQMVW,
\>length11: HANICDGAPAM, \>length12: LWNINSCCRPDT, \>length13:
AWFWEFYQVWFQM

> **Q5a** At which sequence length do your randomly generated peptides
> start to look “unique in nature” (i.e. no 100% coverage + 100%
> identity hit)?

At the sequence length of 10 my randomly generated peptides start to
look “unique in nature”.

> **Q5b** Speculate why very short random peptides are almost always
> found in nr, while longer ones typically are not. Your answer should
> refer both to the size of the sequence space (20𝐿 for a peptide of
> length 𝐿) and to the size of the known protein universe.

There are frequently very short random peptides found in the nr because
there are few possible sequences (20^L, with L being peptide length),
basically making it likely the small sequence will match some section of
a known protein. As we increase peptide length, the number of possible
sequences grows while the number of known proteins remains finite,
essentially decreasing the probability of finding an exact full length
sequence match.

> **Q6** Your results from Q5 should show an interesting pattern: very
> short random peptides almost always match something in the nr
> database, while as the peptides get longer they rapidly start
> looking“unique in nature”. It turns out that biology exploits exactly
> this transition. The adaptive immune system needs to distinguish self
> from non-self (e.g. a viral or bacterial protein). To do this, MHC
> class II molecules on the surface of antigen-presenting cells
> (macrophages, dendritic cells, B cells) bind short peptides derived
> from proteins that have been taken up and degraded inside the cell,
> and display (present) these peptides to CD4+ T helper cells. If a
> T-cell receptor recognizes the displayed peptide as foreign, that T
> cell is activated and an immune response against the invading pathogen
> begins. A key biological observation is that MHC class II molecules
> preferentially bind peptides that are a certain minimum length
> (peptides shorter than this are not used for presentation). In 3–6
> sentences total and using your Q5 data and the reasoning from Q5b,
> what do you think this minimum length is and why might it be a bad
> design choice for the immune system to present very short peptides?

Although the 7 length sequence result did produce a result “unique in
nature”, the 10 amino acid length and longer sequences were the
sequences that started consistently producing results “unique in
nature”. Given this, as well as the fact that we know that as we
increase peptide length, the number of possible sequences (20^L) grows
while the protein universe remains finite, the minimum length is likely
at least 10 amino acids long. Furthermore, it might be a bad design
choice for the immune system to present very short peptides because they
could match other sequences found in proteins that are harmless or apart
of our own body’s cells. It could also a reduction in immune specificity
and cause more immune system attacks that are not intentional.
