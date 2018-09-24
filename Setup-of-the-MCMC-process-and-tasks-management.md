The setup of the program requires to edit or review three configuration files located in the relative path **Config/** and **Config/default/**. In addition, the user will require to provide a object-specific configuration file as well as an object-specific data file. With the current implementation of the code, each object will be a star (or a simulated star) for which you will need to provide the initial guesses, the priors and the data in order to perform the analysis. 
In this page, we review what mandatory changes the user has to make in order to make the program work. We will discuss how to use some of the options in the main configuration files. Finally details on the expected object-specific inputs will be given.

# Main configuration files and their purpose

Three configuration files should be setup. These are given with their relative path here below:
   * **Config/default/config_default.cfg**: Provides all required variables for an MCMC analysis. 
   * **Config/default/errors_default.cfg**
   * **Config/config_presets.cfg**

## Purpose and setup of config_default.cfg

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

### _**MALA** Section_

This section contains all variables that control the Metropolis-Hasting with Truncated Langevin algorithm (MALA). This section is important but the normal user will not require to change it significantly.
Let's see the purpose of each line:

***
	```target_acceptance=0.234;```
This variable controls the target acceptance rate. The Robins-Monroe algorithm will automatically tweak the covariance matrix of the Gaussian proposal law, so that the process maintains an acceptance rate around that value. For a Metropolis-Hasting of large dimensionality (N>3), this must be 0.234. For a MALA algorithm this should be around 0.5. **Note that the MALA algorithm requires the computation of the local gradient (e.g. using a grid or an analytical formula) in order to outperform the classical MH algorithm**. 
For power spectrum fitting (asteroseismology), this is not feasible in practice so that the MALA algorithm should not be used (and is not entirely implemented). Please let the default value (0.234). 
***
	```c0=10;```
Coefficient of relaxation for the optimisation of the covariance matrix. Empirically, large dimensionality requires c0 around 2. Small dimensionality requires c0 within 5-20. Default if for small parameter space. This parameter **does not need** to be changed here because config_presets.cfg overwrites the default value (see the 'Purpose and setup of config_presets.cfg' section in this page). 
***
	epsilon1=1e-12;  
	epsilon2=1e-12;
	A1=1e14;  

Bundaries for the Robins-Monroe stochastic algorithm. These values must be typically defined using the numerical precision of the machine. **The default values are perfectly fine for a double precision calculation.** 
***
	# Define zones where Learning is made in different ways
	Nt_learn=1000, 2500, 100000;   DO NOT LEARN BELLOW THE FIRST VALUE OR AFTER THE LAST VALUE
	periods_learn=1, 10;  if Nt_learn[0]< i <Nt_learn[1], learn every 5 times, etc... 

The training phase is done over some duration. This duration is measured in unit of MCMC iteration. Furthermore, the training does not necessarily need to be done at every iteration, although personal empirical tests showed that it is better to do so. Here Nt_learn is an array that contains as many field as you wish (say of size M) and that is associated with periods_learn (array of size M-1, the number of time intervals), whose specify the periods for the training. 
In the example above, the training starts only if iteration>1000. Between 1000<iteration<2500, it performs the Gaussian matrix adaptation (proposal law) every 1 iteration. Then between 2500<iteration<100000 the training is performed only every 10 iterations.
**We recommend to set ```periods_learn=1,1;``` and to not touch Nt_learn.**

***
	use_drift=0;  When 0, use the MH scheme instead of the MALA scheme ; NOT IMPLEMENTED
	delta=0;  This parameter is only for the MALA algorithm (ie, when the gradient is available). For a RWM, set to 0... ; NOT IMPLEMENTED
	delta_x=1e-10;  Boundary for the MALA... not used for the RWM mode ; NOT IMPLEMENTED

**This section is not entirely implemented because it is not possible to use a MALA algorithm when fitting the asteroseismic power spectrum of a star.** The variable here are controlling the Langevin (gradient) part of the MALA algorithm and would require an analytical formula to describe the local derivative or a grid of models.
**Keep the default values as show above**

 ***
 	Nchains=8;   Number of parallel chains
	dN_mixing=1.;  Perform a chain mixing (parallel tempering) every dN_mixing
 	lambda_temp=1.95; value should always be adjusted so that 120<Tmax<200
The above variables control how many parallel chains ```Nchains``` should be used, and how many iteration we should wait before swaping chains. ```lambda_temp``` also allows you to control the temperature of each parallel chain as T_i=lambda_temp^(i), with 0<i<Nchains-1.  

The values shown above are perfectly fine for performing a robust seismic analysis. 

**However if you wish to compute a reliable estimate of the _Bayesian evidence_**, you need to set ```Nchains=12;``` or higher. ```lambda_temp``` must then be adjusted so that T_imax is around 120 (and not higher than 200).

**Do not set Nchains to values lower than 3.**

*** 	
     proposal_type=Random; Exact_on_grid does not yet exist // PARTLY IMPLEMENTED
This variable controls whether we sample randomly over a grid (fixed precision defined by a grid) or perform a classical MCMC using the double precision. This is of no use for the current implementation and is just an experimental feature.
**Keep the value as above.**
***

### _**Modeling** Section_
This section is used to specify how the program deals with the noise model, the fitted model and the priors. **It is certainly one of the most important section that the user has to edit in this setup file.**
***
	prior_fct_name=io_ms_Global; 

This defines the name of the function that contains the methods to generate the inputs and outputs for your model. If you use the **dev-mixedmodes version**, two options are available for power spectrum fitting:

* ```io_ms_Global```: A suite of models with basic assumptions/priors suitable for Main sequence stars. For example, the Width of all modes of degree l>0 is interpolated using widths from l=0. Also, the number of radial order of each degree must be the same.  

* ```io_evolved_Global```: Models with relaxed assumptions on l=1 modes in order to handle l=1 mixed modes. Typically, l=1 mode parameters are all free. Also even when a smoothness on the frequencies is requested (see the section that explains the structure of a .model file), this is not applied on l=1 modes, but only l=0,2,3 modes. A comprehensive description of the assumptions is not planned at the moment. For further information, you will need to look at the code in io_evolved_global.cpp, models.cpp and prior_calc.cpp. 

If you use the **master** (recommended unless you are member of the WP128 and organize Hare and Hound exercices for PLATO), then keep ```prior_fct_name=io_ms_Global;``` as this is the only available option for the moment on the master version.

***
	model_fct_name=; // Useless in most situations (except for dev/debug). The model must be present in the .model file 
Leave blank. This is an input only useful for internal tests.
***
	likelihood_fct_name=chi(2,2p); 

Name of the function that will calculate the likelihood. two choices:
* ```chi_square```: Usual chi square function used for Gaussian errors. **Do note use for power spectrum fitting** 
* ```chi(2,2p)``` : To use if the noise distribution follows a chi square with 2p degree of freedom. **Must be used for power spectrum fitting**

        likelihood_params=1; 
In case the likelihood function requires some constant parameter, it should appear here.  In the case of a ```chi(2,2p)``` statistics, you must set this to ```p```. '''p''' is usually equal to 1, unless you performed a power spectrum average. See [Appourchaux T., A&A, 2003](http://adsabs.harvard.edu/abs/2003A%26A...412..903A) for further information.
***

_**Data** Section_

_**Outputs** Section_

_**Diagnostics** Section_



