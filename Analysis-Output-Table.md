_The Python script (peca\_[name].py) will produce the following output:_

# data\_R\_CPS.txt
This file contains log<sub>e</sub>-transformed mRNA and protein data, rate parameters and change points scores. The columns headers are as follows. The symbol "x" in the header indicates a time point (e.g. R0 is the rate or rate ratio in the first time period):
* **R**x  
  * synthesis rates for PECA-R and PECA-pS
  * rates ratios for PECA and PECA-N
* **signedCPS**x: the change point score (for PECA) or the synthesis change point score(for PECA-R, PECA-pS) by the direction of change (’-’ indicates down regulation).
* PECA-core and PECA-N only
  * **FDR**x: false discovery rates for rate ratios
* PECA-R and PECA-pS only
  * **D**x: degradation rates
  * **signedCPD**x: change point score for degradation rates by direction of change (’-’ indicates down regulation).
  * **FDR_S**x: FDR for changes in synthesis rates
  * **FDR_D**x: FDR for changes in degradation rates

# mRNAprot.pdf
The gene-specific plots.

---

_GSA module gives the following output:_
# Goterms.txt
A table of p-values corresponding to the CPS in PECA analysis. The columns headers are:
* **GO\_size**: number of genes in the pathway
* **GO\_EdgeCount** (PECA-N only): number of edges connecting the gene.
* **GO\_size\_background**: the number of genes in the pathway that appears in the experimental data.
* **Up(x)**: the p-value based on the number of up-regulated genes
* **MaxSig(Up)**: the maximum of −log<sub>10</sub>(Up(x)) of all x.
* **Down(x)**: the p-value based on the number of down-regulated genes
* **MaxSig(Down)**: the maximum of −log<sub>10</sub>(Down(x)) of all x.
* **Sig(x)**: the p-value based on the number of up-regulated and down-regulated genes
* **Max(Both)**: the maximum of −log<sub>10</sub>(Sig(x)) of all x.

