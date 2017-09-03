Note: The input parameter files appears as `input_params.txt` in the [examples](https://github.com/PECAplus/PECAplus_cmd_line/tree/master/examples) folder. PECA-core and PECA-N uses the same set of binary and Python script in the [peca_core](https://github.com/PECAplus/PECAplus_cmd_line/tree/master/peca_core) folder, PECA-R and PECA-PS uses the same set binary and Python script in [peca_r](https://github.com/PECAplus/PECAplus_cmd_line/tree/master/peca_R) folder. All files in [examples](https://github.com/PECAplus/PECAplus_cmd_line/tree/master/examples) are in Unix format, please use [unix2dos](http://dos2unix.sourceforge.net/) if you are on Windows platform.
# Tutorial: PECA, PECA-N Analysis of mRNA-protein Data
## input parameter file
[Project Presentation](https://github.com/PECAplus/PECAplus_cmd_line/blob/master/examples/peca_n/input_params.txt "Project Presentation PDF")
```
## The two files are RNA and protein input files
FILE_X = RS_mRNA_match.txt 0
FILE_Y = RS_prot_match.txt 0

## Indicate there are two replicates in this data set
N_REP = 2

## We are purposefully giving an equally spaced time point for PECA modeling for a reason. 
## When you have irregularly spaced time intervals, 
## the rate ratios can be inaccurately estimated for larger intervals (30 min interval versus 8 hour interval)
TIME = 0 1 2 3 4 5 6 7

## PECA model parameters are estimated using a sampling-based algorithm called MCMC. 
## This requires a few basic parameters, including the number of burn-in sampling,
## the number of main sampling, and the number of thinning.
## Typical model fit with thousands of genes takes around 2 hours or so,
## which is why we use pre-fitted models during this tutorial
N_BURN = 1000
N_THIN = 10
N_SAMPLE = 1000

## The smoothing parameters. 
## The first value indicates how smooth the curve should be; 
## a small value will yield a smoother curve (smoother),
## a large value will yield a curve interpolating the data closely (less smooth).
## The second value will cause it to shrink towards the prior mean. 
## Suggested values are as follows:
SMOOTHING= 2.0 1.0

## The file that gives the network information.
MODULE= 9606.protein.actions.v10.5_ensg.txt
```

## Run PECA
Once the input parameter file and the two input files are prepared, you can run the PECA analysis using the following command:

`> ./peca_core/bin/peca <input_parameter_filename_here>`

After the completion of the MCMC, run the Python script to get the summary and gene-specific plots

`> python3 peca_core.py`

## PECA_GSA input file
Optionally, once the PECA analysis is done, a GSA analysis can be done on the change points scores. First the input file:
```
## the FDR cutoff for the selection of genes with signifcant change point scores

FDR_cutoff=.05

## the GO term table
GO_term_table=GE_combinedpathways_human_ensg.txt

## The first number is the minimum percentage of genes in ’data R CPS’ for a pathway to be analysed.
## This value should be between 0 and 100.
## The second number is the minimum number of genes 
## that must be selected for an particular pathway to have a p−value
BACKGROUND=50 5
```

## Run PECA_GSA
Once the input parameter file are prepared, you can run the PECA GSA analysis using the following command:

` > ./peca_gsa/bin/gsa <input_parameter_filename_here>`

# Tutorial: PECA-pS Analysis of mRNA-protein Data

## input parameter file

```
## The three files are RNA and protein 
## (FILE_M for degradation proxy, FILE_Y for synthesis proxy)
## input files
FILE_X = TableS2LPS.txt
FILE_M = synM.txt 0
FILE_Y = synH.txt 0

## Indicate that there are two replicates in this data set
N_REP = 2

## Time points in the experiment
TIME = 0 1 2 4 6 9 12

## The smoothing parameters. 
## The first value indicates how smooth the curve should be; 
## a small value will yield a smoother curve (smoother),
## a large value will yield a curve interpolating the data closely (less smooth).
## The second value will cause it to shrink towards the prior mean. 
SMOOTHING= 2.0 1.0

## PECA model parameters are estimated using a sampling-based algorithm called MCMC. 
## This requires a few basic parameters, including the number of burn-in sampling,
## the number of main sampling, and the number of thinning.
## Typical model fit with thousands of genes takes around 2 hours or so,
## which is why we use pre-fitted models during this tutorial
N_BURN = 1000
N_THIN = 10
N_SAMPLE = 1000
```

## Run PECA-pS

Once the input parameter file and the two input files are prepared, you can run the PECA analysis using the following command:

`> ./peca_R/bin/peca <input_parameter_filename_here>`

After the completion of the MCMC, run the Python script to get the summary and gene- specific plots

`> python3 peca_r.py`

# Tutorial: PECA-R Analysis of mRNA-protein Data

## input parameter file

```
## The two files are RNA and protein input files
FILE_X = infX.txt 0
FILE_Y = TableS1LPSmh.txt

## Indicate that there are two replicates in this data set
N_REP = 2

## Time points in the experiment
TIME = 0 1 2 4 6 9 12

## The smoothing parameters. 
## The first value indicates how smooth the curve should be; 
## a small value will yield a smoother curve (smoother),
## a large value will yield a curve interpolating the data closely (less smooth).
## The second value will cause it to shrink towards the prior mean. 
# SMOOTHING= 2.0 1.0

## PECA model parameters are estimated using a sampling-based algorithm called MCMC. 
## This requires a few basic parameters, including the number of burn-in sampling,
## the number of main sampling, and the number of thinning.
## Typical model fit with thousands of genes takes around 2 hours or so,
## which is why we use pre-fitted models during this tutorial
N_BURN = 1000
N_THIN = 10
N_SAMPLE = 1000
```

## Run PECA-R

Once the input parameter file and the two input files are prepared, you can run the PECA analysis using the following command:

`> ./peca_R/bin/peca <input_parameter_filename_here>`

After the completion of the MCMC, run the Python script to get the summary and gene- specific plots

`> python3 peca_r.py`

