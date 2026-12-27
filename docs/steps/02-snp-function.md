# 2. Annotate SNP function

## Figures

Published figures and photographs that illustrate this page, from the [figure gallery](../../figures/verified_20261224/README.md) ([中文](../../figures/verified_20261224/README.zh.md)). Sources and licences are given under each figure.

![Design and construction of the grapevine 200K Axiom SNP array: key steps from accessions and DNA extraction through SNP selection and quality assessment, with the phylogenetic relationships of the accessions used to choose SNP sequences.](../../figures/verified_20261224/grape200k2025_fig1_array_design_and_phenotyping.jpg)

*Design and construction of the grapevine 200K Axiom SNP array: key steps from accessions and DNA extraction through SNP selection and quality assessment, with the phylogenetic relationships of the accessions used to choose SNP sequences.* Zhang Y, Wang Y, Henke M, Carbonell-Bejerano P, Wang Z, Bert P, Wang Y, Li H, Kong J, Fan P, Dai Z, Liang Z (2025). Integrating dense genotyping with high-throughput phenotyping empowers the genetic dissection of berry quality and resilience traits in grapevine. *Advanced Science*, Fig. 1. [doi:10.1002/advs.202412587](https://doi.org/10.1002/advs.202412587) ([PMC12362751](https://pmc.ncbi.nlm.nih.gov/articles/PMC12362751/)); image file: [PMC open-access dataset](https://pmc-oa-opendata.s3.amazonaws.com/PMC12362751.1/ADVS-12-2412587-g004.jpg). Licence: CC BY 4.0; reproduced unchanged.


## Input

- Recorded in the local notebook at lines 167–222, under this step.
- `VS1.final.gff3` and `VS1.final.fa`.
- A later pasted cluster job (lines 198–209) subsets `Grape.pass_biallel.vcf.gz` with `--positions` on `final_capture_ld05maf05mis04dp10_2kb_gff3_10kpanel_maf.txt` before the same annotation.
- `Grape.pass.variant_function` for the pasted `uniq -c` counts.
- PROVEAN is described for missense sites. No local PROVEAN script is in `00_array`.
- `vcf2annovar.py` is not in the local `00_array` folder.

## Do

```bash
gff3ToGenePred
retrieve_seq_from_fasta.pl
python vcf2annovar.py
annotate_variation.pl --buildver VS1 --geneanno
uniq -c
```

## Get

- `gff3ToGenePred` on `VS1.final.gff3`, then `retrieve_seq_from_fasta.pl` on `VS1.final.fa`.
- `python vcf2annovar.py` writes a five-column ANNOVAR file: chromosome, start, end, ref, alt.
- `annotate_variation.pl --buildver VS1 --geneanno`.
- `uniq -c` on `Grape.pass.variant_function` is pasted as: downstream 11664, exonic 47999, exonic;splicing 1, intergenic 95593, intronic 58886, splicing 85, upstream 12335, upstream;downstream 1305, UTR3 4891, UTR5 3501.
- The notes say a PROVEAN score less than -2.5 is deleterious and other scores are neutral.
- The old NR, PSI-BLAST, CD-HIT, and blastdbcmd versions have to match PROVEAN. CD-HIT v4.0 is the version named.
