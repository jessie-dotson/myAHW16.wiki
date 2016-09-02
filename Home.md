### Mixing R and Python

## R 
If you're primarily working in R, and want to call a python package...
(assuming you already have python)
* install rPython (using favorite R package manager.  Rstudio's interface rocks.  just sayin...)

R code needs to 
      `require(rPython)`

And then can call python script:
      `python.load("hello.py")`

You now can get results from the script:
      `secret_message <- python.get("trivial")`

A trivial jupyter notebook demonstrating this can be found [here](https://github.com/jessie-dotson/myAHW16/blob/master/Calling%20python%20from%20R.ipynb).  (Scroll to the bottom of this wiki for a lead on how to get an Rkernel up and running in jupyter notebooks.)

While Rstudio rocks, it can be tricky getting it pointed at your favorite incarnation of python...

good reference:  [R-bloggers post](https://www.r-bloggers.com/calling-python-from-r-with-rpython/)

## Python
If you're primarily using python and want to call R...
(assuming you already have R...)
* install ryp2

A trivial jupyter notebook demonstrating this can be found [here](https://github.com/jessie-dotson/myAHW16/blob/master/Calling%20R%20from%20python.ipynb).

good reference: [R-bloggers post](https://www.r-bloggers.com/pipelining-r-and-python-in-notebooks/)

## Beaker
[http://beakernotebook.com/](http://beakernotebook.com/) 
Beaker is a notebook system which permits code blocks to be written in one of 17 different languages.  (Including python, R, Julia, SQL, ...)  

Tricky bit...  Getting beaker pointed to your language packages.  An example beaker.pref.json file is [here](https://github.com/jessie-dotson/myAHW16/blob/master/beaker.pref.json).  (This file tends to reside in ~/.beaker/v1/config/ )


## Brief aside
It's pretty straight forward to have  Jupyter [notebook](https://github.com/jessie-dotson/myAHW16/blob/master/jld%20R%20notebook.ipynb) using an R kernel.  Good instructions on how to install the necessary R bits can be found [here](https://www.continuum.io/blog/developer/jupyter-and-conda-r).