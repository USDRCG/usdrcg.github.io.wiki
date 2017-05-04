[To the USDRCG site](http://usdrcg.github.io/index.html)

### In this tutorial, you'll learn how to extract knowledge from a piece of text using R.

R is installed on the HPC, but can also be used on your personal computer. This tutorial is specific to using R on the HPC, but if you'd like to install R on your local computer, see [here](https://www.r-project.org/). After you've installed R, you may want to use [RStudio](https://www.rstudio.com/). Furthermore, you may still use this tutorial if you're not working on the HPC. You may just skip ahead to Step 2.

### Step 1: Starting R and obtaining your text(s)

An older version of R is already in your path. You can check the version this way:

    [Wendi.Sapp@login-0-0 ~]$ which R
    /usr/bin/R

This wasn't quite as descriptive as we'd like, so we can start R to find out which version. Do so by typing `R`.

    [Wendi.Sapp@login-0-0 ~]$ R
    
    R version 2.9.0 (2009-04-17)
    Copyright (C) 2009 The R Foundation for Statistical Computing
    ISBN 3-900051-07-0
    
    R is free software and comes with ABSOLUTELY NO WARRANTY.
    You are welcome to redistribute it under certain conditions.
    Type 'license()' or 'licence()' for distribution details.
    
    Natural language support but running in an English locale
    
    R is a collaborative project with many contributors.
    Type 'contributors()' for more information and
    'citation()' on how to cite R or R packages in publications.

    Type 'demo()' for some demos, 'help()' for on-line help, or
    'help.start()' for an HTML browser interface to help.
    Type 'q()' to quit R.

At the top of the output, we see that it says "R version 2.9.0."

If this is satisfactory, you may continue working, but we will work with an updated version in this tutorial.

To source the correct R package, we first need to exit R by typing `q()`.

We'll work with version 3.1.

    [Wendi.Sapp@login-0-0 ~]$ source /share/apps/R-3.1.2/env.sh

Next, we'll need to load our text onto the HPC. If you need assistance moving files, see the tutorial [here](https://github.com/USDRCG/usdrcg.github.io/wiki/Data-Transfer). 

> I'll work with a file in .txt format. If you have a .pdf or other format, you can either convert it or find an R package that will load the file type.

How we can launch R and get started text mining!

    [Wendi.Sapp@login-0-0 ~]$ R
    
    R version 3.1.2 (2014-10-31) -- "Pumpkin Helmet"
    Copyright (C) 2014 The R Foundation for Statistical Computing
    Platform: x86_64-pc-linux-gnu (64-bit)
    
    R is free software and comes with ABSOLUTELY NO WARRANTY.
    You are welcome to redistribute it under certain conditions.
    Type 'license()' or 'licence()' for distribution details.
    
    Natural language support but running in an English locale
    
    R is a collaborative project with many contributors.
    Type 'contributors()' for more information and
    'citation()' on how to cite R or R packages in publications.
    
    Type 'demo()' for some demos, 'help()' for on-line help, or
    'help.start()' for an HTML browser interface to help.
    Type 'q()' to quit R.

### Step 2: Loading R packages and your texts (AKA corpus)







