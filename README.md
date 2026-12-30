# Pokkali Salt-Response Candidate Genes

**Question:** Which genes increase under salt stress in salt-tolerant Pokkali but not in salt-sensitive 93-11?

**Data:** GEO GSE346554 combined FPKM file. Pokkali (POK, library W41, salt-tolerant) and 93-11 (salt-sensitive), control vs 150 mM NaCl, 2 biological replicates each.

**Method:** log2((salt FPKM + 1) / (control FPKM + 1)) per replicate. Candidate genes: increase of at least 1 (about two-fold) in both Pokkali replicates, and a mean change below 0.5 in 93-11.

**Result:** 109 candidate genes. The top candidate is LOC_Os01g45659 (about 15-fold increase in Pokkali, almost no change in 93-11). See `hero_genes.csv`.

**Limitation:** Only 2 replicates per group, so no statistical test was done. These are candidates, not proof. FPKM is less suited to comparing groups than raw counts, and the thresholds were chosen by me. No laboratory validation or gene function analysis yet.

**Next step:** Look up candidate gene functions (RAP-DB) and check whether they relate to salt tolerance.
