# Mixing R and Python
The web is lousy with blog posts debating if real data scientists should use R or Python...  They're totally missing the point.  The win is to be able to use both **and** to be able to mix 'em together!  Below are some pointers on how to get started combining R and Python...

## From R 
If you're primarily working in R, and want to call a python package...
(assuming you already have python)
* install rPython (using favorite R package manager.  Warning -- make sure you're looking at the r package rPython.  There's python package called rPython.  That won't help you at all...)

R code needs to 
      `require(rPython)`

And then can call python script:
      `python.load("hello.py")`

You now can get results from the script:
      `secret_message <- python.get("trivial")`

A toy jupyter notebook demonstrating this can be found [here](https://github.com/jessie-dotson/myAHW16/blob/master/Calling%20python%20from%20R.ipynb).  (Scroll to the bottom of this wiki for a lead on how to get an Rkernel up and running in jupyter notebooks.)

If you want to use RStudio (which is awesome) instead of jupyter notebooks, [here](https://github.com/jessie-dotson/myAHW16/blob/master/PythonFromRdemo.Rmd) is an R markdown file which runs the same code.  The html output of the R markdown is [here](https://github.com/jessie-dotson/myAHW16/blob/master/PythonFromRdemo.html).  (Quick plug...  the html output from R markdown is awesome for passing info to folks who don't code.  :)

You may need to change your path within R to make sure it calls your preferred installation of python.  The command to do so is `Sys.setenv(PATH = paste("/Users/jdotson/anaconda/bin", Sys.getenv("PATH"), sep=":"))`     

good reference:  This [post](https://www.r-bloggers.com/calling-python-from-r-with-rpython/) on R-Bloggers

## From Python
If you're primarily using python and want to call R...
(assuming you already have R...)  First install ryp2.

Prior to calling any R you'll need: `%load_ext rpy2.ipython`

Don't forget to load any R packages you might need:  `%R require(ggplot2)`

Variables can be passed from python to R, and then used in the R code -- and results passed back (of course).  If python code defines x,y, and we want python to have access to the eventual value of an R variable myoutput -- start up the block of R code with a statement like `%%R -i x,y -o myoutput`

A toy jupyter notebook demonstrating this can be found [here](https://github.com/jessie-dotson/myAHW16/blob/master/Calling%20R%20from%20python.ipynb).

good references: 
* rpy2 [home](http://rpy2.bitbucket.org/)
* Another R-bloggers [post](https://www.r-bloggers.com/pipelining-r-and-python-in-notebooks/)

## Beaker
[http://beakernotebook.com/](http://beakernotebook.com/) 
Beaker is the dark horse...  It's a notebook system which permits code blocks to be written in one of 17 different languages.  (Including python, R, Julia, SQL, ...)  

Still learning my way around this one, but the key piece of code to pick up a variable from else where is `beaker::get('varname')`

Tricky bit...  Getting beaker pointed to your language packages.  An example beaker.pref.json file is [here](https://github.com/jessie-dotson/myAHW16/blob/master/beaker.pref.json).  (This file tends to reside in ~/.beaker/v1/config/ ) As a relative newcomer, there's a lot less useful info about getting beaker to work on the web. As an additional complication, the R channel of anaconda doesn't have a cairo package for MacOS (required to run R in beaker), so had to point to an install from CRAN.

[Here's](https://github.com/jessie-dotson/myAHW16/blob/master/firstbeaker.bkr) a toy beaker notebook example with both python and R code blocks.  (this file doesn't render usefully from git hub, so here's a screen shot...)![](https://github.com/jessie-dotson/myAHW16/blob/master/beaker%20shot.png)

## R Studio
R Studio has some python / R (and other language) interplay queued up for its next release.  (Currently available in preview.)  See this [post](http://rmarkdown.rstudio.com/authoring_knitr_engines.html).

## Brief aside
It's pretty straight forward to have  Jupyter [notebook](https://github.com/jessie-dotson/myAHW16/blob/master/jld%20R%20notebook.ipynb) using an R kernel.  Good instructions on how to install the necessary R bits can be found [here](https://www.continuum.io/blog/developer/jupyter-and-conda-r).