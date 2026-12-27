# 15. Local files checked and not used as steps

## Figures

Published figures and photographs that illustrate this page, from the [figure gallery](../../figures/verified_20261224/README.md) ([中文](../../figures/verified_20261224/README.zh.md)). Sources and licences are given under each figure.

![Distribution of the SNP markers of a target-capture sequencing panel across the rice reference genome; rows are 1 Mbp intervals and the number in each cell is the SNP count. A rice example, used to show how panel sites spread across a genome.](../../figures/verified_20261224/ricecapture2022_fig1_panel_snp_distribution.jpg)

*Distribution of the SNP markers of a target-capture sequencing panel across the rice reference genome; rows are 1 Mbp intervals and the number in each cell is the SNP count. A rice example, used to show how panel sites spread across a genome.* Lee C, Cheon KS, Shin Y, Oh H, Jeong YM, Jang H, Park YC, Kim KY, Cho HC, Won YJ, Baek J, Cha YS, Kim SL, Kim KH, Ji H (2022). Development and application of a target capture sequencing SNP-genotyping platform in rice. *Genes*, Fig. 1. [doi:10.3390/genes13050794](https://doi.org/10.3390/genes13050794) ([PMC9141132](https://pmc.ncbi.nlm.nih.gov/articles/PMC9141132/)); image file: [PMC open-access dataset](https://pmc-oa-opendata.s3.amazonaws.com/PMC9141132.1/genes-13-00794-g001.jpg). Licence: CC BY 4.0; reproduced unchanged.

![Distribution of marker density on the grapevine integrated map built from three mapping populations genotyped with the Vitis18K SNP chip; markers are counted in 5 cM bins along each chromosome.](../../figures/verified_20261224/vitis18k2022_fig5_marker_density_integrated_map.jpg)

*Distribution of marker density on the grapevine integrated map built from three mapping populations genotyped with the Vitis18K SNP chip; markers are counted in 5 cM bins along each chromosome.* Vervalle JA, Costantini L, Lorenzi S, Pindo M, Mora R, Bolognesi G, Marini M, Lashbrooke JG, Tobutt KR, Vivier MA, Roodt-Wilding R, Grando MS, Bellin D (2022). A high-density integrated map for grapevine based on three mapping populations genotyped by the Vitis18K SNP chip. *Theoretical and Applied Genetics*, Fig. 5. [doi:10.1007/s00122-022-04225-6](https://doi.org/10.1007/s00122-022-04225-6) ([PMC9734222](https://pmc.ncbi.nlm.nih.gov/articles/PMC9734222/)); image file: [PMC open-access dataset](https://pmc-oa-opendata.s3.amazonaws.com/PMC9734222.1/122_2022_4225_Fig5_HTML.jpg). Licence: CC BY 4.0; reproduced unchanged.


## Input

- Paths under `00_array`.
- `wgs.pos` against `fianl_pos.txt` in `intervalpos&region.py`.
- `dedup_overlaps_region.txt` and probe-cover rows in `WGStest.csv` for `matched_intervals.py`.
- A chip MAF BED for `stat_vcf/maf_distribution.py`.
- Adjacent sites for `stat_vcf/pos_interval_stat.py`.
- Het and missing rates for `stat_vcf/stat_rate.py`.

## Do

```bash
intervalpos&region.py
matched_intervals.py
stat_vcf/maf_distribution.py
stat_vcf/pos_interval_stat.py
stat_vcf/stat_rate.py
```

## Get

- `intervalpos&region.py`: an interval tree. One-off overlap of local position files.
- `matched_intervals.py`: matches `dedup_overlaps_region.txt` to probe-cover rows in `WGStest.csv`. One-off.
- `maf_distribution.py`: a histogram of a chip MAF BED.
- `pos_interval_stat.py`: distance between adjacent sites, plotted.
- `stat_rate.py`: a boxplot of het and missing rates.
- Those are checks or plots on data already in hand. They are not steps of the design path above.
