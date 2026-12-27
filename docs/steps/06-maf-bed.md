# 6. Recompute MAF and make a BED

## Figures

The published figures and photographs illustrating this page come from the [figure gallery](../../figures/verified_20261224/README.md) ([中文](../../figures/verified_20261224/README.zh.md)). Sources and licences are listed under each figure.

![Distribution of polymorphism information content (PIC) values of the SNP markers on a target-capture panel. A rice example, used to show a polymorphism summary of panel markers.](../../figures/verified_20261224/ricecapture2022_fig2_panel_pic_distribution.jpg)

*Distribution of polymorphism information content (PIC) values of the SNP markers on a target-capture panel. A rice example, used to show a polymorphism summary of panel markers.* Lee C, Cheon KS, Shin Y, Oh H, Jeong YM, Jang H, Park YC, Kim KY, Cho HC, Won YJ, Baek J, Cha YS, Kim SL, Kim KH, Ji H (2022). Development and application of a target capture sequencing SNP-genotyping platform in rice. *Genes*, Fig. 2. [doi:10.3390/genes13050794](https://doi.org/10.3390/genes13050794) ([PMC9141132](https://pmc.ncbi.nlm.nih.gov/articles/PMC9141132/)); image file: [PMC open-access dataset](https://pmc-oa-opendata.s3.amazonaws.com/PMC9141132.1/genes-13-00794-g002.jpg). Licence: CC BY 4.0; reproduced unchanged.

## Input

This step is recorded at lines 342–388 of the local notebook as a pasted cluster job on `core.0.4mis0.05maf.ld0.3.snp_dp10.vcf.gz`. Further down, lines 573–591 contain another pasted cluster script (`frq2_all`) that recomputes `--freq2` for r² 0.1, 0.4, 0.5, and 0.7, for `ldtotal`, and for several `panel.*` VCFs. One input listed there is `core.0.4mis0.05maf.ld0.7.snp_dp10.vcf.gz`, although no pruning command for 0.7 was pasted.

## Do

```bash
vcftools --freq
vcftools --freq2
vcftools --counts
vcftools --counts2
awk '{if($5<$6)print $1"\t"$2"\t"$2+1"\t"$5; else print $1"\t"$2"\t"$2+1"\t"$6}' ld3_freq2.frq > ld03_maf2bed.bed
```

## Get

The notes state that plink `--freq` was not usable. Downstream steps use `ld03_maf2bed.bed`, which records the smaller of the two `--freq2` allele frequencies as the score on a 1 bp interval. A second awk command writes the sites without the score to `ld03_maf2sites.bed`, though the body of that command was not pasted.
