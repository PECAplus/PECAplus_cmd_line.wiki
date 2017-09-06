_The Python script will produce the following output:_

# data R CPS.txt
This file contains log<sub>e</sub>-transformed mRNA and protein data, rate parameters and change points scores. The columns headers are:
* **R**X where X is the time point  
  * the synthesis rates for PECA-R and PECA-pS
  * the rates ratio for PECA
* **signedCPS**X where X is the time point, the change point score (for PECA) or the synthesis change point score(for PECA-R,PECA-pS) by the direction of the change (’-’ indicates down regulation).
* (PECA-core and PECA-N only) **FDR**X where X is the time point, the false discovery rates for the rate ratios
* (PECA-R and PECA-pS only) **D**X where X is the time point, the degradation rates
* (PECA-R and PECA-pS only) **signedCPD**X where X is the time point, the change point score for degradation rates by the direction of the change (’-’ indicates down regulation).
* (PECA-R and PECA-pS only) **FDR_S**X where X is the time point, the FDR for synthesis rates
* (PECA-R and PECA-pS only) **FDR_D**X where X is the time point, the FDR for degradation rates

# mRNAprot.pdf
The gene-specific plots.

---

_The GSA module gives the following output:_
# Goterms.txt
A table of p-values corresponding to the CPS in PECA analysis. The columns headers are:
* **GO\_size**, the number of genes in the pathway
* **GO\_EdgeCount** (PECA-N only), the number of edges incident to the gene.
* **GO\_size\_background**, the number of genes in the pathway that appears in the experimental data.
* **Up(X)** where X is the time point, the p-value based on the number of up-regulated genes
* **MaxSig(Up)**, the maximum of −log<sub>10</sub>(Up(X)) for all X.
* **Down(X)** where X is the time point, the p-value based on the number of down-regulated genes
* **MaxSig(Down)**, the maximum of −log<sub>10</sub>(Down(X)) for all X.
* **Sig(X)** where X is the time point, the p-value based on the number of up-regulated and down-regulated genes
* **Max(Both)**, the maximum of −log<sub>10</sub>(Sig(X)) for all X.

