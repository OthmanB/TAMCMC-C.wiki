# Setup of the MCMC process and tasks management

The setup of the program requires to edit or review three configuration files located in the relative path **Config/** and **Config/default/**. In addition, the user will require to provide a object-specific configuration file as well as an object-specific data file. With the current implementation of the code, each object will be a star (or a simulated star) for which you will need to provide the initial guesses, the priors and the data in order to perform the analysis. 
In this page, we review what mandatory changes the user has to make in order to make the program work. We will discuss how to use some of the options in the main configuration files. Finally details on the expected object-specific inputs will be given.

## Main configuration files and their purpose

Three configuration files should be setup. These are given with their relative path here below:
   * **Config/default/config_default.cfg**: Provides all required variables for an MCMC analysis. 
   * **Config/default/errors_default.cfg**
   * **Config/config_presets.cfg**

### Purpose and setup of config_default.cfg

In principle this file can be directly used for performing the MCMC analysis. But due to the intricacies of the parameters listed in the file, we will see that the normal user should only change some options and always use the config_presets instead for most options related to the output handling. This in order to avoid conflicting setup of the configuration variables.

An example of this file is given [here](https://github.com/OthmanB/TAMCMC-C/wiki/Example:-config_default.cfg). Please review it before reading what follows. The **config_default.cfg** file is divided in sections. There is also a basic syntax for handling comments and input/outputs. The structure of the file allows for comments.

The syntax is as follows:
* Comment a line: A commented line should begin by ```#```
* End of a line: Every line should end by ```;```
* Sections: Each beginning of a section is indicated using the ```!``` symbol. The label name of the section must end by a ```:```
* Variables: The name of the variable (or keyword) must be followed by the ```=``` symbol to define the value of the variable. Blank values are allowed
* End of file: The end of the file is indicated by the ```/END;``` keyword

*Note that unrecognized keywords will cause the program to stop**

Lets review section by section the content and purpose of each lines

_**MALA** Section_

_**Modeling** Section_

_**Data** Section_

_**Outputs** Section_

_**Diagnostics** Section_



