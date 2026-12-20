R Notebook
================

# ls = list show

# ls \| wc (work cont) -l (pour ligne) \# permet de compter les lignes.

# telécharger les metadonée, aller sur sra run selctor, télécharger a table en cliquant sur metadata. Donne fichier excel.

# importer l’excel, read.cvs header = TRUE spe = “,”

# 3ème commande data2 changer ce qu’il y a entre “” pour qu eça corresponde à nos donner.

# retéléchrargement écrase fichier et prend des nouveau

``` r
meta_data_table <- read.csv("SraRunTable.csv", sep = ",", header = TRUE)
```

``` r
library(dada2); packageVersion("dada2")
```

    ## Loading required package: Rcpp

    ## Warning: multiple methods tables found for 'transform'

    ## Warning: replacing previous import 'BiocGenerics::transform' by
    ## 'S4Vectors::transform' when loading 'Biostrings'

    ## Warning: replacing previous import 'BiocGenerics::transform' by
    ## 'S4Vectors::transform' when loading 'IRanges'

    ## Warning: multiple methods tables found for 'transform'

    ## Warning: replacing previous import 'BiocGenerics::transform' by
    ## 'S4Vectors::transform' when loading 'XVector'

    ## Warning: replacing previous import 'BiocGenerics::transform' by
    ## 'S4Vectors::transform' when loading 'Seqinfo'

    ## Warning: multiple methods tables found for 'detail'

    ## Warning: replacing previous import 'BiocGenerics::transform' by
    ## 'S4Vectors::transform' when loading 'ShortRead'

    ## Warning: replacing previous import 'BiocGenerics::transform' by
    ## 'S4Vectors::transform' when loading 'GenomicRanges'

    ## Warning: replacing previous import 'BiocGenerics::transform' by
    ## 'S4Vectors::transform' when loading 'GenomicAlignments'

    ## Warning: replacing previous import 'BiocGenerics::transform' by
    ## 'S4Vectors::transform' when loading 'SummarizedExperiment'

    ## Warning: replacing previous import 'BiocGenerics::transform' by
    ## 'S4Vectors::transform' when loading 'S4Arrays'

    ## Warning: replacing previous import 'BiocGenerics::transform' by
    ## 'S4Vectors::transform' when loading 'DelayedArray'

    ## Warning: replacing previous import 'BiocGenerics::transform' by
    ## 'S4Vectors::transform' when loading 'SparseArray'

    ## Warning: multiple methods tables found for 'scale'

    ## Warning: replacing previous import 'BiocGenerics::scale' by
    ## 'DelayedArray::scale' when loading 'SummarizedExperiment'

    ## Warning: replacing previous import 'BiocGenerics::detail' by
    ## 'Biostrings::detail' when loading 'GenomicAlignments'

    ## Warning: replacing previous import 'BiocGenerics::transform' by
    ## 'S4Vectors::transform' when loading 'cigarillo'

    ## Warning: replacing previous import 'BiocGenerics::detail' by
    ## 'Biostrings::detail' when loading 'cigarillo'

    ## Warning: replacing previous import 'BiocGenerics::detail' by
    ## 'Biostrings::detail' when loading 'ShortRead'

    ## Warning: replacing previous import 'utils::data' by 'BiocGenerics::data' when
    ## loading 'pwalign'

    ## Warning: replacing previous import 'BiocGenerics::transform' by
    ## 'S4Vectors::transform' when loading 'pwalign'

    ## Warning: replacing previous import 'BiocGenerics::detail' by
    ## 'Biostrings::detail' when loading 'pwalign'

    ## [1] '1.40.0'

``` r
path <- "/home/rstudio/Instalation-donn-e-/data" # CHANGE ME to the directory containing the fastq files after unzipping.
list.files(path)
```

    ##  [1] "ena-file-download-selected-files-20261007-0855.sh"
    ##  [2] "ERR7132482_1.fastq.gz"                            
    ##  [3] "ERR7132482_2.fastq.gz"                            
    ##  [4] "ERR7132483_1.fastq.gz"                            
    ##  [5] "ERR7132483_2.fastq.gz"                            
    ##  [6] "ERR7132484_1.fastq.gz"                            
    ##  [7] "ERR7132484_2.fastq.gz"                            
    ##  [8] "ERR7132485_1.fastq.gz"                            
    ##  [9] "ERR7132485_2.fastq.gz"                            
    ## [10] "ERR7132486_1.fastq.gz"                            
    ## [11] "ERR7132486_2.fastq.gz"                            
    ## [12] "ERR7132487_1.fastq.gz"                            
    ## [13] "ERR7132487_2.fastq.gz"                            
    ## [14] "ERR7132488_1.fastq.gz"                            
    ## [15] "ERR7132488_2.fastq.gz"                            
    ## [16] "ERR7132489_1.fastq.gz"                            
    ## [17] "ERR7132489_2.fastq.gz"                            
    ## [18] "ERR7132490_1.fastq.gz"                            
    ## [19] "ERR7132490_2.fastq.gz"                            
    ## [20] "ERR7132491_1.fastq.gz"                            
    ## [21] "ERR7132491_2.fastq.gz"                            
    ## [22] "ERR7132492_1.fastq.gz"                            
    ## [23] "ERR7132492_2.fastq.gz"                            
    ## [24] "ERR7132493_1.fastq.gz"                            
    ## [25] "ERR7132493_2.fastq.gz"                            
    ## [26] "ERR7132494_1.fastq.gz"                            
    ## [27] "ERR7132494_2.fastq.gz"                            
    ## [28] "ERR7132495_1.fastq.gz"                            
    ## [29] "ERR7132495_2.fastq.gz"                            
    ## [30] "ERR7132496_1.fastq.gz"                            
    ## [31] "ERR7132496_2.fastq.gz"                            
    ## [32] "ERR7132497_1.fastq.gz"                            
    ## [33] "ERR7132497_2.fastq.gz"                            
    ## [34] "ERR7132498_1.fastq.gz"                            
    ## [35] "ERR7132498_2.fastq.gz"                            
    ## [36] "ERR7132499_1.fastq.gz"                            
    ## [37] "ERR7132499_2.fastq.gz"                            
    ## [38] "ERR7132500_1.fastq.gz"                            
    ## [39] "ERR7132500_2.fastq.gz"                            
    ## [40] "ERR7132501_1.fastq.gz"                            
    ## [41] "ERR7132501_2.fastq.gz"                            
    ## [42] "ERR7132502_1.fastq.gz"                            
    ## [43] "ERR7132502_2.fastq.gz"                            
    ## [44] "ERR7132503_1.fastq.gz"                            
    ## [45] "ERR7132503_2.fastq.gz"                            
    ## [46] "ERR7132504_1.fastq.gz"                            
    ## [47] "ERR7132504_2.fastq.gz"                            
    ## [48] "ERR7132505_1.fastq.gz"                            
    ## [49] "ERR7132505_2.fastq.gz"                            
    ## [50] "ERR7132506_1.fastq.gz"                            
    ## [51] "ERR7132506_2.fastq.gz"                            
    ## [52] "ERR7132507_1.fastq.gz"                            
    ## [53] "ERR7132507_2.fastq.gz"                            
    ## [54] "ERR7132508_1.fastq.gz"                            
    ## [55] "ERR7132508_2.fastq.gz"                            
    ## [56] "ERR7132509_1.fastq.gz"                            
    ## [57] "ERR7132509_2.fastq.gz"                            
    ## [58] "ERR7132510_1.fastq.gz"                            
    ## [59] "ERR7132510_2.fastq.gz"                            
    ## [60] "ERR7132511_1.fastq.gz"                            
    ## [61] "ERR7132511_2.fastq.gz"                            
    ## [62] "ERR7132512_1.fastq.gz"                            
    ## [63] "ERR7132512_2.fastq.gz"                            
    ## [64] "ERR7132551_1.fastq.gz"                            
    ## [65] "ERR7132551_2.fastq.gz"                            
    ## [66] "ERR7132552_1.fastq.gz"                            
    ## [67] "ERR7132552_2.fastq.gz"                            
    ## [68] "ERR7132553_1.fastq.gz"                            
    ## [69] "ERR7132553_2.fastq.gz"                            
    ## [70] "ERR7132554_1.fastq.gz"                            
    ## [71] "ERR7132554_2.fastq.gz"                            
    ## [72] "ERR7132555_1.fastq.gz"                            
    ## [73] "ERR7132555_2.fastq.gz"                            
    ## [74] "ERR7132556_1.fastq.gz"                            
    ## [75] "ERR7132556_2.fastq.gz"                            
    ## [76] "filtered"

``` r
data_metadonner <- read.csv("SraRunTable.csv", sep = ',' , header = TRUE)
```

``` r
path <- "/home/rstudio/Instalation-donn-e-/data" # CHANGE ME to the directory containing the fastq files after unzipping.
list.files(path)
```

    ##  [1] "ena-file-download-selected-files-20261007-0855.sh"
    ##  [2] "ERR7132482_1.fastq.gz"                            
    ##  [3] "ERR7132482_2.fastq.gz"                            
    ##  [4] "ERR7132483_1.fastq.gz"                            
    ##  [5] "ERR7132483_2.fastq.gz"                            
    ##  [6] "ERR7132484_1.fastq.gz"                            
    ##  [7] "ERR7132484_2.fastq.gz"                            
    ##  [8] "ERR7132485_1.fastq.gz"                            
    ##  [9] "ERR7132485_2.fastq.gz"                            
    ## [10] "ERR7132486_1.fastq.gz"                            
    ## [11] "ERR7132486_2.fastq.gz"                            
    ## [12] "ERR7132487_1.fastq.gz"                            
    ## [13] "ERR7132487_2.fastq.gz"                            
    ## [14] "ERR7132488_1.fastq.gz"                            
    ## [15] "ERR7132488_2.fastq.gz"                            
    ## [16] "ERR7132489_1.fastq.gz"                            
    ## [17] "ERR7132489_2.fastq.gz"                            
    ## [18] "ERR7132490_1.fastq.gz"                            
    ## [19] "ERR7132490_2.fastq.gz"                            
    ## [20] "ERR7132491_1.fastq.gz"                            
    ## [21] "ERR7132491_2.fastq.gz"                            
    ## [22] "ERR7132492_1.fastq.gz"                            
    ## [23] "ERR7132492_2.fastq.gz"                            
    ## [24] "ERR7132493_1.fastq.gz"                            
    ## [25] "ERR7132493_2.fastq.gz"                            
    ## [26] "ERR7132494_1.fastq.gz"                            
    ## [27] "ERR7132494_2.fastq.gz"                            
    ## [28] "ERR7132495_1.fastq.gz"                            
    ## [29] "ERR7132495_2.fastq.gz"                            
    ## [30] "ERR7132496_1.fastq.gz"                            
    ## [31] "ERR7132496_2.fastq.gz"                            
    ## [32] "ERR7132497_1.fastq.gz"                            
    ## [33] "ERR7132497_2.fastq.gz"                            
    ## [34] "ERR7132498_1.fastq.gz"                            
    ## [35] "ERR7132498_2.fastq.gz"                            
    ## [36] "ERR7132499_1.fastq.gz"                            
    ## [37] "ERR7132499_2.fastq.gz"                            
    ## [38] "ERR7132500_1.fastq.gz"                            
    ## [39] "ERR7132500_2.fastq.gz"                            
    ## [40] "ERR7132501_1.fastq.gz"                            
    ## [41] "ERR7132501_2.fastq.gz"                            
    ## [42] "ERR7132502_1.fastq.gz"                            
    ## [43] "ERR7132502_2.fastq.gz"                            
    ## [44] "ERR7132503_1.fastq.gz"                            
    ## [45] "ERR7132503_2.fastq.gz"                            
    ## [46] "ERR7132504_1.fastq.gz"                            
    ## [47] "ERR7132504_2.fastq.gz"                            
    ## [48] "ERR7132505_1.fastq.gz"                            
    ## [49] "ERR7132505_2.fastq.gz"                            
    ## [50] "ERR7132506_1.fastq.gz"                            
    ## [51] "ERR7132506_2.fastq.gz"                            
    ## [52] "ERR7132507_1.fastq.gz"                            
    ## [53] "ERR7132507_2.fastq.gz"                            
    ## [54] "ERR7132508_1.fastq.gz"                            
    ## [55] "ERR7132508_2.fastq.gz"                            
    ## [56] "ERR7132509_1.fastq.gz"                            
    ## [57] "ERR7132509_2.fastq.gz"                            
    ## [58] "ERR7132510_1.fastq.gz"                            
    ## [59] "ERR7132510_2.fastq.gz"                            
    ## [60] "ERR7132511_1.fastq.gz"                            
    ## [61] "ERR7132511_2.fastq.gz"                            
    ## [62] "ERR7132512_1.fastq.gz"                            
    ## [63] "ERR7132512_2.fastq.gz"                            
    ## [64] "ERR7132551_1.fastq.gz"                            
    ## [65] "ERR7132551_2.fastq.gz"                            
    ## [66] "ERR7132552_1.fastq.gz"                            
    ## [67] "ERR7132552_2.fastq.gz"                            
    ## [68] "ERR7132553_1.fastq.gz"                            
    ## [69] "ERR7132553_2.fastq.gz"                            
    ## [70] "ERR7132554_1.fastq.gz"                            
    ## [71] "ERR7132554_2.fastq.gz"                            
    ## [72] "ERR7132555_1.fastq.gz"                            
    ## [73] "ERR7132555_2.fastq.gz"                            
    ## [74] "ERR7132556_1.fastq.gz"                            
    ## [75] "ERR7132556_2.fastq.gz"                            
    ## [76] "filtered"

``` r
# Forward and reverse fastq filenames have format: SAMPLENAME_R1_001.fastq and SAMPLENAME_R2_001.fastq
fnFs <- sort(list.files(path, pattern="_1.fastq", full.names = TRUE))
fnRs <- sort(list.files(path, pattern="_2.fastq", full.names = TRUE))
# Extract sample names, assuming filenames have format: SAMPLENAME_XXX.fastq
sample.names <- sapply(strsplit(basename(fnFs), "_"), `[`, 1)
```

``` r
plotQualityProfile(fnFs[1:2])
```

![](analyse-article-test_files/figure-gfm/unnamed-chunk-7-1.png)<!-- -->

``` r
plotQualityProfile(fnRs[1:2])
```

![](analyse-article-test_files/figure-gfm/unnamed-chunk-8-1.png)<!-- -->

``` r
# Place filtered files in filtered/ subdirectory
filtFs <- file.path(path, "filtered", paste0(sample.names, "_F_filt.fastq.gz"))
filtRs <- file.path(path, "filtered", paste0(sample.names, "_R_filt.fastq.gz"))
names(filtFs) <- sample.names
names(filtRs) <- sample.names
```

``` r
out <- filterAndTrim(fnFs, filtFs, fnRs, filtRs, truncLen=c(250,200),
              maxN=0, maxEE=c(2,2), truncQ=2, rm.phix=TRUE,
              compress=TRUE, multithread= FALSE) # On Windows set multithread=FALSE (only needed for filterAndTrim)
head(out)
```

    ##                       reads.in reads.out
    ## ERR7132482_1.fastq.gz    56404     40623
    ## ERR7132483_1.fastq.gz    49918     10574
    ## ERR7132484_1.fastq.gz    98794     48036
    ## ERR7132485_1.fastq.gz    82577     29642
    ## ERR7132486_1.fastq.gz   100421     50434
    ## ERR7132487_1.fastq.gz   104462     46722

``` r
errF <- learnErrors(filtFs, multithread=TRUE)
```

    ## 102293500 total bases in 409174 reads from 16 samples will be used for learning the error rates.

``` r
errR <- learnErrors(filtRs, multithread=TRUE)
```

    ## 100279400 total bases in 501397 reads from 19 samples will be used for learning the error rates.

``` r
plotErrors(errF, nominalQ=TRUE)
```

    ## Warning: Removed 164 rows containing missing values or values outside the scale range
    ## (`geom_line()`).
    ## Removed 164 rows containing missing values or values outside the scale range
    ## (`geom_line()`).

![](analyse-article-test_files/figure-gfm/unnamed-chunk-13-1.png)<!-- -->

``` r
dadaFs <- dada(filtFs, err=errF, multithread=TRUE)
```

    ## Sample 1 - 40623 reads in 8445 unique sequences.
    ## Sample 2 - 10574 reads in 3032 unique sequences.
    ## Sample 3 - 48036 reads in 10919 unique sequences.
    ## Sample 4 - 29642 reads in 7515 unique sequences.
    ## Sample 5 - 50434 reads in 11308 unique sequences.
    ## Sample 6 - 46722 reads in 11449 unique sequences.
    ## Sample 7 - 8275 reads in 3796 unique sequences.
    ## Sample 8 - 5626 reads in 1952 unique sequences.
    ## Sample 9 - 41028 reads in 10656 unique sequences.
    ## Sample 10 - 48902 reads in 14309 unique sequences.
    ## Sample 11 - 11400 reads in 5742 unique sequences.
    ## Sample 12 - 15528 reads in 5051 unique sequences.
    ## Sample 13 - 14804 reads in 7106 unique sequences.
    ## Sample 14 - 7258 reads in 3759 unique sequences.
    ## Sample 15 - 7127 reads in 3803 unique sequences.
    ## Sample 16 - 23195 reads in 5397 unique sequences.
    ## Sample 17 - 26114 reads in 6088 unique sequences.
    ## Sample 18 - 40256 reads in 7201 unique sequences.
    ## Sample 19 - 25853 reads in 5349 unique sequences.
    ## Sample 20 - 23794 reads in 5123 unique sequences.
    ## Sample 21 - 35216 reads in 6897 unique sequences.
    ## Sample 22 - 35024 reads in 7054 unique sequences.
    ## Sample 23 - 21506 reads in 4345 unique sequences.
    ## Sample 24 - 16127 reads in 2952 unique sequences.
    ## Sample 25 - 26718 reads in 6641 unique sequences.
    ## Sample 26 - 27802 reads in 5469 unique sequences.
    ## Sample 27 - 26120 reads in 3302 unique sequences.
    ## Sample 28 - 18324 reads in 4139 unique sequences.
    ## Sample 29 - 22066 reads in 4644 unique sequences.
    ## Sample 30 - 29609 reads in 5376 unique sequences.
    ## Sample 31 - 32025 reads in 4129 unique sequences.
    ## Sample 32 - 13199 reads in 6218 unique sequences.
    ## Sample 33 - 16558 reads in 7094 unique sequences.
    ## Sample 34 - 11471 reads in 4915 unique sequences.
    ## Sample 35 - 11510 reads in 5222 unique sequences.
    ## Sample 36 - 10260 reads in 5099 unique sequences.
    ## Sample 37 - 10219 reads in 4539 unique sequences.

``` r
dadaRs <- dada(filtRs, err=errR, multithread=TRUE)
```

    ## Sample 1 - 40623 reads in 10129 unique sequences.
    ## Sample 2 - 10574 reads in 4183 unique sequences.
    ## Sample 3 - 48036 reads in 13162 unique sequences.
    ## Sample 4 - 29642 reads in 8435 unique sequences.
    ## Sample 5 - 50434 reads in 12227 unique sequences.
    ## Sample 6 - 46722 reads in 12801 unique sequences.
    ## Sample 7 - 8275 reads in 4043 unique sequences.
    ## Sample 8 - 5626 reads in 2278 unique sequences.
    ## Sample 9 - 41028 reads in 11854 unique sequences.
    ## Sample 10 - 48902 reads in 15253 unique sequences.
    ## Sample 11 - 11400 reads in 5837 unique sequences.
    ## Sample 12 - 15528 reads in 5823 unique sequences.
    ## Sample 13 - 14804 reads in 7658 unique sequences.
    ## Sample 14 - 7258 reads in 4119 unique sequences.
    ## Sample 15 - 7127 reads in 3977 unique sequences.
    ## Sample 16 - 23195 reads in 9087 unique sequences.
    ## Sample 17 - 26114 reads in 9279 unique sequences.
    ## Sample 18 - 40256 reads in 11478 unique sequences.
    ## Sample 19 - 25853 reads in 9081 unique sequences.
    ## Sample 20 - 23794 reads in 7816 unique sequences.
    ## Sample 21 - 35216 reads in 9097 unique sequences.
    ## Sample 22 - 35024 reads in 11206 unique sequences.
    ## Sample 23 - 21506 reads in 6947 unique sequences.
    ## Sample 24 - 16127 reads in 5049 unique sequences.
    ## Sample 25 - 26718 reads in 9510 unique sequences.
    ## Sample 26 - 27802 reads in 7591 unique sequences.
    ## Sample 27 - 26120 reads in 5441 unique sequences.
    ## Sample 28 - 18324 reads in 7386 unique sequences.
    ## Sample 29 - 22066 reads in 6062 unique sequences.
    ## Sample 30 - 29609 reads in 9190 unique sequences.
    ## Sample 31 - 32025 reads in 7150 unique sequences.
    ## Sample 32 - 13199 reads in 6859 unique sequences.
    ## Sample 33 - 16558 reads in 8020 unique sequences.
    ## Sample 34 - 11471 reads in 5487 unique sequences.
    ## Sample 35 - 11510 reads in 6274 unique sequences.
    ## Sample 36 - 10260 reads in 5520 unique sequences.
    ## Sample 37 - 10219 reads in 5212 unique sequences.

``` r
dadaFs[[1]]
```

    ## dada-class: object describing DADA2 denoising results
    ## 609 sequence variants were inferred from 8445 input unique sequences.
    ## Key parameters: OMEGA_A = 1e-40, OMEGA_C = 1e-40, BAND_SIZE = 16

``` r
mergers <- mergePairs(dadaFs, filtFs, dadaRs, filtRs, verbose=TRUE)
```

    ## 37335 paired-reads (in 567 unique pairings) successfully merged out of 39028 (in 1147 pairings) input.

    ## 9981 paired-reads (in 296 unique pairings) successfully merged out of 10294 (in 356 pairings) input.

    ## 45383 paired-reads (in 896 unique pairings) successfully merged out of 46851 (in 1298 pairings) input.

    ## 27745 paired-reads (in 623 unique pairings) successfully merged out of 28815 (in 833 pairings) input.

    ## 46821 paired-reads (in 818 unique pairings) successfully merged out of 48752 (in 1421 pairings) input.

    ## 42664 paired-reads (in 799 unique pairings) successfully merged out of 44845 (in 1665 pairings) input.

    ## 7058 paired-reads (in 144 unique pairings) successfully merged out of 7530 (in 264 pairings) input.

    ## 5124 paired-reads (in 61 unique pairings) successfully merged out of 5279 (in 89 pairings) input.

    ## 37904 paired-reads (in 938 unique pairings) successfully merged out of 39524 (in 1366 pairings) input.

    ## 43661 paired-reads (in 949 unique pairings) successfully merged out of 46091 (in 2240 pairings) input.

    ## 9160 paired-reads (in 242 unique pairings) successfully merged out of 10106 (in 578 pairings) input.

    ## 13421 paired-reads (in 150 unique pairings) successfully merged out of 14392 (in 411 pairings) input.

    ## 11713 paired-reads (in 278 unique pairings) successfully merged out of 13284 (in 708 pairings) input.

    ## 5790 paired-reads (in 143 unique pairings) successfully merged out of 6402 (in 332 pairings) input.

    ## 5552 paired-reads (in 150 unique pairings) successfully merged out of 6199 (in 334 pairings) input.

    ## 20699 paired-reads (in 481 unique pairings) successfully merged out of 21850 (in 728 pairings) input.

    ## 23119 paired-reads (in 561 unique pairings) successfully merged out of 24627 (in 864 pairings) input.

    ## 37399 paired-reads (in 598 unique pairings) successfully merged out of 38934 (in 913 pairings) input.

    ## 23483 paired-reads (in 416 unique pairings) successfully merged out of 24614 (in 616 pairings) input.

    ## 21779 paired-reads (in 382 unique pairings) successfully merged out of 22722 (in 596 pairings) input.

    ## 33021 paired-reads (in 432 unique pairings) successfully merged out of 34044 (in 671 pairings) input.

    ## 31887 paired-reads (in 619 unique pairings) successfully merged out of 33460 (in 915 pairings) input.

    ## 19742 paired-reads (in 343 unique pairings) successfully merged out of 20474 (in 543 pairings) input.

    ## 14930 paired-reads (in 304 unique pairings) successfully merged out of 15415 (in 404 pairings) input.

    ## 23677 paired-reads (in 585 unique pairings) successfully merged out of 25219 (in 887 pairings) input.

    ## 25812 paired-reads (in 426 unique pairings) successfully merged out of 26820 (in 635 pairings) input.

    ## 24869 paired-reads (in 212 unique pairings) successfully merged out of 25333 (in 344 pairings) input.

    ## 16224 paired-reads (in 351 unique pairings) successfully merged out of 17173 (in 540 pairings) input.

    ## 20316 paired-reads (in 326 unique pairings) successfully merged out of 21165 (in 496 pairings) input.

    ## 27330 paired-reads (in 468 unique pairings) successfully merged out of 28457 (in 700 pairings) input.

    ## 30163 paired-reads (in 289 unique pairings) successfully merged out of 31046 (in 464 pairings) input.

    ## 10623 paired-reads (in 244 unique pairings) successfully merged out of 11706 (in 687 pairings) input.

    ## 13812 paired-reads (in 236 unique pairings) successfully merged out of 15217 (in 772 pairings) input.

    ## 9403 paired-reads (in 158 unique pairings) successfully merged out of 10286 (in 474 pairings) input.

    ## 9129 paired-reads (in 190 unique pairings) successfully merged out of 10237 (in 522 pairings) input.

    ## 8212 paired-reads (in 195 unique pairings) successfully merged out of 9096 (in 550 pairings) input.

    ## 8501 paired-reads (in 168 unique pairings) successfully merged out of 9214 (in 346 pairings) input.

``` r
# Inspect the merger data.frame from the first sample
head(mergers[[1]])
```

    ##                                                                                                                                                                                                                                                                                                                                                                                                                                       sequence
    ## 1  TGGGGAATATTGGACAATGGGCGCAAGCCTGATCCAGCAATACCGCGTGTGTGAAGAAGGCCTGAGGGTTGTAAAGCACTTTCAATTGTGAAGAAAAGCTAATGGCTAATACCCATTAGCCTTGACGTTAACTTTAGAAGAAGCACCGGCTAACTCCGTGCCAGCAGCCGCGGTAATACGGAGGGTGCAAGCGTTAATCGGAATTACTGGGCGTAAAGCGTGCGTAGGTGGTTTGTTAAGTTAGATGTGAAAGCCCTGGGCTCAACCTAGGAACTGCATTTAAAACTGGCAAACTAGAGTATAGGAGAGGAAAGTGGAATTTCAGGTGTAGCGGTGAAATGCGTAGATATCTGAAGGAACATCAATGGCGAAGGCAGCTTTCTGGACTAATACTGACACTGAGGTACGAAAGCGTGGGTAGCAAACA
    ## 2   TGGGGAATATTGGACAATGGGCGCAAGCCTGATCCAGCAATACCACGTGTGTGAAGAAGGCCTGAGGGTTGTAAAGCACTTTCAATTGGGAGGAAAACAGCTGGGTTAATAGCCCTGCTCTTGACATTACCTTTAGAAGAAGCACCGGCTAACTCCGTGCCAGCAGCCGCGGTAATACGGAGGGTGCGAGCGTTAATCGGAATTACTGGGCGTAAAGCGTACGTAGGCGGTTATTTAAGTCAGATGTGAAAGCCCCGGGCTCAACCTGGGAACTGCATTTGAAACTGGATAACTAGAGTTTGATAGAGGAGAGTAGAATTTCTGGTGTAGCGGTGAAATGCGTAGAGATCAGAAGGAATACCAGTGGCGAAGGCGGCTCTCTGGATCAAAACTGACGCTGAGGTACGAAAGCGTGGGTAGCAAACA
    ## 3                           TGAGGAATATTGCACAATGGAGGAAACTCTGATGCAGCAACGCCGCGTGGAGGATGACGCATTTCGGTGTGTAAACTCCTTTTATAGGTCAAGAAAATGACGGTAGCCTATGAATAAGCACCGGCTAACTCCGTGCCAGCAGCCGCGGTAATACGGAGGGTGCAAGCGTTATTCGGAATCACTGGGCGTAAAGGACACGTAGGCGGGAAGCCAAGTCTGATGTGAAATCCTATGGCTCAACCATAGAACTGCATTGGAAACTGGTTACCTAGAGTATGGGAGGGGGAGATGGAATTAGTGGTGTAGGGGTAAAATCCGTAGATATCACTAGGAATACCTAAAGCGAAGGCGATCTCCTGGAACATTACTGACGCTAAGGTGTGAAAGCGTGGGGAGCAAACG
    ## 4  TGGGGAATATTGCACAATGGACGAAAGTCTGATGCAGCCATGCCGCGTGTGTGAAGAAGGCCTTAGGGTTGTAAAGCACTTTCAGCGAGGAGGAAAGGTTAGTAAGTAATATTTGCTAGCTGTGACGTTACTCGCAGAAGAAGCACCGGCTAATTTAGTGCCAGCAGCCGCGGTAATACTAAAGGTGCAAGCGTTAATCGGAATTACTGGGCGTAAAGCGCGCGTAGGTGGTTTGTTAAGTTGGATGTGAAAGCCCAGGGCTCAACCTTGGAACTGCATTCAAAACTGACTCACTAGAGTACGAGAGAGGTTAGTGGAATTTCCTGTGTAGCGGTGAAATGCGTAGAGATGGGAAGGAACACCAGTGGCGAAGGCGACTGACTGGCTCGATACTGACACTGAGGTGCGAAAGCGTGGGGAGCAAACG
    ## 5 TGGGGAATTTTGCGCAATGGGCGAAAGCCTGACGCAGCAACGCCGCGTGACCGATGAAGCTTCTAGGAGTGTAAAGGTCTGTCGTGAGGGAAGAAAAATCCGGATGTAAATAATGTTCGGACGTGACGGTACCTCACAAGAAAGCACCGGCTAACTTCGTGCCAGCAGCCGCGGTAATACGAGGGGTGCTAGCGTTGTCCGGAATCACTGGGCGTAAAGGGTCCGTAGGCGTTTTGCTAAGTTGATTGTTAAATCCATCGGCTCAACCGATGATCTGCAATCAAAACTGGTAGAATAGAGTTCGAGAGAGGAAAGTAGAATTCCTGGTGTAGCGGTGACATGCGTAGATATCAGGAGGAACACCAATGGCGAAGGCAGCTTTCTGGCTCGATACTGACGCTGAGGGACGAAAGCGTGGGGAGCGAACA
    ## 6                           TGGGGAATATTGCACAATGGAGGAAACTCTGATGCAGCAATGTCGCGTGAGTGAAGAAGGCCCTTGGGTCGTAAAGCTCTTTTATGGGGGAAGATGATGACGGTACCCCAAGAATAAGCACCGGCTAACTATGTGCCAGCAGCCGCGGTAATACATAGGGTGCGAGCGTTGTTCGGAATTACTGGGCGTAAAGGGCGCGCAGGCGGAATAGTAAGTCGGAGGTGAAAGCCCGGGGCTCAACCCCGGAGGGTCTTTCGAAACTACTAATCTAGAGAGGGTCAGGGGCCGGCAGAATTCCTGGTGTAGAGGTGAAATTCGTAGATATCAGGAGGAATACCGGTGGCGAAGGCGGCCGGCTGGGGCCACTCTGACGCTGAGGCGCGAAAGCGTGGGGAGCAAACA
    ##   abundance forward reverse nmatch nmismatch nindel prefer accept
    ## 1     13229       1       1     23         0      0      1   TRUE
    ## 2      2178       2       2     24         0      0      1   TRUE
    ## 3      1515       3       3     48         0      0      2   TRUE
    ## 4       641       6       5     23         0      0      2   TRUE
    ## 5       635       5       8     22         0      0      1   TRUE
    ## 6       595       4       9     48         0      0      1   TRUE

``` r
seqtab <- makeSequenceTable(mergers)
dim(seqtab)
```

    ## [1]   37 3235

``` r
# Inspect distribution of sequence lengths
table(nchar(getSequences(seqtab)))
```

    ## 
    ## 260 300 383 384 385 386 387 388 389 394 400 401 402 403 404 405 406 407 408 409 
    ##   1   1   6  19  24   7   5   2   2   1   2  49 585 406 121  81  19  19   6  10 
    ## 410 411 412 413 414 415 416 417 418 419 420 421 422 423 424 425 426 427 428 429 
    ##  22   4   7   2   4   2   3   8   5   3  40  20 236  55 119  26  97 857 307  41 
    ## 430 438 
    ##   1  10

``` r
seqtab.nochim <- removeBimeraDenovo(seqtab, method="consensus", multithread=TRUE, verbose=TRUE)
```

    ## Identified 408 bimeras out of 3235 input sequences.

``` r
dim(seqtab.nochim)
```

    ## [1]   37 2827

``` r
# Inspect distribution of sequence lengths
table(nchar(getSequences(seqtab)))
```

    ## 
    ## 260 300 383 384 385 386 387 388 389 394 400 401 402 403 404 405 406 407 408 409 
    ##   1   1   6  19  24   7   5   2   2   1   2  49 585 406 121  81  19  19   6  10 
    ## 410 411 412 413 414 415 416 417 418 419 420 421 422 423 424 425 426 427 428 429 
    ##  22   4   7   2   4   2   3   8   5   3  40  20 236  55 119  26  97 857 307  41 
    ## 430 438 
    ##   1  10

``` r
seqtab.nochim <- removeBimeraDenovo(seqtab, method="consensus", multithread=TRUE, verbose=TRUE)
```

    ## Identified 408 bimeras out of 3235 input sequences.

``` r
dim(seqtab.nochim)
```

    ## [1]   37 2827

``` r
sum(seqtab.nochim)/sum(seqtab)
```

    ## [1] 0.9840461

``` r
getN <- function(x) sum(getUniques(x))
track <- cbind(out, sapply(dadaFs, getN), sapply(dadaRs, getN), sapply(mergers, getN), rowSums(seqtab.nochim))
# If processing a single sample, remove the sapply calls: e.g. replace sapply(dadaFs, getN) with getN(dadaFs)
colnames(track) <- c("input", "filtered", "denoisedF", "denoisedR", "merged", "nonchim")
rownames(track) <- sample.names
head(track)
```

    ##             input filtered denoisedF denoisedR merged nonchim
    ## ERR7132482  56404    40623     39657     39682  37335   36667
    ## ERR7132483  49918    10574     10424     10388   9981    9881
    ## ERR7132484  98794    48036     47281     47398  45383   44481
    ## ERR7132485  82577    29642     29076     29244  27745   27451
    ## ERR7132486 100421    50434     49400     49528  46821   45962
    ## ERR7132487 104462    46722     45471     45737  42664   41869

# nouveau lien discord descriptoin de paramètre que l’on petu mettre en tête de chunck. Pour le knit : récup résultat déjà calculer pour eviter que ça prenner 1000 ans. Include = FALSE, il ne le recalcule aps au moment du knit. Chercher d’autre info en plus sur le doc.

\#Allongement de la sélection des donner prise sur les plot quality car
le fragmetn fait 444 il manquait donc une 20 de base j’ai donc ralonger
la sélection de 20 pour R et de 10 pour s.
