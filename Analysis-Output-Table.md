The Python script will produce the following output:

# data R CPS.txt
This file contains log_e-transformed mRNA and protein data, rate parameters and change points scores. The columns headers are:
* RX where X is the time point  
  * the synthesis rates for PECA-R and PECA-pS
91 – the rates ratio for PECA
92 • signedCPSX where X is the time point, the change point score (for PECA) or the
93 synthesis change point score(for PECA-R,PECA-pS) by the direction of the change
94 (’-’ indicates down regulation).
95 • FDRX where X is the time point, the false discovery rates
96 • (PECA-R and PECA-pS only) DX where X is the time point, the degradation rates
97 • (PECA-R and PECA-pS only) signedCPDX where X is the time point, the change
98 point score for degradation rates by the direction of the change (’-’ indicates down
99 regulation).
100 4.2 mRNAprot.pdf
101 The gene-specific plots.
102
103
104 The GSA module gives the following output:
105 4.3 Goterms.txt
106 A table of p-values corresponding to the CPS in PECA analysis. The columns headers
107 are:
108 • GO size, the number of genes in the pathway
109 • GO EdgeCount (PECA-N only), the number of edges incident to the gene.
110 • GO size background, the number of genes in the pathway that appears in the ex-
111 perimental data.
112 • Up(X) where X is the time point, the p-value based on the number of up-regulated
113 genes
114 • MaxSig(Up), the maximum of −log10(Up(X)) for all X.

4

115 • Down(X) where X is the time point, the p-value based on the number of down-
116 regulated genes
117 • MaxSig(Down), the maximum of −log10(Down(X)) for all X.
118 • Sig(X) where X is the time point, the p-value based on the number of up-regulated
119 and down-regulated genes
120 • Max(Both), the maximum of −log10(Sig(X)) for all X.
121 4.4 Tutorial: PECA, PECA-N Analysis of mRNA-protein Data
122 4.4.1 input parameter file
123
124 ## The two f i l e s a re RNA and p r o t e i n i n p u t f i l e s .
125 FILE X = RS mRNA match . t x t
126 FILE Y = RS p rot match . t x t
127
128 ## I n d i c a t e t h a t t h e r e a re two r e p l i c a t e s i n t h i s data s et
129 N REP = 2
130
131 ## We a re p u r p o s e f u l l y g i v i n g an e q u a l l y spaced time p o i n t f o r PECA modeling
132 f o r a reason . When you have i r r e g u l a r l y spaced time i n t e r v a l s , the r at e
133 r a t i o s can be i n a c c u r a t e l y e stimated f o r l a r g e r i n t e r v a l s (30 min i n t e r v a l
134 ve rsus 8 hour i n t e r v a l ) .
135 TIME = 0 1 2 3 4 5 6 7
136
137 ## PECA model pa ramete rs a re e stimated u sing a sampling−based a l g o r it hm c a l l e d
138 MCMC. Thi s r e q u i r e s a few ba s i c parameters , i n c l u d i n g the number of burn
139 −i n sampling , the number of main sampling , and the number of t h i n n i n g .
140 T y p i c a l model f i t w it h thousands of genes ta ke s around 2 hour o r so , which
141 i s we use p r e f i t t e d models d u r i n g t h i s t u t o r i a l .
142 N BURN = 1000
143 N THIN = 10
144 N SAMPLE = 1000
145
146 ## The smoothing pa ramete rs . The f i r s t value i n d i c a t e s how smooth the cu rve
147 should be ; a sma l l value w i l l y i e l d a smoother cu rve ( smoother ) , a l a r g e
148 value a cu rve i n t e r p o l a t i n g the data c l o s e l y ( l e s s smooth ) . The second
149 value i n d i c a t e s how much the cu rve s h r i n k towa rd the p r i o r mean ; a sma l l
150 value w i l l cause i t t o s h r i n k towa rd the p r i o r mean . Suggested value s a re
151 here :
152 SMOOTHING= 2.0 1.0
153
154 ## For PECA−N only , the f i l e t h a t g i ve s the pathway i nf o rm at i o n . MODULE SIZE
155 i n d i c a t e s the minimum and maximum s i z e of the pathway t o be used i n the
156 a n a l y s i s .
157 MODULE= 9606. p r o t e i n . a ct i o n s . v10 . 5 ensg . t x t
158 %MODULE SIZE=0 20

5

159

160 4.4.2 Run PECA
161 Once the input parameter file and the two input files are prepared, you can run the PECA
162 analysis using the following command:
163
164 > . / peca / b i n / peca i n p ut p a r am et e r f i l e n am e h e r e 165

166 After the completion of the MCMC, run the Python script to get the summary and gene-
167 specific plots
168
169 > python3 peca . py 170

171 4.4.3 PECA GSA input file
172 Optionally, once the PECA analysis is done, a GSA analysis can be done on the change
173 points scores. First the input file:
174
175 ## the FDR c u t o f f f o r the s e l e c t i o n of genes w it h s i g n i f c a n t change p o i n t
176 sco res
177 FDR cutoff =.05
178
179 ## the GO term t a b l e
180 GO te rm table=GE combinedpathways human ensg . t x t
181
182 ## The f i r s t number i s the minimum pe rcentage of genes i n ’ data R CPS ’ f o r a
183 pathway t o be analysed . Thi s value should be between 0 and 100. The second
184 number i s the minimum number of genes t h a t must be s e l e ct e d f o r an
185 p a r t i c u l a r pathway t o have a p−value
186 BACKGROUND=50 5 187

188 4.4.4 Run PECA GSA
189 Once the input parameter file are prepared, you can run the PECA GSA analysis using
190 the following command:
191
192 > . / peca gsa / b i n / gsa i n p ut p a r am et e r f i l e n am e h e r e 193

6

194 4.5 Tutorial: PECA-R Analysis of mRNA-protein Data
195 4.5.1 input parameter file
196
197 ## The two f i l e s a re RNA and p r o t e i n i n p u t f i l e s .
198 FILE X = i nf X . t x t 0
199 FILE Y = TableS1LPSmh . t x t
200
201 ## I n d i c a t e t h a t t h e r e a re two r e p l i c a t e s i n t h i s data s et
202 N REP = 2
203
204 ## Time p o i nt s i n the expe riment
205 TIME = 0 1 2 4 6 9 12
206
207 ## The smoothing pa ramete rs . The f i r s t value i n d i c a t e s how smooth the cu rve
208 should be ; a sma l l value w i l l y i e l d a smoother cu rve ( smoother ) , a l a r g e
209 value a cu rve i n t e r p o l a t i n g the data c l o s e l y ( l e s s smooth ) . The second
210 value i n d i c a t e how much the cu rve s h r i n k towa rd the p r i o r mean ; a sma l l
211 value w i l l cause i t t o s h r i n k towa rd the p r i o r mean
212 #SMOOTHING= 2.0 1.0
213
214 ## PECA model pa ramete rs a re e stimated u sing a sampling−based a l g o r it hm c a l l e d
215 MCMC. Thi s r e q u i r e s a few ba s i c parameters , i n c l u d i n g the number of burn
216 −i n sampling , the number of main sampling , and the number of t h i n n i n g .
217 T y p i c a l model f i t w it h thousands of genes ta ke s around 2 hour o r so , which
218 i s we use p r e f i t t e d models d u r i n g t h i s t u t o r i a l .
219 N BURN = 1000
220 N THIN = 10
221 N SAMPLE = 1000 222

223 4.5.2 Run PECA-R
224 Once the input parameter file and the two input files are prepared, you can run the PECA
225 analysis using the following command:
226
227 > . / peca / b i n / peca i n p ut p a r am et e r f i l e n am e h e r e 228

229 After the completion of the MCMC, run the Python script to get the summary and gene-
230 specific plots
231
232 > python3 peca . py 233

7

234 4.6 Tutorial: PECA-pS Analysis of mRNA-protein Data
235 4.6.1 input parameter file
236
237 ## The t h r e e f i l e s a re RNA and p r o t e i n ( FILE M f o r deg radation proxy , FILE Y
238 f o r s y nt h e s i s p roxy ) i n p ut f i l e s .
239 FILE X = TableS2LPS . t x t
240 FILE M = synM . t x t 0
241 FILE Y = synH . t x t 0
242
243 ## I n d i c a t e t h a t t h e r e a re two r e p l i c a t e s i n t h i s data s et
244 N REP = 2
245
246 ## Time p o i nt s i n the expe riment
247 TIME = 0 1 2 4 6 9 12
248
249 ## The smoothing pa ramete rs . The f i r s t value i n d i c a t e how smooth the cu rve
250 should be ; a sma l l value w i l l y i e l d a smoother cu rve ( smoother ) , a l a r g e
251 value a cu rve i n t e r p o l a t i n g the data c l o s e l y ( l e s s smooth ) . The second
252 value i n d i c a t e how much the cu rve s h r i n k towa rd the p r i o r mean ; a sma l l
253 value w i l l cause i t t o s h r i n k towa rd the p r i o r mean
254 SMOOTHING= 2.0 1.0
255
256 ## PECA model pa ramete rs a re e stimated u sing a sampling−based a l g o r it hm c a l l e d
257 MCMC. Thi s r e q u i r e s a few ba s i c parameters , i n c l u d i n g the number of burn
258 −i n sampling , the number of main sampling , and the number of t h i n n i n g .
259 T y p i c a l model f i t w it h thousands of genes ta ke s around 2 hour o r so , which
260 i s we use p r e f i t t e d models d u r i n g t h i s t u t o r i a l .
261 N BURN = 1000
262 N THIN = 10
263 N SAMPLE = 1000 264

265 4.6.2 Run PECA-pS
266 Once the input parameter file and the two input files are prepared, you can run the PECA
267 analysis using the following command:
268
269 > . / peca / b i n / peca i n p ut p a r am et e r f i l e n am e h e r e 270

271 After the completion of the MCMC, run the Python script to get the summary and gene-
272 specific plots
273
274 > python3 peca . py 275

8

276 5 Copyrights
277 Copyright (C) <2017> Guoshou Teo < gt49@nyu.edu >, Christine Vogel < cvogel@nyu.edu
278 >, and Hyungwon Choi < hwchoi@nus.edu.sg