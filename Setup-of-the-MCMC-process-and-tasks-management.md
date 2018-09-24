The setup of the program requires to edit or review three configuration files located in the relative path **Config/** and **Config/default/**. In addition, the user will require to provide a object-specific configuration file as well as an object-specific data file. With the current implementation of the code, each object will be a star (or a simulated star) for which you will need to provide the initial guesses, the priors and the data in order to perform the analysis. 
In this page, we review what mandatory changes the user has to make in order to make the program work. We will discuss how to use some of the options in the main configuration files. Finally details on the expected object-specific inputs will be given.

# Main configuration files and their purpose

Three configuration files should be setup. These are given with their relative path here below:
   * **Config/default/config_default.cfg**: Provides all required variables for an MCMC analysis. 
   * **Config/default/errors_default.cfg**: Provides initial uncertainties values for each parameters. This is used to construct the initial covariance matrixes for the MCMC sampling process.
   * **Config/config_presets.cfg**: This is the master configuration file. It manages the MCMC sampling tasks.

### [Purpose and setup of config_default.cfg](https://github.com/OthmanB/TAMCMC-C/wiki/Purpose-and-setup-of-config_default.cfg)

### [Purpose and setup of errors_default.cfg](https://github.com/OthmanB/TAMCMC-C/wiki/Purpose-and-Setup-of-errors_default.cfg)

### [Purpose and setup of config_presets.cfg](https://github.com/OthmanB/TAMCMC-C/wiki/Purpose-and-Setup-of-the-config_presets.cfg)
