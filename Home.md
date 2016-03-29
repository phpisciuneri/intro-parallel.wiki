## Abstract

Walk through the development of an explicit first-order upwind method for a one-dimensional top-hat profile subject to convection and diffusion.

## Introduction

Lets begin with the convection diffusion equation:

IMAGE

Consider the first-order upwind method for the one dimensional convection-diffusion equation:

IMAGE

IMAGE


Build the serial version:

```bash
$ gfortran main.f90 -o serial
```

Build the parallel version:

```bash
$ gfortran main_openmp.f90 -fopenmp -o parallel
```


