- scCATCH is compatible in windows, linuxs and Mac.

### [1] Windows 10, R 3.6.1, by source package --working
```
> install.packages("D:/github_repo/scCATCH_2.0.tar.gz", repos = NULL, type = "source")
* installing *source* package 'scCATCH' ...
** using staged installation
** R
** data
*** moving datasets to lazyload DB
Registered S3 method overwritten by 'R.oo':
  method        from       
  throw.default R.methodsS3
** inst
** byte-compile and prepare package for lazy loading
Warning: replacing previous import 'Matrix::cov2cor' by 'stats::cov2cor' when loading 'scCATCH'
Warning: replacing previous import 'Matrix::toeplitz' by 'stats::toeplitz' when loading 'scCATCH'
Warning: replacing previous import 'Matrix::update' by 'stats::update' when loading 'scCATCH'
** help
*** installing help indices
  converting help for package 'scCATCH'
    finding HTML links ... 好了
    findmarkergenes                         html  
    mouse_kidney_203_Seurat                 html  
    scCATCH                                 html  
** building package indices
** installing vignettes
** testing if installed package can be loaded from temporary location
*** arch - i386
Warning: replacing previous import 'Matrix::toeplitz' by 'stats::toeplitz' when loading 'scCATCH'
Warning: replacing previous import 'Matrix::update' by 'stats::update' when loading 'scCATCH'
Warning: replacing previous import 'Matrix::cov2cor' by 'stats::cov2cor' when loading 'scCATCH'
*** arch - x64
Warning: replacing previous import 'Matrix::cov2cor' by 'stats::cov2cor' when loading 'scCATCH'
Warning: replacing previous import 'Matrix::toeplitz' by 'stats::toeplitz' when loading 'scCATCH'
Warning: replacing previous import 'Matrix::update' by 'stats::update' when loading 'scCATCH'
** testing if installed package can be loaded from final location
*** arch - i386
Warning: replacing previous import 'Matrix::toeplitz' by 'stats::toeplitz' when loading 'scCATCH'
Warning: replacing previous import 'Matrix::update' by 'stats::update' when loading 'scCATCH'
Warning: replacing previous import 'Matrix::cov2cor' by 'stats::cov2cor' when loading 'scCATCH'
*** arch - x64
Warning: replacing previous import 'Matrix::cov2cor' by 'stats::cov2cor' when loading 'scCATCH'
Warning: replacing previous import 'Matrix::toeplitz' by 'stats::toeplitz' when loading 'scCATCH'
Warning: replacing previous import 'Matrix::update' by 'stats::update' when loading 'scCATCH'
** testing if installed package keeps a record of temporary installation path
* DONE (scCATCH)
Making 'packages.html' ... 好了
```

### [2] Windows 10, R 3.6.1, by devtools --working
```
> devtools::install_github('ZJUFanLab/scCATCH')
Downloading GitHub repo ZJUFanLab/scCATCH@master
These packages have more recent versions available.
Which would you like to update?

 1: All                                         
 2: CRAN packages only                          
 3: None                                        
 4: Seurat       (3.1.0     -> 3.1.5    ) [CRAN]
 5: data.table   (1.12.2    -> 1.12.8   ) [CRAN]
 6: ape          (5.3       -> 5.4      ) [CRAN]
 7: fitdistrplus (1.0-14    -> 1.1-1    ) [CRAN]
 8: future       (1.14.0    -> 1.17.0   ) [CRAN]
 9: future.apply (1.3.0     -> 1.5.0    ) [CRAN]
10: ggplot2      (3.2.0     -> 3.3.1    ) [CRAN]
11: ggrepel      (0.8.1     -> 0.8.2    ) [CRAN]
12: ggridges     (0.5.1     -> 0.5.2    ) [CRAN]
13: igraph       (1.2.4.1   -> 1.2.5    ) [CRAN]
14: leiden       (0.3.1     -> 0.3.3    ) [CRAN]
15: pbapply      (1.4-1     -> 1.4-2    ) [CRAN]
16: plotly       (4.9.0     -> 4.9.2.1  ) [CRAN]
17: Rcpp         (1.0.2     -> 1.0.4.6  ) [CRAN]
18: RcppAnnoy    (0.0.12    -> 0.0.16   ) [CRAN]
19: reticulate   (1.13      -> 1.16     ) [CRAN]
20: rlang        (0.4.0     -> 0.4.6    ) [CRAN]
21: ROCR         (1.0-7     -> 1.0-11   ) [CRAN]
22: rsvd         (1.0.2     -> 1.0.3    ) [CRAN]
23: scales       (1.0.0     -> 1.1.1    ) [CRAN]
24: sctransform  (0.2.0     -> 0.2.1    ) [CRAN]
25: uwot         (0.1.3     -> 0.1.8    ) [CRAN]
26: RcppEigen    (0.3.3.5.0 -> 0.3.3.7.0) [CRAN]
27: RcppProgress (0.4.1     -> 0.4.2    ) [CRAN]
28: digest       (0.6.20    -> 0.6.25   ) [CRAN]
29: glue         (1.3.1     -> 1.4.1    ) [CRAN]
30: isoband      (0.2.0     -> 0.2.1    ) [CRAN]
31: tibble       (2.1.3     -> 3.0.1    ) [CRAN]
32: withr        (2.1.2     -> 2.2.0    ) [CRAN]
33: farver       (2.0.1     -> 2.0.3    ) [CRAN]
34: R6           (2.4.0     -> 2.4.1    ) [CRAN]
35: testthat     (2.2.1     -> 2.3.2    ) [CRAN]
36: cli          (1.1.0     -> 2.0.2    ) [CRAN]
37: ellipsis     (0.2.0.1   -> 0.3.1    ) [CRAN]
38: fansi        (0.4.0     -> 0.4.1    ) [CRAN]
39: pillar       (1.4.2     -> 1.4.4    ) [CRAN]
40: pkgconfig    (2.0.2     -> 2.0.3    ) [CRAN]
41: vctrs        (0.2.0     -> 0.3.1    ) [CRAN]
42: pkgload      (1.0.2     -> 1.1.0    ) [CRAN]
43: pkgbuild     (1.0.4     -> 1.0.8    ) [CRAN]
44: rstudioapi   (0.10      -> 0.11     ) [CRAN]
45: callr        (3.3.1     -> 3.4.3    ) [CRAN]
46: prettyunits  (1.0.2     -> 1.1.1    ) [CRAN]
47: backports    (1.1.4     -> 1.1.8    ) [CRAN]
48: processx     (3.4.1     -> 3.4.2    ) [CRAN]
49: ps           (1.3.0     -> 1.3.3    ) [CRAN]
50: globals      (0.12.4    -> 0.12.5   ) [CRAN]
51: listenv      (0.7.0     -> 0.8.0    ) [CRAN]
52: plyr         (1.8.4     -> 1.8.6    ) [CRAN]
53: curl         (4.0       -> 4.3      ) [CRAN]
54: jsonlite     (1.6       -> 1.6.1    ) [CRAN]
55: mime         (0.7       -> 0.9      ) [CRAN]
56: sys          (3.2       -> 3.3      ) [CRAN]
57: zoo          (1.8-6     -> 1.8-8    ) [CRAN]
58: htmltools    (0.3.6     -> 0.5.0    ) [CRAN]
59: htmlwidgets  (1.3       -> 1.5.1    ) [CRAN]
60: tidyr        (0.8.3     -> 1.1.0    ) [CRAN]
61: hexbin       (1.27.3    -> 1.28.1   ) [CRAN]
62: dplyr        (0.8.3     -> 1.0.0    ) [CRAN]
63: crosstalk    (1.0.0     -> 1.1.0.1  ) [CRAN]
64: purrr        (0.3.2     -> 0.3.4    ) [CRAN]
65: promises     (1.0.1     -> 1.1.1    ) [CRAN]
66: tidyselect   (0.2.5     -> 1.1.0    ) [CRAN]
67: yaml         (2.2.0     -> 2.2.1    ) [CRAN]
68: later        (0.8.0     -> 1.1.0.1  ) [CRAN]
69: stringi      (1.4.3     -> 1.4.6    ) [CRAN]
70: BH           (1.69.0-1  -> 1.72.0-3 ) [CRAN]
71: gplots       (3.0.1.1   -> 3.0.3    ) [CRAN]
72: gtools       (3.8.1     -> 3.8.2    ) [CRAN]
73: caTools      (1.17.1.2  -> 1.18.0   ) [CRAN]
74: reshape2     (1.4.3     -> 1.4.4    ) [CRAN]
75: RSpectra     (0.15-0    -> 0.16-0   ) [CRAN]

Enter one or more numbers, or an empty line to skip updates:
3
√  checking for file 'C:\Users\Syed\AppData\Local\Temp\RtmpwtKzm6\remotes2cf82a9f58fc\ZJUFanLab-scCATCH-5637658/DESCRIPTION' ...
-  preparing 'scCATCH':
√  checking DESCRIPTION meta-information ... 
-  checking for LF line-endings in source and make files and shell scripts
-  checking for empty or unneeded directories
-  looking to see if a 'data/datalist' file should be added
-  building 'scCATCH_2.0.tar.gz' (6.5s)
   
* installing *source* package 'scCATCH' ...
** using staged installation
** R
** data
*** moving datasets to lazyload DB
Registered S3 method overwritten by 'R.oo':
  method        from       
  throw.default R.methodsS3
** byte-compile and prepare package for lazy loading
Warning: replacing previous import 'Matrix::cov2cor' by 'stats::cov2cor' when loading 'scCATCH'
Warning: replacing previous import 'Matrix::toeplitz' by 'stats::toeplitz' when loading 'scCATCH'
Warning: replacing previous import 'Matrix::update' by 'stats::update' when loading 'scCATCH'
** help
*** installing help indices
  converting help for package 'scCATCH'
    finding HTML links ... 好了
    findmarkergenes                         html  
    mouse_kidney_203_Seurat                 html  
    scCATCH                                 html  
** building package indices
** installing vignettes
** testing if installed package can be loaded from temporary location
*** arch - i386
Warning: replacing previous import 'Matrix::toeplitz' by 'stats::toeplitz' when loading 'scCATCH'
Warning: replacing previous import 'Matrix::update' by 'stats::update' when loading 'scCATCH'
Warning: replacing previous import 'Matrix::cov2cor' by 'stats::cov2cor' when loading 'scCATCH'
*** arch - x64
Warning: replacing previous import 'Matrix::cov2cor' by 'stats::cov2cor' when loading 'scCATCH'
Warning: replacing previous import 'Matrix::toeplitz' by 'stats::toeplitz' when loading 'scCATCH'
Warning: replacing previous import 'Matrix::update' by 'stats::update' when loading 'scCATCH'
** testing if installed package can be loaded from final location
*** arch - i386
Warning: replacing previous import 'Matrix::toeplitz' by 'stats::toeplitz' when loading 'scCATCH'
Warning: replacing previous import 'Matrix::update' by 'stats::update' when loading 'scCATCH'
Warning: replacing previous import 'Matrix::cov2cor' by 'stats::cov2cor' when loading 'scCATCH'
*** arch - x64
Warning: replacing previous import 'Matrix::cov2cor' by 'stats::cov2cor' when loading 'scCATCH'
Warning: replacing previous import 'Matrix::toeplitz' by 'stats::toeplitz' when loading 'scCATCH'
Warning: replacing previous import 'Matrix::update' by 'stats::update' when loading 'scCATCH'
** testing if installed package keeps a record of temporary installation path
* DONE (scCATCH)
Making 'packages.html' ... 好了
```

### [3] Linux (Ubuntu 18.04), R 3.6.3, by source package --working
```
> install.packages("~/scCATCH_2.0.tar.gz", repos = NULL, type = "source")
Installing package into ‘/home/shaoxin/R/x86_64-pc-linux-gnu-library/3.6’
(as ‘lib’ is unspecified)
* installing *source* package ‘scCATCH’ ...
** using staged installation
** R
** data
*** moving datasets to lazyload DB
** inst
** byte-compile and prepare package for lazy loading
Warning: replacing previous import ‘Matrix::cov2cor’ by ‘stats::cov2cor’ when loading ‘scCATCH’
Warning: replacing previous import ‘Matrix::toeplitz’ by ‘stats::toeplitz’ when loading ‘scCATCH’
Warning: replacing previous import ‘Matrix::update’ by ‘stats::update’ when loading ‘scCATCH’
** help
*** installing help indices
** building package indices
** installing vignettes
** testing if installed package can be loaded from temporary location
Warning: replacing previous import ‘Matrix::cov2cor’ by ‘stats::cov2cor’ when loading ‘scCATCH’
Warning: replacing previous import ‘Matrix::toeplitz’ by ‘stats::toeplitz’ when loading ‘scCATCH’
Warning: replacing previous import ‘Matrix::update’ by ‘stats::update’ when loading ‘scCATCH’
** testing if installed package can be loaded from final location
Warning: replacing previous import ‘Matrix::cov2cor’ by ‘stats::cov2cor’ when loading ‘scCATCH’
Warning: replacing previous import ‘Matrix::toeplitz’ by ‘stats::toeplitz’ when loading ‘scCATCH’
Warning: replacing previous import ‘Matrix::update’ by ‘stats::update’ when loading ‘scCATCH’
** testing if installed package keeps a record of temporary installation path
* DONE (scCATCH)
```

### [4] Linux (Ubuntu 18.04), R 3.6.3, by devtools --working
```
R version 3.6.3 (2020-02-29) -- "Holding the Windsock"
Copyright (C) 2020 The R Foundation for Statistical Computing
Platform: x86_64-pc-linux-gnu (64-bit)

> devtools::install_github('ZJUFanLab/scCATCH')
Downloading GitHub repo ZJUFanLab/scCATCH@master
✓  checking for file ‘/tmp/RtmpuKJCHS/remotesa5c542145da7/ZJUFanLab-scCATCH-5637658/DESCRIPTION’ ...
─  preparing ‘scCATCH’:
✓  checking DESCRIPTION meta-information ...
─  checking for LF line-endings in source and make files and shell scripts
─  checking for empty or unneeded directories
─  looking to see if a ‘data/datalist’ file should be added
─  building ‘scCATCH_2.0.tar.gz’ (2.9s)
   
Installing package into ‘/home/shaoxin/R/x86_64-pc-linux-gnu-library/3.6’
(as ‘lib’ is unspecified)
* installing *source* package ‘scCATCH’ ...
** using staged installation
** R
** data
*** moving datasets to lazyload DB
** byte-compile and prepare package for lazy loading
Warning: replacing previous import ‘Matrix::cov2cor’ by ‘stats::cov2cor’ when loading ‘scCATCH’
Warning: replacing previous import ‘Matrix::toeplitz’ by ‘stats::toeplitz’ when loading ‘scCATCH’
Warning: replacing previous import ‘Matrix::update’ by ‘stats::update’ when loading ‘scCATCH’
** help
*** installing help indices
** building package indices
** installing vignettes
** testing if installed package can be loaded from temporary location
Warning: replacing previous import ‘Matrix::cov2cor’ by ‘stats::cov2cor’ when loading ‘scCATCH’
Warning: replacing previous import ‘Matrix::toeplitz’ by ‘stats::toeplitz’ when loading ‘scCATCH’
Warning: replacing previous import ‘Matrix::update’ by ‘stats::update’ when loading ‘scCATCH’
** testing if installed package can be loaded from final location
Warning: replacing previous import ‘Matrix::cov2cor’ by ‘stats::cov2cor’ when loading ‘scCATCH’
Warning: replacing previous import ‘Matrix::toeplitz’ by ‘stats::toeplitz’ when loading ‘scCATCH’
Warning: replacing previous import ‘Matrix::update’ by ‘stats::update’ when loading ‘scCATCH’
** testing if installed package keeps a record of temporary installation path
* DONE (scCATCH)
```

### [5] MacOS Mojave 10.14.6 (18G103), R 3.6.1, by source package --working
```
> install.packages("~/Desktop/scCATCH_2.0.tar.gz", repos = NULL, type = "source")
* installing *source* package ‘scCATCH’ ...
** using staged installation
** R
** data
*** moving datasets to lazyload DB
** inst
** byte-compile and prepare package for lazy loading
Warning: replacing previous import ‘Matrix::cov2cor’ by ‘stats::cov2cor’ when loading ‘scCATCH’
Warning: replacing previous import ‘Matrix::toeplitz’ by ‘stats::toeplitz’ when loading ‘scCATCH’
Warning: replacing previous import ‘Matrix::update’ by ‘stats::update’ when loading ‘scCATCH’
** help
*** installing help indices
** building package indices
** installing vignettes
** testing if installed package can be loaded from temporary location
Warning: replacing previous import ‘Matrix::cov2cor’ by ‘stats::cov2cor’ when loading ‘scCATCH’
Warning: replacing previous import ‘Matrix::toeplitz’ by ‘stats::toeplitz’ when loading ‘scCATCH’
Warning: replacing previous import ‘Matrix::update’ by ‘stats::update’ when loading ‘scCATCH’
** testing if installed package can be loaded from final location
Warning: replacing previous import ‘Matrix::cov2cor’ by ‘stats::cov2cor’ when loading ‘scCATCH’
Warning: replacing previous import ‘Matrix::toeplitz’ by ‘stats::toeplitz’ when loading ‘scCATCH’
Warning: replacing previous import ‘Matrix::update’ by ‘stats::update’ when loading ‘scCATCH’
** testing if installed package keeps a record of temporary installation path
* DONE (scCATCH)
```

### [6] Linux (Ubuntu 18.04), R 4.0.2, by source package --working
```
R version 4.0.2 (2020-06-22) -- "Taking Off Again"
Copyright (C) 2020 The R Foundation for Statistical Computing
Platform: x86_64-pc-linux-gnu (64-bit)

> install.packages("~/workspace/R/scCATCH_2.1.R-4.0.tar.gz", repos = NULL, type = "source")
Installing package into ‘/home/shaoxin/R/x86_64-pc-linux-gnu-library/4.0’
(as ‘lib’ is unspecified)
* installing *source* package ‘scCATCH’ ...
** using staged installation
** R
** data
*** moving datasets to lazyload DB
** byte-compile and prepare package for lazy loading
** help
*** installing help indices
** building package indices
** testing if installed package can be loaded from temporary location
** testing if installed package can be loaded from final location
** testing if installed package keeps a record of temporary installation path
* DONE (scCATCH)
```