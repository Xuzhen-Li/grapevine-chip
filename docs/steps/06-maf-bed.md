# 6. Recompute MAF and make a BED

## Figures

Published figures and photographs that illustrate this page, from the [figure gallery](../../figures/verified_20261224/README.md) ([中文](../../figures/verified_20261224/README.zh.md)). Sources and licences are given under each figure.

![Distribution of polymorphism information content (PIC) values of the SNP markers on a target-capture panel. A rice example, used to show a polymorphism summary of panel markers.](../../figures/verified_20261224/ricecapture2022_fig2_panel_pic_distribution.jpg)

*Distribution of polymorphism information content (PIC) values of the SNP markers on a target-capture panel. A rice example, used to show a polymorphism summary of panel markers.* Lee C, Cheon KS, Shin Y, Oh H, Jeong YM, Jang H, Park YC, Kim KY, Cho HC, Won YJ, Baek J, Cha YS, Kim SL, Kim KH, Ji H (2022). Development and application of a target capture sequencing SNP-genotyping platform in rice. *Genes*, Fig. 2. [doi:10.3390/genes13050794](https://doi.org/10.3390/genes13050794) ([PMC9141132](https://pmc.ncbi.nlm.nih.gov/articles/PMC9141132/)); image file: [PMC open-access dataset](https://pmc-oa-opendata.s3.amazonaws.com/PMC9141132.1/genes-13-00794-g002.jpg). Licence: CC BY 4.0; reproduced unchanged.


## Input

- Recorded in the local notebook at lines 342–388, under this step.
- Pasted cluster job on `core.0.4mis0.05maf.ld0.3.snp_dp10.vcf.gz`.
- Lines 573–591 recompute `--freq2` for r² 0.1, 0.4, 0.5, and 0.7, for `ldtotal`, and for several `panel.*` VCFs. That block is also a pasted cluster script (`frq2_all`).
- One input named there is `core.0.4mis0.05maf.ld0.7.snp_dp10.vcf.gz`. No prune command for 0.7 was pasted.

## Do

```bash
vcftools --freq
vcftools --freq2
vcftools --counts
vcftools --counts2
awk '{if($5<$6)print $1"\t"$2"\t"$2+1"\t"$5; else print $1"\t"$2"\t"$2+1"\t"$6}' ld3_freq2.frq > ld03_maf2bed.bed
```

## Get

- The notes say plink `--freq` was not usable.
- The BED used downstream is `ld03_maf2bed.bed`. The score is the smaller of the two `--freq2` allele frequencies, on a 1 bp interval.
- A second awk writes sites without the score (`ld03_maf2sites.bed`). That second awk body was not pasted.
