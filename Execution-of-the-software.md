When the input data and input parameter file is ready, use the following command line call in the working directory. Please note that the run time for MCMC sampler is not short, likely tens of minutes for a proper number of iterations (e.g., N SAMPLE=1,000).

# For Linux/Mac OS X

Run the MCMC component of PECA program:

` > ./peca/bin/peca [peca-input-parameter-file]`

After the completion of the MCMC, run the Python script to get the summary and gene-specific plots

` > python3 peca.py`

Optionally, run the GSA analysis on the PECA output:

` > ./peca_gsa/bin/gsa [gsa-input-parameter-file]`

# For 64-bit Windows

Run the MCMC component of PECA program:

` > .\peca\windows64binary\peca.exe [peca-input-parameter-file]`

After the completion of the MCMC, run the Python script to get the summary and gene-
80 specific plots. Optionally, run the GSA analysis on the PECA output:

` > .\peca_gsa\windows64binary\gsa.exe [gsa-input-parameter-file]`