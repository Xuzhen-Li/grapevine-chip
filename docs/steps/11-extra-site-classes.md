# 11. Sites the notes add but do not script

## Figures

Published figures and photographs that illustrate this page, from the [figure gallery](../../figures/verified_20261224/README.md) ([中文](../../figures/verified_20261224/README.zh.md)). Sources and licences are given under each figure.

![Validation of polymorphisms associated with seed-to-berry ratio (A), berry colour (B) and muscat taste (C) in the fruit-bearing genotypes of the breeding parental and flower sex panels.](../../figures/verified_20261224/vitis22k2026_fig5_trait_snp_validation_berry_color.jpg)

*Validation of polymorphisms associated with seed-to-berry ratio (A), berry colour (B) and muscat taste (C) in the fruit-bearing genotypes of the breeding parental and flower sex panels.* Costantini L, Micheletti D, Bettinelli P, Minio A, Spina L, Nicolini D, Troggio M, Cantù D, Vezzulli S, Bianco L (2026). An advanced genotyping tool to inspect grapevine variability: the Axiom Vitis22K SNP array. *Frontiers in Plant Science*, Fig. 5. [doi:10.3389/fpls.2026.1771381](https://doi.org/10.3389/fpls.2026.1771381) ([PMC13041636](https://pmc.ncbi.nlm.nih.gov/articles/PMC13041636/)); image file: [PMC open-access dataset](https://pmc-oa-opendata.s3.amazonaws.com/PMC13041636.1/fpls-17-1771381-g005.jpg). Licence: CC BY 4.0; reproduced unchanged.


## Input

- Lines 498–499, sites added from a 10k set. The notes say the paste-back result already exists. No steps.
- Lines 508–510, breeding sites: per-population MAF, at least half of the groups above 0.2 (0.5*0.2?), typed sites taken from GWAS. No command.
- Lines 512–513, private sites: MAF = 0 inside a population and very small in the others. No command.
- Lines 515–517, deduplicate. The notes sketch `cat file1 file2 file3.... > final_merge |sort | uniq`. The redirect is written that way in the notes. It is not a finished command.

## Do

```bash
# No command was written down for this step.
```

## Get

- No output file is named for the 10k paste-back, the breeding sites, or the private sites.
- The dedup sketch is not a finished command, so it is not run here.
