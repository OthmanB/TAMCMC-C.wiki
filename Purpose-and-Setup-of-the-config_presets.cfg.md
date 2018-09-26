The ```config_presets.cfg``` provides a convenient way to analyse an ensemble of object, using a set of predefined rules for the Burn-in, Training and Acquisition phase of the MCMC.
This is the main configuration file of the program, that you should use for setting up you tasks.
At start, the program read the ```config_default.cfg``` first to perform the general setup of the MCMC. Then it overwrites the necessary MCMC variables in order to match what is requested in the ```config_presets.cfg``` file.
The template of ```config_presets.cfg``` can be found [here](https://github.com/OthmanB/TAMCMC-C/wiki/Example:-config_presets.cfg). Please review it before reading what follows.

The syntax of the file is the same as any other cfg file that I use. 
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
* ```diags/pdfs```: Contains two-column text files with the histogram for each parameters. Only the index of the parameter is shown so that this may not be the most convenient output to use. For an in-depth analysis, I recommend to start by using 
 my post-MCMC analysis program (written in IDL), given in https://github.com/OthmanB/PostTAMCMC-C-IDL. Later, I may develop some C-Python toolset which will have the advantage to be free compared to IDL...
* ```restore```: This is a directory that the last state of the MCMC chain either for the Burn-in, Training or Acquire phase. This is very useful as it contains all the information required to restart a process in case of unexpected failure, or if you wish to add more samples to your initial analysis. 

***
      processing      = Burn-in  , Learning , Acquire;  Names of the processed phase. Each phase corresponds to a preconfigured setup. This is also defining the input_root_name variable
      Nsamples        = 15000     ,  700000  , 500000;   Number of samples processed at each phase
      c0              = 1.8       ,   1.7  ,    0;     
      restore         =  0       ,    1    ,    2;     0= No restore, 1=Restore only the last values, 2=Restore last values and covariance matrix, 3=Restore all and append existing files
      core_out        =  B       ,    L    ,    A;   gives the suffix for output files. typical syntax: [ID]_[data_type]_[out_core].* [data_type] can be: 'restore' or output data filenames
      core_in         =  B       ,    B    ,    L;

This table of values defines what kind of process is made, how many samples are performed at each step, and the initial starting point of the analysis. Note that in the example, the number of columns is limited to 3. But in practice you can put as many column as you want (although this is of little interest in most situations). 

**However be aware that the name of the processing phase can only be one of these:** **Burn-in**, **Learning** or **Acquire**.

Let's see how to read this table. For each of these phases:

### Burn-in Phase
In the example, **we first perform a Burn-in**. This phase is always necessary when  performing a new analysis of an object, because your initial guesses will always far from the true and the MCMC process needs time to converge towards the region of interest (around the global maximum of probability).

Because it is assumed that this is the first time the object is analysed, we have ```restore=0``` for that phase. This means that the analysis start from the initial input values provided in the .model file. 

The duration of Burn-in is model and guess dependent. If you have very poor guess and a large parameter space, the Burn-in might be extremely long (e.g. around 100 000 samples for a main sequence star). Instead, if you wisely set your initial guesses, you might be able to save a lot of time by having a very short Burn-in phase (typically around 5000 samples if only few parameters are quite off). It is up to the user to guess what is the best duration, which is defined using the ```Nsamples``` variables. Make use of the likelihood plot provided in the ```diags``` directory to verify that your Burn-in phase was long enough.

During that phase, we adapt the covariance matrix because it is certain that the initial covariance matrix is far from the actual optimal covariance matrix. The coefficient of relaxation for the adaptive process is here set to ```c0=1.8``` which is suitable for large parameter spaces (N>>10). **You certainly do not need to modify it for an asteroseismic analysis.**

The outputs from the **Burn-in** are written in a file which will be tagged as Burn-in by putting the letter ```B``` (```core_out = B```) in the name of the output files. For example, if your object is named **MYSTAR**, the output files will be of the form ``` MYSTAR_B_*.*```. You can of course change this as you wish.

Note that ```core_in = B``` is not used because ```restore=0``` so that there is nothing to restore in that case.

### Learning / Training Phase

Once the MCMC has reached the region of the global maximum of probability, the actual sampling of the distribution can begin. But this can only be efficient if the covariance matrix of the proposal law guarantees that the sampling is optimal, ie. that the acceptance rate is around 23.4%. This is achieved by performing a learning (or training) of the covariance matrix on the data. **The second column of the table is for that purpose**. 

For this phase you have ```processing = Learning```. Also ```Nsamples=700000``` and ```c0=1.7```. The number of samples may look very large. However, because the precision of the estimates of the covariance matrix increases with ```Nsamples```, this long Training phase is required. Empirically for seismology, I found that those values **always** guarantee an optimal sample, with an acceptance rate between 18% and 25%. Note that if you reduce Nsamples, you should also reduce c0 in order to maintain the same level of "adaptive capability". This because the training correspond to a coupling of the MCMC process with an adaptive algorithm (here a Robbins-Monro algorithm), the coupling strength decreasing as ```1/i``` (```i``` being the iteration number). 

Meanwhile, reducing ```Nsamples``` and ```c0``` make you less efficiently adapting the covariance matrix to the data. This may lead to an optimisation over a local region of the parameter space and to a bad evaluation of the global covariance matrix. This is especially true if the dimensionality of the problem is very large (as it is the case in asteroseimology).

**If you have time, I invite you to try to play with ```Nsamples``` and ```c0``` during the training phase in order to see its effect on the acceptance rate (saved in an eps file along with the likelihood in the ```diags``` directory) during the Acquire phase. Otherwise, just keep the default values shown above.** 

You will note that this time, ```restore=1```, ```core_out=L``` and ```core_in=B```. 

This means that the program will load the restore file for the **Burn-in phase** (because ```core_in=B```) of the object that is analysed, write outputs by tagging the filenames using the letter ```L``` and restore the last position of the MCMC process achieved during the **Burn-in phase**. It is important to note that here the covariance matrix of the **Burn-in phase** will not be used as starting point, which is the particularity of ```restore=1```. Instead, the program will use the initial covariance matrix as defined by values in ```errors_default.cfg```. If you wish to restore last position of the MCMC process **and** the full covariance matrix, it is required to set ```restore=2```.

**Note 1: **

**Setting ```restore=2``` is not recommended during the training phase: During the Burn-in step, the covariance matrix is adapted based on positions in the parameter space that are very poorly representing the global posterior distribution. It is therefore very likely that the covariance matrix was extremely poorly estimated (in particular correlations on non-diagonal terms), which may render difficult to evaluate the best covariance matrix (terms in the matrix very inappropriate).**

**Note 2: **

** In principle, results obtained during the Training phase are accurately sampling the pdfs of the target distribution. This is actually proven asymptotically (for ```Nsamples --> infinity```) in the [Atchade T., 2005](https://pdfs.semanticscholar.org/0f0c/30a5bb83291007915f5b23614d0be62cd304.pdf), the paper that serves as basis for my program. However, I noticed that in practice, the pdfs can appear twisted by the existing feedback between the adaptive algorithm and the actual MCMC process. This twisting is weak for i>200 000 iterations, and ignoring the first hundred of thousands iterations of the training phase will provide a very good evaluation of the final pdfs in most cases.

**However, NEVER consider results from the training phase as accurate. The final and trusted results should ALWAYS be those obtained from the Acquire phase**.

**Note 3:**

** ```restore =1``` or ```restore =2``` ALWAYS create a new file. This means that if there is an existing run with of the same object, with the same tag (```B```, ```L``` or ```A```), all data of that past run WILL BE LOST.** If you want to finish a run that stoped unnexpectly, read the last section of this page: **What to do if you need to complete an analysis that was interrupted?**
  
### Acquire Phase

To start the **Acquire phase** one needs to have finished the **Burn-in and Training phase**. 

During the **Acquire phase**, the adaptive process is turned OFF (```c0=0```) and both final state of the training phase adn adapted the covariance matrix are used to start the new run. This explains that we have ```restore=2``` and ```core_in=L```.
Following the logic explained above, ```core_out=A``` means that the outputs of this analysis will be tagged using the ```A``` letter.

**You are free to set the number of samples as you wish here. But ```Nsamples=500 000``` is always a good start.**

***
  
      start_index_processing=0; 
      last_index_processing=0; 
These two values indicate which column of the table above should be processed. In the current example, only the **Burn-in phase** will be performed for **all tasks** (we will come back to the list of task later).

If you wish to perform the **Burn-in** and **Training** phase sequentially, just set ```start_index_processing=0;``` and ```last_index_processing=1;```.

To perform all three steps sequentially, set ```start_index_processing=0;``` and ```last_index_processing=2;```.

***
     table_ids=2, 2; Number of lines and number of columns
     00088.0   1; A simulated data set
     kplr008379927_kasoc-psd_slc_v2_1000  1;

This section lists all task that have to be performed. The first line (```table_ids=2, 2;```) specifies the maximum size of the array. 

The following lines give the task name (first column) and the argument for the likelihood function (see ```config_default.cfg```, option ```likelihood_params```). It is here set to 1 meaning that the fit is performed assuming a khi(2,2) distribution. If you set it to 2, will be a khi(2,4), etc...

**Note that the name of the tasks MUST BE THE SAME as the name of the .data and .model file associated to the task.**
 
***
### What to do if you need to complete an analysis that was interrupted?

In some rare occasion, the MCMC process may encounter some numerical issues, or you computer may experience a power failure, etc... In that case, you may not have been able to finish all of the wished samples.

In this situation, you can do the following to restart the run from the last restore point (how frequent the restore point is done is controlled by Nbuffer in ```config_default.cfg```):

1. For the desired phase, set ```restore=3```, contrary to ```restore=0,1,2```, this will **append** the output file, if they already exist.

2. For the desired phase, set ```core_in``` to be the same as ```core_out``. This will load data from the file set in ```core_in```, and write on that same file by appending existing data. For example to continue a learning phase from it last position: ```core_in=L``` and ```core_out=L```

3. Optionally, you can change the number of samples to be processed. This could be useful if you perform an Acquire phase and realise that you need more samples to properly sample the posterior.

4. Be sure to set ```start_index_processing``` and possibly ```last_index_processing``` to the correct value (0 for a **Burn-in**, 1 for a **Training** and 2 for an **Acquire**)

***