# 13. What the notes call the capture freeze

## Figures

Published figures and photographs illustrating this page come from the [figure gallery](../../figures/verified_20261224/README.md) ([中文](../../figures/verified_20261224/README.zh.md)). Sources and licences are listed under each figure.

![Principle of hybridisation capture: a sequencing library is mixed with biotinylated RNA baits, and bait-bound fragments are pulled down with streptavidin-coated magnetic beads.](../../figures/verified_20261224/S06_capture2021_fig1_hybridisation_capture_schematic.png)

*Principle of hybridisation capture: a sequencing library is mixed with biotinylated RNA baits, and bait-bound fragments are pulled down with streptavidin-coated magnetic beads.* Armbrecht L, Hallegraeff G, Bolch CJS, Woodward C, Cooper A (2021). Hybridisation capture allows DNA damage analysis of ancient marine eukaryotes. *Scientific Reports*, Fig. 1. [doi:10.1038/s41598-021-82578-6](https://doi.org/10.1038/s41598-021-82578-6) ([PMC7864908](https://pmc.ncbi.nlm.nih.gov/articles/PMC7864908/)). Licence: CC BY 4.0; cropped from the article PDF page rendered at 300 dpi; content unchanged.

![Distribution of the SNP markers of a target-capture sequencing panel across the rice reference genome; rows are 1 Mbp intervals and the number in each cell is the SNP count. A rice example, used to show how panel sites spread across a genome.](../../figures/verified_20261224/ricecapture2022_fig1_panel_snp_distribution.jpg)

*Distribution of the SNP markers of a target-capture sequencing panel across the rice reference genome; rows are 1 Mbp intervals and the number in each cell is the SNP count. A rice example, used to show how panel sites spread across a genome.* Lee C, Cheon KS, Shin Y, Oh H, Jeong YM, Jang H, Park YC, Kim KY, Cho HC, Won YJ, Baek J, Cha YS, Kim SL, Kim KH, Ji H (2022). Development and application of a target capture sequencing SNP-genotyping platform in rice. *Genes*, Fig. 1. [doi:10.3390/genes13050794](https://doi.org/10.3390/genes13050794) ([PMC9141132](https://pmc.ncbi.nlm.nih.gov/articles/PMC9141132/)); image file: [PMC open-access dataset](https://pmc-oa-opendata.s3.amazonaws.com/PMC9141132.1/genes-13-00794-g001.jpg). Licence: CC BY 4.0; reproduced unchanged.

![Distribution of marker density on the grapevine integrated map built from three mapping populations genotyped with the Vitis18K SNP chip; markers are counted in 5 cM bins along each chromosome.](../../figures/verified_20261224/vitis18k2022_fig5_marker_density_integrated_map.jpg)

*Distribution of marker density on the grapevine integrated map built from three mapping populations genotyped with the Vitis18K SNP chip; markers are counted in 5 cM bins along each chromosome.* Vervalle JA, Costantini L, Lorenzi S, Pindo M, Mora R, Bolognesi G, Marini M, Lashbrooke JG, Tobutt KR, Vivier MA, Roodt-Wilding R, Grando MS, Bellin D (2022). A high-density integrated map for grapevine based on three mapping populations genotyped by the Vitis18K SNP chip. *Theoretical and Applied Genetics*, Fig. 5. [doi:10.1007/s00122-022-04225-6](https://doi.org/10.1007/s00122-022-04225-6) ([PMC9734222](https://pmc.ncbi.nlm.nih.gov/articles/PMC9734222/)); image file: [PMC open-access dataset](https://pmc-oa-opendata.s3.amazonaws.com/PMC9734222.1/122_2022_4225_Fig5_HTML.jpg). Licence: CC BY 4.0; reproduced unchanged.

## Input

At lines 552–554, Illumina scoring is listed as the final step, with instructions to prepare three file formats. Later, at lines 907–909 under `##final` and `#1 capture`, the pasted line names three inputs: `ld05_maf05mis04dp10_gff3_final_uniq.txt`, `ld05maf05mis04dp10_2kb.maf_array_pos.txt`, and `panel_raw.vcf.gz`.

## Do

```bash
cat ld05_maf05mis04dp10_gff3_final_uniq.txt ld05maf05mis04dp10_2kb.maf_array_pos.txt panel_raw.vcf.gz | sort | uniq | wc -l
```

## Get

Neither the file formats nor a command were written for the Illumina scoring step. The third input in the pasted command is a VCF filename, and the notes do not record the `wc -l` result. Do not treat this line as a cleaned site list.
