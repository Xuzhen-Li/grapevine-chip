# 10. Merge functional positions

## Figures

Published figures and photographs illustrating this page come from the [figure gallery](../../figures/verified_20261224/README.md) ([中文](../../figures/verified_20261224/README.zh.md)). Sources and licences are listed under each figure.

![Strategy for variant selection and the final number of SNPs and InDels tiled on the Axiom Vitis22K SNP array.](../../figures/verified_20261224/vitis22k2026_fig1_variant_selection_strategy.jpg)

*Strategy for variant selection and the final number of SNPs and InDels tiled on the Axiom Vitis22K SNP array.* Costantini L, Micheletti D, Bettinelli P, Minio A, Spina L, Nicolini D, Troggio M, Cantù D, Vezzulli S, Bianco L (2026). An advanced genotyping tool to inspect grapevine variability: the Axiom Vitis22K SNP array. *Frontiers in Plant Science*, Fig. 1. [doi:10.3389/fpls.2026.1771381](https://doi.org/10.3389/fpls.2026.1771381) ([PMC13041636](https://pmc.ncbi.nlm.nih.gov/articles/PMC13041636/)); image file: [PMC open-access dataset](https://pmc-oa-opendata.s3.amazonaws.com/PMC13041636.1/fpls-17-1771381-g001.jpg). Licence: CC BY 4.0; reproduced unchanged.

## Input

This step is recorded in the local notebook at lines 493–494 and 898–905. The inputs are the CDS, exon, and gene `*.maf_array_pos.txt` files for the unpruned set and for r² thresholds of 0.5, 0.3, 0.1, and 0.4.

## Do

```bash
cat *.maf_array_pos.txt | sort|uniq
```

## Get

The merge produces `ld05_maf05mis04dp10_gff3_final_uniq.txt` and the corresponding ld03, ld01, and ld04 files.
