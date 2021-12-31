- scCATCH is compatible in windows, linuxs and Mac.
### [1] Windows
```
> version
               _                           
platform       x86_64-w64-mingw32          
arch           x86_64                      
os             mingw32                     
system         x86_64, mingw32             
status                                     
major          4                           
minor          1.1                         
year           2021                        
month          08                          
day            10                          
svn rev        80725                       
language       R                           
version.string R version 4.1.1 (2021-08-10)
nickname       Kick Things
```

```
# by source package --working
> install.packages("D:/workspace/github_repo/scCATCH_3.0.tar.gz", repos = NULL, type = "source")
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

```
# by devtools --working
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

### [2] Linux
```
> version
               _                           
platform       x86_64-pc-linux-gnu         
arch           x86_64                      
os             linux-gnu                   
system         x86_64, linux-gnu           
status                                     
major          4                           
minor          1.1                         
year           2021                        
month          08                          
day            10                          
svn rev        80725                       
language       R                           
version.string R version 4.1.1 (2021-08-10)
nickname       Kick Things
```

```
# by source package --working
> install.packages("~/temp/scCATCH_3.0.tar.gz", repos = NULL, type = "source")
Installing package into ‘/home/shaoxin/R/x86_64-pc-linux-gnu-library/4.1’
(as ‘lib’ is unspecified)
* installing *source* package ‘scCATCH’ ...
** using staged installation
** R
** data
*** moving datasets to lazyload DB
** inst
** byte-compile and prepare package for lazy loading
** help
*** installing help indices
** building package indices
** installing vignettes
** testing if installed package can be loaded from temporary location
** testing if installed package can be loaded from final location
** testing if installed package keeps a record of temporary installation path
* DONE (scCATCH)
```

```
# by devtools --working
> devtools::install_github(repo = "ZJUFanLab/scCATCH")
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
√  checking for file 'C:\Users\61046\AppData\Local\Temp\RtmpAVeUb5\remotes158c34c46ebe\ZJUFanLab-scCATCH-b7cbfce/DESCRIPTION' ...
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