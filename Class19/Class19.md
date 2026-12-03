# Class 19: Pertussis and the CMI-PB project
Amanda Collins (A17767170)

- [Background](#background)
- [Investigating pertussis cases by
  year](#investigating-pertussis-cases-by-year)
- [The CMI-PB Project](#the-cmi-pb-project)
- [Side note: Working with dates](#side-note-working-with-dates)
- [Joining multiple tables](#joining-multiple-tables)
- [Ab data](#ab-data)
- [Examine the IgG Ab Titer levels](#examine-the-igg-ab-titer-levels)
- [Obtaining CMI-PB RNASeq data](#obtaining-cmi-pb-rnaseq-data)

## Background

Pertussis (more commonly known as whooping cough) is a highly contagious
respiratory disease caused by the bacterium *Bordetella pertussis*.
People of all ages can be infected leading to violent coughing fits
followed by a characteristic high-pitched “whoop” like intake of breath.
Children have the highest risk for severe complications and death.
Recent estimates from the WHO indicate that ~16 million cases and
200,000 infant deaths are due to pertussis annually (Black et al. 2010).

Vaccination has signifcantly reduced the incidence if pertussis, but
outbreaks still occur, especially in areas with low vaccination rates.

## Investigating pertussis cases by year

The CDC tracks Pertussis case numbers in the U.S. since the 1920s

**Q1.** Using either the archival file (pertussis.csv) or the most
recent data on the NNDSS assign the CDC pertussis case number data to a
data frame called cdc and use ggplot to make a plot of cases numbers
over time.

``` r
library(readr)

cdc <- read_csv("pertussis.csv")
```

    Rows: 104 Columns: 3
    ── Column specification ────────────────────────────────────────────────────────
    Delimiter: ","
    chr (1): Status
    dbl (1): Year
    num (1): Cases

    ℹ Use `spec()` to retrieve the full column specification for this data.
    ℹ Specify the column types or set `show_col_types = FALSE` to quiet this message.

``` r
#head(cdc)

library (ggplot2)
ggplot(cdc) +
  aes(Year, Cases) +
  geom_line() 
```

![](Class19_files/figure-commonmark/unnamed-chunk-1-1.png)

**Q2.** Using the ggplot geom_vline() function add lines to your
previous plot for the 1948 introduction of the wP vaccine (DTP) and the
1992 switch to aP vaccine (DTaP), along with the roll-out of “booster
shots” in 2005 (Tdap). See example in the hint below. What do you
notice?

> Cases started to decline after the initial vaccine roll-out in 1948,
> but then increased again after the switch to aP in 1992. The booster
> shots in 2005 seem to have helped reduce cases again, but only
> temporarily.

``` r
library(ggplot2)

ggplot(cdc) +
  aes(Year, Cases) +
  geom_line() +
  geom_vline(xintercept = 2005, col="gray") +
  geom_vline(xintercept = 1948, col="blue") +
  geom_vline(xintercept = 1992, col="red")
```

![](Class19_files/figure-commonmark/unnamed-chunk-2-1.png)

``` r
ggplot(cdc, aes(x = Year, y = Cases)) +
  geom_point() +
  geom_line() +
  geom_vline(xintercept = 2020, col="pink") +
  geom_vline(xintercept = 1948, col="blue") +
  geom_vline(xintercept = 1992, col="magenta")
```

![](Class19_files/figure-commonmark/unnamed-chunk-3-1.png)

``` r
  labs(title = "Pertussis Cases by Year (1922-2025)",
       x = "Year",
       y = "Number of cases")
```

    <ggplot2::labels> List of 3
     $ x    : chr "Year"
     $ y    : chr "Number of cases"
     $ title: chr "Pertussis Cases by Year (1922-2025)"

**Q3.** Describe what happened after the introduction of the aP vaccine?
Do you have a possible explanation for the observed trend?

> After the introduction of the aP vaccine, cases slowly started to
> increase again, reaching levels of people with Pertussis that haven’t
> been experienced since the 1950s. My possible explanation for the
> observed trend is that the new vaccine is weaker so therefore its
> strength declines quicker over time in comparison to the wP vaccine.

## The CMI-PB Project

The goal of the [CMI-PB project](https://www.cmi-pb.org/) is to track
and make freely available long-term humeral and cellular immune response
data for a large number of individuals who received either **DTwP** or
**DTaP** vaccines in infancy followed by **Tdap booster vaccines**.

CMI-PB makes all their data available in JSON format API. We can read
this into R with the **jsonlite** packages.
`install.package("jsonlite")`

``` r
# Allows us to read, write and process JSON data
library(jsonlite)
```

``` r
subject <- read_json("https://www.cmi-pb.org/api/v5_1/subject", simplifyVector = TRUE) 
head(subject)
```

      subject_id infancy_vac biological_sex              ethnicity  race
    1          1          wP         Female Not Hispanic or Latino White
    2          2          wP         Female Not Hispanic or Latino White
    3          3          wP         Female                Unknown White
    4          4          wP           Male Not Hispanic or Latino Asian
    5          5          wP           Male Not Hispanic or Latino Asian
    6          6          wP         Female Not Hispanic or Latino White
      year_of_birth date_of_boost      dataset
    1    1986-01-01    2016-09-12 2020_dataset
    2    1968-01-01    2019-01-28 2020_dataset
    3    1983-01-01    2016-10-10 2020_dataset
    4    1988-01-01    2016-08-29 2020_dataset
    5    1991-01-01    2016-08-29 2020_dataset
    6    1988-01-01    2016-10-10 2020_dataset

**Q(General).** How many “subjects” i.e. people are in this study?

``` r
nrow(subject)
```

    [1] 172

**Q4.** How many aP and wP infancy vaccinated subjects are in the
dataset?

``` r
table(subject$infancy_vac)
```

    aP wP 
    87 85 

**Q5.** How many Male and Female subjects/patients are in the dataset?

``` r
table(subject$biological_sex)
```

    Female   Male 
       112     60 

**Q6.** What is the breakdown of race and biological sex (e.g. number of
Asian females, White males etc…)? Is this representative of the US
population?

> NOT representative of the US population.

``` r
table(subject$race, subject$biological_sex)
```

                                               
                                                Female Male
      American Indian/Alaska Native                  0    1
      Asian                                         32   12
      Black or African American                      2    3
      More Than One Race                            15    4
      Native Hawaiian or Other Pacific Islander      1    1
      Unknown or Not Reported                       14    7
      White                                         48   32

``` r
specimen <- read_json("https://www.cmi-pb.org/api/v5_1/specimen", simplifyVector = TRUE)

head(specimen)
```

      specimen_id subject_id actual_day_relative_to_boost
    1           1          1                           -3
    2           2          1                            1
    3           3          1                            3
    4           4          1                            7
    5           5          1                           11
    6           6          1                           32
      planned_day_relative_to_boost specimen_type visit
    1                             0         Blood     1
    2                             1         Blood     2
    3                             3         Blood     3
    4                             7         Blood     4
    5                            14         Blood     5
    6                            30         Blood     6

## Side note: Working with dates

``` r
library(lubridate)
```

    Attaching package: 'lubridate'

    The following objects are masked from 'package:base':

        date, intersect, setdiff, union

``` r
today()
```

    [1] "2026-12-03"

``` r
today() - ymd("2000-01-01")
```

    Time difference of 9833 days

``` r
time_length( today() - ymd("2000-01-01"),  "years")
```

    [1] 26.92129

**Q7.** Using this approach determine (i) the average age of wP
individuals, (ii) the average age of aP individuals; and (iii) are they
significantly different?

``` r
library(dplyr)
```

    Attaching package: 'dplyr'

    The following objects are masked from 'package:stats':

        filter, lag

    The following objects are masked from 'package:base':

        intersect, setdiff, setequal, union

``` r
# Age in days
subject$age <- today() - ymd(subject$year_of_birth)

# (i) wP individuals
wp <- subject |> filter(infancy_vac == "wP")
round(summary(time_length(wp$age, "years")))
```

       Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
         24      34      36      38      41      59 

``` r
# (ii) aP individuals
ap <- subject |> filter(infancy_vac == "aP")
round(summary(time_length(ap$age, "years")))
```

       Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
         24      28      29      29      30      36 

``` r
t.test(time_length(wp$age, "years"),
       time_length(ap$age, "years"))
```

        Welch Two Sample t-test

    data:  time_length(wp$age, "years") and time_length(ap$age, "years")
    t = 12.918, df = 104.03, p-value < 2.2e-16
    alternative hypothesis: true difference in means is not equal to 0
    95 percent confidence interval:
      7.407351 10.094058
    sample estimates:
    mean of x mean of y 
     37.56734  28.81663 

**Q8.** Determine the age of all individuals at time of boost?

``` r
int <- ymd(subject$date_of_boost) - ymd(subject$year_of_birth)
age_at_boost <- time_length(int, "year")
age_at_boost
```

      [1] 30.69678 51.07461 33.77413 28.65982 25.65914 28.77481 35.84942 34.14921
      [9] 20.56400 34.56263 30.65845 34.56263 19.56194 23.61944 27.61944 29.56331
     [17] 36.69815 19.65777 22.73511 35.65777 33.65914 31.65777 25.73580 24.70089
     [25] 28.70089 33.73580 19.73443 34.73511 19.73443 28.73648 27.73443 19.81109
     [33] 26.77344 33.81246 25.77413 19.81109 18.85010 19.81109 31.81109 22.81177
     [41] 31.84942 19.84942 18.85010 18.85010 19.90691 18.85010 20.90897 19.04449
     [49] 20.04381 19.90691 19.90691 19.00616 19.00616 20.04381 20.04381 20.07940
     [57] 21.08145 20.07940 20.07940 20.07940 32.26557 25.90007 23.90144 25.90007
     [65] 28.91992 42.92129 47.07461 47.07461 29.07324 21.07324 21.07324 28.15058
     [73] 24.15058 24.15058 21.14990 21.14990 31.20876 26.20671 32.20808 27.20876
     [81] 26.20671 21.20739 20.26557 22.26420 19.32375 21.32238 19.32375 19.32375
     [89] 22.41752 20.41889 21.41821 19.47707 23.47707 20.47639 21.47570 19.47707
     [97] 35.90965 28.73648 22.68309 20.83231 18.83368 18.83368 27.68241 32.68172
    [105] 27.68241 25.68378 23.68241 26.73785 32.73648 24.73648 25.79603 25.79603
    [113] 25.79603 31.79466 19.83299 21.91102 27.90965 24.06297 23.90965 27.12115
    [121] 22.12183 23.12115 26.17933 22.17933 29.17728 29.23477 26.23682 28.29295
    [129] 31.29363 26.29432 24.35044 27.35113 25.40999 32.41068 27.56194 27.41136
    [137] 24.50650 22.56263 29.56057 21.69473 26.69678 31.90691 19.90691 23.90691
    [145] 20.90623 31.00616 23.00616 35.00616 32.00548 32.00548 31.04449 28.12047
    [153] 25.11978 26.11910 26.19302 22.19302 26.19302 23.19507 29.19370 27.32923
    [161] 30.32717 24.55852 30.55715 32.55852 30.55715 22.67488 26.67488 32.67625
    [169] 20.67625 31.75086 20.86516 36.06297

``` r
subject$age_at_boost <- time_length(int, "year")
```

**Q9.** With the help of a faceted boxplot or histogram (see below), do
you think these two groups are significantly different?

``` r
ggplot(subject) +
  aes(time_length(age, "year"),
      fill=as.factor(infancy_vac)) +
  geom_histogram(show.legend=FALSE) +
  facet_wrap(vars(infancy_vac), nrow=2) +
  xlab("Age in years")
```

    `stat_bin()` using `bins = 30`. Pick better value `binwidth`.

![](Class19_files/figure-commonmark/unnamed-chunk-19-1.png)

> The two groups are clearly significantly different in age. In the
> histogram, the aP ages cluster in the mid-20s to mid-30s, while the wP
> ages are spread across older ages. There is barely any overlap between
> the two groups.

## Joining multiple tables

We need to “join” or merge/link these two tables to have the full
dataset. We can do this using the **dplyr** package and the
`inner_join()` function.

**Q10.** Complete the code to join specimen and subject tables to make a
new merged data frame containing all specimen records along with their
associated subject details:

``` r
library(dplyr)

meta <- inner_join(subject, specimen)
```

    Joining with `by = join_by(subject_id)`

``` r
head(meta)
```

      subject_id infancy_vac biological_sex              ethnicity  race
    1          1          wP         Female Not Hispanic or Latino White
    2          1          wP         Female Not Hispanic or Latino White
    3          1          wP         Female Not Hispanic or Latino White
    4          1          wP         Female Not Hispanic or Latino White
    5          1          wP         Female Not Hispanic or Latino White
    6          1          wP         Female Not Hispanic or Latino White
      year_of_birth date_of_boost      dataset        age age_at_boost specimen_id
    1    1986-01-01    2016-09-12 2020_dataset 14946 days     30.69678           1
    2    1986-01-01    2016-09-12 2020_dataset 14946 days     30.69678           2
    3    1986-01-01    2016-09-12 2020_dataset 14946 days     30.69678           3
    4    1986-01-01    2016-09-12 2020_dataset 14946 days     30.69678           4
    5    1986-01-01    2016-09-12 2020_dataset 14946 days     30.69678           5
    6    1986-01-01    2016-09-12 2020_dataset 14946 days     30.69678           6
      actual_day_relative_to_boost planned_day_relative_to_boost specimen_type
    1                           -3                             0         Blood
    2                            1                             1         Blood
    3                            3                             3         Blood
    4                            7                             7         Blood
    5                           11                            14         Blood
    6                           32                            30         Blood
      visit
    1     1
    2     2
    3     3
    4     4
    5     5
    6     6

``` r
dim(meta)
```

    [1] 1503   15

## Ab data

Read Antibody titer levels table:

``` r
titer <- read_json("https://www.cmi-pb.org/api/v5_1/plasma_ab_titer", simplifyVector = TRUE)

head(titer)
```

      specimen_id isotype is_antigen_specific antigen        MFI MFI_normalised
    1           1     IgE               FALSE   Total 1110.21154       2.493425
    2           1     IgE               FALSE   Total 2708.91616       2.493425
    3           1     IgG                TRUE      PT   68.56614       3.736992
    4           1     IgG                TRUE     PRN  332.12718       2.602350
    5           1     IgG                TRUE     FHA 1887.12263      34.050956
    6           1     IgE                TRUE     ACT    0.10000       1.000000
       unit lower_limit_of_detection
    1 UG/ML                 2.096133
    2 IU/ML                29.170000
    3 IU/ML                 0.530000
    4 IU/ML                 6.205949
    5 IU/ML                 4.679535
    6 IU/ML                 2.816431

**Q11.** Now using the same procedure join meta with titer data so we
can further analyze this data in terms of time of visit aP/wP,
male/female etc.

One more “join” to merge these data with all the metadata about the
subjects and specimens.

``` r
abdata <- inner_join(titer, meta)
```

    Joining with `by = join_by(specimen_id)`

``` r
dim(abdata)
```

    [1] 61956    22

``` r
head(abdata)
```

      specimen_id isotype is_antigen_specific antigen        MFI MFI_normalised
    1           1     IgE               FALSE   Total 1110.21154       2.493425
    2           1     IgE               FALSE   Total 2708.91616       2.493425
    3           1     IgG                TRUE      PT   68.56614       3.736992
    4           1     IgG                TRUE     PRN  332.12718       2.602350
    5           1     IgG                TRUE     FHA 1887.12263      34.050956
    6           1     IgE                TRUE     ACT    0.10000       1.000000
       unit lower_limit_of_detection subject_id infancy_vac biological_sex
    1 UG/ML                 2.096133          1          wP         Female
    2 IU/ML                29.170000          1          wP         Female
    3 IU/ML                 0.530000          1          wP         Female
    4 IU/ML                 6.205949          1          wP         Female
    5 IU/ML                 4.679535          1          wP         Female
    6 IU/ML                 2.816431          1          wP         Female
                   ethnicity  race year_of_birth date_of_boost      dataset
    1 Not Hispanic or Latino White    1986-01-01    2016-09-12 2020_dataset
    2 Not Hispanic or Latino White    1986-01-01    2016-09-12 2020_dataset
    3 Not Hispanic or Latino White    1986-01-01    2016-09-12 2020_dataset
    4 Not Hispanic or Latino White    1986-01-01    2016-09-12 2020_dataset
    5 Not Hispanic or Latino White    1986-01-01    2016-09-12 2020_dataset
    6 Not Hispanic or Latino White    1986-01-01    2016-09-12 2020_dataset
             age age_at_boost actual_day_relative_to_boost
    1 14946 days     30.69678                           -3
    2 14946 days     30.69678                           -3
    3 14946 days     30.69678                           -3
    4 14946 days     30.69678                           -3
    5 14946 days     30.69678                           -3
    6 14946 days     30.69678                           -3
      planned_day_relative_to_boost specimen_type visit
    1                             0         Blood     1
    2                             0         Blood     1
    3                             0         Blood     1
    4                             0         Blood     1
    5                             0         Blood     1
    6                             0         Blood     1

**Q12.** How many specimens (i.e. entries in abdata) do we have for each
isotype?

``` r
table(abdata$isotype)
```

      IgE   IgG  IgG1  IgG2  IgG3  IgG4 
     6698  7265 11993 12000 12000 12000 

## Examine the IgG Ab Titer levels

We can use **dplyr** and the `filter()` function to focus on IgG only:

``` r
igg <- abdata |>
  filter(isotype== "IgG")
```

``` r
ggplot(igg) +
  aes(MFI_normalised, antigen) +
  geom_boxplot()
```

![](Class19_files/figure-commonmark/unnamed-chunk-27-1.png)

**Q13.** Complete the following code to make a summary boxplot of Ab
titer levels (MFI) for all antigens

``` r
ggplot(igg) +
  aes(MFI_normalised, antigen) +
  geom_boxplot() +
  xlim(0,75) +
  facet_wrap(vars(visit), nrow=2)
```

    Warning: Removed 5 rows containing non-finite outside the scale range
    (`stat_boxplot()`).

![](Class19_files/figure-commonmark/unnamed-chunk-28-1.png)

**Q14.** What antigens show differences in the level of IgG antibody
titers recognizing them over time? Why these and not others?

> The antigens whose IgG levels clearly change over time are FIM2/3, PT
> and FHA, and somewhat PRN. Their boxes are close to zero at visits
> 1–3. They move right (higher MFI) and spread out around visits 4–7,
> then drop again. FIM2/3 shows the biggest change.

We can attempt to examine differences between wP and aP here by setting
color and/or facet values of the plot to include infancy_vac status.

``` r
ggplot(igg) +
  aes(MFI_normalised, antigen, col=infancy_vac ) +
  geom_boxplot(show.legend = FALSE) + 
  facet_wrap(vars(visit), nrow=2) +
  xlim(0,75) +
  theme_bw()
```

    Warning: Removed 5 rows containing non-finite outside the scale range
    (`stat_boxplot()`).

![](Class19_files/figure-commonmark/unnamed-chunk-29-1.png)

Another version of this plot adding infancy_vac to the faceting:

``` r
igg |>
  filter(visit < 8) |>
  ggplot() +
  aes(MFI_normalised, antigen, col=infancy_vac ) +
  geom_boxplot(show.legend = FALSE) + 
  xlim(0,75) +
  facet_wrap(vars(visit), nrow=2)
```

    Warning: Removed 5 rows containing non-finite outside the scale range
    (`stat_boxplot()`).

![](Class19_files/figure-commonmark/unnamed-chunk-30-1.png)

There is not a clear difference in Ab response between wP and aP primed
individuals. It is the same key antigen levels that are changing over
time…

``` r
igg |>
ggplot() +
  aes(MFI_normalised, antigen, col=infancy_vac ) +
  geom_boxplot(show.legend = FALSE) + 
  xlim(0,75) +
  facet_wrap(vars(infancy_vac, visit), nrow=2)
```

    Warning: Removed 5 rows containing non-finite outside the scale range
    (`stat_boxplot()`).

![](Class19_files/figure-commonmark/unnamed-chunk-31-1.png)

**Q15.** Filter to pull out only two specific antigens for analysis and
create a boxplot for each. You can chose any you like. Below I picked a
“control” antigen (**“OVA”**, that is not in our vaccines) and a clear
antigen of interest (**“FIM2/3”**, one of the key virulence factors
produced by the bacterium B. pertussis).

``` r
igg |>
  filter(antigen %in% c("FIM2/3", "OVA")) |>
  filter(visit %in% c(1:8)) |>
  ggplot() +
    aes(x = MFI_normalised, 
        y = antigen,
        col = infancy_vac) +
  geom_boxplot(show.legend = FALSE) +
  facet_wrap(vars(visit), nrow = 2) +
  theme_bw()
```

![](Class19_files/figure-commonmark/unnamed-chunk-32-1.png)

**Q16.** What do you notice about these two antigens time courses? What
other antigens follow this trend of FIM2/3 and why?

> The two antigens act very differently over the 8 visits. OVA stays low
> and flat at every visit, which indicated it is likely a control.
> FIM2/3 starts low at visits 1–3, then rises sharply after the booster
> and peaks at around visits 5–6. It declines again by visits 7–8. PT,
> FHA and PRN follow the same trend as FIM2/3, though usually with a
> smaller increase.

**Q17.** Do you see any clear difference in aP vs. wP responses?

> No, there appears to be no clear difference between aP and wP
> responses in this plot. For FIM2/3, both groups rise after the booster
> and fall again over the same visits, and their boxes overlap heavily
> at every visit.

Lets finish this section by looking at the 2021 dataset IgG PT antigen
levels time-course:

``` r
abdata |> 
  filter(dataset == "2021_dataset") |> 
  filter(isotype == "IgG") |>
  filter(antigen == "PT") |>
  ggplot() +
    aes(x=planned_day_relative_to_boost,
        y=MFI_normalised,
        col=infancy_vac,
        group=subject_id) +
    geom_point() +
    geom_line() +
    geom_vline(xintercept=0, linetype="dashed") +
    geom_vline(xintercept=14, linetype="dashed") +
  labs(title="CMI-PB 2021 dataset IgG PT",
       subtitle = "Dashed lines indicate day 0 (pre-boost) and 14 (apparent peak levels)")
```

![](Class19_files/figure-commonmark/unnamed-chunk-33-1.png)

**Q(Bonus).** Can you make a plot with a smooth trendline for wP and aP
that clearly shows a difference in the levels and duration of Ab
responses.

``` r
abdata |> 
  filter(dataset == "2021_dataset") |> 
  filter(isotype == "IgG") |>
  filter(antigen == "PT") |>
  ggplot() +
    aes(x = planned_day_relative_to_boost,
        y = MFI_normalised,
        col = infancy_vac,
        group = subject_id) +
    geom_point(alpha = 0.3) +
    geom_line(alpha = 0.2) +
    geom_smooth(aes(group = infancy_vac), se = TRUE) +
    geom_vline(xintercept = 0, linetype = "dashed") +
    geom_vline(xintercept = 14, linetype = "dashed") +
    labs(title = "CMI-PB 2021 dataset IgG PT",
         subtitle = "Dashed lines indicate day 0 (pre-boost) and 14 (apparent peak levels)",
         x = "Days relative to boost",
         y = "PT IgG (MFI normalised)",
         col = "Infancy vaccine") +
    theme_bw()
```

    `geom_smooth()` using method = 'loess' and formula = 'y ~ x'

![](Class19_files/figure-commonmark/unnamed-chunk-34-1.png)

## Obtaining CMI-PB RNASeq data

For RNA-Seq data the API query mechanism quickly hits the web browser
interface limit for file size. We will present alternative download
mechanisms for larger CMI-PB datasets in the next section. However, we
can still do “targeted” RNA-Seq querys via the web accessible API.

We can obtain RNA-Seq results for a specific ENSEMBLE gene identifier or
multiple identifiers combined with the & character:

For example use the following URL
https://www.cmi-pb.org/api/v2/rnaseq?versioned_ensembl_gene_id=eq.ENSG00000211896.7

Let’s read available RNA-Seq data for the IGHG1 gene into R and
investigate the time course of it’s gene expression values.

``` r
url <- "https://www.cmi-pb.org/api/v2/rnaseq?versioned_ensembl_gene_id=eq.ENSG00000211896.7"

rna <- read_json(url, simplifyVector = TRUE) 
```

We need to join this with our metadata. just like we did for our Ab data
before.

``` r
ssrna <- inner_join(rna, meta)
```

    Joining with `by = join_by(specimen_id)`

**Q18.** Make a plot of the time course of gene expression for IGHG1
gene (i.e. a plot of visit vs. tpm).

``` r
ggplot(ssrna) +
  aes(visit, tpm, group = subject_id) +
  geom_point() +
  geom_line(alpha = 0.2) +
  geom_vline(xintercept = 4, col="blue", lty=2)
```

![](Class19_files/figure-commonmark/unnamed-chunk-37-1.png)

**Q19.** Change your last plot to use x axis of
planned_day_relative_to_boost and filter to include only days less than
100. What do you notice about the expression of this gene (i.e. when is
it at it’s maximum level)?

``` r
ssrna |> distinct(visit, planned_day_relative_to_boost)
```

       visit planned_day_relative_to_boost
    1      3                             3
    2      7                           120
    3      2                             1
    4      4                             7
    5      1                             0
    6      5                            14
    7      6                            30
    8      7                            14
    9      2                           -14
    10     4                             1
    11     1                           -30
    12     6                             7
    13     3                             0
    14     9                            60
    15     8                            28
    16     5                             3
    17    10                           120
    18    11                           365
    19     5                             7
    20     7                            28
    21     6                            14
    22     9                           120
    23    10                           365

``` r
ssrna |>
  filter(planned_day_relative_to_boost < 100) |>
  ggplot() +
    aes(planned_day_relative_to_boost, tpm, group = subject_id) +
    geom_point() +
    geom_line(alpha = 0.2) +
    geom_vline(xintercept = 0, col = "blue", lty = 2) +
    labs(x = "Days relative to boost", y = "IGHG1 expression (TPM)")
```

![](Class19_files/figure-commonmark/unnamed-chunk-39-1.png)

> IGHG1 expression is low before the boost. It spikes to its maximum
> within a few days after the booster (day 7) and then falls back toward
> baseline within about a week.

**Q20.** Does this pattern in time match the trend of antibody titer
data? If not, why not? What peaks first gene expression or antibody
levels?

> No, the timing doesn’t match exactly. Gene expression peaks first.
> IGHG1 expression spikes within a few days of the booster and drops
> back to baseline by about a week. Antibody titers, such as PT and
> FIM2/3 IgG, rise more slowly, and stay high for longer.

**Q(Bonus).** Can you make the same plot for the CCL3 gene? Any
difference between aP and wP?

``` r
# Get CCL3 RNA-seq data (same API call as IGHG1, different gene ID)
url <- "https://www.cmi-pb.org/api/v2/rnaseq?versioned_ensembl_gene_id=eq.ENSG00000211896.7"
rna_ccl3 <- read_json(url, simplifyVector = TRUE)
```

``` r
# Join with the metadata, same as you did for IGHG1
ccl3 <- inner_join(rna_ccl3, meta)
```

    Joining with `by = join_by(specimen_id)`

``` r
ggplot(ccl3) +
  aes(visit, tpm, group = subject_id, col = infancy_vac) +
  geom_point() +
  geom_line(alpha = 0.2) +
  geom_vline(xintercept = 4, col = "blue", lty = 2) +
  labs(title = "CCL3 expression over time",
       y = "CCL3 expression (TPM)") 
```

![](Class19_files/figure-commonmark/unnamed-chunk-42-1.png)

``` r
# Same plot as Q19, colored by aP vs wP
ccl3 |>
  filter(planned_day_relative_to_boost < 100) |>
  ggplot() +
    aes(planned_day_relative_to_boost, tpm,
        group = subject_id, col = infancy_vac) +
    geom_point() +
    geom_line(alpha = 0.2) +
    geom_vline(xintercept = 0, lty = 2) +
    labs(title = "CCL3 expression over time",
         x = "Days relative to boost", y = "CCL3 expression (TPM)") +
    theme_bw()
```

![](Class19_files/figure-commonmark/unnamed-chunk-43-1.png)
