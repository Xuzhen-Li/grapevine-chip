# 8. One highest-MAF site per 2 kb window

## Figures

The published figures and photographs illustrating this page come from the [figure gallery](../../figures/verified_20261224/README.md) ([中文](../../figures/verified_20261224/README.zh.md)). Sources and licences are listed under each figure.

![Performance of the 200K SNP array markers: circular genomic view of marker density on the 19 chromosomes, the distribution of spacing between neighbouring SNPs, and overlaps between SNP sets.](../../figures/verified_20261224/grape200k2025_fig2_marker_performance_spacing.jpg)

*Performance of the 200K SNP array markers: circular genomic view of marker density on the 19 chromosomes, the distribution of spacing between neighbouring SNPs, and overlaps between SNP sets.* Zhang Y, Wang Y, Henke M, Carbonell-Bejerano P, Wang Z, Bert P, Wang Y, Li H, Kong J, Fan P, Dai Z, Liang Z (2025). Integrating dense genotyping with high-throughput phenotyping empowers the genetic dissection of berry quality and resilience traits in grapevine. *Advanced Science*, Fig. 2. [doi:10.1002/advs.202412587](https://doi.org/10.1002/advs.202412587) ([PMC12362751](https://pmc.ncbi.nlm.nih.gov/articles/PMC12362751/)); image file: [PMC open-access dataset](https://pmc-oa-opendata.s3.amazonaws.com/PMC12362751.1/ADVS-12-2412587-g006.jpg). Licence: CC BY 4.0; reproduced unchanged.

## Input

This step is recorded in the local notebook at lines 411–440 (a fenced bash block marked `###final` for window selection) and lines 595–627 (`##method 2`, a pasted cluster script). Windows are built from the genome file `VS1.final.fa.2col.bed`, and each LD set uses the MAF BED from step 6 together with the matching `core.0.4mis0.05maf.ld0.*.snp_dp10.vcf.gz`.

Further down, lines 814–830 (`##method 7`, a pasted cluster script tagged `#2kb`) repeat the 2 kb maximum-MAF selection on `core.0.4mis0.05maf.snp_dp10.vcf.gz`, with no LD label in the filename.

## Do

```bash
bedtools makewindows -g VS1.final.fa.2col.bed -w 2000 > VS1.window.bed
bedtools intersect
bedtools groupby -g 1,2,3 -c 5 -o max
awk '{if($5==$9) ...}'
vcftools --positions
```

## Get

For each LD set, the workflow intersects the window BED with the MAF BED, runs `bedtools groupby -g 1,2,3 -c 5 -o max`, intersects back, and keeps rows where the site score equals the window maximum. Selected positions are written to `ld{01,03,04,05}maf05mis04dp10_2kb.maf_array_pos.txt`, and `vcftools --positions` extracts a VCF from the matching `core.0.4mis0.05maf.ld0.*.snp_dp10.vcf.gz`.

Earlier notes preceding the working version record that a `sort` by score failed to select one site per window (with row counts jumping between about 18 and 140 times ten thousand in the note text) and that `groupby -full` retained the wrong row; these entries are failed drafts within the same section, not a second method. In the method 7 script, the freq2 awk command reads `total_ld_freq2` instead of `total_ld_freq2.frq`.
