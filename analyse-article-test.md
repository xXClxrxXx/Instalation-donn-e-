Analyse d’article : Partie 1
================

# Contexte de l’étude

Cette étude porte sur l’influence des panaches hydrothermaux sur les
communautés de l’océan arctique. Elle va se porter sur deux sites
principaux : Aurora et Polaris. Ils sont tous les deux situés sur la
dorsale Gakkel, cette dorsale traverse l’océan arctique sur 1 800 km.

Cette étude est réalisée avec différents objectifs : - Combler une
lacune sur les connaissances que nous avons sur les régions polaires -
Savoir si d’autres sources d’énergie que le soufre peuvent être
principales pour les micro-organismes. - Un point de vue
d’astrobiologie, car ces communautés sont constamment sous la glace, ce
qui peut se rapprocher de la vie sur des lunes glacées.

Dans ce rapport, le pipeline DADA2 va être appliqué au jeu de données
récolté suite à cette étude. Cela va permettre d’analyser la composition
de la communauté bactérienne des deux sites cités plus tôt et de
comparer nos résultats avec ceux de l’article.

# Téléchargement des métadonnées et données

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

Cette ligne de code permet l’installation du pipeline DADA2.

``` r
data_metadonner <- read.csv("SraRunTable.csv", sep = ',' , header = TRUE)
```

``` r
path <- "/home/rstudio/Instalation-donn-e-/data" 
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

Les données et métadonnées sont maintenant installées. Ces informations
ont été trouvées sur SRA Run Selector et sur le site de l’ENA grâce au
numéro du projet suivant : PRJEB48226, fourni dans l’article.

La commande “list.files” permet de vérifier que toutes les données des
différents échantillons ont bien été téléchargées. Il y en a 21 à
Polaris et 16 à Aurora. Ce qui fait au total 37 échantillons, tout cela
x2 car il y a les fichiers \_1.fastq.gz et \_2.fastq.gz qui
correspondent aux deux sens de lecture possibles (forward et reverse).

Cela donne donc un total de 74 fichiers, ce qui correspond au nombre de
fichiers d’échantillons téléchargés. Toutes les données ont bien été
récupérées.

``` r
fnFs <- sort(list.files(path, pattern="_1.fastq", full.names = TRUE))
fnRs <- sort(list.files(path, pattern="_2.fastq", full.names = TRUE))
sample.names <- sapply(strsplit(basename(fnFs), "_"), `[`, 1)
```

# Observation du score de qualité.

Le tracé des graphiques de qualité permet d’observer la qualité de
séquençage. Cela nous permet de choisir où tronquer les reads,
c’est-à-dire la position où le score de qualité devient mauvais, pour la
prochaine étape de filtrage. Les auteurs de l’article ont fait un
nettoyage équivalent avec Trimmomatic.

``` r
plotQualityProfile(fnFs[1:2])
```

![](analyse-article-test_files/figure-gfm/unnamed-chunk-5-1.png)<!-- -->
Ce graphique correspond au score de qualité des reads dans le sens
forward. On peut voir que la qualité commence à baisser vers la fin,
mais nous pouvons quand même choisir de tronquer les reads à 250.

``` r
plotQualityProfile(fnRs[1:2])
```

![](analyse-article-test_files/figure-gfm/unnamed-chunk-6-1.png)<!-- -->
Ce graphique de qualité est donc celui des reads dans le sens reverse.
On peut voir que la qualité chute de manière plus importante sur la fin
que pour les reads forward. Il a été choisi de tronquer ces reads à 210.

``` r
filtFs <- file.path(path, "filtered", paste0(sample.names, "_F_filt.fastq.gz"))
filtRs <- file.path(path, "filtered", paste0(sample.names, "_R_filt.fastq.gz"))
names(filtFs) <- sample.names
names(filtRs) <- sample.names
```

# Filtrage et tronquage

``` r
out <- filterAndTrim(fnFs, filtFs, fnRs, filtRs, truncLen=c(250,210),
              maxN=3, truncQ=2, rm.phix=TRUE,
              compress=TRUE, multithread= FALSE) 
head(out)
```

    ##                       reads.in reads.out
    ## ERR7132482_1.fastq.gz    56404     38742
    ## ERR7132483_1.fastq.gz    49918      9327
    ## ERR7132484_1.fastq.gz    98794     44115
    ## ERR7132485_1.fastq.gz    82577     26296
    ## ERR7132486_1.fastq.gz   100421     46980
    ## ERR7132487_1.fastq.gz   104462     42996

Cette commande permet de filtrer les échantillons selon différents
critères, comme par exemple celui de la troncature, qui a été défini
grâce aux graphiques de qualité. Les valeurs des différents filtres ont
été modifiées car la sélection était trop stricte pour ce jeu de
données, ce qui entraînait une perte importante de reads.

# Calcul du modèle d’erreurs et application.

``` r
errF <- learnErrors(filtFs, multithread=TRUE)
```

    ## 102019750 total bases in 408079 reads from 18 samples will be used for learning the error rates.

``` r
errR <- learnErrors(filtRs, multithread=TRUE)
```

    ## 104178690 total bases in 496089 reads from 22 samples will be used for learning the error rates.

DADA2 vient apprendre les erreurs des reads forward et reverse. Il
estime à partir de nos données la probabilité de chaque substitution,
cela permet d’obtenir un modèle d’erreur qui correspond à nos données. À
la fin, cela permet de distinguer les erreurs des vraies variables.

Il vient ensuite tracer le graphique de toutes les substitutions
possibles par rapport au score de qualité.

``` r
plotErrors(errF, nominalQ=TRUE)
```

    ## Warning: Removed 164 rows containing missing values or values outside the scale range
    ## (`geom_line()`).
    ## Removed 164 rows containing missing values or values outside the scale range
    ## (`geom_line()`).

![](analyse-article-test_files/figure-gfm/unnamed-chunk-11-1.png)<!-- -->

``` r
dadaFs <- dada(filtFs, err=errF, multithread=TRUE)
```

    ## Sample 1 - 38742 reads in 8039 unique sequences.
    ## Sample 2 - 9327 reads in 2630 unique sequences.
    ## Sample 3 - 44115 reads in 9913 unique sequences.
    ## Sample 4 - 26296 reads in 6473 unique sequences.
    ## Sample 5 - 46980 reads in 10425 unique sequences.
    ## Sample 6 - 42996 reads in 10408 unique sequences.
    ## Sample 7 - 5772 reads in 2720 unique sequences.
    ## Sample 8 - 3993 reads in 1432 unique sequences.
    ## Sample 9 - 37615 reads in 9620 unique sequences.
    ## Sample 10 - 45032 reads in 12980 unique sequences.
    ## Sample 11 - 8127 reads in 4202 unique sequences.
    ## Sample 12 - 11226 reads in 3735 unique sequences.
    ## Sample 13 - 10395 reads in 5051 unique sequences.
    ## Sample 14 - 4921 reads in 2643 unique sequences.
    ## Sample 15 - 4871 reads in 2628 unique sequences.
    ## Sample 16 - 17062 reads in 4092 unique sequences.
    ## Sample 17 - 19703 reads in 4794 unique sequences.
    ## Sample 18 - 30906 reads in 5652 unique sequences.
    ## Sample 19 - 17103 reads in 3752 unique sequences.
    ## Sample 20 - 18018 reads in 3949 unique sequences.
    ## Sample 21 - 27699 reads in 5471 unique sequences.
    ## Sample 22 - 25190 reads in 5284 unique sequences.
    ## Sample 23 - 16383 reads in 3354 unique sequences.
    ## Sample 24 - 11325 reads in 2209 unique sequences.
    ## Sample 25 - 20381 reads in 5258 unique sequences.
    ## Sample 26 - 22072 reads in 4405 unique sequences.
    ## Sample 27 - 20600 reads in 2652 unique sequences.
    ## Sample 28 - 11641 reads in 2810 unique sequences.
    ## Sample 29 - 17612 reads in 3696 unique sequences.
    ## Sample 30 - 20808 reads in 3981 unique sequences.
    ## Sample 31 - 25058 reads in 3245 unique sequences.
    ## Sample 32 - 8790 reads in 4274 unique sequences.
    ## Sample 33 - 10828 reads in 4847 unique sequences.
    ## Sample 34 - 7806 reads in 3415 unique sequences.
    ## Sample 35 - 7588 reads in 3557 unique sequences.
    ## Sample 36 - 6925 reads in 3554 unique sequences.
    ## Sample 37 - 6731 reads in 3105 unique sequences.

``` r
dadaRs <- dada(filtRs, err=errR, multithread=TRUE)
```

    ## Sample 1 - 38742 reads in 10222 unique sequences.
    ## Sample 2 - 9327 reads in 3804 unique sequences.
    ## Sample 3 - 44115 reads in 12631 unique sequences.
    ## Sample 4 - 26296 reads in 7790 unique sequences.
    ## Sample 5 - 46980 reads in 12008 unique sequences.
    ## Sample 6 - 42996 reads in 12318 unique sequences.
    ## Sample 7 - 5772 reads in 3084 unique sequences.
    ## Sample 8 - 3993 reads in 1788 unique sequences.
    ## Sample 9 - 37615 reads in 11430 unique sequences.
    ## Sample 10 - 45032 reads in 14754 unique sequences.
    ## Sample 11 - 8127 reads in 4537 unique sequences.
    ## Sample 12 - 11226 reads in 4667 unique sequences.
    ## Sample 13 - 10395 reads in 5804 unique sequences.
    ## Sample 14 - 4921 reads in 3027 unique sequences.
    ## Sample 15 - 4871 reads in 2945 unique sequences.
    ## Sample 16 - 17062 reads in 7278 unique sequences.
    ## Sample 17 - 19703 reads in 7744 unique sequences.
    ## Sample 18 - 30906 reads in 9619 unique sequences.
    ## Sample 19 - 17103 reads in 6747 unique sequences.
    ## Sample 20 - 18018 reads in 6414 unique sequences.
    ## Sample 21 - 27699 reads in 7825 unique sequences.
    ## Sample 22 - 25190 reads in 9025 unique sequences.
    ## Sample 23 - 16383 reads in 5727 unique sequences.
    ## Sample 24 - 11325 reads in 3972 unique sequences.
    ## Sample 25 - 20381 reads in 8015 unique sequences.
    ## Sample 26 - 22072 reads in 6637 unique sequences.
    ## Sample 27 - 20600 reads in 4644 unique sequences.
    ## Sample 28 - 11641 reads in 5235 unique sequences.
    ## Sample 29 - 17612 reads in 5204 unique sequences.
    ## Sample 30 - 20808 reads in 7241 unique sequences.
    ## Sample 31 - 25058 reads in 6039 unique sequences.
    ## Sample 32 - 8790 reads in 5088 unique sequences.
    ## Sample 33 - 10828 reads in 5790 unique sequences.
    ## Sample 34 - 7806 reads in 4075 unique sequences.
    ## Sample 35 - 7588 reads in 4545 unique sequences.
    ## Sample 36 - 6925 reads in 4105 unique sequences.
    ## Sample 37 - 6731 reads in 3785 unique sequences.

``` r
dadaFs[[1]]
```

    ## dada-class: object describing DADA2 denoising results
    ## 581 sequence variants were inferred from 8039 input unique sequences.
    ## Key parameters: OMEGA_A = 1e-40, OMEGA_C = 1e-40, BAND_SIZE = 16

Ces commandes permettent l’application du modèle d’erreur aux données
utilisées.

# Fusion des reads

``` r
mergers <- mergePairs(dadaFs, filtFs, dadaRs, filtRs, verbose=TRUE)
```

    ## 35520 paired-reads (in 521 unique pairings) successfully merged out of 37216 (in 1080 pairings) input.

    ## 8715 paired-reads (in 274 unique pairings) successfully merged out of 9006 (in 326 pairings) input.

    ## 41395 paired-reads (in 831 unique pairings) successfully merged out of 42990 (in 1216 pairings) input.

    ## 24564 paired-reads (in 592 unique pairings) successfully merged out of 25608 (in 795 pairings) input.

    ## 43389 paired-reads (in 759 unique pairings) successfully merged out of 45364 (in 1360 pairings) input.

    ## 38831 paired-reads (in 709 unique pairings) successfully merged out of 41003 (in 1518 pairings) input.

    ## 4790 paired-reads (in 97 unique pairings) successfully merged out of 5062 (in 164 pairings) input.

    ## 3586 paired-reads (in 41 unique pairings) successfully merged out of 3719 (in 67 pairings) input.

    ## 34420 paired-reads (in 875 unique pairings) successfully merged out of 36054 (in 1289 pairings) input.

    ## 40101 paired-reads (in 884 unique pairings) successfully merged out of 42422 (in 2104 pairings) input.

    ## 6419 paired-reads (in 180 unique pairings) successfully merged out of 7108 (in 425 pairings) input.

    ## 9680 paired-reads (in 99 unique pairings) successfully merged out of 10368 (in 276 pairings) input.

    ## 7951 paired-reads (in 187 unique pairings) successfully merged out of 9062 (in 462 pairings) input.

    ## 3855 paired-reads (in 102 unique pairings) successfully merged out of 4269 (in 231 pairings) input.

    ## 3576 paired-reads (in 100 unique pairings) successfully merged out of 4073 (in 219 pairings) input.

    ## 14789 paired-reads (in 349 unique pairings) successfully merged out of 15869 (in 537 pairings) input.

    ## 17073 paired-reads (in 435 unique pairings) successfully merged out of 18356 (in 682 pairings) input.

    ## 28435 paired-reads (in 468 unique pairings) successfully merged out of 29737 (in 731 pairings) input.

    ## 15138 paired-reads (in 283 unique pairings) successfully merged out of 16067 (in 425 pairings) input.

    ## 16133 paired-reads (in 294 unique pairings) successfully merged out of 16954 (in 469 pairings) input.

    ## 25580 paired-reads (in 328 unique pairings) successfully merged out of 26622 (in 552 pairings) input.

    ## 22739 paired-reads (in 478 unique pairings) successfully merged out of 23934 (in 713 pairings) input.

    ## 14687 paired-reads (in 260 unique pairings) successfully merged out of 15474 (in 420 pairings) input.

    ## 10335 paired-reads (in 233 unique pairings) successfully merged out of 10714 (in 309 pairings) input.

    ## 17697 paired-reads (in 469 unique pairings) successfully merged out of 19026 (in 715 pairings) input.

    ## 20347 paired-reads (in 339 unique pairings) successfully merged out of 21259 (in 523 pairings) input.

    ## 19571 paired-reads (in 160 unique pairings) successfully merged out of 19895 (in 258 pairings) input.

    ## 10022 paired-reads (in 216 unique pairings) successfully merged out of 10814 (in 336 pairings) input.

    ## 15945 paired-reads (in 259 unique pairings) successfully merged out of 16703 (in 392 pairings) input.

    ## 18900 paired-reads (in 341 unique pairings) successfully merged out of 19828 (in 529 pairings) input.

    ## 23515 paired-reads (in 231 unique pairings) successfully merged out of 24308 (in 365 pairings) input.

    ## 6802 paired-reads (in 154 unique pairings) successfully merged out of 7603 (in 417 pairings) input.

    ## 8703 paired-reads (in 157 unique pairings) successfully merged out of 9644 (in 496 pairings) input.

    ## 6344 paired-reads (in 106 unique pairings) successfully merged out of 6981 (in 332 pairings) input.

    ## 5880 paired-reads (in 129 unique pairings) successfully merged out of 6661 (in 337 pairings) input.

    ## 5489 paired-reads (in 141 unique pairings) successfully merged out of 6077 (in 392 pairings) input.

    ## 5463 paired-reads (in 104 unique pairings) successfully merged out of 5962 (in 218 pairings) input.

``` r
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
    ## 1     12818       1       1     33         0      0      1   TRUE
    ## 2      2145       2       2     34         0      0      1   TRUE
    ## 3      1448       3       3     58         0      0      1   TRUE
    ## 4       622       6       5     33         0      0      2   TRUE
    ## 5       612       5       8     32         0      0      1   TRUE
    ## 6       553       4       9     58         0      0      1   TRUE

Les lectures forward et reverse sont fusionnées ensemble pour former
l’amplicon entier. Cette fusion est réalisée grâce à la zone de
chevauchement. Dans l’article les auteurs ont réalisé cette étape avec
le logiciel PEAR.

# Construction table

``` r
seqtab <- makeSequenceTable(mergers)
dim(seqtab)
```

    ## [1]   37 2768

Cette commande permet la construction de la table d’ASV. Il y a 37
lignes, ce qui correspond aux 37 échantillons présents dans l’article
(16 (échantillons d’Aurora) + 21 (échantillons de Polaris) = 37).

``` r
table(nchar(getSequences(seqtab)))
```

    ## 
    ## 260 383 384 385 386 387 388 389 394 400 401 402 403 404 405 406 407 408 409 410 
    ##   1   7  18  20   6   4   1   2   1   2  40 495 369 103  76  16  14   4   9  20 
    ## 411 412 413 414 415 416 417 418 419 420 421 422 423 424 425 426 427 428 429 430 
    ##   3   5   1   4   1   3   6   5   3  35  19 208  53 110  19  83 681 272  38   1 
    ## 438 
    ##  10

Cela permet de voir la longueur des séquences. Cette longueur doit être
proche de la région amplifiée. D’après l’article, c’est la région V3-V4
avec une taille de 400 - 425 pb. Il est observable que la majorité des
reads est dans cet intervalle.

# Filtrage des chimères.

Les chimères sont des séquences créées pendant la PCR. Ces séquences ne
sont pas présentes dans l’échantillon. La commande suivante va donc les
filtrer et les retirer des reads conservés.

``` r
seqtab.nochim <- removeBimeraDenovo(seqtab, method="consensus", multithread=TRUE, verbose=TRUE)
```

    ## Identified 268 bimeras out of 2768 input sequences.

``` r
dim(seqtab.nochim)
```

    ## [1]   37 2500

268 ASV ont été supprimés de la table d’ASV.

``` r
sum(seqtab.nochim)/sum(seqtab)
```

    ## [1] 0.9853216

Il y a donc environ 98% des reads qui ont été conservés après le retrait
des chimères.

# Bilan de chaque étape.

``` r
getN <- function(x) sum(getUniques(x))
track <- cbind(out, sapply(dadaFs, getN), sapply(dadaRs, getN), sapply(mergers, getN), rowSums(seqtab.nochim))

colnames(track) <- c("input", "filtered", "denoisedF", "denoisedR", "merged", "nonchim")
rownames(track) <- sample.names
head(track)
```

    ##             input filtered denoisedF denoisedR merged nonchim
    ## ERR7132482  56404    38742     37804     37851  35520   34921
    ## ERR7132483  49918     9327      9200      9081   8715    8549
    ## ERR7132484  98794    44115     43428     43433  41395   40585
    ## ERR7132485  82577    26296     25911     25864  24564   24293
    ## ERR7132486 100421    46980     45918     46129  43389   42685
    ## ERR7132487 104462    42996     41761     41861  38831   38193

Ce tableau correspond à combien de reads restent après chaque étape
réalisée. On peut voir à la seconde ligne qu’il y a eu une chute des
reads conservés après le premier filtrage, là où le tronquage a été
appliqué. Après vérification de la qualité de tous les échantillons, 12
échantillons ont été révélés comme de mauvaise qualité, ce qui explique
cette chute observée.

Ils vont être retirés du jeu de données dans la partie phyloseq.

# Assignation taxonomique

``` r
download.file(
  "https://zenodo.org/record/1172783/files/silva_nr_v132_train_set.fa.gz?download=1",
  destfile = "silva_nr_v132_train_set.fa.gz",
  mode = "wb")
```

``` r
taxa <- assignTaxonomy(seqtab.nochim,
                       "silva_nr_v132_train_set.fa.gz",
                       multithread = TRUE)
```

La base de données de référence utilisée dans l’article est téléchargée
pour pouvoir être appliquée. Cela va permettre par la suite d’attribuer
un nom à chaque ASV, en allant du règne jusqu’au genre, grâce à une
comparaison à cette base.

``` r
taxa.print <- taxa 
rownames(taxa.print) <- NULL
head(taxa.print)
```

    ##      Kingdom    Phylum                          Class                
    ## [1,] "Bacteria" "Proteobacteria"                "Gammaproteobacteria"
    ## [2,] "Bacteria" "Epsilonbacteraeota"            "Campylobacteria"    
    ## [3,] "Bacteria" "Epsilonbacteraeota"            "Campylobacteria"    
    ## [4,] "Bacteria" "Proteobacteria"                "Gammaproteobacteria"
    ## [5,] "Bacteria" "Marinimicrobia_(SAR406_clade)" NA                   
    ## [6,] "Bacteria" "Proteobacteria"                "Alphaproteobacteria"
    ##      Order               Family          Genus          
    ## [1,] "Thiomicrospirales" "Thioglobaceae" "SUP05_cluster"
    ## [2,] "Campylobacterales" "Thiovulaceae"  "Sulfurimonas" 
    ## [3,] "Campylobacterales" "Thiovulaceae"  "Sulfurimonas" 
    ## [4,] "Thiomicrospirales" "Thioglobaceae" "SUP05_cluster"
    ## [5,] NA                  NA              NA             
    ## [6,] "SAR11_clade"       "Clade_I"       "Clade_Ib"

On peut voir que les ASV les plus abondantes sont celles du groupe
d’intérêt dans l’article. Ces ASV sont celles du genre SUP05 et
Sulfurimonas, ce qui correspond au groupe désigné comme les plus
abondants dans les panaches étudiés dans l’article. D’après l’article,
SUP05 oxyde le soufre à Polaris et Sulfurimonas oxyde l’hydrogène dans
le panache du site Aurora.

# Phyloseq

``` r
install.packages("igraph", type = "source") 
```

    ## Installing package into '/usr/local/lib/R/site-library'
    ## (as 'lib' is unspecified)

``` r
BiocManager::install("phyloseq", update = FALSE, force = TRUE)
```

    ## 'getOption("repos")' replaces Bioconductor standard repositories, see
    ## 'help("repositories", package = "BiocManager")' for details.
    ## Replacement repositories:
    ##     CRAN: https://p3m.dev/cran/__linux__/noble/latest

    ## Bioconductor version 3.24 (BiocManager 1.30.27), R 4.6.1 (2026-06-24)

    ## Installing package(s) 'phyloseq'

``` r
library(phyloseq); packageVersion("phyloseq")
```

    ## [1] '1.58.0'

``` r
library(Biostrings); packageVersion("Biostrings")
```

    ## Loading required package: BiocGenerics

    ## Loading required package: generics

    ## 
    ## Attaching package: 'generics'

    ## The following objects are masked from 'package:base':
    ## 
    ##     as.difftime, as.factor, as.ordered, intersect, is.element, setdiff,
    ##     setequal, union

    ## 
    ## Attaching package: 'BiocGenerics'

    ## The following objects are masked from 'package:stats':
    ## 
    ##     IQR, mad, sd, var, xtabs

    ## The following object is masked from 'package:utils':
    ## 
    ##     data

    ## The following objects are masked from 'package:base':
    ## 
    ##     anyDuplicated, aperm, append, as.data.frame, basename, cbind,
    ##     colnames, dirname, do.call, duplicated, eval, evalq, Filter, Find,
    ##     get, grep, grepl, is.unsorted, lapply, Map, mapply, match, mget,
    ##     order, paste, pmax, pmax.int, pmin, pmin.int, Position, rank,
    ##     rbind, Reduce, rownames, sapply, saveRDS, scale, sequence, table,
    ##     tapply, transform, unique, unsplit, which.max, which.min

    ## Loading required package: S4Vectors

    ## Loading required package: stats4

    ## 
    ## Attaching package: 'S4Vectors'

    ## The following object is masked from 'package:utils':
    ## 
    ##     findMatches

    ## The following objects are masked from 'package:base':
    ## 
    ##     expand.grid, I, unname

    ## Loading required package: IRanges

    ## 
    ## Attaching package: 'IRanges'

    ## The following object is masked from 'package:phyloseq':
    ## 
    ##     distance

    ## Loading required package: XVector

    ## Loading required package: Seqinfo

    ## 
    ## Attaching package: 'Biostrings'

    ## The following object is masked from 'package:BiocGenerics':
    ## 
    ##     detail

    ## The following object is masked from 'package:base':
    ## 
    ##     strsplit

    ## [1] '2.80.2'

``` r
library(ggplot2); packageVersion("ggplot2")
```

    ## [1] '4.0.3'

``` r
theme_set(theme_bw())
```

Installation de phyloseq, il permet de construire une table qui regroupe
tous les objets créés précédemment avec les métadonnées. Permettant de
nouvelles analyses.

``` r
meta <- read.csv("SraRunTable.csv")
colnames(meta)      
```

    ##  [1] "Run"                                     
    ##  [2] "Assay.Type"                              
    ##  [3] "AvgSpotLen"                              
    ##  [4] "Bases"                                   
    ##  [5] "BioProject"                              
    ##  [6] "BioSample"                               
    ##  [7] "Broker_name"                             
    ##  [8] "Bytes"                                   
    ##  [9] "Center.Name"                             
    ## [10] "Collection_Date"                         
    ## [11] "Consent"                                 
    ## [12] "DATASTORE.filetype"                      
    ## [13] "DATASTORE.provider"                      
    ## [14] "DATASTORE.region"                        
    ## [15] "ENA.FIRST.PUBLIC..run."                  
    ## [16] "ena_first_public"                        
    ## [17] "ENA.LAST.UPDATE..run."                   
    ## [18] "ena_last_update"                         
    ## [19] "environment_.biome."                     
    ## [20] "environment_.feature."                   
    ## [21] "environment_.material."                  
    ## [22] "environmental_package"                   
    ## [23] "Experiment"                              
    ## [24] "external_id"                             
    ## [25] "geo_loc_name_country"                    
    ## [26] "geo_loc_name_country_continent"          
    ## [27] "geographic_location_.country_and.or_sea."
    ## [28] "Geographic_location_.depth."             
    ## [29] "geographic_location_.latitude."          
    ## [30] "geographic_location_.longitude."         
    ## [31] "INSDC_center_alias"                      
    ## [32] "INSDC_center_name"                       
    ## [33] "INSDC_first_public"                      
    ## [34] "INSDC_last_update"                       
    ## [35] "INSDC_status"                            
    ## [36] "Instrument"                              
    ## [37] "Investigation_type"                      
    ## [38] "LibraryLayout"                           
    ## [39] "LibrarySelection"                        
    ## [40] "LibrarySource"                           
    ## [41] "Organism"                                
    ## [42] "Platform"                                
    ## [43] "project_name"                            
    ## [44] "ReleaseDate"                             
    ## [45] "create_date"                             
    ## [46] "version"                                 
    ## [47] "sample_description"                      
    ## [48] "Sample.Name"                             
    ## [49] "Sample_name"                             
    ## [50] "Sequencing_method"                       
    ## [51] "SRA.Study"                               
    ## [52] "submitted_to_insdc"                      
    ## [53] "Submitter_Id"                            
    ## [54] "water_environmental_package"             
    ## [55] "pcr_primers"                             
    ## [56] "target_gene"                             
    ## [57] "target_subfragment"

``` r
head(meta)
```

    ##          Run Assay.Type AvgSpotLen    Bases BioProject     BioSample
    ## 1 ERR7132482   AMPLICON        500 28202091 PRJEB48226 SAMEA10418639
    ## 2 ERR7132483   AMPLICON        399 19947615 PRJEB48226 SAMEA10418640
    ## 3 ERR7132484   AMPLICON        460 45482971 PRJEB48226 SAMEA10418641
    ## 4 ERR7132485   AMPLICON        439 36275655 PRJEB48226 SAMEA10418642
    ## 5 ERR7132486   AMPLICON        464 46674981 PRJEB48226 SAMEA10418643
    ## 6 ERR7132487   AMPLICON        453 47403324 PRJEB48226 SAMEA10418644
    ##                                     Broker_name    Bytes
    ## 1 German Federation for Biological Data (GFBio) 16052864
    ## 2 German Federation for Biological Data (GFBio) 12914089
    ## 3 German Federation for Biological Data (GFBio) 26690872
    ## 4 German Federation for Biological Data (GFBio) 21732119
    ## 5 German Federation for Biological Data (GFBio) 27146332
    ## 6 German Federation for Biological Data (GFBio) 28079685
    ##                                    Center.Name Collection_Date Consent
    ## 1 MAX PLANCK INSTITUTE FOR MARINE MICROBIOLOGY      2016-03-10  public
    ## 2 MAX PLANCK INSTITUTE FOR MARINE MICROBIOLOGY      2016-03-10  public
    ## 3 MAX PLANCK INSTITUTE FOR MARINE MICROBIOLOGY      2016-09-28  public
    ## 4 MAX PLANCK INSTITUTE FOR MARINE MICROBIOLOGY      2016-09-28  public
    ## 5 MAX PLANCK INSTITUTE FOR MARINE MICROBIOLOGY      2016-09-28  public
    ## 6 MAX PLANCK INSTITUTE FOR MARINE MICROBIOLOGY      2016-09-28  public
    ##   DATASTORE.filetype DATASTORE.provider                     DATASTORE.region
    ## 1   run.zq,fastq,sra         gs,ncbi,s3 gs.us-east1,ncbi.public,s3.us-east-1
    ## 2   fastq,run.zq,sra         ncbi,s3,gs s3.us-east-1,gs.us-east1,ncbi.public
    ## 3   sra,run.zq,fastq         gs,s3,ncbi ncbi.public,s3.us-east-1,gs.us-east1
    ## 4   fastq,run.zq,sra         gs,s3,ncbi s3.us-east-1,gs.us-east1,ncbi.public
    ## 5   run.zq,fastq,sra         ncbi,gs,s3 s3.us-east-1,ncbi.public,gs.us-east1
    ## 6   run.zq,sra,fastq         gs,s3,ncbi gs.us-east1,s3.us-east-1,ncbi.public
    ##   ENA.FIRST.PUBLIC..run. ena_first_public ENA.LAST.UPDATE..run. ena_last_update
    ## 1             2022-10-02       2022-08-30            2022-10-02      2022-08-30
    ## 2             2022-10-02       2022-08-30            2022-10-02      2022-08-30
    ## 3             2022-10-02       2022-08-30            2022-10-02      2022-08-30
    ## 4             2022-10-02       2022-08-30            2022-10-02      2022-08-30
    ## 5             2022-10-02       2022-08-30            2022-10-02      2022-08-30
    ## 6             2022-10-02       2022-08-30            2022-10-02      2022-08-30
    ##                                environment_.biome.
    ## 1 oceanic abissopelagic zone biome [ENVO:01000038]
    ## 2 oceanic abissopelagic zone biome [ENVO:01000038]
    ## 3 oceanic abissopelagic zone biome [ENVO:01000038]
    ## 4 oceanic abissopelagic zone biome [ENVO:01000038]
    ## 5 oceanic abissopelagic zone biome [ENVO:01000038]
    ## 6 oceanic abissopelagic zone biome [ENVO:01000038]
    ##                environment_.feature.    environment_.material.
    ## 1 hydrothermal plume [ENVO:01000130] sea water [ENVO:00002149]
    ## 2 hydrothermal plume [ENVO:01000130] sea water [ENVO:00002149]
    ## 3 hydrothermal plume [ENVO:01000130] sea water [ENVO:00002149]
    ## 4 hydrothermal plume [ENVO:01000130] sea water [ENVO:00002149]
    ## 5 hydrothermal plume [ENVO:01000130] sea water [ENVO:00002149]
    ## 6 hydrothermal plume [ENVO:01000130] sea water [ENVO:00002149]
    ##   environmental_package Experiment   external_id geo_loc_name_country
    ## 1                 water ERX6699921 SAMEA10418639         uncalculated
    ## 2                 water ERX6699922 SAMEA10418640         uncalculated
    ## 3                 water ERX6699923 SAMEA10418641         uncalculated
    ## 4                 water ERX6699924 SAMEA10418642         uncalculated
    ## 5                 water ERX6699925 SAMEA10418643         uncalculated
    ## 6                 water ERX6699926 SAMEA10418644         uncalculated
    ##   geo_loc_name_country_continent geographic_location_.country_and.or_sea.
    ## 1                   uncalculated                             Arctic Ocean
    ## 2                   uncalculated                             Arctic Ocean
    ## 3                   uncalculated                             Arctic Ocean
    ## 4                   uncalculated                             Arctic Ocean
    ## 5                   uncalculated                             Arctic Ocean
    ## 6                   uncalculated                             Arctic Ocean
    ##   Geographic_location_.depth. geographic_location_.latitude.
    ## 1                        2666                         86.955
    ## 2                        2640                         86.959
    ## 3                        3150                         86.948
    ## 4                        3006                         86.951
    ## 5                        2846                         86.955
    ## 6                        2827                         86.954
    ##   geographic_location_.longitude.                           INSDC_center_alias
    ## 1                          55.679 Max Planck Institute for Marine Microbiology
    ## 2                          55.675 Max Planck Institute for Marine Microbiology
    ## 3                          55.855 Max Planck Institute for Marine Microbiology
    ## 4                          55.907 Max Planck Institute for Marine Microbiology
    ## 5                          55.957 Max Planck Institute for Marine Microbiology
    ## 6                          55.941 Max Planck Institute for Marine Microbiology
    ##                              INSDC_center_name   INSDC_first_public
    ## 1 Max Planck Institute for Marine Microbiology 2022-08-30T00:12:31Z
    ## 2 Max Planck Institute for Marine Microbiology 2022-08-30T00:12:31Z
    ## 3 Max Planck Institute for Marine Microbiology 2022-08-30T00:12:31Z
    ## 4 Max Planck Institute for Marine Microbiology 2022-08-30T00:12:31Z
    ## 5 Max Planck Institute for Marine Microbiology 2022-08-30T00:12:31Z
    ## 6 Max Planck Institute for Marine Microbiology 2022-08-30T00:12:31Z
    ##      INSDC_last_update INSDC_status     Instrument Investigation_type
    ## 1 2022-08-30T00:12:31Z       public Illumina MiSeq     mimarks-survey
    ## 2 2022-08-30T00:12:31Z       public Illumina MiSeq     mimarks-survey
    ## 3 2022-08-30T00:12:31Z       public Illumina MiSeq     mimarks-survey
    ## 4 2022-08-30T00:12:31Z       public Illumina MiSeq     mimarks-survey
    ## 5 2022-08-30T00:12:31Z       public Illumina MiSeq     mimarks-survey
    ## 6 2022-08-30T00:12:31Z       public Illumina MiSeq     mimarks-survey
    ##   LibraryLayout LibrarySelection LibrarySource            Organism Platform
    ## 1        PAIRED              PCR   METAGENOMIC sediment metagenome ILLUMINA
    ## 2        PAIRED              PCR   METAGENOMIC sediment metagenome ILLUMINA
    ## 3        PAIRED              PCR   METAGENOMIC sediment metagenome ILLUMINA
    ## 4        PAIRED              PCR   METAGENOMIC sediment metagenome ILLUMINA
    ## 5        PAIRED              PCR   METAGENOMIC sediment metagenome ILLUMINA
    ## 6        PAIRED              PCR   METAGENOMIC sediment metagenome ILLUMINA
    ##                                                                                                                                                                                                                                   project_name
    ## 1 Microbial community from deep-sea non-buoyant hydrothermal plumes of the Gakkel Ridge (Central Arctic Ocean); M. Molari was benefited with the ERC advanced investigation grant ABYSS (294757) and with the JPIOcean (BMBF grant 03F0707A-G)
    ## 2 Microbial community from deep-sea non-buoyant hydrothermal plumes of the Gakkel Ridge (Central Arctic Ocean); M. Molari was benefited with the ERC advanced investigation grant ABYSS (294757) and with the JPIOcean (BMBF grant 03F0707A-G)
    ## 3 Microbial community from deep-sea non-buoyant hydrothermal plumes of the Gakkel Ridge (Central Arctic Ocean); M. Molari was benefited with the ERC advanced investigation grant ABYSS (294757) and with the JPIOcean (BMBF grant 03F0707A-G)
    ## 4 Microbial community from deep-sea non-buoyant hydrothermal plumes of the Gakkel Ridge (Central Arctic Ocean); M. Molari was benefited with the ERC advanced investigation grant ABYSS (294757) and with the JPIOcean (BMBF grant 03F0707A-G)
    ## 5 Microbial community from deep-sea non-buoyant hydrothermal plumes of the Gakkel Ridge (Central Arctic Ocean); M. Molari was benefited with the ERC advanced investigation grant ABYSS (294757) and with the JPIOcean (BMBF grant 03F0707A-G)
    ## 6 Microbial community from deep-sea non-buoyant hydrothermal plumes of the Gakkel Ridge (Central Arctic Ocean); M. Molari was benefited with the ERC advanced investigation grant ABYSS (294757) and with the JPIOcean (BMBF grant 03F0707A-G)
    ##            ReleaseDate          create_date version
    ## 1 2022-10-02T00:00:00Z 2022-10-09T03:53:00Z       1
    ## 2 2022-10-02T00:00:00Z 2022-10-09T03:53:00Z       1
    ## 3 2022-10-02T00:00:00Z 2022-10-09T03:53:00Z       1
    ## 4 2022-10-02T00:00:00Z 2022-10-09T03:53:00Z       1
    ## 5 2022-10-02T00:00:00Z 2022-10-09T03:53:00Z       1
    ## 6 2022-10-02T00:00:00Z 2022-10-09T03:53:00Z       1
    ##             sample_description   Sample.Name
    ## 1        PS101/177-1 Plume CTD SAMEA10418639
    ## 2        PS101/177-1 Plume CTD SAMEA10418640
    ## 3 PS101/159-1 Bottom water CTD SAMEA10418641
    ## 4  PS101/159-1 Below Plume CTD SAMEA10418642
    ## 5        PS101/159-1 Plume CTD SAMEA10418643
    ## 6        PS101/159-1 Plume CTD SAMEA10418644
    ##                                  Sample_name Sequencing_method SRA.Study
    ## 1 54438:51db5f48-99bc-4d05-a72d-d7e4511a82a6    Illumina MiSeq ERP132568
    ## 2 54437:51db5f48-99bc-4d05-a72d-d7e4511a82a6    Illumina MiSeq ERP132568
    ## 3 54436:51db5f48-99bc-4d05-a72d-d7e4511a82a6    Illumina MiSeq ERP132568
    ## 4 54435:51db5f48-99bc-4d05-a72d-d7e4511a82a6    Illumina MiSeq ERP132568
    ## 5 54434:51db5f48-99bc-4d05-a72d-d7e4511a82a6    Illumina MiSeq ERP132568
    ## 6 54433:51db5f48-99bc-4d05-a72d-d7e4511a82a6    Illumina MiSeq ERP132568
    ##   submitted_to_insdc                               Submitter_Id
    ## 1               true 54438:51db5f48-99bc-4d05-a72d-d7e4511a82a6
    ## 2               true 54437:51db5f48-99bc-4d05-a72d-d7e4511a82a6
    ## 3               true 54436:51db5f48-99bc-4d05-a72d-d7e4511a82a6
    ## 4               true 54435:51db5f48-99bc-4d05-a72d-d7e4511a82a6
    ## 5               true 54434:51db5f48-99bc-4d05-a72d-d7e4511a82a6
    ## 6               true 54433:51db5f48-99bc-4d05-a72d-d7e4511a82a6
    ##   water_environmental_package                                 pcr_primers
    ## 1                       water S-D-Bact-0341-b-S-17 / S-D-Bact-0785-a-A-21
    ## 2                       water S-D-Bact-0341-b-S-17 / S-D-Bact-0785-a-A-21
    ## 3                       water S-D-Bact-0341-b-S-17 / S-D-Bact-0785-a-A-21
    ## 4                       water S-D-Bact-0341-b-S-17 / S-D-Bact-0785-a-A-21
    ## 5                       water S-D-Bact-0341-b-S-17 / S-D-Bact-0785-a-A-21
    ## 6                       water S-D-Bact-0341-b-S-17 / S-D-Bact-0785-a-A-21
    ##   target_gene target_subfragment
    ## 1    16S rRNA              V3-V4
    ## 2    16S rRNA              V3-V4
    ## 3    16S rRNA              V3-V4
    ## 4    16S rRNA              V3-V4
    ## 5    16S rRNA              V3-V4
    ## 6    16S rRNA              V3-V4

``` r
samples.out <- rownames(seqtab.nochim)
samdf <- meta[match(samples.out, meta$Run), ]
rownames(samdf) <- samples.out
```

``` r
all(samples.out %in% meta$Run)  
```

    ## [1] TRUE

``` r
sum(is.na(samdf$Run))           
```

    ## [1] 0

Ces commandes permettent l’association des différents échantillons aux
métadonnées qui leur correspondent.

``` r
ps <- phyloseq(otu_table(seqtab.nochim, taxa_are_rows=FALSE),
               sample_data(samdf),
               tax_table(taxa))
ps <- prune_samples(sample_names(ps) != "ERR7132483", ps) # Remove mock sample
ps <- prune_samples(sample_names(ps) != "ERR7132492", ps)
ps <- prune_samples(sample_names(ps) != "ERR7132494", ps)
ps <- prune_samples(sample_names(ps) != "ERR7132495", ps)
ps <- prune_samples(sample_names(ps) != "ERR7132496", ps)
ps <- prune_samples(sample_names(ps) != "ERR7132509", ps)
ps <- prune_samples(sample_names(ps) != "ERR7132551", ps)
ps <- prune_samples(sample_names(ps) != "ERR7132552", ps)
ps <- prune_samples(sample_names(ps) != "ERR7132553", ps)
ps <- prune_samples(sample_names(ps) != "ERR7132554", ps)
ps <- prune_samples(sample_names(ps) != "ERR7132555", ps)
ps <- prune_samples(sample_names(ps) != "ERR7132556", ps)
```

Voici la liste des 12 échantillons retirés du jeu de données annoncés
plus tôt dans ce rapport.

``` r
dna <- Biostrings::DNAStringSet(taxa_names(ps))
names(dna) <- taxa_names(ps)
ps <- merge_phyloseq(ps, dna)
taxa_names(ps) <- paste0("ASV", seq(ntaxa(ps)))
ps
```

    ## phyloseq-class experiment-level object
    ## otu_table()   OTU Table:         [ 2500 taxa and 25 samples ]
    ## sample_data() Sample Data:       [ 25 samples by 57 sample variables ]
    ## tax_table()   Taxonomy Table:    [ 2500 taxa by 6 taxonomic ranks ]
    ## refseq()      DNAStringSet:      [ 2500 reference sequences ]

Cette commande permet de nommer les ASV de manière courte et stocke
chaque séquence dans l’objet “ps”.

``` r
sample_variables(ps)
```

    ##  [1] "Run"                                     
    ##  [2] "Assay.Type"                              
    ##  [3] "AvgSpotLen"                              
    ##  [4] "Bases"                                   
    ##  [5] "BioProject"                              
    ##  [6] "BioSample"                               
    ##  [7] "Broker_name"                             
    ##  [8] "Bytes"                                   
    ##  [9] "Center.Name"                             
    ## [10] "Collection_Date"                         
    ## [11] "Consent"                                 
    ## [12] "DATASTORE.filetype"                      
    ## [13] "DATASTORE.provider"                      
    ## [14] "DATASTORE.region"                        
    ## [15] "ENA.FIRST.PUBLIC..run."                  
    ## [16] "ena_first_public"                        
    ## [17] "ENA.LAST.UPDATE..run."                   
    ## [18] "ena_last_update"                         
    ## [19] "environment_.biome."                     
    ## [20] "environment_.feature."                   
    ## [21] "environment_.material."                  
    ## [22] "environmental_package"                   
    ## [23] "Experiment"                              
    ## [24] "external_id"                             
    ## [25] "geo_loc_name_country"                    
    ## [26] "geo_loc_name_country_continent"          
    ## [27] "geographic_location_.country_and.or_sea."
    ## [28] "Geographic_location_.depth."             
    ## [29] "geographic_location_.latitude."          
    ## [30] "geographic_location_.longitude."         
    ## [31] "INSDC_center_alias"                      
    ## [32] "INSDC_center_name"                       
    ## [33] "INSDC_first_public"                      
    ## [34] "INSDC_last_update"                       
    ## [35] "INSDC_status"                            
    ## [36] "Instrument"                              
    ## [37] "Investigation_type"                      
    ## [38] "LibraryLayout"                           
    ## [39] "LibrarySelection"                        
    ## [40] "LibrarySource"                           
    ## [41] "Organism"                                
    ## [42] "Platform"                                
    ## [43] "project_name"                            
    ## [44] "ReleaseDate"                             
    ## [45] "create_date"                             
    ## [46] "version"                                 
    ## [47] "sample_description"                      
    ## [48] "Sample.Name"                             
    ## [49] "Sample_name"                             
    ## [50] "Sequencing_method"                       
    ## [51] "SRA.Study"                               
    ## [52] "submitted_to_insdc"                      
    ## [53] "Submitter_Id"                            
    ## [54] "water_environmental_package"             
    ## [55] "pcr_primers"                             
    ## [56] "target_gene"                             
    ## [57] "target_subfragment"

``` r
head(data.frame(sample_data(ps)))
```

    ##                   Run Assay.Type AvgSpotLen    Bases BioProject     BioSample
    ## ERR7132482 ERR7132482   AMPLICON        500 28202091 PRJEB48226 SAMEA10418639
    ## ERR7132484 ERR7132484   AMPLICON        460 45482971 PRJEB48226 SAMEA10418641
    ## ERR7132485 ERR7132485   AMPLICON        439 36275655 PRJEB48226 SAMEA10418642
    ## ERR7132486 ERR7132486   AMPLICON        464 46674981 PRJEB48226 SAMEA10418643
    ## ERR7132487 ERR7132487   AMPLICON        453 47403324 PRJEB48226 SAMEA10418644
    ## ERR7132488 ERR7132488   AMPLICON        402 24598249 PRJEB48226 SAMEA10418645
    ##                                              Broker_name    Bytes
    ## ERR7132482 German Federation for Biological Data (GFBio) 16052864
    ## ERR7132484 German Federation for Biological Data (GFBio) 26690872
    ## ERR7132485 German Federation for Biological Data (GFBio) 21732119
    ## ERR7132486 German Federation for Biological Data (GFBio) 27146332
    ## ERR7132487 German Federation for Biological Data (GFBio) 28079685
    ## ERR7132488 German Federation for Biological Data (GFBio) 15556771
    ##                                             Center.Name Collection_Date Consent
    ## ERR7132482 MAX PLANCK INSTITUTE FOR MARINE MICROBIOLOGY      2016-03-10  public
    ## ERR7132484 MAX PLANCK INSTITUTE FOR MARINE MICROBIOLOGY      2016-09-28  public
    ## ERR7132485 MAX PLANCK INSTITUTE FOR MARINE MICROBIOLOGY      2016-09-28  public
    ## ERR7132486 MAX PLANCK INSTITUTE FOR MARINE MICROBIOLOGY      2016-09-28  public
    ## ERR7132487 MAX PLANCK INSTITUTE FOR MARINE MICROBIOLOGY      2016-09-28  public
    ## ERR7132488 MAX PLANCK INSTITUTE FOR MARINE MICROBIOLOGY      2016-09-28  public
    ##            DATASTORE.filetype DATASTORE.provider
    ## ERR7132482   run.zq,fastq,sra         gs,ncbi,s3
    ## ERR7132484   sra,run.zq,fastq         gs,s3,ncbi
    ## ERR7132485   fastq,run.zq,sra         gs,s3,ncbi
    ## ERR7132486   run.zq,fastq,sra         ncbi,gs,s3
    ## ERR7132487   run.zq,sra,fastq         gs,s3,ncbi
    ## ERR7132488   fastq,sra,run.zq         gs,s3,ncbi
    ##                                DATASTORE.region ENA.FIRST.PUBLIC..run.
    ## ERR7132482 gs.us-east1,ncbi.public,s3.us-east-1             2022-10-02
    ## ERR7132484 ncbi.public,s3.us-east-1,gs.us-east1             2022-10-02
    ## ERR7132485 s3.us-east-1,gs.us-east1,ncbi.public             2022-10-02
    ## ERR7132486 s3.us-east-1,ncbi.public,gs.us-east1             2022-10-02
    ## ERR7132487 gs.us-east1,s3.us-east-1,ncbi.public             2022-10-02
    ## ERR7132488 ncbi.public,gs.us-east1,s3.us-east-1             2022-10-02
    ##            ena_first_public ENA.LAST.UPDATE..run. ena_last_update
    ## ERR7132482       2022-08-30            2022-10-02      2022-08-30
    ## ERR7132484       2022-08-30            2022-10-02      2022-08-30
    ## ERR7132485       2022-08-30            2022-10-02      2022-08-30
    ## ERR7132486       2022-08-30            2022-10-02      2022-08-30
    ## ERR7132487       2022-08-30            2022-10-02      2022-08-30
    ## ERR7132488       2022-08-30            2022-10-02      2022-08-30
    ##                                         environment_.biome.
    ## ERR7132482 oceanic abissopelagic zone biome [ENVO:01000038]
    ## ERR7132484 oceanic abissopelagic zone biome [ENVO:01000038]
    ## ERR7132485 oceanic abissopelagic zone biome [ENVO:01000038]
    ## ERR7132486 oceanic abissopelagic zone biome [ENVO:01000038]
    ## ERR7132487 oceanic abissopelagic zone biome [ENVO:01000038]
    ## ERR7132488 oceanic abissopelagic zone biome [ENVO:01000038]
    ##                         environment_.feature.    environment_.material.
    ## ERR7132482 hydrothermal plume [ENVO:01000130] sea water [ENVO:00002149]
    ## ERR7132484 hydrothermal plume [ENVO:01000130] sea water [ENVO:00002149]
    ## ERR7132485 hydrothermal plume [ENVO:01000130] sea water [ENVO:00002149]
    ## ERR7132486 hydrothermal plume [ENVO:01000130] sea water [ENVO:00002149]
    ## ERR7132487 hydrothermal plume [ENVO:01000130] sea water [ENVO:00002149]
    ## ERR7132488 hydrothermal plume [ENVO:01000130] sea water [ENVO:00002149]
    ##            environmental_package Experiment   external_id geo_loc_name_country
    ## ERR7132482                 water ERX6699921 SAMEA10418639         uncalculated
    ## ERR7132484                 water ERX6699923 SAMEA10418641         uncalculated
    ## ERR7132485                 water ERX6699924 SAMEA10418642         uncalculated
    ## ERR7132486                 water ERX6699925 SAMEA10418643         uncalculated
    ## ERR7132487                 water ERX6699926 SAMEA10418644         uncalculated
    ## ERR7132488                 water ERX6699927 SAMEA10418645         uncalculated
    ##            geo_loc_name_country_continent
    ## ERR7132482                   uncalculated
    ## ERR7132484                   uncalculated
    ## ERR7132485                   uncalculated
    ## ERR7132486                   uncalculated
    ## ERR7132487                   uncalculated
    ## ERR7132488                   uncalculated
    ##            geographic_location_.country_and.or_sea. Geographic_location_.depth.
    ## ERR7132482                             Arctic Ocean                        2666
    ## ERR7132484                             Arctic Ocean                        3150
    ## ERR7132485                             Arctic Ocean                        3006
    ## ERR7132486                             Arctic Ocean                        2846
    ## ERR7132487                             Arctic Ocean                        2827
    ## ERR7132488                             Arctic Ocean                        2653
    ##            geographic_location_.latitude. geographic_location_.longitude.
    ## ERR7132482                         86.955                          55.679
    ## ERR7132484                         86.948                          55.855
    ## ERR7132485                         86.951                          55.907
    ## ERR7132486                         86.955                          55.957
    ## ERR7132487                         86.954                          55.941
    ## ERR7132488                         86.952                          55.919
    ##                                      INSDC_center_alias
    ## ERR7132482 Max Planck Institute for Marine Microbiology
    ## ERR7132484 Max Planck Institute for Marine Microbiology
    ## ERR7132485 Max Planck Institute for Marine Microbiology
    ## ERR7132486 Max Planck Institute for Marine Microbiology
    ## ERR7132487 Max Planck Institute for Marine Microbiology
    ## ERR7132488 Max Planck Institute for Marine Microbiology
    ##                                       INSDC_center_name   INSDC_first_public
    ## ERR7132482 Max Planck Institute for Marine Microbiology 2022-08-30T00:12:31Z
    ## ERR7132484 Max Planck Institute for Marine Microbiology 2022-08-30T00:12:31Z
    ## ERR7132485 Max Planck Institute for Marine Microbiology 2022-08-30T00:12:31Z
    ## ERR7132486 Max Planck Institute for Marine Microbiology 2022-08-30T00:12:31Z
    ## ERR7132487 Max Planck Institute for Marine Microbiology 2022-08-30T00:12:31Z
    ## ERR7132488 Max Planck Institute for Marine Microbiology 2022-08-30T00:12:31Z
    ##               INSDC_last_update INSDC_status     Instrument Investigation_type
    ## ERR7132482 2022-08-30T00:12:31Z       public Illumina MiSeq     mimarks-survey
    ## ERR7132484 2022-08-30T00:12:31Z       public Illumina MiSeq     mimarks-survey
    ## ERR7132485 2022-08-30T00:12:31Z       public Illumina MiSeq     mimarks-survey
    ## ERR7132486 2022-08-30T00:12:31Z       public Illumina MiSeq     mimarks-survey
    ## ERR7132487 2022-08-30T00:12:31Z       public Illumina MiSeq     mimarks-survey
    ## ERR7132488 2022-08-30T00:12:31Z       public Illumina MiSeq     mimarks-survey
    ##            LibraryLayout LibrarySelection LibrarySource            Organism
    ## ERR7132482        PAIRED              PCR   METAGENOMIC sediment metagenome
    ## ERR7132484        PAIRED              PCR   METAGENOMIC sediment metagenome
    ## ERR7132485        PAIRED              PCR   METAGENOMIC sediment metagenome
    ## ERR7132486        PAIRED              PCR   METAGENOMIC sediment metagenome
    ## ERR7132487        PAIRED              PCR   METAGENOMIC sediment metagenome
    ## ERR7132488        PAIRED              PCR   METAGENOMIC sediment metagenome
    ##            Platform
    ## ERR7132482 ILLUMINA
    ## ERR7132484 ILLUMINA
    ## ERR7132485 ILLUMINA
    ## ERR7132486 ILLUMINA
    ## ERR7132487 ILLUMINA
    ## ERR7132488 ILLUMINA
    ##                                                                                                                                                                                                                                            project_name
    ## ERR7132482 Microbial community from deep-sea non-buoyant hydrothermal plumes of the Gakkel Ridge (Central Arctic Ocean); M. Molari was benefited with the ERC advanced investigation grant ABYSS (294757) and with the JPIOcean (BMBF grant 03F0707A-G)
    ## ERR7132484 Microbial community from deep-sea non-buoyant hydrothermal plumes of the Gakkel Ridge (Central Arctic Ocean); M. Molari was benefited with the ERC advanced investigation grant ABYSS (294757) and with the JPIOcean (BMBF grant 03F0707A-G)
    ## ERR7132485 Microbial community from deep-sea non-buoyant hydrothermal plumes of the Gakkel Ridge (Central Arctic Ocean); M. Molari was benefited with the ERC advanced investigation grant ABYSS (294757) and with the JPIOcean (BMBF grant 03F0707A-G)
    ## ERR7132486 Microbial community from deep-sea non-buoyant hydrothermal plumes of the Gakkel Ridge (Central Arctic Ocean); M. Molari was benefited with the ERC advanced investigation grant ABYSS (294757) and with the JPIOcean (BMBF grant 03F0707A-G)
    ## ERR7132487 Microbial community from deep-sea non-buoyant hydrothermal plumes of the Gakkel Ridge (Central Arctic Ocean); M. Molari was benefited with the ERC advanced investigation grant ABYSS (294757) and with the JPIOcean (BMBF grant 03F0707A-G)
    ## ERR7132488 Microbial community from deep-sea non-buoyant hydrothermal plumes of the Gakkel Ridge (Central Arctic Ocean); M. Molari was benefited with the ERC advanced investigation grant ABYSS (294757) and with the JPIOcean (BMBF grant 03F0707A-G)
    ##                     ReleaseDate          create_date version
    ## ERR7132482 2022-10-02T00:00:00Z 2022-10-09T03:53:00Z       1
    ## ERR7132484 2022-10-02T00:00:00Z 2022-10-09T03:53:00Z       1
    ## ERR7132485 2022-10-02T00:00:00Z 2022-10-09T03:53:00Z       1
    ## ERR7132486 2022-10-02T00:00:00Z 2022-10-09T03:53:00Z       1
    ## ERR7132487 2022-10-02T00:00:00Z 2022-10-09T03:53:00Z       1
    ## ERR7132488 2022-10-02T00:00:00Z 2022-10-09T03:53:00Z       1
    ##                      sample_description   Sample.Name
    ## ERR7132482        PS101/177-1 Plume CTD SAMEA10418639
    ## ERR7132484 PS101/159-1 Bottom water CTD SAMEA10418641
    ## ERR7132485  PS101/159-1 Below Plume CTD SAMEA10418642
    ## ERR7132486        PS101/159-1 Plume CTD SAMEA10418643
    ## ERR7132487        PS101/159-1 Plume CTD SAMEA10418644
    ## ERR7132488        PS101/159-1 Plume CTD SAMEA10418645
    ##                                           Sample_name Sequencing_method
    ## ERR7132482 54438:51db5f48-99bc-4d05-a72d-d7e4511a82a6    Illumina MiSeq
    ## ERR7132484 54436:51db5f48-99bc-4d05-a72d-d7e4511a82a6    Illumina MiSeq
    ## ERR7132485 54435:51db5f48-99bc-4d05-a72d-d7e4511a82a6    Illumina MiSeq
    ## ERR7132486 54434:51db5f48-99bc-4d05-a72d-d7e4511a82a6    Illumina MiSeq
    ## ERR7132487 54433:51db5f48-99bc-4d05-a72d-d7e4511a82a6    Illumina MiSeq
    ## ERR7132488 54432:51db5f48-99bc-4d05-a72d-d7e4511a82a6    Illumina MiSeq
    ##            SRA.Study submitted_to_insdc
    ## ERR7132482 ERP132568               true
    ## ERR7132484 ERP132568               true
    ## ERR7132485 ERP132568               true
    ## ERR7132486 ERP132568               true
    ## ERR7132487 ERP132568               true
    ## ERR7132488 ERP132568               true
    ##                                          Submitter_Id
    ## ERR7132482 54438:51db5f48-99bc-4d05-a72d-d7e4511a82a6
    ## ERR7132484 54436:51db5f48-99bc-4d05-a72d-d7e4511a82a6
    ## ERR7132485 54435:51db5f48-99bc-4d05-a72d-d7e4511a82a6
    ## ERR7132486 54434:51db5f48-99bc-4d05-a72d-d7e4511a82a6
    ## ERR7132487 54433:51db5f48-99bc-4d05-a72d-d7e4511a82a6
    ## ERR7132488 54432:51db5f48-99bc-4d05-a72d-d7e4511a82a6
    ##            water_environmental_package
    ## ERR7132482                       water
    ## ERR7132484                       water
    ## ERR7132485                       water
    ## ERR7132486                       water
    ## ERR7132487                       water
    ## ERR7132488                       water
    ##                                            pcr_primers target_gene
    ## ERR7132482 S-D-Bact-0341-b-S-17 / S-D-Bact-0785-a-A-21    16S rRNA
    ## ERR7132484 S-D-Bact-0341-b-S-17 / S-D-Bact-0785-a-A-21    16S rRNA
    ## ERR7132485 S-D-Bact-0341-b-S-17 / S-D-Bact-0785-a-A-21    16S rRNA
    ## ERR7132486 S-D-Bact-0341-b-S-17 / S-D-Bact-0785-a-A-21    16S rRNA
    ## ERR7132487 S-D-Bact-0341-b-S-17 / S-D-Bact-0785-a-A-21    16S rRNA
    ## ERR7132488 S-D-Bact-0341-b-S-17 / S-D-Bact-0785-a-A-21    16S rRNA
    ##            target_subfragment
    ## ERR7132482              V3-V4
    ## ERR7132484              V3-V4
    ## ERR7132485              V3-V4
    ## ERR7132486              V3-V4
    ## ERR7132487              V3-V4
    ## ERR7132488              V3-V4

``` r
colnames(sample_data(ps))[6:32]
```

    ##  [1] "BioSample"                               
    ##  [2] "Broker_name"                             
    ##  [3] "Bytes"                                   
    ##  [4] "Center.Name"                             
    ##  [5] "Collection_Date"                         
    ##  [6] "Consent"                                 
    ##  [7] "DATASTORE.filetype"                      
    ##  [8] "DATASTORE.provider"                      
    ##  [9] "DATASTORE.region"                        
    ## [10] "ENA.FIRST.PUBLIC..run."                  
    ## [11] "ena_first_public"                        
    ## [12] "ENA.LAST.UPDATE..run."                   
    ## [13] "ena_last_update"                         
    ## [14] "environment_.biome."                     
    ## [15] "environment_.feature."                   
    ## [16] "environment_.material."                  
    ## [17] "environmental_package"                   
    ## [18] "Experiment"                              
    ## [19] "external_id"                             
    ## [20] "geo_loc_name_country"                    
    ## [21] "geo_loc_name_country_continent"          
    ## [22] "geographic_location_.country_and.or_sea."
    ## [23] "Geographic_location_.depth."             
    ## [24] "geographic_location_.latitude."          
    ## [25] "geographic_location_.longitude."         
    ## [26] "INSDC_center_alias"                      
    ## [27] "INSDC_center_name"

``` r
unique(sample_data(ps)$sample_description)
```

    ##  [1] "PS101/177-1 Plume CTD"            "PS101/159-1 Bottom water CTD"    
    ##  [3] "PS101/159-1 Below Plume CTD"      "PS101/159-1 Plume CTD"           
    ##  [5] "PS101/159-1 Above Plume CTD"      "PS101/139-1 Bottom water CTD"    
    ##  [7] "PS101/139-1 Plume CTD"            "PS86/74-1 External Reference CTD"
    ##  [9] "PS86/69-1 Plume CTD"              "PS86/69-1 Above Plume CTD"       
    ## [11] "PS86/66-1 Bottom water CTD"       "PS86/66-1 Plume CTD"             
    ## [13] "PS86/66-1 Above Plume CTD"        "PS86/57-1 Below Plume CTD"       
    ## [15] "PS86/57-1 Plume CTD"              "PS86/57-1 Above Plume CTD"       
    ## [17] "PS86/55-1 Bottom water CTD"       "PS86/55-1 Plume CTD"             
    ## [19] "PS86/52-1 Internal Reference CTD" "PS86/23-1 Bottom water CTD"      
    ## [21] "PS86/23-1 Plume CTD"

``` r
unique(sample_data(ps)$Sample_name)
```

    ##  [1] "54438:51db5f48-99bc-4d05-a72d-d7e4511a82a6"
    ##  [2] "54436:51db5f48-99bc-4d05-a72d-d7e4511a82a6"
    ##  [3] "54435:51db5f48-99bc-4d05-a72d-d7e4511a82a6"
    ##  [4] "54434:51db5f48-99bc-4d05-a72d-d7e4511a82a6"
    ##  [5] "54433:51db5f48-99bc-4d05-a72d-d7e4511a82a6"
    ##  [6] "54432:51db5f48-99bc-4d05-a72d-d7e4511a82a6"
    ##  [7] "54431:51db5f48-99bc-4d05-a72d-d7e4511a82a6"
    ##  [8] "54430:51db5f48-99bc-4d05-a72d-d7e4511a82a6"
    ##  [9] "54429:51db5f48-99bc-4d05-a72d-d7e4511a82a6"
    ## [10] "54427:51db5f48-99bc-4d05-a72d-d7e4511a82a6"
    ## [11] "54423:51db5f48-99bc-4d05-a72d-d7e4511a82a6"
    ## [12] "54422:51db5f48-99bc-4d05-a72d-d7e4511a82a6"
    ## [13] "54421:51db5f48-99bc-4d05-a72d-d7e4511a82a6"
    ## [14] "54420:51db5f48-99bc-4d05-a72d-d7e4511a82a6"
    ## [15] "54419:51db5f48-99bc-4d05-a72d-d7e4511a82a6"
    ## [16] "54418:51db5f48-99bc-4d05-a72d-d7e4511a82a6"
    ## [17] "54417:51db5f48-99bc-4d05-a72d-d7e4511a82a6"
    ## [18] "54416:51db5f48-99bc-4d05-a72d-d7e4511a82a6"
    ## [19] "54415:51db5f48-99bc-4d05-a72d-d7e4511a82a6"
    ## [20] "54414:51db5f48-99bc-4d05-a72d-d7e4511a82a6"
    ## [21] "54413:51db5f48-99bc-4d05-a72d-d7e4511a82a6"
    ## [22] "54412:51db5f48-99bc-4d05-a72d-d7e4511a82a6"
    ## [23] "54410:51db5f48-99bc-4d05-a72d-d7e4511a82a6"
    ## [24] "54409:51db5f48-99bc-4d05-a72d-d7e4511a82a6"
    ## [25] "54408:51db5f48-99bc-4d05-a72d-d7e4511a82a6"

Cela permet d’analyser les métadonnées et de repérer les variables que
nous pouvons utiliser pour comparer les différents sites entre eux.

``` r
sd <- data.frame(sample_data(ps))

sd$Site <- ifelse(grepl("PS101", sd$sample_description), "Polaris", "Aurora")

sd$Type_eau <- ifelse(grepl("Above Plume", sd$sample_description), "Above plume",
               ifelse(grepl("Below Plume", sd$sample_description), "Below plume",
               ifelse(grepl("Plume", sd$sample_description), "Plume",
               ifelse(grepl("Bottom water", sd$sample_description), "Bottom water",
               ifelse(grepl("Reference", sd$sample_description), "Reference", NA)))))

sd$Type_eau <- factor(sd$Type_eau,
                      levels = c("Reference", "Above plume", "Plume", "Below plume", "Bottom water"))

sample_data(ps) <- sample_data(sd)

table(sd$Site, sd$Type_eau, useNA = "ifany")
```

    ##          
    ##           Reference Above plume Plume Below plume Bottom water
    ##   Aurora          3           3     5           1            3
    ##   Polaris         0           1     6           1            2

On crée deux types de variables : - site : qui correspond à Polaris ou
Aurora - type d’eau : pour comparer les différentes zones de prélèvement
de l’eau. Les auteurs ont réalisé des prélèvements au-dessus, en dessous
et dans les panaches tout en prenant de l’eau de fond.

L’utilisation de ces deux variables permet de faire correspondre nos
figures avec certaines figures de l’article et donc de pouvoir réaliser
une comparaison entre elles.

# Diversité Alpha

``` r
plot_richness(ps, x = "Type_eau", measures = c("Shannon", "Simpson"), color = "Site")
```

    ## Warning: `aes_string()` was deprecated in ggplot2 3.0.0.
    ## ℹ Please use tidy evaluation idioms with `aes()`.
    ## ℹ See also `vignette("ggplot2-in-packages")` for more information.
    ## ℹ The deprecated feature was likely used in the phyloseq package.
    ##   Please report the issue at <https://github.com/joey711/phyloseq/issues>.
    ## This warning is displayed once per session.
    ## Call `lifecycle::last_lifecycle_warnings()` to see where this warning was
    ## generated.

![](analyse-article-test_files/figure-gfm/unnamed-chunk-37-1.png)<!-- -->

La diversité alpha permet d’observer la diversité au sein des
échantillons. L’indice de Shannon et de Simpson réalise cela en
regardant la richesse et l’équitabilité des échantillons.

Les deux indices sont bas pour les deux sites, le panache correspond au
“Plume”. Dans le cas de Polaris l’indice de Shannon va jusqu’aux
alentours de 2 et entre 2 et 3 pour Aurora contre 4 à 5 pour la plupart
des autres types d’eau. Quand on regarde l’indice de Simpson on peut
voir que les résultats sont aussi bas pour le site Polaris, cela descend
jusqu’à environ 0,6 et c’est à environ 0,75 pour Aurora, contre
quasiment 1 pour les autres types d’eau.

Cela signifie qu’un petit nombre de taxons domine la communauté. Ce qui
est cohérent avec l’article où nous avons vu que SUP05 et Sulfurimonas
dominent les deux sites.

Il est à noter que cette analyse est réalisée sur un faible nombre
d’échantillons et qu’il n’y a pas de test statistique réalisé
contrairement à l’article où ils ont utilisé une ANOVA ou un test de
Kruskal-Wallis.

# Ordination

``` r
ps.prop <- transform_sample_counts(ps, function(otu) otu/sum(otu))
```

``` r
ord.nmds.bray <- ordinate(ps.prop, method="NMDS", distance="bray")
```

    ## Run 0 stress 0.1170843 
    ## Run 1 stress 0.151093 
    ## Run 2 stress 0.1510929 
    ## Run 3 stress 0.1170843 
    ## ... New best solution
    ## ... Procrustes: rmse 9.993068e-05  max resid 0.0003783692 
    ## ... Similar to previous best
    ## Run 4 stress 0.1170843 
    ## ... Procrustes: rmse 4.410778e-05  max resid 0.0001620977 
    ## ... Similar to previous best
    ## Run 5 stress 0.1170843 
    ## ... Procrustes: rmse 0.0001006745  max resid 0.0003786944 
    ## ... Similar to previous best
    ## Run 6 stress 0.1170843 
    ## ... New best solution
    ## ... Procrustes: rmse 3.548642e-05  max resid 0.0001352129 
    ## ... Similar to previous best
    ## Run 7 stress 0.1170843 
    ## ... Procrustes: rmse 5.452801e-05  max resid 0.000199171 
    ## ... Similar to previous best
    ## Run 8 stress 0.1170843 
    ## ... Procrustes: rmse 6.216708e-05  max resid 0.0002296041 
    ## ... Similar to previous best
    ## Run 9 stress 0.1170843 
    ## ... New best solution
    ## ... Procrustes: rmse 6.536901e-06  max resid 1.516753e-05 
    ## ... Similar to previous best
    ## Run 10 stress 0.1599815 
    ## Run 11 stress 0.1170843 
    ## ... New best solution
    ## ... Procrustes: rmse 6.407574e-06  max resid 2.077638e-05 
    ## ... Similar to previous best
    ## Run 12 stress 0.1599813 
    ## Run 13 stress 0.1513259 
    ## Run 14 stress 0.1170843 
    ## ... Procrustes: rmse 2.057877e-05  max resid 7.743733e-05 
    ## ... Similar to previous best
    ## Run 15 stress 0.1513259 
    ## Run 16 stress 0.1492368 
    ## Run 17 stress 0.1513259 
    ## Run 18 stress 0.1170843 
    ## ... New best solution
    ## ... Procrustes: rmse 3.861163e-06  max resid 9.736418e-06 
    ## ... Similar to previous best
    ## Run 19 stress 0.1528078 
    ## Run 20 stress 0.1795193 
    ## *** Best solution repeated 1 times

On vient calculer la distance de “Bray-Curtis” entre tous les
échantillons. Pour ensuite les projeter en deux dimensions. Deux
échantillons proches sur le graphique ont une communauté proche.

``` r
plot_ordination(ps.prop, ord.nmds.bray, color = "Type_eau", shape = "Site", title = "Bray NMDS")
```

![](analyse-article-test_files/figure-gfm/unnamed-chunk-40-1.png)<!-- -->
On peut voir que les échantillons se séparent en fonction des sites. À
droite on va avoir ceux d’Aurora et à gauche ceux de Polaris. Les
communautés des deux sites sont donc différentes. Au site Polaris, les
échantillons du panache sont séparés du reste, il y a une communauté
très spécifique. À Aurora, les échantillons du panache sont plus proches
des autres types d’eau que sur le site Polaris.

Les auteurs de l’article ont aussi eu cette conclusion. Cela suggère que
les eaux de fond sont mélangées avec du fluide des sources
hydrothermales.

# Bar plot

``` r
top20 <- names(sort(taxa_sums(ps), decreasing = TRUE))[1:20]
ps.top20 <- transform_sample_counts(ps, function(OTU) OTU / sum(OTU))
ps.top20 <- prune_taxa(top20, ps.top20)

plot_bar(ps.top20, x = "Type_eau", fill = "Family") +
  facet_wrap(~Site, scales = "free_x")
```

![](analyse-article-test_files/figure-gfm/unnamed-chunk-41-1.png)<!-- -->
Ce graphe permet d’observer la répartition des 20 ASV les plus
abondants. Malheureusement il n’est pas très lisible, d’où le code
suivant :

``` r
library(dplyr)
```

    ## 
    ## Attaching package: 'dplyr'

    ## The following objects are masked from 'package:Biostrings':
    ## 
    ##     collapse, intersect, setdiff, setequal, union

    ## The following object is masked from 'package:Seqinfo':
    ## 
    ##     intersect

    ## The following object is masked from 'package:XVector':
    ## 
    ##     slice

    ## The following objects are masked from 'package:IRanges':
    ## 
    ##     collapse, desc, intersect, setdiff, slice, union

    ## The following objects are masked from 'package:S4Vectors':
    ## 
    ##     first, intersect, rename, setdiff, setequal, union

    ## The following objects are masked from 'package:BiocGenerics':
    ## 
    ##     combine, intersect, setdiff, setequal, union

    ## The following object is masked from 'package:generics':
    ## 
    ##     explain

    ## The following objects are masked from 'package:stats':
    ## 
    ##     filter, lag

    ## The following objects are masked from 'package:base':
    ## 
    ##     intersect, setdiff, setequal, union

``` r
library(RColorBrewer)

ps.genus <- tax_glom(ps, taxrank = "Genus", NArm = FALSE)
ps.genus <- transform_sample_counts(ps.genus, function(x) x / sum(x))

df <- psmelt(ps.genus)
df$Genus[is.na(df$Genus)] <- "Non classé"

top <- df %>%
  group_by(Genus) %>%
  summarise(m = mean(Abundance)) %>%
  arrange(desc(m)) %>%
  slice_head(n = 11) %>%
  pull(Genus)

df$Genus2 <- ifelse(df$Genus %in% top, df$Genus, "Autres")
df$Genus2 <- factor(df$Genus2, levels = c(top, "Autres"))

df_mean <- df %>%
  group_by(Site, Type_eau, Sample, Genus2) %>%
  summarise(Abundance = sum(Abundance), .groups = "drop") %>%
  group_by(Site, Type_eau, Genus2) %>%
  summarise(Abundance = mean(Abundance), .groups = "drop")

cols <- c(brewer.pal(11, "Paired"), "grey70")
names(cols) <- levels(df$Genus2)


ggplot(df_mean, aes(x = Type_eau, y = Abundance * 100, fill = Genus2)) +
  geom_col(width = 0.8) +
  facet_wrap(~Site, scales = "free_x") +
  scale_fill_manual(values = cols, name = "Genre") +
  labs(x = NULL, y = "Abondance relative moyenne (%)") +
  theme_bw(base_size = 12) +
  theme(axis.text.x = element_text(angle = 45, hjust = 1),
        panel.grid.major.x = element_blank(),
        strip.background = element_rect(fill = "grey90"))
```

![](analyse-article-test_files/figure-gfm/unnamed-chunk-42-1.png)<!-- -->
Dans ce graphique, les ASV sont regroupés par genre puis toutes celles
du même genre sont additionnées. Pour par la suite être converties en
pourcentage.

Avec ce graphique, ce sont les 11 genres les plus abondants qui vont
être identifiés, les autres genres seront dans la catégorie “autres”,
cela permet une lecture plus facile du graphique. Puis l’abondance de
chaque type d’échantillon est calculée en fonction du type d’eau pour
les deux sites étudiés.

Ce graphique permet de faire les conclusions suivantes. Le site Polaris
est dominé par SUP05 tandis qu’à Aurora le panache est dominé par
Sulfurimonas. Ces conclusions rentrent en cohérence avec celles de
l’article. Cette différence de dominance est expliquée dans l’article
grâce à la chimie. À Polaris, le sulfure est libre et va être utilisé
par SUP05 tandis que sur le site Aurora c’est majoritairement de
l’hydrogène qui va être utilisé par Sulfurimonas.
