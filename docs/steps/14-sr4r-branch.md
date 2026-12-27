# 14. SR4R-style branch (separate, unfinished)

## Input

Lines 912–944 list SR4R reference downloads covering PCA, structure, IBS, ROH, LD, pi, Tajima's D, Fst, hapmap tools, `1.3.extractSNPflankSeq`, imputation, minimal-marker match, annotation and genotype tarballs, and indels. These files were downloaded as reference material in the notes, not produced as grapevine results.

Lines 948–967 (`#0.raw`) apply a biallelic filter to `Grape.${i}.pass_snp.vcf.gz` using pasted per-chromosome cluster `vcftools` jobs. Prose at lines 968–987 calls for missingness under 20% of individuals, followed by missingness under 20% and allele frequency under 0.005, noting that missingness should be applied first; the commands actually pasted at lines 1081–1087 are different. Lines 1088–1134 split by chromosome and run Beagle (`beagle.12Jul19.0df.jar`). A local copy of the Python tool sits at `00_array/minimal_marker/minimial.py`, whose opening lines match the dependency check; it is an external marker-minimization tool and is not pasted into this repository. Lines 1651–1800 add an indel side branch consisting of pasted cluster jobs.

Lines 1802–1829 sketch several further site sets and checks with no finished commands: breeding sites according to maker, fixed sites formed as a union with another person's lists, table versus wine, cultivar versus wild, and a loop that prints columns from `Grape.CEU.${i}1.TajimaD.gene.kegg.txt` for groups A, B, C, D, F, and G. The same block notes a barcode check that randomly selects 100 individuals from gVCFs, and ends with machine learning as a heading only (line 1829).

## Do

```bash
vcftools --min-alleles 2 --max-alleles 2
MergeVcfs
plink --mind 0.2
plink --geno 0.1
plink --maf 0.05
plink --export vcf --out indv02mis0.1maf005_bi_snp
beagle.12Jul19.0df.jar
minimalmarkers
00_array/minimal_marker/minimial.py
SelectVariants -select-type INDEL
```

## Get

Lines 1039–1067 merge the per-chromosome biallelic VCFs into `Grape.pass_biallel.vcf.gz` using a pasted `MergeVcfs` command. In the pasted `plink` block, the output name uses `maf005` even though the flag in the same block is `--maf 0.05`. The notes also state that per-chromosome `plink` conversion was buggy and that `plink` cannot feed Beagle without a cM map. They further paste `OutOfMemoryError: GC overhead limit exceeded` and report that chromosome 18 kept failing.

Subsequent minimal-marker runs (`minimalmarkers`, followed by a Python script pinned in the notes to Python >= 3.6, numpy >= 1.19.0, and numba >= 0.50.0) are recorded as pasted cluster jobs. According to the notes, these jobs overflowed temporary files when the sample count was large, and VCF input failed until a genotype matrix was built from `vcftools` `.012` output. The indel branch uses `SelectVariants -select-type INDEL`, followed by the same mind, geno, and maf filters and minimal markers.

No finished commands exist for the breeding-site, fixed-site, table-versus-wine, cultivar-versus-wild, Tajima column, barcode, or machine-learning notes, and no outputs from those items were recorded.
