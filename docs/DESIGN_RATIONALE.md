# Why the panel is built this way

## Figures

The published figures and photographs below come from the [figure gallery](../figures/verified_20261224/README.md) ([中文](../figures/verified_20261224/README.zh.md)), with sources and licences listed beneath each image.

![A bunch of red grapes (Cabernet Sauvignon) in a row of vines in the vineyards of Lalande-de-Pomerol, Bordeaux, France.](../figures/verified_20261224/P_cabernet_sauvignon_bunch.jpg)

*A bunch of red grapes (Cabernet Sauvignon) in a row of vines in the vineyards of Lalande-de-Pomerol, Bordeaux, France.* Photo: Christophe Eyquem. [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Grappe_de_raisin_cabernet_sauvignon.jpg). Licence: CC BY 3.0; reproduced unchanged.

![A bunch of white table grapes.](../figures/verified_20261224/P_white_table_grapes.jpg)

*A bunch of white table grapes.* Photo: Carl Davies, CSIRO. [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:CSIRO_ScienceImage_3368_White_Grapes.jpg). Licence: CC BY 3.0; reproduced unchanged.

![Riesling grapes at Schloss Johannisberg, Germany.](../figures/verified_20261224/P_riesling_schloss_johannisberg_cc0.jpg)

*Riesling grapes at Schloss Johannisberg, Germany.* Photo: Gerda Arendt. [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Riesling_grapes_at_Schloss_Johannisberg.jpg). Licence: CC0; reproduced unchanged.

This page sets out the design rationale for the grapevine capture panel, drawn from the step files in [steps/](steps/) and the notes in [../notes/](../notes/). Explanations stated in the notes are attributed with "the notes say", inferences drawn from the commands themselves are marked "reading of the commands", and omissions where no reason was recorded are noted as well.

## The idea in one paragraph

Start with whole-genome SNP calls across a grapevine collection on the `VS1.final.fa` reference (19 chromosomes). Retain clean biallelic SNPs that are sufficiently common and well covered, then thin them by linkage disequilibrium to avoid keeping redundant neighboring variants. Next, space sites evenly by keeping one site per 2 kb window, selecting the variant with the highest minor allele frequency. Repeat that selection inside exons, genes, and CDS so genic regions are deliberately covered, merge the resulting lists, and add planned special classes (breeding sites and population-private sites). Their union forms the capture list. Once the chip is produced, compare its genotypes against whole-genome calls on the same samples.

## Step by step

### 1. Start set: whole-genome SNPs on VS1

- Input files are per-chromosome `Grape.${i}.pass_snp.vcf.gz` ([step 3](steps/03-maf-missingness.md)).
- Genome annotations come from `VS1.final.gff3`, used for overlap counts and later for the genic selections ([step 1](steps/01-annotation-overlap.md), [step 2](steps/02-snp-function.md)).

### 2. Biallelic, MAF, and missingness filters

- The first pass applies `--max-missing 0.5 --maf 0.01 --min-alleles 2 --max-alleles 2` per chromosome and then merges the chromosomes ([step 3](steps/03-maf-missingness.md)).
- Later file names point to a stricter set filtered at MAF 0.05 and missingness 0.4 (`Grape.0_05maf_0_4mis_pass_snps_filtered.vcf.gz`). The notes say this filter "was already done", without recording the command.
- Reading of the commands: biallelic sites match what a two-allele assay can score, and a minimum MAF removes sites that would be monomorphic across most samples. Neither reason is stated explicitly in the notes.

### 3. LD pruning: the knob for panel size

- Sites are pruned with `plink --indep-pairwise 50 5 <r2>` at r² cutoffs of 0.1, 0.3, and 0.5 on the loose set and 0.1 on the strict set; file names also show 0.4 and 0.7 sets ([step 4](steps/04-ld-prune.md), [step 6](steps/06-maf-bed.md)).
- Reading of the commands: each r² cutoff yields a different number of retained sites, and downstream steps were carried out in parallel across several cutoffs (ld01, ld03, ld04, ld05). Tuning this threshold controls the final site count, though the notes do not record a specific target.

### 4. Mean depth at least 10

- The pruned sets are filtered with `vcftools --min-meanDP 10` ([step 5](steps/05-mean-depth.md)); the notes specify a floor of 10 reads.
- Reading of the commands: sites with low resequencing depth produce less reliable genotype calls and make poor candidates for a capture panel.

### 5. Score each site by minor allele frequency

- Allele frequencies are computed with `vcftools --freq2`, and the smaller of the two allele frequencies is stored as the BED score on a 1 bp interval (`ld03_maf2bed.bed`) ([step 6](steps/06-maf-bed.md)).
- The notes say plink `--freq` could not be used for this step.

### 6. One site per 2 kb window, highest MAF wins

- Windows are generated with `bedtools makewindows -w 2000`, intersected with the MAF BED, summarized with `groupby ... -o max`, and filtered to keep the site matching each window maximum ([step 8](steps/08-window-2kb.md)).
- This rule governs marker spacing across the panel. Reading of the commands: it distributes sites evenly along every chromosome while retaining the most polymorphic variant in each window.
- The notes record two failed attempts before this worked: sorting by score did not enforce one site per window, and `groupby -full` retained the wrong row.
- An earlier plan using 25/24 bp windows around each site was dropped. The notes say adjacent blocks overlapped and a 25 bp window loses meaning once windows touch, so the 2 kb window replaced it ([step 12](steps/12-flank.md)).

### 7. The same pick inside exons, genes, and CDS

- The same selection is repeated across exon, gene, and CDS features extracted from `VS1.final.gff3` ([step 9](steps/09-exon-gene-cds.md)), and the resulting lists are merged with `sort | uniq` ([step 10](steps/10-merge-functional.md)).
- Reading of the commands: this guarantees deliberate coverage of genic sequence rather than relying on genome-wide windows alone.
- The notes warn that alternative splicing can cause a single site to overlap multiple features, so deduplication is needed from the first intersect onward.
- SNP effects were also annotated with ANNOVAR (`--buildver VS1`), and PROVEAN was noted for missense sites, with scores below -2.5 labeled as deleterious ([step 2](steps/02-snp-function.md)). The notes give no indication that these annotations were used for site selection.

### 8. Special site classes (planned, not scripted)

From [step 11](steps/11-extra-site-classes.md):

- Sites carried over from an earlier 10k set.
- Breeding sites with a per-population MAF above 0.2 in at least half of the groups, plus GWAS hits.
- Private sites with MAF 0 within one population and very low MAF across the others.

No commands or output files were recorded for any of these classes; they represent planned additions only.

### 9. Probe flanks and coordinate checks

- A 50 bp flank extraction appears only as a heading, with one site checked via `blastn -task megablast` against `v4_genome_ref.fasta` ([step 12](steps/12-flank.md)).
- This is only a single-site coordinate check; a complete flank-extraction and probe-design step is absent from the notes.

### 10. Freeze

- The frozen capture list is formed as the union of the merged genic set, the 2 kb window set, and `panel_raw.vcf.gz` ([step 13](steps/13-freeze.md)).
- The notes list vendor (Illumina) scoring as the final step and state that three file formats are required, though those formats, the corresponding command, and the final site count were never recorded.

## Checking a panel after it is made

Checks run on capture data are collected in [../notes/stat_array.md](../notes/stat_array.md) and `scripts/stat_italy/`:

- Genotype concordance between capture and whole-genome calls on the same samples, broken down by genotype change types such as 0/1 to 0/0 (`scripts/stat_italy/hete2homo.py`, with a synthetic example in `scripts/stat_italy/example_synthetic/`). The script compares the two files row by row, requiring identical sites in the same order and identical samples in the same columns, and halts if they diverge (checking CHROM, POS, REF, and ALT).
- Per-sample missing rate calculated with `bcftools`, alongside library complexity from `preseq c_curve`.
- Changes in mapping rate before and after capture and before and after PCR (`group4_capeff.py`, `pcr_bias/mappedrate_fold.py`, `dna_probe/group2_map.py`).
- Site-level summaries covering MAF distribution, spacing between adjacent sites, heterozygosity, and missing rate (`scripts/stat_vcf/`, `scripts/stat_array/`).

## What is missing

- Commands for the MAF 0.05 / missingness 0.4 filter, the r² 0.4 and 0.7 LD prunes, and `get_keep.pl`.
- Population definitions used for the per-group split ([step 7](steps/07-population-split.md)).
- Scripts for selecting breeding, private, or GWAS sites.
- Probe design, vendor scoring, and the final site count.
- A separate SR4R-style branch (minimal markers, Beagle, indels) that was started and left unfinished ([step 14](steps/14-sr4r-branch.md)).
