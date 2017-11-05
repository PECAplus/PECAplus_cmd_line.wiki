Note: PECA-core and PECA-N uses the same binary and Python script in the [peca\_core](https://github.com/PECAplus/PECAplus_cmd_line/tree/master/peca_core) folder, PECA-R and PECA-pS uses the same set of binary and Python script in [peca\_r](https://github.com/PECAplus/PECAplus_cmd_line/tree/master/peca_R) folder. All files in [examples](https://github.com/PECAplus/PECAplus_cmd_line/tree/master/examples) are in Unix format, please use [unix2dos](https://en.wikipedia.org/wiki/Unix2dos) if you are on Windows platform.
# Tutorial: PECA, PECA-N Analysis of mRNA-protein Data
## input parameter file
[input parameter file](https://github.com/PECAplus/PECAplus_cmd_line/blob/master/examples/peca_n/input_params.txt)

## Run PECA
Once the input parameter file and the two input files are prepared, you can run the PECA analysis using the following command:

`> ./peca_core/peca_core_bin <input_parameter_filename_here>`

The above step may take a long time (e.g. 1 hour). Hence do not log off your computer. If you are using linux platform, you can launch the command in screen interface while you are offline.

After the completion of the MCMC, run the Python script [peca\_core.py](https://github.com/PECAplus/PECAplus_cmd_line/blob/master/peca_core/peca_core.py "peca_core.py") to get the summary and gene-specific plots

`> python3 peca_core.py`

The output files are described in the Analysis Output section.

## PECA\_GSA input file
Following this step, a GSA analysis can be done on the change points scores. First the input parameter file:

[input parameter file](https://github.com/PECAplus/PECAplus_cmd_line/blob/master/examples/peca_gsa/input_params.txt)

## Run PECA\_GSA
Once the input parameter file is prepared, you can run the PECA GSA analysis using the following command:

` > ./peca_gsa/gsa_bin <input_parameter_filename_here>`

# Tutorial: PECA-pS Analysis of mRNA-protein Data

## input parameter file

[input parameter file](https://github.com/PECAplus/PECAplus_cmd_line/blob/master/examples/peca_ps/input_params.txt)

## Run PECA-pS

Once the input parameter file and the two input files are prepared, you can run the PECA analysis using the following command:

`> ./peca_R/peca_r_bin <input_parameter_filename_here>`

After the completion of the MCMC, run the Python script [peca\_r.py](https://github.com/PECAplus/PECAplus_cmd_line/blob/master/peca_R/peca_r.py "peca_r.py") to get the summary and gene-specific plots

`> python3 peca_r.py`

# Tutorial: PECA-R Analysis of mRNA-protein Data

## input parameter file

[input parameter file](https://github.com/PECAplus/PECAplus_cmd_line/blob/master/examples/peca_r/input_params.txt)

## Run PECA-R

Once the input parameter file and the two input files are prepared, you can run the PECA analysis using the following command:

`> ./peca_R/peca_r_bin <input_parameter_filename_here>`

After the completion of the MCMC, run the Python script [peca\_r.py](https://github.com/PECAplus/PECAplus_cmd_line/blob/master/peca_R/peca_r.py "peca_r.py") to get the summary and gene-specific plots

`> python3 peca_r.py`

# Tutorial: PECA, PECA-N for mRNA-level inference
## input parameter file
[input parameter file](https://github.com/PECAplus/PECAplus_cmd_line/blob/master/examples/peca_mRNA/input_params.txt)

For mRNA-level analysis, you can can place the mRNA data as **FIlE\_Y**, and leave **FIlE_X** empty.

## Run PECA
Once the input parameter file and the two input files are prepared, you can run the PECA analysis using the following command:

`> ./peca_core/peca_core_bin <input_parameter_filename_here>`

After the completion of the MCMC, run the Python script [peca\_core.py](https://github.com/PECAplus/PECAplus_cmd_line/blob/master/peca_core/peca_core.py "peca_core.py") to get the summary and gene-specific plots

`> python3 peca_core.py`

