# 3. Filter MAF and missingness

## Figures

Published figures and photographs that illustrate this page, from the [figure gallery](../../figures/verified_20261224/README.md) ([中文](../../figures/verified_20261224/README.zh.md)). Sources and licences are given under each figure.

![Distribution of polymorphism information content (PIC) values of the SNP markers on a target-capture panel. A rice example, used to show a polymorphism summary of panel markers.](../../figures/verified_20261224/ricecapture2022_fig2_panel_pic_distribution.jpg)

*Distribution of polymorphism information content (PIC) values of the SNP markers on a target-capture panel. A rice example, used to show a polymorphism summary of panel markers.* Lee C, Cheon KS, Shin Y, Oh H, Jeong YM, Jang H, Park YC, Kim KY, Cho HC, Won YJ, Baek J, Cha YS, Kim SL, Kim KH, Ji H (2022). Development and application of a target capture sequencing SNP-genotyping platform in rice. *Genes*, Fig. 2. [doi:10.3390/genes13050794](https://doi.org/10.3390/genes13050794) ([PMC9141132](https://pmc.ncbi.nlm.nih.gov/articles/PMC9141132/)); image file: [PMC open-access dataset](https://pmc-oa-opendata.s3.amazonaws.com/PMC9141132.1/genes-13-00794-g002.jpg). Licence: CC BY 4.0; reproduced unchanged.


## Input

- Recorded in the local notebook at lines 251–296, under this step.
- A loop writes one cluster script per chromosome.
- Input named in the filter line: `.../Grape.${i}.pass_snp.vcf.gz`.
- Lines 297–298 are a later filter the notes say was already done. The file named later is `Grape.0_05maf_0_4mis_pass_snps_filtered.vcf.gz`.

## Do

```bash
vcftools --gzvcf .../Grape.${i}.pass_snp.vcf.gz --max-missing 0.5 --maf 0.01 --min-alleles 2 --max-alleles 2 --recode --stdout | gzip
gatk MergeVcfs
```

## Get

- Output name in the filter line: `Grape.${i}.0_01maf_0_5mis_pass_snps_filtered.vcf.gz`.
- The following merge script's `-I` names use `0_1maf` instead of `0_01maf`. The notes do not explain the rename.
- Merge is a pasted cluster `gatk MergeVcfs` of chromosomes 1–19 to `Grape.0_1maf_0_5mis_pass_snps_filtered.vcf.gz`.
- No `vcftools` line for `--maf 0.05` or `--max-missing 0.4` appears in the later section. The notes say that filter was already done.
