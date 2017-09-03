Note: The input parameter files appears as `input_params.txt` in the [examples](https://github.com/PECAplus/PECAplus_cmd_line/tree/master/examples) folder. PECA-core and PECA-N uses the same set of binary and Python script in the [peca_core](https://github.com/PECAplus/PECAplus_cmd_line/tree/master/peca_core) folder, PECA-R and PECA-PS uses the same set binary and Python script in [peca_r](https://github.com/PECAplus/PECAplus_cmd_line/tree/master/peca_R) folder. All files in [examples](https://github.com/PECAplus/PECAplus_cmd_line/tree/master/examples) are in Unix format, please use [unix2dos](https://en.wikipedia.org/wiki/Unix2dos) if you are on Windows platform.
# Tutorial: PECA, PECA-N Analysis of mRNA-protein Data
## input parameter file
[input parameter file](https://github.com/PECAplus/PECAplus_cmd_line/blob/master/examples/peca_n/input_params.txt)

## Run PECA
Once the input parameter file and the two input files are prepared, you can run the PECA analysis using the following command:

`> ./peca_core/bin/peca <input_parameter_filename_here>`

After the completion of the MCMC, run the Python script [peca_core.py](https://github.com/PECAplus/PECAplus_cmd_line/blob/master/peca_core/peca_core.py "peca_core.py") to get the summary and gene-specific plots

`> python3 peca_core.py`

## PECA_GSA input file
Optionally, once the PECA analysis is done, a GSA analysis can be done on the change points scores. First the input file:

[input parameter file](https://github.com/PECAplus/PECAplus_cmd_line/blob/master/examples/peca_gsa/input_params.txt)

## Run PECA_GSA
Once the input parameter file are prepared, you can run the PECA GSA analysis using the following command:

` > ./peca_gsa/bin/gsa <input_parameter_filename_here>`

# Tutorial: PECA-pS Analysis of mRNA-protein Data

## input parameter file

[input parameter file](https://github.com/PECAplus/PECAplus_cmd_line/blob/master/examples/peca_ps/input_params.txt)

## Run PECA-pS

Once the input parameter file and the two input files are prepared, you can run the PECA analysis using the following command:

`> ./peca_R/bin/peca <input_parameter_filename_here>`

After the completion of the MCMC, run the Python script [peca_r.py](https://github.com/PECAplus/PECAplus_cmd_line/blob/master/peca_R/peca_r.py "peca_r.py") to get the summary and gene-specific plots

`> python3 peca_r.py`

# Tutorial: PECA-R Analysis of mRNA-protein Data

## input parameter file

[input parameter file](https://github.com/PECAplus/PECAplus_cmd_line/blob/master/examples/peca_r/input_params.txt)

## Run PECA-R

Once the input parameter file and the two input files are prepared, you can run the PECA analysis using the following command:

`> ./peca_R/bin/peca <input_parameter_filename_here>`

After the completion of the MCMC, run the Python script [peca_r.py](https://github.com/PECAplus/PECAplus_cmd_line/blob/master/peca_R/peca_r.py "peca_r.py") to get the summary and gene-specific plots

`> python3 peca_r.py`

# Tutorial: PECA, PECA-N mRNA-level inference
## input parameter file
[input parameter file](https://github.com/PECAplus/PECAplus_cmd_line/blob/master/examples/peca_mRNA/input_params.txt)

## Run PECA
Once the input parameter file and the two input files are prepared, you can run the PECA analysis using the following command:

`> ./peca_core/bin/peca <input_parameter_filename_here>`

After the completion of the MCMC, run the Python script [peca_core.py](https://github.com/PECAplus/PECAplus_cmd_line/blob/master/peca_core/peca_core.py "peca_core.py") to get the summary and gene-specific plots

`> python3 peca_core.py`

