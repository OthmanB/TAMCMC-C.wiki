# TAMCMC-C: Tempered Adaptive Markov Chain Monte-Carlo algorithm in C/C++.

## Goal of TAMCMC-C

TAMCMC-C is a made of:

1. A core code that handles any kind of Bayesian MCMC fitting based on an adaptive markovian sampler proposed by [Atchade Y., 2005](https://pdfs.semanticscholar.org/0f0c/30a5bb83291007915f5b23614d0be62cd304.pdf). 

2. A module that has for purpose to fit asteroseismic power spectra.

This Wiki will not go through the details of the part 1. Instead it is intended to understand how to use the asteroseismic fitting module.

We will review the following:

1. [How to setup the compiler and compile the program](https://github.com/OthmanB/TAMCMC-C/wiki/Compiling)
2. [How to perform the initial setup of the MCMC process and handling input/outputs for the default configuration](https://github.com/OthmanB/TAMCMC-C/wiki/Setup-of-the-MCMC-process-and-tasks-management)
3. [Description of the object-specific model and data file structure (*.data and *.model)](https://github.com/OthmanB/TAMCMC-C/wiki/Model-and-Data-files)
4. Performing data and model processing, based on the setups defined in 1, 2 and 3
5. Understanding the outputs and how to interact with them
