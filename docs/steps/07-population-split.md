# 7. Split named populations

## Figures

The published figures and photographs illustrating this page come from the [figure gallery](../../figures/verified_20261224/README.md) ([中文](../../figures/verified_20261224/README.zh.md)). Sources and licences are listed under each figure.

![Principal component analysis (PCA) of SNP data from the panel genotyped with the Vitis22K array, coloured by taxonomic class; PC1 separates wild and cultivated Vitis groups and their hybrids, PC2 separates V. vinifera ssp. sativa and sylvestris.](../../figures/verified_20261224/vitis22k2026_fig3_pca_taxonomic_classes.jpg)

*Principal component analysis (PCA) of SNP data from the panel genotyped with the Vitis22K array, coloured by taxonomic class; PC1 separates wild and cultivated Vitis groups and their hybrids, PC2 separates V. vinifera ssp. sativa and sylvestris.* Costantini L, Micheletti D, Bettinelli P, Minio A, Spina L, Nicolini D, Troggio M, Cantù D, Vezzulli S, Bianco L (2026). An advanced genotyping tool to inspect grapevine variability: the Axiom Vitis22K SNP array. *Frontiers in Plant Science*, Fig. 3. [doi:10.3389/fpls.2026.1771381](https://doi.org/10.3389/fpls.2026.1771381) ([PMC13041636](https://pmc.ncbi.nlm.nih.gov/articles/PMC13041636/)); image file: [PMC open-access dataset](https://pmc-oa-opendata.s3.amazonaws.com/PMC13041636.1/fpls-17-1771381-g003.jpg). Licence: CC BY 4.0; reproduced unchanged.

## Input

This step is recorded at lines 390–406 of the local notebook, which names the groups `CG1-6`, `WWE12`, and `WEE12` without defining them. A loop over `*.info` files writes cluster scripts that subset the MAF 0.05 and missingness 0.4 VCF.

## Do

```bash
vcftools --keep
```

## Get

The output is one VCF per `*.info` group listed above. No output filename is recorded in this step.
