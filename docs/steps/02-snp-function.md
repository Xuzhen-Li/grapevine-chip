# 2. Annotate SNP function

## Figures

The published figures and photographs illustrating this page come from the [figure gallery](../../figures/verified_20261224/README.md) ([中文](../../figures/verified_20261224/README.zh.md)). Sources and licences are listed under each figure.

![Design and construction of the grapevine 200K Axiom SNP array: key steps from accessions and DNA extraction through SNP selection and quality assessment, with the phylogenetic relationships of the accessions used to choose SNP sequences.](../../figures/verified_20261224/grape200k2025_fig1_array_design_and_phenotyping.jpg)

*Design and construction of the grapevine 200K Axiom SNP array: key steps from accessions and DNA extraction through SNP selection and quality assessment, with the phylogenetic relationships of the accessions used to choose SNP sequences.* Zhang Y, Wang Y, Henke M, Carbonell-Bejerano P, Wang Z, Bert P, Wang Y, Li H, Kong J, Fan P, Dai Z, Liang Z (2025). Integrating dense genotyping with high-throughput phenotyping empowers the genetic dissection of berry quality and resilience traits in grapevine. *Advanced Science*, Fig. 1. [doi:10.1002/advs.202412587](https://doi.org/10.1002/advs.202412587) ([PMC12362751](https://pmc.ncbi.nlm.nih.gov/articles/PMC12362751/)); image file: [PMC open-access dataset](https://pmc-oa-opendata.s3.amazonaws.com/PMC12362751.1/ADVS-12-2412587-g004.jpg). Licence: CC BY 4.0; reproduced unchanged.

## Input

This step is recorded at lines 167–222 of the local notebook and uses `VS1.final.gff3` and `VS1.final.fa`. A pasted cluster job at lines 198–209 subsets `Grape.pass_biallel.vcf.gz` with `--positions` on `final_capture_ld05maf05mis04dp10_2kb_gff3_10kpanel_maf.txt` before running the same annotation, and `Grape.pass.variant_function` provides the pasted `uniq -c` counts.

The notes also describe PROVEAN for missense sites. Neither a local PROVEAN script nor `vcf2annovar.py` is present in the local `00_array` folder.

## Do

```bash
gff3ToGenePred
retrieve_seq_from_fasta.pl
python vcf2annovar.py
annotate_variation.pl --buildver VS1 --geneanno
uniq -c
```

## Get

The ANNOVAR workflow runs `gff3ToGenePred` on `VS1.final.gff3` followed by `retrieve_seq_from_fasta.pl` on `VS1.final.fa`. Next, `python vcf2annovar.py` writes a five-column ANNOVAR file (chromosome, start, end, ref, alt), which is annotated with `annotate_variation.pl --buildver VS1 --geneanno`. The pasted `uniq -c` summary of `Grape.pass.variant_function` reports: downstream 11664, exonic 47999, exonic;splicing 1, intergenic 95593, intronic 58886, splicing 85, upstream 12335, upstream;downstream 1305, UTR3 4891, UTR5 3501.

For PROVEAN scoring, the notes state that a score less than -2.5 is deleterious and all other scores are neutral. PROVEAN requires compatible legacy versions of NR, PSI-BLAST, CD-HIT, and blastdbcmd; CD-HIT v4.0 is the version named.
