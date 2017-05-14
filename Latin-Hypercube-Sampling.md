# Latin Hypercube Sampling

## What is this?

Latin Hypercube is a sampling technique that enables the "meaningful" sampling of statistical distributions in high dimensions while keeping the number of samples relatively low.

In GridCal I have used the [pyDOE](https://github.com/tisimst/pyDOE) library. A simple explanation is given [here](https://github.com/tisimst/pyDOE/blob/master/doc/randomized.rst)

## what does it have to do with electrical grids?

Well, if you want to explore the loading in a grid you need to characterize each generator and load with its CDF (Cumulative Density Function) and then make combinations of CDF values and run power flows to see what happens (average voltage, voltage standard deviation, etc...)

You can do this with Monte Carlo, and Now with Latin Hypercube Sampling :)

![](https://github.com/SanPen/GridCal/blob/master/pics/lhs_results_iee330.png)
