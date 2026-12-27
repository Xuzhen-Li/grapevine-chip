# 8. One highest-MAF site per 2 kb window

## Figures

Published figures and photographs that illustrate this page, from the [figure gallery](../../figures/verified_20261224/README.md) ([中文](../../figures/verified_20261224/README.zh.md)). Sources and licences are given under each figure.

![Performance of the 200K SNP array markers: circular genomic view of marker density on the 19 chromosomes, the distribution of spacing between neighbouring SNPs, and overlaps between SNP sets.](../../figures/verified_20261224/grape200k2025_fig2_marker_performance_spacing.jpg)

*Performance of the 200K SNP array markers: circular genomic view of marker density on the 19 chromosomes, the distribution of spacing between neighbouring SNPs, and overlaps between SNP sets.* Zhang Y, Wang Y, Henke M, Carbonell-Bejerano P, Wang Z, Bert P, Wang Y, Li H, Kong J, Fan P, Dai Z, Liang Z (2025). Integrating dense genotyping with high-throughput phenotyping empowers the genetic dissection of berry quality and resilience traits in grapevine. *Advanced Science*, Fig. 2. [doi:10.1002/advs.202412587](https://doi.org/10.1002/advs.202412587) ([PMC12362751](https://pmc.ncbi.nlm.nih.gov/articles/PMC12362751/)); image file: [PMC open-access dataset](https://pmc-oa-opendata.s3.amazonaws.com/PMC12362751.1/ADVS-12-2412587-g006.jpg). Licence: CC BY 4.0; reproduced unchanged.


## Input

- Recorded in the local notebook at lines 411–440 (a fenced bash block the notes mark `###final` for the window pick) and lines 595–627 (`##method 2`, a pasted cluster script).
- Window genome file: `VS1.final.fa.2col.bed`.
- For each LD set, the MAF BED from step 6, and the matching `core.0.4mis0.05maf.ld0.*.snp_dp10.vcf.gz`.
- Lines 814–830 (`##method 7`, pasted cluster script, `#2kb`) repeat the 2 kb max pick on `core.0.4mis0.05maf.snp_dp10.vcf.gz` (no LD in the filename).

## Do

```bash
bedtools makewindows -g VS1.final.fa.2col.bed -w 2000 > VS1.window.bed
bedtools intersect
bedtools groupby -g 1,2,3 -c 5 -o max
awk '{if($5==$9) ...}'
vcftools --positions
```

## Get

- Positions go to `ld{01,03,04,05}maf05mis04dp10_2kb.maf_array_pos.txt`.
- `vcftools --positions` extracts a VCF from the matching `core.0.4mis0.05maf.ld0.*.snp_dp10.vcf.gz`.
- For each LD set the notes intersect the window BED with the MAF BED, run `bedtools groupby -g 1,2,3 -c 5 -o max`, intersect back, and keep rows where the site score equals the window max.
- The notes before the working version say a `sort` by score did not pick one site per window (row counts jumped between about 18 and 140 times ten thousand in the note text) and that `groupby -full` kept the wrong row. Those attempts are failed drafts in the same section, not a second method.
- The freq2 awk in the method 7 script reads `total_ld_freq2`, not `total_ld_freq2.frq`.
