### Mixing R and Python

## R 
If you're primarily working in R, and want to call a python package...
(assuming you already have python)
* install praw (pip install praw)
* install rPython (using favorite R package manager.  I like Rstudio's interface...)

Python script needs to have:
      `import praw`

R code needs to 
      `require(rPython)`

And then can call python script:
      `python.load("hello.py")`

Tricky bit...  Getting R pointed at your favorite incarnation of python

good reference:  [R-bloggers post](https://www.r-bloggers.com/calling-python-from-r-with-rpython/)

## Jupyter Notebooks
# Brief side
A simple Jupyter [notebook](https://github.com/jessie-dotson/myAHW16/blob/master/jld%20R%20notebook.ipynb) using an R kernel

## Beaker
[http://beakernotebook.com/](http://beakernotebook.com/) 
