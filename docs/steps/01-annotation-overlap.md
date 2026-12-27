# 1. Look at where reads and sites fall on the annotation

## Figures

Published figures and photographs that illustrate this page, from the [figure gallery](../../figures/verified_20261224/README.md) ([中文](../../figures/verified_20261224/README.zh.md)). Sources and licences are given under each figure.

![Two workflows for variant discovery from grapevine resequencing data, with the depth-of-coverage distributions per site and the genotype concordance between callers.](../../figures/verified_20261224/G15_M002_grape_variant_calling_workflows_PMC7467000_fig1.jpg)

*Two workflows for variant discovery from grapevine resequencing data, with the depth-of-coverage distributions per site and the genotype concordance between callers.* Kim MS, Hur YY, Kim JH, Jeong SC (2020). Genome resequencing, improvement of variant calling, and population genomic analyses provide insights into the seedlessness in the genus Vitis. *G3: Genes, Genomes, Genetics*, Fig. 1. [doi:10.1534/g3.120.401521](https://doi.org/10.1534/g3.120.401521) ([PMC7467000](https://pmc.ncbi.nlm.nih.gov/articles/PMC7467000/)); image file: [PMC open-access dataset](https://pmc-oa-opendata.s3.amazonaws.com/PMC7467000.1/3365f1.jpg). Licence: CC BY 4.0; reproduced unchanged.

![Distribution along the chromosomes of the 21,610 variants of the Axiom Vitis22K SNP array that have a unique position on the PN40024.T2T (v5) genome, coloured by SNP origin.](../../figures/verified_20261224/vitis22k2026_fig2_variant_distribution_chromosomes.jpg)

*Distribution along the chromosomes of the 21,610 variants of the Axiom Vitis22K SNP array that have a unique position on the PN40024.T2T (v5) genome, coloured by SNP origin.* Costantini L, Micheletti D, Bettinelli P, Minio A, Spina L, Nicolini D, Troggio M, Cantù D, Vezzulli S, Bianco L (2026). An advanced genotyping tool to inspect grapevine variability: the Axiom Vitis22K SNP array. *Frontiers in Plant Science*, Fig. 2. [doi:10.3389/fpls.2026.1771381](https://doi.org/10.3389/fpls.2026.1771381) ([PMC13041636](https://pmc.ncbi.nlm.nih.gov/articles/PMC13041636/)); image file: [PMC open-access dataset](https://pmc-oa-opendata.s3.amazonaws.com/PMC13041636.1/fpls-17-1771381-g002.jpg). Licence: CC BY 4.0; reproduced unchanged.


## Input

- Recorded in the local notebook at lines 3–36, under this step.
- `VS1.final.gff3` for where captured sites fall on features.
- `final_capture_ld05maf05mis04dp10_2kb_gff3_10kpanel_maf.bed` against `annotation.gff3` for one pasted count.
- Lines 44–164 are pasted cluster jobs that turn BAM depth or panel positions into CMplot density CSVs.

## Do

```bash
samtools depth
sambamba depth -t 10 -w 500
bedtools intersect
qualimap bamqc
```

## Get

- `samtools depth` and `sambamba depth -t 10 -w 500` are written as ways to see base or window depth.
- `bedtools intersect` against `VS1.final.gff3` is written to count how captured sites fall on features.
- Overlap counts pasted from `final_capture_ld05maf05mis04dp10_2kb_gff3_10kpanel_maf.bed` against `annotation.gff3`: `.` 45212, CDS 50292, exon 60112, five_prime_UTR 4100, gene 116589, mRNA 125290, TandemRepeat 9773, TEprotein 1113, three_prime_UTR 5720, Transposon 112874.
- The next line says this still drops some regions. These are overlap counts in the notes, not a frozen panel size.
- The later cluster jobs use `samtools depth`, drop `HiC_scaffold`, and `qualimap bamqc`. They are sample-coverage pictures, not site selection.
