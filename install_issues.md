- scCATCH is compatible in windows, linuxs and Mac.

### [1] Windows 10, R 4.1.1, by source package --working
```
> install.packages("D:/github_repo/scCATCH_3.0.tar.gz", repos = NULL, type = "source")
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

### [2] Windows 10, R 4.1.1, by devtools --working
```
> devtools::install_github('ZJUFanLab/scCATCH')
Using github PAT from envvar GITHUB_PAT
Downloading GitHub repo ZJUFanLab/scCATCH@HEAD
These packages have more recent versions available.
It is recommended to update all of them.
Which would you like to update?

1: All                            
2: CRAN packages only             
3: None                           
4: stringi (1.7.5 -> 1.7.6) [CRAN]
5: glue    (1.4.2 -> 1.6.0) [CRAN]

Enter one or more numbers, or an empty line to skip updates: 3
√  checking for file 'C:\Users\61046\AppData\Local\Temp\RtmpOOjl7z\remotes467434617cf0\ZJUFanLab-scCATCH-c3bfd1f/DESCRIPTION' ...
-  preparing 'scCATCH':
√  checking DESCRIPTION meta-information ... 
-  checking for LF line-endings in source and make files and shell scripts
-  checking for empty or unneeded directories
-  building 'scCATCH_3.0.tar.gz'
   
* installing *source* package 'scCATCH' ...
** using staged installation
** R
** data
*** moving datasets to lazyload DB
** inst
** byte-compile and prepare package for lazy loading
** help
*** installing help indices
  converting help for package 'scCATCH'
    finding HTML links ... done
    cellmatch                               html  
    createscCATCH                           html  
    demo_data                               html  
    demo_geneinfo                           html  
    demo_marker                             html  
    findcelltype-scCATCH-method             html  
    findcelltype                            html  
    findmarkergene-scCATCH-method           html  
    findmarkergene                          html  
    geneinfo                                html  
    rev_gene                                html  
    scCATCH                                 html  
** building package indices
** installing vignettes
** testing if installed package can be loaded from temporary location
** testing if installed package can be loaded from final location
** testing if installed package keeps a record of temporary installation path
* DONE (scCATCH)
Making 'packages.html' ... done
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