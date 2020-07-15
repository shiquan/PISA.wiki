## Prepare the raw data and reference

* Download raw data: `http://cf.10xgenomics.com/samples/cell-exp/3.0.0/pbmc_1k_v3/pbmc_1k_v3_fastqs.tar`
* STAR index of reference and GTF annotation file can be download here: `http://cf.10xgenomics.com/supp/cell-exp/refdata-cellranger-GRCh38-3.0.0.tar.gz`; or you can manually index the reference, we not include details about indexing here
* Cell barcode and UMI configure file: https://github.com/shiquan/PISA_docs/raw/master/example/10X_3end_scRNA_readStructV3.json

## The third-party programs we will use
* STAR (https://github.com/alexdobin/STAR)
* sambamba (https://lomereiter.github.io/sambamba/)

## Tutorial
Around 50G is required for the STAR index. And 5 threads are used in the tutorial.

### 1. Parse cell barcode and UMI
```
PISA parse -config 10X_3end_scRNA_readStructV3.json -1 reads.fq -report fastq_report.csv pbmc_1k_v3_S1_L001_R1_001.fastq.gz,bmc_1k_v3_S1_L002_R1_001.fastq.gz pbmc_1k_v3_S1_L001_R2_001.fastq.gz,pbmc_1k_v3_S1_L002_R2_001.fastq.gz
```
### 2. Align reads with STAR
```
STAR --outSAMmultNmax 1 --outStd SAM --outSAMunmapped Within --runThreadN t \
     --genomeDir refdata-cellranger-GRCh38-3.0.0/star --readFilesIn reads.fq 1>aln.sam
```
### 3. Convert SAM to BAM
```
PISA sam2bam -o aln.bam -report alignment_report.csv -@ 5 aln.sam 
```
### 4. Sort BAM by genomics coordinate
```
sambamba sort -t 5 -o sorted.bam aln.bam
```

### 5. Gene annotations
```
PISA anno -gtf refdata-cellranger-GRCh38-3.0.0/genes/genes.gtf -o anno.bam -@ 5 -report anno_report.csv aln.bam
```

### 6. UMIs correction for one cell in one gene
```
PISA corr -tag UB -tags-block CB,GN -o final.bam -@ 5 anno.bam
```

### 7. Count UMIs per Cell
```
PISA attrcnt -cb CB -tags UB,GN -o umi_gene_counts.tsv -@ 5 -dedup final.bam

# The following step pick the top 1000 cells based on UMIs
sort -k3,3nr umi_gene_counts.tsv |head -n 1000 |cut -f1 > cell_barcodes.txt 
```
Note:
umi_gene_counts.tsv include unique UMIs and genes per cell. User can future call cells from the file by drawing knee plot or other methods such as [EmptyDrops](https://bioconductor.org/packages/release/bioc/html/DropletUtils.html) which is a nice R package and designed to distinguish real cells with empty drops.

### 8. Generate Cell X Gene expression matrix
```
PISA count -tag CB -anno-tag GN -umi UB -list cell_barcodes.txt -o gene_counts.tsv -@ 5 final.bam
```
### Notes
Analysis results of cellrangerV3 of same data can be found at: [https://support.10xgenomics.com/single-cell-gene-expression/datasets/3.0.0/pbmc_1k_v3](https://support.10xgenomics.com/single-cell-gene-expression/datasets/3.0.0/pbmc_1k_v3).