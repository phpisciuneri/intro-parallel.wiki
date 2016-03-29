## Abstract

Walk through the development of an explicit first-order upwind method for a one-dimensional top-hat profile subject to convection and diffusion.

## Introduction

Lets begin with the convection diffusion equation:

![](https://github.com/phpisciuneri/intro-parallel/blob/master/wiki/eq1.png)

Consider the first-order upwind method for the one dimensional convection-diffusion equation:

![](https://github.com/phpisciuneri/intro-parallel/blob/master/wiki/eq2.png)

![](https://github.com/phpisciuneri/intro-parallel/blob/master/wiki/eq3.png)

## Initial Condition

![](https://github.com/phpisciuneri/intro-parallel/blob/master/wiki/figure_1.png)


Build the serial version:

```bash
$ gfortran main.f90 -o serial
```

Build the parallel version:

```bash
$ gfortran main_openmp.f90 -fopenmp -o parallel
```

