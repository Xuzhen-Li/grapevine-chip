# 5. Mean depth

## Figures

Published figures and photographs that illustrate this page, from the [figure gallery](../../figures/verified_20261224/README.md) ([中文](../../figures/verified_20261224/README.zh.md)). Sources and licences are given under each figure.

![Performance of a capture assay for regulatory regions: target coverage depth, specificity and genome coverage breadth across diploid, tetraploid and hexaploid wheat and relatives, and variant density along chromosomes. A wheat example, used to show depth and coverage statistics of capture data.](../../figures/verified_20261224/wheatcapture2023_fig2_capture_coverage_performance.jpg)

*Performance of a capture assay for regulatory regions: target coverage depth, specificity and genome coverage breadth across diploid, tetraploid and hexaploid wheat and relatives, and variant density along chromosomes. A wheat example, used to show depth and coverage statistics of capture data.* Zhang J, Debernardi JM, Burguener GF, Choulet F, Paux E, O'Connor L, Enk J, Dubcovsky J (2023). A second-generation capture panel for cost-effective sequencing of genome regulatory regions in wheat and relatives. *The Plant Genome*, Fig. 2. [doi:10.1002/tpg2.20296](https://doi.org/10.1002/tpg2.20296) ([PMC12807264](https://pmc.ncbi.nlm.nih.gov/articles/PMC12807264/)); image file: [PMC open-access dataset](https://pmc-oa-opendata.s3.amazonaws.com/PMC12807264.1/TPG2-16-e20296-g002.jpg). Licence: CC BY 4.0; reproduced unchanged.


## Input

- Recorded in the local notebook at lines 325–338, under this step.
- The notes say 10 reads, and the pasted flag is `--min-meanDP 10`.
- The pasted cluster script runs on `core.0.4mis0.05maf.ld0.3.snp.vcf.gz`, `core.0.4mis0.05maf.ld0.1.snp.vcf.gz`, and `core.0.4mis0.05maf.ld0.4.snp.vcf.gz`.

## Do

```bash
vcftools --min-meanDP 10
```

## Get

- The same three names with `_dp10` appended.
- How the r² 0.4 file was produced is not pasted (see step 4).
