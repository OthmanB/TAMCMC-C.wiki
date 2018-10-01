# 1. Data files

Those are expected to follow a simple ASCII format, divided in columns, with a header and optional labels and units.

Here below is a sample of such a data file, containing three columns.

    #  Simulation created using Spectra-Simulator-CPP-v2
    #  freq (microHz)  spectrum (ppm2/microHz)  model spectrum (ppm2/microHz)
    !   Frequency           Simulated PSF          Noiseless PSF
    *   (microHz)           (ppm^2/microHz)        (ppm^2/microHz)
        0.0000000000        0.0468871996           0.3267776
        0.0385802469        0.3067915446           0.3267776
        0.0771604938        0.1464326375           0.3267776
        0.1157407407        0.2437716416           0.3267776
        0.1543209877        0.2002603904           0.3267776
        0.1929012346        0.4082111201           0.3267776
        0.2314814815        0.0521795537           0.3267776
        0.2700617284        0.3111287597           0.3267776
        0.3086419753        0.6186070290           0.3267776
        0.3472222222        0.3463181309           0.3267776
        0.3858024691        0.4357858002           0.3267776
        0.4243827160        0.5392750834           0.3267776
        0.4629629630        0.6441501574           0.3267776
        0.5015432099        0.6528440086           0.3267776
        0.5401234568        0.0080713407           0.3267776
        0.5787037037        0.2890534192           0.3267776
        0.6172839506        0.0049388337           0.3267776
        0.6558641975        0.0717549200           0.3267776


## Syntax
As seen in the example above, the syntax is as follow:
* ``#`` symbol: Header lines. You can insert any comment there. Should only appear on the top of the file.
* ``!`` symbol: Labels for the columns. Any name in latex format should be fine. This should be interpreted properly by gnu-plot for the visual rendering.
* ``*`` symbol: Units for each column. Latex format is accepted and should be used by gnu-plot for the visual rendering.

## Instructions:
* The MCMC sampler assumes that the spectrum is given in microHz. Be sure that your unit are consistent.
* The program assumes that the frequency resolution is constant. This means that you cannot ignore some range of frequency within the fit frequency range (fmin, fmax). In other words, do not introduce wholes in the middle of your data file. This limitation is due to the possiblity of truncating the Lorentzian during the fit to (1) accelerate de analysis or (2) keep valid the Nigam Asymmetry relation (valid only near resonance) when fitting the asymmetry. The program uses the resolution of the spectrum to know at which position the truncated Lorentzian should be inserted in the full vector of the model.

# 2. Model files
Under construction...

Here, we will review two examples of files, to illustrate the setup of those files. We will then review the full list of implemented option/keywords that can be used in model files. 

Example with Harvey-like profile: https://github.com/OthmanB/TAMCMC-C/wiki/Example:-Model-file-with-Harvey-like-profile

Example with White noise only (simulation): https://github.com/OthmanB/TAMCMC-C/wiki/Example:-Model-file-for-White-noise-data-only