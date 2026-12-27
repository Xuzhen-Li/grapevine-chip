# 9. Same pick on exon, gene, and CDS

## Figures

Published figures and photographs illustrating this page come from the [figure gallery](../../figures/verified_20261224/README.md) ([中文](../../figures/verified_20261224/README.zh.md)). Sources and licences are listed under each figure.

![Strategy for variant selection and the final number of SNPs and InDels tiled on the Axiom Vitis22K SNP array.](../../figures/verified_20261224/vitis22k2026_fig1_variant_selection_strategy.jpg)

*Strategy for variant selection and the final number of SNPs and InDels tiled on the Axiom Vitis22K SNP array.* Costantini L, Micheletti D, Bettinelli P, Minio A, Spina L, Nicolini D, Troggio M, Cantù D, Vezzulli S, Bianco L (2026). An advanced genotyping tool to inspect grapevine variability: the Axiom Vitis22K SNP array. *Frontiers in Plant Science*, Fig. 1. [doi:10.3389/fpls.2026.1771381](https://doi.org/10.3389/fpls.2026.1771381) ([PMC13041636](https://pmc.ncbi.nlm.nih.gov/articles/PMC13041636/)); image file: [PMC open-access dataset](https://pmc-oa-opendata.s3.amazonaws.com/PMC13041636.1/fpls-17-1771381-g001.jpg). Licence: CC BY 4.0; reproduced unchanged.

## Input

The annotation input is `VS1.final.gff3`, with the corresponding cluster scripts pasted into the local notebook. Exon selection is recorded under `##method 4` (lines 445–491 and 631–659), BED file creation at lines 689–693, and gene selection under `##method 5` (lines 697–718), where the rest of the script matches the exon pipeline through `vcftools --positions`. CDS selection follows under `##method 6` (heading at line 756) using the same intersect, groupby, and max sequence, and Method 7 (lines 831–839) contains the pasted CDS and exon half of that workflow for the unpruned set.

## Do

```bash
awk -v OFS="\t" '{if($3=="exon") print $0}' VS1.final.gff3
bedtools intersect
bedtools groupby
vcftools --positions
sort|uniq
wc -l
```

## Get

Gene and CDS intervals use the same `awk` filter with `$3=="gene"` and `$3=="CDS"`, keeping chromosome, start, and end coordinates followed by `sort|uniq`.

Notebook entries at lines 454–491 explain that exon counts did not match expectations because alternative splicing places a single site in more than one feature, so deduplication must start at the first intersect. Those entries also record that the assembly uses Hi-C names, the GFF uses numeric identifiers, and the frequency file may contain chromosomes only.

Pasted `wc -l` output at lines 662–685 lists intermediate file lengths, including 171237 lines in `VS1.final.exon.bed` and 51217 lines in `ld05maf05mis04dp10_exon.maf_array_pos.txt`. Those numbers reflect file lengths logged in the notes, not a released panel size.
