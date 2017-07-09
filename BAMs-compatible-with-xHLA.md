xHLA is compatible with **BAM file against hg38 (no alt contigs)**. Aligners supported include:
- BWA-mem with default parameter
- Illumina Isis/Isaac software

### For BAMs generated against hg38 with alt contigs
We need to extract all ALT contigs related to HLA and re-align with BWA-mem. Please see [`bin/get-reads-alt.sh`](https://github.com/humanlongevity/HLA/blob/master/bin/get-reads-alt.sh).

### For BAMs generated with funny aligner parameters
We need to extract all HLA region reads and unmapped reads and re-align with BWA-mem with default parameters. Please see [`bin/get-reads-unmap.sh`](https://github.com/humanlongevity/HLA/blob/master/bin/get-reads-unmap.sh).


