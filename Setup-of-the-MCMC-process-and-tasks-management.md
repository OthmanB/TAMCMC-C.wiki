The setup of the program requires to edit or review three configuration files located in the relative path **Config/** and **Config/default/**. In addition, the user will require to provide a object-specific configuration file as well as an object-specific data file. With the current implementation of the code, each object will be a star (or a simulated star) for which you will need to provide the initial guesses, the priors and the data in order to perform the analysis. 
In this page, we review what mandatory changes the user has to make in order to make the program work. We will discuss how to use some of the options in the main configuration files. Finally details on the expected object-specific inputs will be given.

# Main configuration files and their purpose

Three configuration files should be setup. These are given with their relative path here below:
   * **Config/default/config_default.cfg**: Provides all required variables for an MCMC analysis. 
   * **Config/default/errors_default.cfg**: Provides initial uncertainties values for each parameters. This is used to construct the initial covariance matrixes for the MCMC sampling process.
   * **Config/config_presets.cfg**: This is the master configuration file. It manages the MCMC sampling tasks.

To learn more about the setup of the config_default.cfg file, go here.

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
	target_acceptance=0.234;
This variable controls the target acceptance rate. The Robins-Monroe algorithm will automatically tweak the covariance matrix of the Gaussian proposal law, so that the process maintains an acceptance rate around that value. For a Metropolis-Hasting of large dimensionality (N>3), this must be 0.234. For a MALA algorithm this should be around 0.5. **Note that the MALA algorithm requires the computation of the local gradient (e.g. using a grid or an analytical formula) in order to outperform the classical MH algorithm**. 
For power spectrum fitting (asteroseismology), this is not feasible in practice so that the MALA algorithm should not be used (and is not entirely implemented). Please let the default value (0.234). 
***
	c0=10;
Coefficient of relaxation for the optimisation of the covariance matrix. Empirically, large dimensionality requires c0 around 2. Small dimensionality requires c0 within 5-20. Default if for small parameter space. This parameter **does not need** to be changed here because config_presets.cfg overwrites the default value (see the 'Purpose and setup of config_presets.cfg' section in this page). 
***
	epsilon1=1e-12;  
	epsilon2=1e-12;
	A1=1e14;  

Bundaries for the Robins-Monroe stochastic algorithm. These values must be typically defined using the numerical precision of the machine. **The default values are perfectly fine for a double precision calculation.** 
***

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
This section contains the information on the inputs data. The program uses the information on the variables below to properly handle input data and their associated uncertainties (if any).
***
	verbose_data=0; 

Variable that shows the data on the screen if set to 1. We recommend to set it to 0 because asteroseismic data can contain 10^5 data points (for longest Kepler data). 
***
	x_col=0; // column that contains the x axis (if any). Set to -1 if irrelevant
	y_col=1; // column that contains the y axis (if any). Set to -1 if irrelevant
	ysig_col=-1;  // column that contains the uncertainty (if any). Set to -1 if irrelevant
Input data files have for extension '.data' and must be organized in columns. The file can have as many columns as you like, however, you need to specify which columns provides the x-axis values (frequencies of the power spectrum in microHz) adn which column has the y-axis values (power of the spectrum). 
In the case of a power spectrum fitting the variable ```ysig_col``` is not required and must be set to -1. This because the chi(2,2p) distribution is not defined by the variance. If it happens that you fit using with a gaussian likelihood (chi_square fitting), then the column that contain the uncertainties can be specified using ```ysig_col```.

***

_**Outputs** Section_
This section is dedicated to the required variables for proper handling of the outputs. Here you can control how much information you can retrieve from the MCMC process, control how frequently the data are saved and their basic format.
Many of these options are not critical, but a proper setup will make your sampling process more efficient.
***
	Nsamples=150;  Number of computed samples
```Nsamples``` controls the number of samples that should be computed. **You do not need to change this value because this actually controlled by the config_presets.cfg file. **
***
	Nbuffer=15000;
```Nbuffer``` controls how frequently data are written on disk. Because it is also the number of samples that are kept in memory, this is a critical parameters **that must be tuned wisely according to the physical memory of your system and how fast your HDD are**. It is hard to predict the best buffer size due to the fact that the memory usage also depend on the data volume. For a modern machine, typically there is 16 Gb of memory. Then you can run 6 parallel instances of the program (e.g. on 6 different cores) analysing LEGACY Kepler data (up to 4 years of data) without problem with ```Nbuffer=10000```. 
You can increase this if you have more memory (or less parallel instances) in order to minimize the time spent on writting on output files.
**As a rule of thumb, try to write on output files less than a couple of times per day**.
***
	erase_old_files=1;  if set to 0, it appends the existing files (if any exist)
This option is to control wether the program should append or not the output files. **The normal user does not need to change this** because config_presets.cfg will manage this. 
***
	file_format=binary;  "text" or "binary". Alternatively, "debug" is to generate both type of files (to compare outputs from both files)
You can request outputs to be in text format. But ***I strongly discourage this*** because output files will be huges. It is only interesting for small-size problem (eg. global seismic parameter fitting, which is not yet entirely test in the current versions).
**It is therefore recommended to keep ```file_format=binary;```
***
All the following variables help to select which outputs have to be written on disk. Note that outputs that are not written will be permanently lost. Let's briefly explain each of those options.
 
	get_params=1;  
If set to 1, this will save the parameters (constant and variables) of the fitted model. **For the normal user, this option should always be set to 1**.

	get_statcriteria=1;  
If set to 1, this will save the statistical parameters (logLikelihood, logPrior, logPosterior, ...). **For the normal user**, I recommend to always set this to 1

	get_proposal_params=0;  
If set to 1, save the proposal parameters (sigmas, mus, covarmats) of the parallel chains. 
**This is not a critical output and does not need to be saved unless for debug purpose.**

	get_parallel_tempering=1; 
If set to 1, this will save the parallel tempering information (swaped chain, probability, ...). **In most situations this is not required. But the output files keeping these information are only few Mb and it cost nothing to always keep this to 1.**

	get_models=0;  
If set to 1, this will save the models for all chains. **I strongly encourage to keep this to 0. This because for large data set, say greater than few thousand points (always the case with seismology) the output data files are getting HUGE and will saturate the memory.** By security even when set to 1, the program forbids to save the full models if the data are too large.
*** 
	output_root_name=;
	output_dir=;
	params_txt_fileout=params; 
	proposal_txt_fileout=proposals; 
	parallel_tempering_txt_fileout= parallel_tempering; 
	model_txt_fileout= models;
	stat_txt_fileout= stat_criteria;
	acceptance_txt_fileout= acceptance;
The above variables are for defining the name and directories of output files. **The normal user does not need to touch any of these option**. This will be automatically handled by config_presets.cfg.
***
	do_restore_last_index=0; Set this to 1 if you need to restart an Training phase which improperly stoped (do_restore_proposal and do_restore_variables might also be 1 in that case)
	do_restore_proposal=0; If set to 1, restore the proposal law (covariance matrix) of a previous run
	do_restore_variables=0; If set to 1, restore the last values for variables of a previous run
	do_restore_proposal_mean=0; If set to 1, DO NOT restore the last value for the proposal BUT restore the average proposal law (over Nbuffer) as stored in the restore file. Often better to use the mean for the Acquire phase (more accurate covariance matrix)
	restore_dir=; The directory where all files required to restore a run are put. 
	restore_file_in=restore_; The root name of the restored files. 
	restore_file_out=restore_; Same as restore_file_in, but this is the name for output files

These variables control how the program behave at starts when it encounter existing restore files for a given analysis. Basically, the program need to know whether the analysis should be restarted ignoring the last state of the markov chain (as saved in the restore files), partially accounting for that information (e.g. ignore the saved covariance matrix and just restart the process at the last point) or fully account for it (restore all information of the last point in the MCMC chain). 

**Although those variables are critical for a proper management of the outputs, the normal user does not needed to modify any of these options.** They will be automatically handled by the config_preset.cfg.
***
        do_backup_input_file=1; If set to 1, compress and save the [identifier].data into the [outputs_dir]/inputs_backup/ directory
	do_backup_cfg_files=1;  If set to 1, compress and save the [identifier].model, config_default.cfg, errors_default.cfg and config_presets.cfg into the [outputs_dir]/inputs_backup/ directory

Options that let you decided whether you wish to save the input data and configuration files in a zip file. 

_**Diagnostics** Section_
The diagnostics section enables you to control how chain diagnostics are performed and the visual rendering. Note that visual rendering can be performed only if GSL was included at compilation time.
Note that diagnostics are performed at a refresh rate defined by Nbuffer (see the _**Output Section**_)
***
	chains_diags=1; 
If set to 1, generates plots for the acceptance rate and for the likelihoods of all chains 
***
	evidence_diags=1;
If set to 1, evaluates the evidence. This is calculated using the parallel chains, as per described in [Gregory, 2005 (book)](http://adsabs.harvard.edu/abs/2005blda.book.....G).
***
	pdfs_diags=1; 
If set to 1, generate plots of the pdfs for the samples for all fitted parameters. Constant parameters are not shown. 
***
	model_initial_diags=1; If set to 1, generates a plot which shows the model on top of data at the first iteration
	model_buffer_diags=0; If set to 1, generates a plot which shows the model on top of data, averaged over Nsamples=Nbuffer (and indexed by Ncopy)
	model_final_diags=1; If set to 1, generates a plot which shows the model on top of data at the end of the analysis

When set to 1, these option allow you to visual the fit. I recommend to let ```model_buffer_diags=0;``` as this is not very informative. The most important is certainly to keep ```model_initial_diags=1;``` because it allows you to perform a visual check of the goodness of the initial fit and evaluate if something wrong happened when generating the initial model.
```model_final_diags=1``` is usually not really necessary as well.
***
	output_root_name=; E.G. the KIC number and/or calculation phase
	output_dir=;
	file_chains_diags=acceptance;
	file_evidence_diags=evidence;
	file_pdfs_diags=pdfs_plots; 
	file_model_init_diags=model_init; 
	file_model_buffer_diags=model_buffer; 
	file_model_final_diags=model_final; 
All the above option control the output directory and names for the diagnostic files. **You do not need to change any of this.** The config_presets.cfg file will be used to define the output directories automatically.
***
Here bellow are extra miscellaneous control variables for the plots/diagnostics. They are just controlling the visual outputs. The comments of each lines are self explanatory. **You do not need to change any of these**.

	# When the model_*_diags are set to 1, it is possible to show the data and/or a smooth of the data. Two level of smooth can be overploted
	# data_scoef1 and data_scoef2. Note that these coefficient should be in the same unit as the x-axis of the data (e.g. microHz or seconds)
	# The variable show_original_data set whether we show or not the unsmoothed data when overploting all the curves (0 is recommended for very noisy data).
	show_original_data=0;
	data_scoef1=0.6; 
	data_scoef2=2.0; 

	# When the pdfs_diags is set to 1, histograms are created. It is required to set the number of classes for those histograms
	Nclasses=200; Number of classes for the histograms

	# Interpolation factor for the evidence computation. Used to interpolate beta=1/Tcoefs and <P(D|M,I)>(beta) so that the evidence is precise
	evidence_interpolation_factor=1000;


