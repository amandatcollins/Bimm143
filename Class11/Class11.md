# Class 11: AlphaFold Analysis
Amanda Collins (A17767170)

## Background

We ran 3 AlphaFold predictions,

- HIV-PR_monomer
- HIV-PR_dimer
- My fina-a-gene protein sequence

## 1. HIV-PR Monomer

``` r
list.files(path="HIV_monomer_94b5b_2",
           full.names=F,
           pattern=".pdb")
```

    [1] "HIV_monomer_94b5b_2_unrelaxed_rank_001_alphafold2_ptm_model_4_seed_000.pdb"
    [2] "HIV_monomer_94b5b_2_unrelaxed_rank_002_alphafold2_ptm_model_5_seed_000.pdb"
    [3] "HIV_monomer_94b5b_2_unrelaxed_rank_003_alphafold2_ptm_model_3_seed_000.pdb"
    [4] "HIV_monomer_94b5b_2_unrelaxed_rank_004_alphafold2_ptm_model_1_seed_000.pdb"
    [5] "HIV_monomer_94b5b_2_unrelaxed_rank_005_alphafold2_ptm_model_2_seed_000.pdb"

``` r
pdb_files <- list.files(path="HIV_monomer_94b5b_2",
           full.names=T,
           pattern=".pdb")
```

``` r
library(bio3d)

pdbs <- pdbaln(pdb_files, fit=TRUE, exefile="msa")
```

    Reading PDB files:
    HIV_monomer_94b5b_2/HIV_monomer_94b5b_2_unrelaxed_rank_001_alphafold2_ptm_model_4_seed_000.pdb
    HIV_monomer_94b5b_2/HIV_monomer_94b5b_2_unrelaxed_rank_002_alphafold2_ptm_model_5_seed_000.pdb
    HIV_monomer_94b5b_2/HIV_monomer_94b5b_2_unrelaxed_rank_003_alphafold2_ptm_model_3_seed_000.pdb
    HIV_monomer_94b5b_2/HIV_monomer_94b5b_2_unrelaxed_rank_004_alphafold2_ptm_model_1_seed_000.pdb
    HIV_monomer_94b5b_2/HIV_monomer_94b5b_2_unrelaxed_rank_005_alphafold2_ptm_model_2_seed_000.pdb
    .....

    Extracting sequences

    pdb/seq: 1   name: HIV_monomer_94b5b_2/HIV_monomer_94b5b_2_unrelaxed_rank_001_alphafold2_ptm_model_4_seed_000.pdb 
    pdb/seq: 2   name: HIV_monomer_94b5b_2/HIV_monomer_94b5b_2_unrelaxed_rank_002_alphafold2_ptm_model_5_seed_000.pdb 
    pdb/seq: 3   name: HIV_monomer_94b5b_2/HIV_monomer_94b5b_2_unrelaxed_rank_003_alphafold2_ptm_model_3_seed_000.pdb 
    pdb/seq: 4   name: HIV_monomer_94b5b_2/HIV_monomer_94b5b_2_unrelaxed_rank_004_alphafold2_ptm_model_1_seed_000.pdb 
    pdb/seq: 5   name: HIV_monomer_94b5b_2/HIV_monomer_94b5b_2_unrelaxed_rank_005_alphafold2_ptm_model_2_seed_000.pdb 

``` r
pdbs
```

                                   1        .         .         .         .         50 
    [Truncated_Name:1]HIV_monome   PQITLWQRPLVTIKIGGQLKEALLDTGADDTVLEEMSLPGRWKPKMIGGI
    [Truncated_Name:2]HIV_monome   PQITLWQRPLVTIKIGGQLKEALLDTGADDTVLEEMSLPGRWKPKMIGGI
    [Truncated_Name:3]HIV_monome   PQITLWQRPLVTIKIGGQLKEALLDTGADDTVLEEMSLPGRWKPKMIGGI
    [Truncated_Name:4]HIV_monome   PQITLWQRPLVTIKIGGQLKEALLDTGADDTVLEEMSLPGRWKPKMIGGI
    [Truncated_Name:5]HIV_monome   PQITLWQRPLVTIKIGGQLKEALLDTGADDTVLEEMSLPGRWKPKMIGGI
                                   ************************************************** 
                                   1        .         .         .         .         50 

                                  51        .         .         .         .        99 
    [Truncated_Name:1]HIV_monome   GGFIKVRQYDQILIEICGHKAIGTVLVGPTPVNIIGRNLLTQIGCTLNF
    [Truncated_Name:2]HIV_monome   GGFIKVRQYDQILIEICGHKAIGTVLVGPTPVNIIGRNLLTQIGCTLNF
    [Truncated_Name:3]HIV_monome   GGFIKVRQYDQILIEICGHKAIGTVLVGPTPVNIIGRNLLTQIGCTLNF
    [Truncated_Name:4]HIV_monome   GGFIKVRQYDQILIEICGHKAIGTVLVGPTPVNIIGRNLLTQIGCTLNF
    [Truncated_Name:5]HIV_monome   GGFIKVRQYDQILIEICGHKAIGTVLVGPTPVNIIGRNLLTQIGCTLNF
                                   ************************************************* 
                                  51        .         .         .         .        99 

    Call:
      pdbaln(files = pdb_files, fit = TRUE, exefile = "msa")

    Class:
      pdbs, fasta

    Alignment dimensions:
      5 sequence rows; 99 position columns (99 non-gap, 0 gap) 

    + attr: xyz, resno, b, chain, id, ali, resid, sse, call

### RMSD

Calculate the RMSD of all models to each other (i.e. pairwise)

``` r
rd <- rmsd(pdbs,fit=T)
```

    Warning in rmsd(pdbs, fit = T): No indices provided, using the 99 non NA positions

and a heatmap directory

``` r
range(rd)
```

    [1] 0.000 1.229

``` r
library(pheatmap)

colnames(rd) <- paste0("m",1:5)
rownames(rd) <- paste0("m",1:5)
pheatmap(rd)
```

![](Class11_files/figure-commonmark/unnamed-chunk-6-1.png)

### RMSF

Calculate RMSF - how far apart each amino-acid is scross all 5 AlphaFold
models

``` r
rf <- rmsf(pdbs$xyz)
plot.bio3d(rf)
```

![](Class11_files/figure-commonmark/unnamed-chunk-7-1.png)

### Residue Conservation

Read the AF MSA

``` r
aln_file <- list.files(path="HIV_monomer_94b5b_2",
                       pattern=".a3m$", 
                       full.names= TRUE)
#aln_file

aln <- read.fasta(aln_file[1],to.upper=TRUE)
```

    [1] " ** Duplicated sequence id's: 101 **"

We can score residue conservation in the alignment with the conserv()
function.

``` r
sim <- conserv(aln)
```

Plot this conservation result:

``` r
plot(sim,type="h")
```

![](Class11_files/figure-commonmark/unnamed-chunk-10-1.png)

``` r
con <- consensus(aln, cutoff = 0.88)
con$seq
```

      [1] "-" "-" "-" "-" "-" "-" "-" "-" "P" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [19] "-" "-" "-" "-" "-" "-" "D" "T" "G" "A" "D" "-" "-" "-" "-" "-" "-" "-"
     [37] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [55] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [73] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [91] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
    [109] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
    [127] "-" "-" "-" "-" "-" "-"

``` r
m1.pdb <- read.pdb(pdb_files[1])
occ <- vec2resno(sim[1:99], m1.pdb$atom$resno)
write.pdb(m1.pdb, o=occ, file="m1_conserv.pdb")
```

### AF scores (pLDDT & PAE scores)

The lPDDT scores are stored in the PDB models “B-factor” col and in a
separate JSON format file in the results directory. We can use either:

``` r
plotb3(pdbs$b[1,], typ="l", lwd=2)
points(pdbs$b[2,], typ="l", col="red")
points(pdbs$b[3,], typ="l", col="blue")
points(pdbs$b[4,], typ="l", col="darkgreen")
points(pdbs$b[5,], typ="l", col="orange")
abline(v=100, col="gray")
```

![](Class11_files/figure-commonmark/unnamed-chunk-13-1.png)

``` r
#plot(m1.pdbs$atom$b[m1.pdb$calapha],tp="h")
```

## 2. HIV-PR Dimer

### Read the AF models

``` r
list.files(path="HIV_dimer_23119",
           full.names=F,
           pattern=".pdb")
```

    [1] "HIV_dimer_23119_unrelaxed_rank_001_alphafold2_multimer_v3_model_4_seed_000.pdb"
    [2] "HIV_dimer_23119_unrelaxed_rank_002_alphafold2_multimer_v3_model_1_seed_000.pdb"
    [3] "HIV_dimer_23119_unrelaxed_rank_003_alphafold2_multimer_v3_model_5_seed_000.pdb"
    [4] "HIV_dimer_23119_unrelaxed_rank_004_alphafold2_multimer_v3_model_2_seed_000.pdb"
    [5] "HIV_dimer_23119_unrelaxed_rank_005_alphafold2_multimer_v3_model_3_seed_000.pdb"

``` r
pdb_files <- list.files(path="HIV_dimer_23119",
           full.names=TRUE,
           pattern=".pdb")

pdbs <- pdbaln(pdb_files, fit=TRUE, exefile="msa")
```

    Reading PDB files:
    HIV_dimer_23119/HIV_dimer_23119_unrelaxed_rank_001_alphafold2_multimer_v3_model_4_seed_000.pdb
    HIV_dimer_23119/HIV_dimer_23119_unrelaxed_rank_002_alphafold2_multimer_v3_model_1_seed_000.pdb
    HIV_dimer_23119/HIV_dimer_23119_unrelaxed_rank_003_alphafold2_multimer_v3_model_5_seed_000.pdb
    HIV_dimer_23119/HIV_dimer_23119_unrelaxed_rank_004_alphafold2_multimer_v3_model_2_seed_000.pdb
    HIV_dimer_23119/HIV_dimer_23119_unrelaxed_rank_005_alphafold2_multimer_v3_model_3_seed_000.pdb
    .....

    Extracting sequences

    pdb/seq: 1   name: HIV_dimer_23119/HIV_dimer_23119_unrelaxed_rank_001_alphafold2_multimer_v3_model_4_seed_000.pdb 
    pdb/seq: 2   name: HIV_dimer_23119/HIV_dimer_23119_unrelaxed_rank_002_alphafold2_multimer_v3_model_1_seed_000.pdb 
    pdb/seq: 3   name: HIV_dimer_23119/HIV_dimer_23119_unrelaxed_rank_003_alphafold2_multimer_v3_model_5_seed_000.pdb 
    pdb/seq: 4   name: HIV_dimer_23119/HIV_dimer_23119_unrelaxed_rank_004_alphafold2_multimer_v3_model_2_seed_000.pdb 
    pdb/seq: 5   name: HIV_dimer_23119/HIV_dimer_23119_unrelaxed_rank_005_alphafold2_multimer_v3_model_3_seed_000.pdb 

### RMSD

``` r
rd <- rmsd(pdbs,fit=T)
```

    Warning in rmsd(pdbs, fit = T): No indices provided, using the 198 non NA positions

``` r
range(rd)
```

    [1]  0.000 13.941

``` r
library(pheatmap)

colnames(rd) <- paste0("m",1:5)
rownames(rd) <- paste0("m",1:5)
pheatmap(rd)
```

![](Class11_files/figure-commonmark/unnamed-chunk-17-1.png)

### RMSF

``` r
library(bio3d)
rf <- rmsf(pdbs$xyz)
plot.bio3d(rf)
```

![](Class11_files/figure-commonmark/unnamed-chunk-18-1.png)

### Residue Conservation

``` r
aln_file <- list.files(path="HIV_dimer_23119",
                       pattern=".a3m$", 
                       full.names= TRUE)
#aln_file

aln <- read.fasta(aln_file[1],to.upper=TRUE)
```

    [1] " ** Duplicated sequence id's: 101 **"
    [2] " ** Duplicated sequence id's: 101 **"

``` r
sim <- conserv(aln)
```

Plot this conservation result:

``` r
plot(sim,type="h")
```

![](Class11_files/figure-commonmark/unnamed-chunk-21-1.png)

``` r
con <- consensus(aln, cutoff = 0.88)
con$seq
```

      [1] "-" "-" "-" "-" "-" "-" "-" "-" "P" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [19] "-" "-" "-" "-" "-" "-" "D" "T" "G" "A" "D" "-" "-" "-" "-" "-" "-" "-"
     [37] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [55] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [73] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [91] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
    [109] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
    [127] "-" "-" "-" "-" "-" "-"

``` r
d1.pdb <- read.pdb(pdb_files[1])
occ <- vec2resno(c(sim[1:99],sim[1:99]), d1.pdb$atom$resno)
write.pdb(d1.pdb, o=occ, file="d1_conserv.pdb")
```

### AF scores (pLDDT & PAE scores)

``` r
plotb3(pdbs$b[1,], typ="l", lwd=2)
points(pdbs$b[2,], typ="l", col="red")
points(pdbs$b[3,], typ="l", col="blue")
points(pdbs$b[4,], typ="l", col="darkgreen")
points(pdbs$b[5,], typ="l", col="orange")
abline(v=100, col="gray")
```

![](Class11_files/figure-commonmark/unnamed-chunk-24-1.png)

``` r
#plot(d1.pdbs$atom$b[d1.pdb$calapha],tp="h")
```

## 3. My Find-A_Gene Sequence

``` r
list.files(path="FIND_a_gene_83352",
           full.names=F,
           pattern=".pdb")
```

    [1] "FIND_a_gene_83352_unrelaxed_rank_001_alphafold2_ptm_model_1_seed_000.pdb"
    [2] "FIND_a_gene_83352_unrelaxed_rank_002_alphafold2_ptm_model_3_seed_000.pdb"
    [3] "FIND_a_gene_83352_unrelaxed_rank_003_alphafold2_ptm_model_4_seed_000.pdb"
    [4] "FIND_a_gene_83352_unrelaxed_rank_004_alphafold2_ptm_model_5_seed_000.pdb"
    [5] "FIND_a_gene_83352_unrelaxed_rank_005_alphafold2_ptm_model_2_seed_000.pdb"

``` r
pdb_files <- list.files(path="FIND_a_gene_83352",
           full.names=T,
           pattern=".pdb")

pdbs <- pdbaln(pdb_files, fit=TRUE, exefile="msa")
```

    Reading PDB files:
    FIND_a_gene_83352/FIND_a_gene_83352_unrelaxed_rank_001_alphafold2_ptm_model_1_seed_000.pdb
    FIND_a_gene_83352/FIND_a_gene_83352_unrelaxed_rank_002_alphafold2_ptm_model_3_seed_000.pdb
    FIND_a_gene_83352/FIND_a_gene_83352_unrelaxed_rank_003_alphafold2_ptm_model_4_seed_000.pdb
    FIND_a_gene_83352/FIND_a_gene_83352_unrelaxed_rank_004_alphafold2_ptm_model_5_seed_000.pdb
    FIND_a_gene_83352/FIND_a_gene_83352_unrelaxed_rank_005_alphafold2_ptm_model_2_seed_000.pdb
    .....

    Extracting sequences

    pdb/seq: 1   name: FIND_a_gene_83352/FIND_a_gene_83352_unrelaxed_rank_001_alphafold2_ptm_model_1_seed_000.pdb 
    pdb/seq: 2   name: FIND_a_gene_83352/FIND_a_gene_83352_unrelaxed_rank_002_alphafold2_ptm_model_3_seed_000.pdb 
    pdb/seq: 3   name: FIND_a_gene_83352/FIND_a_gene_83352_unrelaxed_rank_003_alphafold2_ptm_model_4_seed_000.pdb 
    pdb/seq: 4   name: FIND_a_gene_83352/FIND_a_gene_83352_unrelaxed_rank_004_alphafold2_ptm_model_5_seed_000.pdb 
    pdb/seq: 5   name: FIND_a_gene_83352/FIND_a_gene_83352_unrelaxed_rank_005_alphafold2_ptm_model_2_seed_000.pdb 

``` r
pdbs
```

                                   1        .         .         .         .         50 
    [Truncated_Name:1]FIND_a_gen   MSMRRGVKAKICAQYTYGQPVPGSVEVEVCRPLQRYTLSLSVITPDHPEG
    [Truncated_Name:2]FIND_a_gen   MSMRRGVKAKICAQYTYGQPVPGSVEVEVCRPLQRYTLSLSVITPDHPEG
    [Truncated_Name:3]FIND_a_gen   MSMRRGVKAKICAQYTYGQPVPGSVEVEVCRPLQRYTLSLSVITPDHPEG
    [Truncated_Name:4]FIND_a_gen   MSMRRGVKAKICAQYTYGQPVPGSVEVEVCRPLQRYTLSLSVITPDHPEG
    [Truncated_Name:5]FIND_a_gen   MSMRRGVKAKICAQYTYGQPVPGSVEVEVCRPLQRYTLSLSVITPDHPEG
                                   ************************************************** 
                                   1        .         .         .         .         50 

                                  51        .         .         .         .         100 
    [Truncated_Name:1]FIND_a_gen   IPLVEVPCFKETKQTDKQGCAAFTIPMSTFTKMDKKAVQDHLRFRVKMEE
    [Truncated_Name:2]FIND_a_gen   IPLVEVPCFKETKQTDKQGCAAFTIPMSTFTKMDKKAVQDHLRFRVKMEE
    [Truncated_Name:3]FIND_a_gen   IPLVEVPCFKETKQTDKQGCAAFTIPMSTFTKMDKKAVQDHLRFRVKMEE
    [Truncated_Name:4]FIND_a_gen   IPLVEVPCFKETKQTDKQGCAAFTIPMSTFTKMDKKAVQDHLRFRVKMEE
    [Truncated_Name:5]FIND_a_gen   IPLVEVPCFKETKQTDKQGCAAFTIPMSTFTKMDKKAVQDHLRFRVKMEE
                                   ************************************************** 
                                  51        .         .         .         .         100 

                                 101        .         .         .         .         150 
    [Truncated_Name:1]FIND_a_gen   EGTGISRPQETRIQISHVIGKLSFIHTPKIYNKGENVAGQVKAVHFNNTP
    [Truncated_Name:2]FIND_a_gen   EGTGISRPQETRIQISHVIGKLSFIHTPKIYNKGENVAGQVKAVHFNNTP
    [Truncated_Name:3]FIND_a_gen   EGTGISRPQETRIQISHVIGKLSFIHTPKIYNKGENVAGQVKAVHFNNTP
    [Truncated_Name:4]FIND_a_gen   EGTGISRPQETRIQISHVIGKLSFIHTPKIYNKGENVAGQVKAVHFNNTP
    [Truncated_Name:5]FIND_a_gen   EGTGISRPQETRIQISHVIGKLSFIHTPKIYNKGENVAGQVKAVHFNNTP
                                   ************************************************** 
                                 101        .         .         .         .         150 

                                 151        .         .         .         .         200 
    [Truncated_Name:1]FIND_a_gen   IPDMKLYVFKGERWSASRIHNLTTDSNGFASFSLNTETFGGDIQLHVSNK
    [Truncated_Name:2]FIND_a_gen   IPDMKLYVFKGERWSASRIHNLTTDSNGFASFSLNTETFGGDIQLHVSNK
    [Truncated_Name:3]FIND_a_gen   IPDMKLYVFKGERWSASRIHNLTTDSNGFASFSLNTETFGGDIQLHVSNK
    [Truncated_Name:4]FIND_a_gen   IPDMKLYVFKGERWSASRIHNLTTDSNGFASFSLNTETFGGDIQLHVSNK
    [Truncated_Name:5]FIND_a_gen   IPDMKLYVFKGERWSASRIHNLTTDSNGFASFSLNTETFGGDIQLHVSNK
                                   ************************************************** 
                                 151        .         .         .         .         200 

                                 201        .         .         .         .         250 
    [Truncated_Name:1]FIND_a_gen   PELGYSGYRTPYYEDGHHTVSLAQASTPDTKTVSTLEVKKKDEPLPCDKE
    [Truncated_Name:2]FIND_a_gen   PELGYSGYRTPYYEDGHHTVSLAQASTPDTKTVSTLEVKKKDEPLPCDKE
    [Truncated_Name:3]FIND_a_gen   PELGYSGYRTPYYEDGHHTVSLAQASTPDTKTVSTLEVKKKDEPLPCDKE
    [Truncated_Name:4]FIND_a_gen   PELGYSGYRTPYYEDGHHTVSLAQASTPDTKTVSTLEVKKKDEPLPCDKE
    [Truncated_Name:5]FIND_a_gen   PELGYSGYRTPYYEDGHHTVSLAQASTPDTKTVSTLEVKKKDEPLPCDKE
                                   ************************************************** 
                                 201        .         .         .         .         250 

                                 251        .         .         .         .         300 
    [Truncated_Name:1]FIND_a_gen   EDISIRYTVVGEKQGSVHVMYLVLSRGAIVTQGFKQVEVQDQSVNEGEVS
    [Truncated_Name:2]FIND_a_gen   EDISIRYTVVGEKQGSVHVMYLVLSRGAIVTQGFKQVEVQDQSVNEGEVS
    [Truncated_Name:3]FIND_a_gen   EDISIRYTVVGEKQGSVHVMYLVLSRGAIVTQGFKQVEVQDQSVNEGEVS
    [Truncated_Name:4]FIND_a_gen   EDISIRYTVVGEKQGSVHVMYLVLSRGAIVTQGFKQVEVQDQSVNEGEVS
    [Truncated_Name:5]FIND_a_gen   EDISIRYTVVGEKQGSVHVMYLVLSRGAIVTQGFKQVEVQDQSVNEGEVS
                                   ************************************************** 
                                 251        .         .         .         .         300 

                                 301        .         .         .         .         350 
    [Truncated_Name:1]FIND_a_gen   FKFTVSPDSAPDIQVLAYTILPSETVIAHSADFSTEKCFGHKVSLEFSPS
    [Truncated_Name:2]FIND_a_gen   FKFTVSPDSAPDIQVLAYTILPSETVIAHSADFSTEKCFGHKVSLEFSPS
    [Truncated_Name:3]FIND_a_gen   FKFTVSPDSAPDIQVLAYTILPSETVIAHSADFSTEKCFGHKVSLEFSPS
    [Truncated_Name:4]FIND_a_gen   FKFTVSPDSAPDIQVLAYTILPSETVIAHSADFSTEKCFGHKVSLEFSPS
    [Truncated_Name:5]FIND_a_gen   FKFTVSPDSAPDIQVLAYTILPSETVIAHSADFSTEKCFGHKVSLEFSPS
                                   ************************************************** 
                                 301        .         .         .         .         350 

                                 351        .         .         .         .         400 
    [Truncated_Name:1]FIND_a_gen   SAVPGEETTMQVTSQPDSLCGVSAVDQSVLIKEPGKTLNADKIFGLLPVS
    [Truncated_Name:2]FIND_a_gen   SAVPGEETTMQVTSQPDSLCGVSAVDQSVLIKEPGKTLNADKIFGLLPVS
    [Truncated_Name:3]FIND_a_gen   SAVPGEETTMQVTSQPDSLCGVSAVDQSVLIKEPGKTLNADKIFGLLPVS
    [Truncated_Name:4]FIND_a_gen   SAVPGEETTMQVTSQPDSLCGVSAVDQSVLIKEPGKTLNADKIFGLLPVS
    [Truncated_Name:5]FIND_a_gen   SAVPGEETTMQVTSQPDSLCGVSAVDQSVLIKEPGKTLNADKIFGLLPVS
                                   ************************************************** 
                                 351        .         .         .         .         400 

                                 401        .         .         .         .         450 
    [Truncated_Name:1]FIND_a_gen   KSTHIPYEVQDPVECMLVRPKRYVLPYPSERDDAYTVFENIGMKMATNLF
    [Truncated_Name:2]FIND_a_gen   KSTHIPYEVQDPVECMLVRPKRYVLPYPSERDDAYTVFENIGMKMATNLF
    [Truncated_Name:3]FIND_a_gen   KSTHIPYEVQDPVECMLVRPKRYVLPYPSERDDAYTVFENIGMKMATNLF
    [Truncated_Name:4]FIND_a_gen   KSTHIPYEVQDPVECMLVRPKRYVLPYPSERDDAYTVFENIGMKMATNLF
    [Truncated_Name:5]FIND_a_gen   KSTHIPYEVQDPVECMLVRPKRYVLPYPSERDDAYTVFENIGMKMATNLF
                                   ************************************************** 
                                 401        .         .         .         .         450 

                                 451        .         .         .         .         500 
    [Truncated_Name:1]FIND_a_gen   IRTPSCLKYRGREYHHGHHGPHYGISYRFNSVPVVARMDVALASPGGAGG
    [Truncated_Name:2]FIND_a_gen   IRTPSCLKYRGREYHHGHHGPHYGISYRFNSVPVVARMDVALASPGGAGG
    [Truncated_Name:3]FIND_a_gen   IRTPSCLKYRGREYHHGHHGPHYGISYRFNSVPVVARMDVALASPGGAGG
    [Truncated_Name:4]FIND_a_gen   IRTPSCLKYRGREYHHGHHGPHYGISYRFNSVPVVARMDVALASPGGAGG
    [Truncated_Name:5]FIND_a_gen   IRTPSCLKYRGREYHHGHHGPHYGISYRFNSVPVVARMDVALASPGGAGG
                                   ************************************************** 
                                 451        .         .         .         .         500 

                                 501        .         .         .         .         550 
    [Truncated_Name:1]FIND_a_gen   DYAEPPPLQTVRTFFPETWIWDLVEVGETGTKDVSLTVPDTITTWETEAF
    [Truncated_Name:2]FIND_a_gen   DYAEPPPLQTVRTFFPETWIWDLVEVGETGTKDVSLTVPDTITTWETEAF
    [Truncated_Name:3]FIND_a_gen   DYAEPPPLQTVRTFFPETWIWDLVEVGETGTKDVSLTVPDTITTWETEAF
    [Truncated_Name:4]FIND_a_gen   DYAEPPPLQTVRTFFPETWIWDLVEVGETGTKDVSLTVPDTITTWETEAF
    [Truncated_Name:5]FIND_a_gen   DYAEPPPLQTVRTFFPETWIWDLVEVGETGTKDVSLTVPDTITTWETEAF
                                   ************************************************** 
                                 501        .         .         .         .         550 

                                 551        .         .         .         .         600 
    [Truncated_Name:1]FIND_a_gen   CLSPQGFGLAPRKEITVFQPFFLELTLPYSIIRGEHFELKATIFNYLSTC
    [Truncated_Name:2]FIND_a_gen   CLSPQGFGLAPRKEITVFQPFFLELTLPYSIIRGEHFELKATIFNYLSTC
    [Truncated_Name:3]FIND_a_gen   CLSPQGFGLAPRKEITVFQPFFLELTLPYSIIRGEHFELKATIFNYLSTC
    [Truncated_Name:4]FIND_a_gen   CLSPQGFGLAPRKEITVFQPFFLELTLPYSIIRGEHFELKATIFNYLSTC
    [Truncated_Name:5]FIND_a_gen   CLSPQGFGLAPRKEITVFQPFFLELTLPYSIIRGEHFELKATIFNYLSTC
                                   ************************************************** 
                                 551        .         .         .         .         600 

                                 601        .         .         .         .         650 
    [Truncated_Name:1]FIND_a_gen   IMLTVTPTPSLDYTLTPLSGDEYTSCLCGNERKTLSWTMAPSVLGVMNVT
    [Truncated_Name:2]FIND_a_gen   IMLTVTPTPSLDYTLTPLSGDEYTSCLCGNERKTLSWTMAPSVLGVMNVT
    [Truncated_Name:3]FIND_a_gen   IMLTVTPTPSLDYTLTPLSGDEYTSCLCGNERKTLSWTMAPSVLGVMNVT
    [Truncated_Name:4]FIND_a_gen   IMLTVTPTPSLDYTLTPLSGDEYTSCLCGNERKTLSWTMAPSVLGVMNVT
    [Truncated_Name:5]FIND_a_gen   IMLTVTPTPSLDYTLTPLSGDEYTSCLCGNERKTLSWTMAPSVLGVMNVT
                                   ************************************************** 
                                 601        .         .         .         .         650 

                                 651        .         .         .         .         700 
    [Truncated_Name:1]FIND_a_gen   VSAEAVASHTSCNNEVVSMPDRGRIDVVTRSLIVKAEGTEMTKTHNWLLC
    [Truncated_Name:2]FIND_a_gen   VSAEAVASHTSCNNEVVSMPDRGRIDVVTRSLIVKAEGTEMTKTHNWLLC
    [Truncated_Name:3]FIND_a_gen   VSAEAVASHTSCNNEVVSMPDRGRIDVVTRSLIVKAEGTEMTKTHNWLLC
    [Truncated_Name:4]FIND_a_gen   VSAEAVASHTSCNNEVVSMPDRGRIDVVTRSLIVKAEGTEMTKTHNWLLC
    [Truncated_Name:5]FIND_a_gen   VSAEAVASHTSCNNEVVSMPDRGRIDVVTRSLIVKAEGTEMTKTHNWLLC
                                   ************************************************** 
                                 651        .         .         .         .         700 

                                 701        .         .         .         .         750 
    [Truncated_Name:1]FIND_a_gen   PKGEALTEEIDLQLPENVIAGSARASLSVLGDILGRALKNLDGLLQMPYG
    [Truncated_Name:2]FIND_a_gen   PKGEALTEEIDLQLPENVIAGSARASLSVLGDILGRALKNLDGLLQMPYG
    [Truncated_Name:3]FIND_a_gen   PKGEALTEEIDLQLPENVIAGSARASLSVLGDILGRALKNLDGLLQMPYG
    [Truncated_Name:4]FIND_a_gen   PKGEALTEEIDLQLPENVIAGSARASLSVLGDILGRALKNLDGLLQMPYG
    [Truncated_Name:5]FIND_a_gen   PKGEALTEEIDLQLPENVIAGSARASLSVLGDILGRALKNLDGLLQMPYG
                                   ************************************************** 
                                 701        .         .         .         .         750 

                                 751        .         .         .         .         800 
    [Truncated_Name:1]FIND_a_gen   CGEQNMALLAPNIYILQYLKNTKQLTPAILEKATNFLTSGYQRQLNYKHG
    [Truncated_Name:2]FIND_a_gen   CGEQNMALLAPNIYILQYLKNTKQLTPAILEKATNFLTSGYQRQLNYKHG
    [Truncated_Name:3]FIND_a_gen   CGEQNMALLAPNIYILQYLKNTKQLTPAILEKATNFLTSGYQRQLNYKHG
    [Truncated_Name:4]FIND_a_gen   CGEQNMALLAPNIYILQYLKNTKQLTPAILEKATNFLTSGYQRQLNYKHG
    [Truncated_Name:5]FIND_a_gen   CGEQNMALLAPNIYILQYLKNTKQLTPAILEKATNFLTSGYQRQLNYKHG
                                   ************************************************** 
                                 751        .         .         .         .         800 

                                 801        .         .         .         .         850 
    [Truncated_Name:1]FIND_a_gen   DGAYSTFGSGPGNTWLTAFVLRSFAKAQSFIYIDPKNIEESKTWLESTQR
    [Truncated_Name:2]FIND_a_gen   DGAYSTFGSGPGNTWLTAFVLRSFAKAQSFIYIDPKNIEESKTWLESTQR
    [Truncated_Name:3]FIND_a_gen   DGAYSTFGSGPGNTWLTAFVLRSFAKAQSFIYIDPKNIEESKTWLESTQR
    [Truncated_Name:4]FIND_a_gen   DGAYSTFGSGPGNTWLTAFVLRSFAKAQSFIYIDPKNIEESKTWLESTQR
    [Truncated_Name:5]FIND_a_gen   DGAYSTFGSGPGNTWLTAFVLRSFAKAQSFIYIDPKNIEESKTWLESTQR
                                   ************************************************** 
                                 801        .         .         .         .         850 

                                 851        .         .         .         .         900 
    [Truncated_Name:1]FIND_a_gen   ENGCFLASGKLFNNRMKGGVSDEVTLSAYITAAFLEMKISATEDVVKKSL
    [Truncated_Name:2]FIND_a_gen   ENGCFLASGKLFNNRMKGGVSDEVTLSAYITAAFLEMKISATEDVVKKSL
    [Truncated_Name:3]FIND_a_gen   ENGCFLASGKLFNNRMKGGVSDEVTLSAYITAAFLEMKISATEDVVKKSL
    [Truncated_Name:4]FIND_a_gen   ENGCFLASGKLFNNRMKGGVSDEVTLSAYITAAFLEMKISATEDVVKKSL
    [Truncated_Name:5]FIND_a_gen   ENGCFLASGKLFNNRMKGGVSDEVTLSAYITAAFLEMKISATEDVVKKSL
                                   ************************************************** 
                                 851        .         .         .         .         900 

                                 901        .         .         .         .941 
    [Truncated_Name:1]FIND_a_gen   SCLKESIGELSNTYTTALLAYVFTLAGDTETRDHLLQQRGR
    [Truncated_Name:2]FIND_a_gen   SCLKESIGELSNTYTTALLAYVFTLAGDTETRDHLLQQRGR
    [Truncated_Name:3]FIND_a_gen   SCLKESIGELSNTYTTALLAYVFTLAGDTETRDHLLQQRGR
    [Truncated_Name:4]FIND_a_gen   SCLKESIGELSNTYTTALLAYVFTLAGDTETRDHLLQQRGR
    [Truncated_Name:5]FIND_a_gen   SCLKESIGELSNTYTTALLAYVFTLAGDTETRDHLLQQRGR
                                   ***************************************** 
                                 901        .         .         .         .941 

    Call:
      pdbaln(files = pdb_files, fit = TRUE, exefile = "msa")

    Class:
      pdbs, fasta

    Alignment dimensions:
      5 sequence rows; 941 position columns (941 non-gap, 0 gap) 

    + attr: xyz, resno, b, chain, id, ali, resid, sse, call

### RMSD

``` r
rd <- rmsd(pdbs,fit=T)
```

    Warning in rmsd(pdbs, fit = T): No indices provided, using the 941 non NA positions

``` r
range(rd)
```

    [1] 0.000 6.306

``` r
library(pheatmap)

colnames(rd) <- paste0("m",1:5)
rownames(rd) <- paste0("m",1:5)
pheatmap(rd)
```

![](Class11_files/figure-commonmark/unnamed-chunk-29-1.png)

### RMSF

``` r
rf <- rmsf(pdbs$xyz)
plot.bio3d(rf)
```

![](Class11_files/figure-commonmark/unnamed-chunk-30-1.png)

### Residue Conservation

``` r
aln_file <- list.files(path="FIND_a_gene_833522",
                       pattern=".a3m$",
                       full.names=TRUE,
                       recursive=TRUE)
aln_file
```

    character(0)

``` r
sim <- conserv(aln)
```

``` r
plot(sim,type="h")
```

![](Class11_files/figure-commonmark/unnamed-chunk-33-1.png)

``` r
con <- consensus(aln, cutoff = 0.88)
con$seq
```

      [1] "-" "-" "-" "-" "-" "-" "-" "-" "P" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [19] "-" "-" "-" "-" "-" "-" "D" "T" "G" "A" "D" "-" "-" "-" "-" "-" "-" "-"
     [37] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [55] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [73] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [91] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
    [109] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
    [127] "-" "-" "-" "-" "-" "-"

``` r
f1.pdb <- read.pdb(pdb_files[1])
occ <- vec2resno(sim[1:941], f1.pdb$atom$resno)
write.pdb(f1.pdb, o=occ, file="f1_conserv.pdb")
```

### AF scores (pLDDT & PAE scores)

``` r
plotb3(pdbs$b[1,], typ="l", lwd=2)
points(pdbs$b[2,], typ="l", col="red")
points(pdbs$b[3,], typ="l", col="blue")
points(pdbs$b[4,], typ="l", col="darkgreen")
points(pdbs$b[5,], typ="l", col="orange")
abline(v=100, col="gray")
```

![](Class11_files/figure-commonmark/unnamed-chunk-36-1.png)
