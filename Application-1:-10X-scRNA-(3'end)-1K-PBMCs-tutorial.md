## Prepare the raw data and reference

* Download raw data: `http://cf.10xgenomics.com/samples/cell-exp/3.0.0/pbmc_1k_v3/pbmc_1k_v3_fastqs.tar`
* STAR index of reference and GTF annotation file can be download here: `http://cf.10xgenomics.com/supp/cell-exp/refdata-cellranger-GRCh38-3.0.0.tar.gz`; or you can manually index the reference, we not include details about indexing here
* Cell barcode and UMI configure file: https://github.com/shiquan/PISA_docs/raw/master/example/10X_3end_scRNA_readStructV3.json

## The third-party programs we will use
* STAR (https://github.com/alexdobin/STAR)
* sambamba (https://lomereiter.github.io/sambamba/)
* picard.jar (https://broadinstitute.github.io/picard/)

## Tutorial
Around 50G is required for the STAR index. And 5 threads are used in the tutorial.

### 1. Parse cell barcode and UMI
```
PISA parse -config 10X_3end_scRNA_readStructV3.json -1 reads.fq -report fastq_report.csv pbmc_1k_v3_S1_L001_R1_001.fastq.gz,bmc_1k_v3_S1_L002_R1_001.fastq.gz pbmc_1k_v3_S1_L001_R2_001.fastq.gz,pbmc_1k_v3_S1_L002_R2_001.fastq.gz
```
### 2. Align reads with STAR
```
//  From PISA v0.4, the mapping quality score of the read map to not only one exonic location but also non-exonic loci can be adjusted. This 
//  method requires the aligner prints all locations in the SAM. STAR outputs multiple hits in default.

STAR --outStd SAM --outSAMunmapped Within --runThreadN 5 \
     --genomeDir refdata-cellranger-GRCh38-3.0.0/star --readFilesIn reads.fq 1>aln.sam
```
### 3. Convert SAM to BAM
```
// The following command converts SAM to BAM file and adjust the mapping quality score of multi-hits.
PISA sam2bam -report alignment_report.csv -@ 5 -adjust-mapq -gtf refdata-cellranger-GRCh38-3.0.0/genes/genes.gtf -o aln.bam aln.sam

```
### 4. Sort BAM by genomics coordinate
```
// samtools or Picard.jar can also be used to sort bam.
sambamba sort -t 5 -o sorted.bam aln.bam
```

### 5. Gene annotations
```
PISA anno -gtf refdata-cellranger-GRCh38-3.0.0/genes/genes.gtf -o anno.bam -@ 5 -report anno_report.csv aln.bam
```

### 6. UMIs correction for one cell in one gene
```
PISA corr -tag UR -new-tag UB -tags-block CB,GN -cr -o final.bam -@ 5 anno.bam
```

### 7. Mark PCR duplication (Optional Step)
```
// To remove or mark duplicates for the downstream analysis, Picard MarkDuplicates is recommended. But this step has no influence on gene expression analysis since gene expression count only relies on the diversity of UMIs.
// the following command tested with Picard version: 2.22.3
// java -jar picard.jar MarkDuplicates MOLECULAR_IDENTIFIER_TAG=UB BARCODE_TAG=CB I=final.bam O=markdup.bam  M=markdup.matrix
```

### 8. Generate Cell X Gene expression matrix
```
mkdir raw_gene_expression
PISA count -tag CB -anno-tag GN -umi UB -outdir raw_gene_expression -@ 5 final.bam
```

Note:
The directory *raw_gene_expression* includes the raw gene expression matrix in MEX format. Users can future select the valid cells and filter empty drops from this matrix. Or just pick the cells with top 1,000 UMIs. For more information, please refer to [EmptyDrops](https://bioconductor.org/packages/release/bioc/html/DropletUtils.html).


### Notes
Analysis results of cellrangerV3 of the same data can be found at [https://support.10xgenomics.com/single-cell-gene-expression/datasets/3.0.0/pbmc_1k_v3](https://support.10xgenomics.com/single-cell-gene-expression/datasets/3.0.0/pbmc_1k_v3).