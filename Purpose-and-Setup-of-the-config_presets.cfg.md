The ```config_presets.cfg``` provides a convenient way to analyse an ensemble of object, using a set of predefined rules for the Burn-in, Training and Acquisition phase of the MCMC.
This is the main configuration file of the program, that you should use for setting up you tasks.
At start, the program read the ```config_default.cfg``` first to perform the general setup of the MCMC. Then it overwrites the necessary MCMC variables in order to match what is requested in the ```config_presets.cfg``` file.
The template of ```config_presets.cfg``` can be found [here](https://github.com/OthmanB/TAMCMC-C/wiki/Example:-config_presets.cfg). Please review it before reading what follows.

Let's take a look at each section and line of this configuration file.
***   
     force_manual_config=0; 
     manual_config_file=; 

In case you need to run a specific configuration file that is different from the ```config_default.cfg``` prior to start your process, you can set ```force_manual_config=1``` and provide the name of the file using the ```manual_config_file``` variable. This will override the presets by using your own specific configuration. Note that this configuration file should be of same structure than the ```config_default.cfg```, with all variables set. You will therefore need to look into the code (```config.cpp``` and ```config.h```) in order to be sure that you do not miss any keyword. Indeed, the full list was not provided in the ```config_default.cfg``` [template](https://github.com/OthmanB/TAMCMC-C/wiki/Purpose-and-setup-of-config_default.cfg) available on this wiki, to avoid to confuse the normal user. 

**The normal user will just need to let the default value shown above and can ignore this option**

***
    cfg_models_dir=/home/obenomar/Pro/CPPTAMCMC/1.3.1/test/inputs/;
    cfg_out_dir=/home/obenomar/Pro/CPPTAMCMC/1.3.1/test/outputs/;

```cfg_models_dir``` and ```cfg_out_dir``` are used to defined where to locate the object-specific configuration files (*.data and *.model) and to define which directory should contain the outputs. 
As for the outputs, a subdirectory will be created using the name of the task (defined by the name of the .model and .data file). Within this subdirectory, files will be organised into various directories: ```diags```, ```diags/pdfs```, ```restore``` and ```outputs```. Those will be created automatically. The content of each of the directory is the following:

* ```diags```: Contains binary (if requested as output format), text files and images that helps to diagnose the proper convergence of the MCMC process, to visualise the fit of the model and to visualise the pdfs. The quantity of outputs present in this directory is controled by the options defined in the ```config_default.cfg``` file.
* ```diags/pdfs```: Contains two-column text files with the histogram for each parameters. Only the index of the parameter is shown so that this may not be the most convenient output to use during post-processing. For in-depth analysis, I recommend the use of my post-MCMC analysis program (written in IDL), given in https://github.com/OthmanB/PostTAMCMC-C-IDL.
* ```restore```: This is a directory that the last state of the MCMC chain either for the Burn-in, Training or Acquire phase. This is very useful as it contains all the information required to restart a process in case of unexpected failure, or if you wish to add more samples to your initial analysis. 

