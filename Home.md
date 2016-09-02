### Mixing R and Python

## R 
If you're primarily working in R, and want to call a python package...
(assuming you already have python)
* install praw (pip install praw)
* install rPython (using favorite R package manager.  Rstudio's interface rocks.  just sayin...)

Python script needs to have:
      `import praw`

R code needs to 
      `require(rPython)`

And then can call python script:
      `python.load("hello.py")`

Tricky bit...  Getting R pointed at your favorite incarnation of python

good reference:  [R-bloggers post](https://www.r-bloggers.com/calling-python-from-r-with-rpython/)

## Python
If you're primarily using python and want to call R...


## Beaker
[http://beakernotebook.com/](http://beakernotebook.com/) 
Beaker is a notebook system which permits code blocks to be written in one of 17 different languages.  (Including python, R, Julia, SQL, ...)  

Tricky bit...  Getting beaker pointed to your language packages.  An example beaker.pref.json file is [here](https://github.com/jessie-dotson/myAHW16/blob/master/beaker.pref.json).  (This file tends to reside in ~/.beaker/v1/config/ )


## Brief aside
It's pretty straight forward to have  Jupyter [notebook](https://github.com/jessie-dotson/myAHW16/blob/master/jld%20R%20notebook.ipynb) using an R kernel.  Good instructions on how to install the necessary R bits can be found [here](https://www.continuum.io/blog/developer/jupyter-and-conda-r).