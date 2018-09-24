# Instruction for compiling and building the main program and the tools

This page is intended to briefly explain how to compile the program. It will go through the few options available to you to perform the compilation in 'light' environments.

## Setup the compiler

### Dependencies
The program is built on the top of Eigen3 (https://eigen.tuxfamily.org/dox/). Eigen is a high efficiency library to perform linear algebra. As such, it handles Vector, Matrix and Tensors operations. It supports OpenMP so that multiple cores enhances the computation speed. The Boost library is also used for some operations. GSL (Gnuplot) is used for rendering the inputs (initial fit) and outputs (pdf, final fit, MCMC diagnostics,...). Note that the rendering by GSL and OpenMP is optional but has to be favored because useful for debuging and for efficiency.
Although the compilation can be done manually by linking all sources and headers, I strongly recommend to use the cmake script to perform the compilation. This help will assume that you follow this recommendation.

To summarise, here is what you need:

**Mandatory dependencies**: Eigen, Boost

**Recommended dependencies:** Cmake, GSL (optional), OpenMP (optional)

### Compiling environment
Depending on which machine you perform the compilation, you may encounter require to edit the CMakeList.txt file in order to have the optimal performance. The current CMake configuration file is tweaked to be optimal in three environments
  * DALMA, the NYU Abu Dhabi Supercomputer. To ensure optimal compilation, the option ```-BUILD_ON_DALMA=ON``` must be added at the execution of cmake
  * Any recent Linux distribution that has g/g++ installed. No specific option is required. This kind of environment is automatically detected.
  * Any Mac computer with an up-to-date Xcode suite. The compilation is then made using Clang. Note that Clang **does not support** OpenMP so that program run on a single CPU. You will need to deactivate OpenMP support in that case using the cmake flag ```-WITH_OPENMP=OFF```


### Compilation instructions
1. Download in the directory of your choice the program. For example using git: ```git clone https://github.com/OthmanB/TAMCMC-C.git```

2. From the main directory of the program, create a 'build' directory, in which you perform the compilation using cmake:
```
mkdir build
cd build
cmake ..
make
```

3. If you want to add options for the compilation, do it at cmake execution. Here is the list of available options:
* ```-BUILD_ON_DALMA=ON  (Default is OFF)``` Build with options optimized to for g++ compilation on NYU Supercomputer
* ```-WITH_GSL=OFF   (Default is ON)``` Build without graphical outputs. 
* ```-WITH_OPENMP=OFF (Default is ON)``` Build without OpenMP.