# 11. Sites the notes add but do not script

## Figures

Published figures and photographs illustrating this page come from the [figure gallery](../../figures/verified_20261224/README.md) ([中文](../../figures/verified_20261224/README.zh.md)). Sources and licences are listed under each figure.

![Validation of polymorphisms associated with seed-to-berry ratio (A), berry colour (B) and muscat taste (C) in the fruit-bearing genotypes of the breeding parental and flower sex panels.](../../figures/verified_20261224/vitis22k2026_fig5_trait_snp_validation_berry_color.jpg)

*Validation of polymorphisms associated with seed-to-berry ratio (A), berry colour (B) and muscat taste (C) in the fruit-bearing genotypes of the breeding parental and flower sex panels.* Costantini L, Micheletti D, Bettinelli P, Minio A, Spina L, Nicolini D, Troggio M, Cantù D, Vezzulli S, Bianco L (2026). An advanced genotyping tool to inspect grapevine variability: the Axiom Vitis22K SNP array. *Frontiers in Plant Science*, Fig. 5. [doi:10.3389/fpls.2026.1771381](https://doi.org/10.3389/fpls.2026.1771381) ([PMC13041636](https://pmc.ncbi.nlm.nih.gov/articles/PMC13041636/)); image file: [PMC open-access dataset](https://pmc-oa-opendata.s3.amazonaws.com/PMC13041636.1/fpls-17-1771381-g005.jpg). Licence: CC BY 4.0; reproduced unchanged.

## Input

Three additional site classes appear in the notes without accompanying commands or procedural steps. At lines 498–499, sites are added from a 10k set, where the notes state only that the paste-back result already exists. At lines 508–510, breeding sites are specified by per-population MAF with at least half of the groups above 0.2 (0.5*0.2?), alongside typed sites taken from GWAS. At lines 512–513, private sites are defined as having MAF = 0 inside a population and very small values in the others.

At lines 515–517, deduplication is sketched as `cat file1 file2 file3.... > final_merge |sort | uniq`. The redirect appears that way in the notes, so the line is not a finished command.

## Do

```bash
# No command was written down for this step.
```

## Get

No output file is named for the 10k paste-back, the breeding sites, or the private sites. Because the deduplication sketch is not a finished command, it is not run here.
