PECA expects three mandatory input files. These include **gene data**, **protein data**. The last file is a container for input parameters, which describes the name of the two data files, the number of replicates, and the time points (example files can be found in the [examples](https://github.com/PECAplus/PECAplus_cmd_line/tree/master/examples) folder).

  The PECA software requires that the user provide the following options for data processing and modeling:
* **FILE\_X**:  
The name of the tab-delimited file containing the mRNA data.  
Append `0` after a whitespace to switch off log<sub>e</sub>-transformation.
* **FILE\_M (PECA-pS only)**:  
The name of the tab-delimited file containing the M channel (degradation proxy) data.  
Append `0` after a whitespace to switch off log<sub>e</sub>-transformation.  
The PECA software will match the rows by the gene IDs, and only gene IDs that appear in all 3 files FILE\_M, FILE\_X and FILE\_Y will be analyzed.
* **FILE\_Y**:
    * for PECA-pS: The name of the tab-delimited file containing the H channel (synthesis proxy) data.  
Append `0` after a whitespace to switch off log<sub>e</sub>-transformation.  
The PECA software will match the rows by the gene IDs, only gene IDs that appear in all 3 files FILE\_M, FILE\_X and FILE\_Y will be analyzed. 
    * for all other PECA modules: The name of the tab-delimited file containing the protein data.  
Append `0` after a whitespace to switch off log<sub>e</sub>-transformation.  
The PECA software will match the rows by the gene IDs, only gene ID that appear in both FILE\_X and FILE\_Y will be analysed.
* **TIME**: The time points.
* **SMOOTHING**: The smoothing parameters. Two positive real number separated by a whitespace.  
Remove line if no smoothing is required.
* **N\_BURN**: Number of burn-in.
* **N\_THIN**: Number of thinning.
* **N\_SAMPLE**: Number of MCMC samples to collect.  
Note that  
`(total number of iteration) = N_BURN + N_THIN × N_SAMPLE`  

If module data (network information) is used, the following options need to be set:
* **MODULE**: The name of the file containing the module data. Exclude this line when module data is not used.


The PECA GSA software requires that the user provide the following options for data processing and modeling:
* **FDR cutoff**: The FDR cutoff for the selection of genes. Values should be between 0 and 1.
* **GO term table**: The pathway / gene group / biological function data.
* **BACKGROUND**: The first number is the minimum percentage of genes in ’data R CPS’ for a pathway to be analysed. This value should be between 0 and 100. The second number is the minimum number of genes that must be selected for an particular pathway to tested (otherwise p-value 1 is reported for the pathway). This value should be a positive integer.
* **SYNTHESIS(PECA-R,PECA-pS only)**: 1 to indicate GSA on the synthesis rates, 0 to indicate GSA on the degradation rates.
