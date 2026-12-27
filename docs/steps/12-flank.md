# 12. Flank sequence

## Figures

Published figures and photographs illustrating this page come from the [figure gallery](../../figures/verified_20261224/README.md) ([中文](../../figures/verified_20261224/README.zh.md)). Sources and licences are listed under each figure.

![Principle of hybridisation capture: a sequencing library is mixed with biotinylated RNA baits, and bait-bound fragments are pulled down with streptavidin-coated magnetic beads.](../../figures/verified_20261224/S06_capture2021_fig1_hybridisation_capture_schematic.png)

*Principle of hybridisation capture: a sequencing library is mixed with biotinylated RNA baits, and bait-bound fragments are pulled down with streptavidin-coated magnetic beads.* Armbrecht L, Hallegraeff G, Bolch CJS, Woodward C, Cooper A (2021). Hybridisation capture allows DNA damage analysis of ancient marine eukaryotes. *Scientific Reports*, Fig. 1. [doi:10.1038/s41598-021-82578-6](https://doi.org/10.1038/s41598-021-82578-6) ([PMC7864908](https://pmc.ncbi.nlm.nih.gov/articles/PMC7864908/)). Licence: CC BY 4.0; cropped from the article PDF page rendered at 300 dpi; content unchanged.

## Input

Line 41 contains only a heading (extract flank 50 with prel) with no command beneath it. Lines 521–542 return to `vcftools --freq2`, followed by a site BED, the `awk` command below, and a commented-out `bedtools flank` call.

The local script `00_array/lifeover/megablast.sh` (25 lines, itself wrapped in a Markdown fence) sets `FLANK=100` for chromosome 1, position 3055017. Another local script, `lifeover/make_chain_file.sh`, is a UCSC same-species liftover setup whose download example uses *Glycine max*, not the grapevine panel.

## Do

```bash
vcftools --freq2
awk 'NR==1 {next}{print $1"\t"$2-25"\t"$2+24}'
bedtools flank -i ld03_maf2sites.bed -g VS1.final.fa.2col.bed -l 25 -r 24
00_array/lifeover/megablast.sh
samtools faidx
blastn -task megablast
lifeover/make_chain_file.sh
```

## Get

The notes then reject running groupby on the 25/24 windows because the blocks overlap, and a 25 bp window loses its meaning when adjacent windows touch. According to the notes, the 2 kb window (step 8) replaced this approach.

`megablast.sh` runs `samtools faidx` on `VS1.final.fa` and `blastn -task megablast` against `v4_genome_ref.fasta`, with a single alignment row pasted beneath the command. This is a single-site coordinate check, not the panel flank step.
