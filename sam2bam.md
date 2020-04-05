FASTQ+ file works seamlessly with current-state preprocessing and alignment software designed for FASTQ, such as FastQC, bwa, STAR etc. The read name and additional information of FASTQ+ will be kept in the SAM after alignment (figure A). `PISA sam2bam` pick the tag fields in read name, and convert them into additional SAM tags. As we designed in the first step, all the tags in FASTQ+ follow the specs of SAM format, TAG:TYPE:VALUE will be compatible in the alignment file (figure B). `sam2bam` output in BAM format in default.


![](https://github.com/shiquan/PISA_docs/raw/master/fig/sam2bam.png)


```
Usage:
PISA sam2bam -@ 2 -report alignment.csv -o out.bam in.sam
```