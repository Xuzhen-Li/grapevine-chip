# 4. LD prune

## Figures

The published figures and photographs illustrating this page come from the [figure gallery](../../figures/verified_20261224/README.md) ([中文](../../figures/verified_20261224/README.zh.md)). Sources and licences are listed under each figure.

![Linkage within a family and the decay of linkage disequilibrium in populations over generations.](../../figures/verified_20261224/S16_commons_linkage_and_LD_decay.png)

*Linkage within a family and the decay of linkage disequilibrium in populations over generations.* William S. Bush, Jason H. Moore (from PLOS Computational Biology 2012, [doi:10.1371/journal.pcbi.1002822](https://doi.org/10.1371/journal.pcbi.1002822)). [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Linkage_and_Linkage_Disequilibrium.png). Licence: CC BY 3.0; reproduced unchanged.

## Input

Lines 300–310 of the local notebook record the pruning step for the MAF 0.01 and missingness 0.5 VCF (`Grape.0_1maf_0_5mis_pass_snps_filtered.vcf.gz`) as plain shell commands rather than an SBATCH script. Lines 312–323 cover the MAF 0.05 and missingness 0.4 pruning pass with a pasted cluster script starting from `Grape.0_05maf_0_4mis_pass_snps_filtered.vcf.gz`.

`get_keep.pl` is not present in the local `00_array` folder. The notes also state that the map ID should be rewritten as `chrom_pos`, although no command for that rewrite was pasted.

## Do

```bash
plink --allow-extra-chr --recode --chr-set 19 --gzvcf Grape.0_1maf_0_5mis_pass_snps_filtered.vcf.gz --make-bed
plink --file ... --indep-pairwise 50 5 0.5
plink --file ... --indep-pairwise 50 5 0.3
plink --file ... --indep-pairwise 50 5 0.1
perl get_keep.pl
plink --file s1_vcf --indep-pairwise 50 5 0.1
```

## Get

Running `perl get_keep.pl` on each `.prune.in` file writes `core.05mis01maf.ld01.snp.vcf.gz`, together with the corresponding `ld03` and `ld05` outputs. The second pasted script runs only `plink --file s1_vcf --indep-pairwise 50 5 0.1` followed by `get_keep.pl` to produce `core.005maf04mis.ld0.1.snp.vcf.gz`. The note explains that the other cutoffs were already present and that this run adds 0.1.
