# 3. Filter MAF and missingness

## Figures

The published figures and photographs illustrating this page come from the [figure gallery](../../figures/verified_20261224/README.md) ([中文](../../figures/verified_20261224/README.zh.md)). Sources and licences are listed under each figure.

![Distribution of polymorphism information content (PIC) values of the SNP markers on a target-capture panel. A rice example, used to show a polymorphism summary of panel markers.](../../figures/verified_20261224/ricecapture2022_fig2_panel_pic_distribution.jpg)

*Distribution of polymorphism information content (PIC) values of the SNP markers on a target-capture panel. A rice example, used to show a polymorphism summary of panel markers.* Lee C, Cheon KS, Shin Y, Oh H, Jeong YM, Jang H, Park YC, Kim KY, Cho HC, Won YJ, Baek J, Cha YS, Kim SL, Kim KH, Ji H (2022). Development and application of a target capture sequencing SNP-genotyping platform in rice. *Genes*, Fig. 2. [doi:10.3390/genes13050794](https://doi.org/10.3390/genes13050794) ([PMC9141132](https://pmc.ncbi.nlm.nih.gov/articles/PMC9141132/)); image file: [PMC open-access dataset](https://pmc-oa-opendata.s3.amazonaws.com/PMC9141132.1/genes-13-00794-g002.jpg). Licence: CC BY 4.0; reproduced unchanged.

## Input

This step is recorded at lines 251–296 of the local notebook, where a loop writes one cluster script per chromosome using `.../Grape.${i}.pass_snp.vcf.gz` as the filter input. Lines 297–298 mention an additional filter that the notes say had already been run, with `Grape.0_05maf_0_4mis_pass_snps_filtered.vcf.gz` named later.

## Do

```bash
vcftools --gzvcf .../Grape.${i}.pass_snp.vcf.gz --max-missing 0.5 --maf 0.01 --min-alleles 2 --max-alleles 2 --recode --stdout | gzip
gatk MergeVcfs
```

## Get

The filtering command writes per-chromosome outputs named `Grape.${i}.0_01maf_0_5mis_pass_snps_filtered.vcf.gz`. In the following merge script, the `-I` input names use `0_1maf` instead of `0_01maf`, a filename change the notes do not explain. The merge step itself is a pasted cluster job running `gatk MergeVcfs` across chromosomes 1–19 to produce `Grape.0_1maf_0_5mis_pass_snps_filtered.vcf.gz`.

No `vcftools` command for `--maf 0.05` or `--max-missing 0.4` appears in the later section; the notes state that this filter had already been completed.
