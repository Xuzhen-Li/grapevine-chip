# grapevine-chip

This repository documents the design of a grapevine SNP capture panel: which sites were retained, how they were spaced, and why. Start with [docs/DESIGN_RATIONALE.md](docs/DESIGN_RATIONALE.md).

It is a record of a single design compiled from a working notebook, not a runnable pipeline. Many commands come directly from SLURM jobs referencing paths that existed only on that cluster. VCFs, BAMs, and probe tables are not included.

To analyze genotyping by target sequencing data from an existing chip, use [gtbs-chip-service-kit](https://github.com/Xuzhen-Li/gtbs-chip-service-kit). The walkthrough for the grapevine 167K panel is in [grapeancestry](https://github.com/Xuzhen-Li/grapeancestry), with a demo report at [ramos2019_np.batch.report.html](https://xuzhen-li.github.io/grapeancestry/demo/results/ramos2019_np.batch.report.html).

## Figures

All figures for this repository are collected by step in the [figure gallery](figures/verified_20261224/README.md) ([中文](figures/verified_20261224/README.zh.md)), and each step page also includes its own figures.

![Dormant grapevines trained along wires in a vineyard in the Cape Winelands, with cover crops growing between the rows.](figures/verified_20261224/P_vineyard_cape_winelands_cc0.jpg)

*Dormant grapevines trained along wires in a vineyard in the Cape Winelands, with cover crops growing between the rows.* Photo: lumoplank. [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Cape_Winelands_-_Stellenbosch3785.jpg). Licence: CC0; reproduced unchanged.

![An old vine of the rare wild grape (Vitis vinifera subsp. sylvestris) in the Ketscher Rheininsel nature reserve, Germany.](figures/verified_20261224/P_vitis_sylvestris_wild_grape_cc0.jpg)

*An old vine of the rare wild grape (Vitis vinifera subsp. sylvestris) in the Ketscher Rheininsel nature reserve, Germany.* Photo: AnRo0002. [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:20140606Vitis_vinifera_subsp._sylvestris05.jpg). Licence: CC0; reproduced unchanged.

![Two workflows for variant discovery from grapevine resequencing data, with the depth-of-coverage distributions per site and the genotype concordance between callers.](figures/verified_20261224/G15_M002_grape_variant_calling_workflows_PMC7467000_fig1.jpg)

*Two workflows for variant discovery from grapevine resequencing data, with the depth-of-coverage distributions per site and the genotype concordance between callers.* Kim MS, Hur YY, Kim JH, Jeong SC (2020). Genome resequencing, improvement of variant calling, and population genomic analyses provide insights into the seedlessness in the genus Vitis. *G3: Genes, Genomes, Genetics*, Fig. 1. [doi:10.1534/g3.120.401521](https://doi.org/10.1534/g3.120.401521) ([PMC7467000](https://pmc.ncbi.nlm.nih.gov/articles/PMC7467000/)); image file: [PMC open-access dataset](https://pmc-oa-opendata.s3.amazonaws.com/PMC7467000.1/3365f1.jpg). Licence: CC BY 4.0; reproduced unchanged.

## Design in short

1. Start with whole-genome SNP calls on the VS1 reference (19 chromosomes).
2. Retain biallelic SNPs and filter by MAF and missingness (0.01/0.5 for the loose threshold; file names also reference a stricter 0.05/0.4 set whose command was not recorded).
3. Prune for LD with `plink --indep-pairwise 50 5 <r2>` at r² cutoffs of 0.1, 0.3, and 0.5 (file names also show 0.4 and 0.7). This cutoff determines the panel size.
4. Filter to sites with a mean depth of at least 10.
5. Score each site by minor allele frequency.
6. Select one site per 2 kb window, keeping the site with the highest MAF.
7. Repeat this selection within exons, genes, and CDS, then merge the resulting sets.
8. Add planned site classes (breeding sites and population-private sites); this step was never scripted.
9. Freeze the union. Vendor scoring was planned as the final step, though it was not recorded.

Once the chip is produced, compare its genotypes against whole-genome calls on the same samples with `scripts/stat_italy/hete2homo.py` (see `scripts/stat_italy/example_synthetic/` for a synthetic example). Because the script pairs the two files row by row, both inputs must list the same sites in the same order and the same samples in the same columns; otherwise, it stops with a message.

## Source

These steps follow a local notebook in a folder named `00_array`. In that notebook, the reference files are named `VS1.final.fa` and `VS1.final.gff3`, and the chromosome count is passed to plink as `--chr-set 19`.

## Step files

Each step is documented in one file divided into Input, Do, and Get sections; see [docs/steps.md](docs/steps.md) for the index.

1. [Where reads and sites fall](docs/steps/01-annotation-overlap.md)
2. [SNP function](docs/steps/02-snp-function.md)
3. [MAF and missingness](docs/steps/03-maf-missingness.md)
4. [LD prune](docs/steps/04-ld-prune.md)
5. [Mean depth](docs/steps/05-mean-depth.md)
6. [MAF bed](docs/steps/06-maf-bed.md)
7. [Named populations](docs/steps/07-population-split.md)
8. [One site per 2 kb](docs/steps/08-window-2kb.md)
9. [Exon, gene, and CDS](docs/steps/09-exon-gene-cds.md)
10. [Merge functional positions](docs/steps/10-merge-functional.md)
11. [Site classes with no script](docs/steps/11-extra-site-classes.md)
12. [Flank](docs/steps/12-flank.md)
13. [Capture freeze](docs/steps/13-freeze.md)
14. [Unfinished SR4R branch](docs/steps/14-sr4r-branch.md)

Author: Xuzhen Li ([ORCID](https://orcid.org/0000-0003-3670-6657))
