## Prepare the raw data and reference
* Download raw data: `http://cf.10xgenomics.com/samples/cell-exp/3.0.0/pbmc_1k_v3/pbmc_1k_v3_fastqs.tar` (5.2G)
* Here we use STAR to align the reads, but users can select other software for different preferences or applications. To build the genome index of STAR has beyond the scope of this tutorial, but you can read from [here](https://github.com/alexdobin/STAR/blob/master/doc/STARmanual.pdf) or download from [CNGB](https://ftp.cngb.org/pub/CNSA/data2/CNP0000906/).
* Cell barcode and UMI configure file: https://github.com/shiquan/PISA_docs/raw/master/example/10X_3end_scRNA_readStructV3.json

## The third-party programs we will use
* STAR (https://github.com/alexdobin/STAR)
* sambamba (https://lomereiter.github.io/sambamba/)

## Tutorial
Around 50G is required for the STAR index. And 5 threads are used in the tutorial.

### 1. Parse cell barcode and UMI
```
$ PISA parse -config 10X_3end_scRNA_readStructV3.json -1 reads.fq -report fastq_report.csv pbmc_1k_v3_S1_L001_R1_001.fastq.gz,bmc_1k_v3_S1_L002_R1_001.fastq.gz pbmc_1k_v3_S1_L001_R2_001.fastq.gz,pbmc_1k_v3_S1_L002_R2_001.fastq.gz
```
This step generates FASTQ+ files and correct cell barcodes if the white list is supplied. In this test, we didn't set white list, so `matched barcodes` in the report is 0.
```
$ head fastq_report.csv
Number of Fragments,66601887
Fragments pass QC,66601887
Fragments with Exactly Matched Barcodes,0
Fragments with Failed Barcodes,0
Fragments Filtered on Low Quality,0
Fragments Filtered on Unknown Sample Barcodes,0
Q30 bases in Cell Barcode,94.1%
Q30 bases in Sample Barcode,0.0%
Q30 bases in UMI,92.7%
Q30 bases in Reads,90.2%
```

### 2. Align reads with STAR

To get identical results with 10X's Cell Ranger, you need use 10X's gtf to index genome and annotate BAM as they modified it from original ENSEMBL gtf.

```
$ STAR --outStd SAM --outSAMunmapped Within --runThreadN 5  --genomeDir ~/Documents/datasets/GRCh38/star_index --readFilesIn reads.fq 1>aln.sam
```
FASTQ+ aligned SAM records can be look like this.
```
$ samtools view aln.sam|head -n 1
A00228:279:HFWFVDMXX:1:1101:8486:1000|||UB:Z:CGTATGTAAGGT|||CB:Z:NGTGATTAGCTGTACT	0	chr19	12748180	255	1S90M	*	0	0	NACAAAGTCCCCCCCATAATACAGGGGGAGCCACTTGGGCAGGAGGCAGGGAGGGGTCCATTCCCCCTGGTGGGGCTGGTGGGGAGCTGTA	#FFFFFFFFFFFFFFF:FFFFFFF:FFFFFFFFFFFFFFFFFFFFFFFFFF:FFFFFFFFFFFFFFFF:FFFFFFFFFFFFFFFFFFFFFF	NH:i:1	HI:i:1	AS:i:88	nM:i:0
```
### 3. Convert SAM to BAM
This step will convert the SAM to BAM, while generating the summary of alignments and parse the tags from the read id to SAM optional field. If `-adjust-mapq` and `-gtf` parameters set, mapping quality of multi-reads (reads mapped to one gene region and more than one integenic region) will be adjusted.
```
$ PISA sam2bam -report alignment_report.csv -@ 5 -adjust-mapq -gtf ~/Documents/datasets/GRCh38/gtf/genes.gtf -o aln.bam aln.sam
[2021-11-25 16:22:28] GTF loading..
[2021-11-25 16:22:54] Load 60609 genes.
[2021-11-25 16:22:54] Load time : 26.395 sec
[2021-11-25 16:30:43] Real time: 494.786 sec; CPU: 1112.013 sec
```
Converted records can be look like this.
```
$ samtools view aln.bam|head -n 1
A00228:279:HFWFVDMXX:1:1101:8486:1000	0	chr19	12748180	255	1S90M	*	0	0NACAAAGTCCCCCCCATAATACAGGGGGAGCCACTTGGGCAGGAGGCAGGGAGGGGTCCATTCCCCCTGGTGGGGCTGGTGGGGAGCTGTA	#FFFFFFFFFFFFFFF:FFFFFFF:FFFFFFFFFFFFFFFFFFFFFFFFFF:FFFFFFFFFFFFFFFF:FFFFFFFFFFFFFFFFFFFFFF	NH:i:1	HI:i:1	AS:i:88	nM:i:0	UB:Z:CGTATGTAAGGT	CB:Z:NGTGATTAGCTGTACT
```
And the summary.
```
$ cat alignment_report.csv
Raw reads,66601887
Mapped reads,63566768 (95.44%)
Plus strand,35880205
Minus strand,27686563
Mitochondria ratio,6.79%
Mapping quality corrected reads,1031320
```

### 4. Sort BAM by genomics coordinate (Optional)
Sorted and indexed bam can be further used to do a lot of secondary analysis, but it's not mandatory if you just want the gene expression count matrix. Because annotation and expression count step do not require a sorted bam.
```
// samtools or Picard.jar can also be used to sort bam. But sambamba has the best performance.
$ sambamba sort -t 5 -o sorted.bam aln.bam
```

### 5. Gene annotations
```
$ PISA anno -gtf ~/Documents/datasets/GRCh38/gtf/genes.gtf -o anno.bam aln.bam -@ 5
[2021-11-25 16:41:29] GTF loading..
[2021-11-25 16:41:52] Load 60609 genes.
[2021-11-25 16:41:52] Load time : 22.846 sec
Reads Mapped to Genome (Map Quality >= 0),95.4%
Reads Mapped to Exonic Regions,59.7%
Reads Mapped to Intronic Regions,26.4%
Reads Mapped to both Exonic and Intronic Regions,1.1%
Reads Mapped Antisense to Gene,8.7%
Reads Mapped to Intergenic Regions,4.0%
Reads Mapped to Gene but Failed to Interpret Type,0.1%
[2021-11-25 16:52:45] Real time: 675.783 sec; CPU: 1353.637 sec
```

### 6. UMIs correction for one cell in one gene
```
$ PISA corr -tag UR -new-tag UB -tags-block CB,GN -cr -o final.bam -@ 5 anno.bam
[2021-11-25 17:01:12] Building index ..
[2021-11-25 17:01:29] Build time : 17.017 sec
[2021-11-25 17:05:49] Real time: 277.004 sec; CPU: 1043.016 sec
```

### 7. Generate Cell X Gene expression matrix
```
$ mkdir raw_gene_expression
$ PISA count -tag CB -anno-tag GN -umi UB -outdir raw_gene_expression -@ 5 final.bam
[2021-11-25 17:07:33] Real time: 74.243 sec; CPU: 170.052 sec; Peak RSS: 1.207 GB.
```

Note:
The directory *raw_gene_expression* includes the raw gene expression matrix in MEX format. 

### 8. Cell selection with DropletUtils
In the last step, we generate a raw gene expression matrix. By using R package [DropletUtils](), we select "valid' cell barcodes from this raw matrix and generate a filtered gene expression matrix in the end. 

```
# load required packages
require(DropletUtils)
require(SingleCellExperiment)
require(Matrix)

## the function to read MEX matrix folder 
readmex <- function(mex_dir){
  barcode.path <- paste0(mex_dir, "/barcodes.tsv.gz")
  features.path <- paste0(mex_dir, "/features.tsv.gz")
  matrix.path <- paste0(mex_dir, "/matrix.mtx.gz")
  mat <- readMM(file = matrix.path)
  feature.names = read.delim(features.path,
                             header = FALSE,
                             stringsAsFactors = FALSE)
  barcode.names = read.delim(barcode.path,
                             header = FALSE,
                             stringsAsFactors = FALSE)
  colnames(mat) = barcode.names$V1
  rownames(mat) = feature.names$V1
  mat
}

# Read raw MEX file into a sparse matrix
counts <- readmex("~/Downloads/bam/raw_gene_expression/")

# Read sparse matrix as a SingleCellExperiment object
sce <- SingleCellExperiment(list('counts' = counts))

# Run barcodeRanks function from DropletUtils, see ref for details
br.out <- barcodeRanks(sce)

# Get all barcodes above the inflection point
filter_bcs <- rownames(br.out)[br.out$total >metadata(br.out)$inflection]

# the filer matrix
filter_counts <- counts[,filter_bcs]

# write file to new folder in 10X format for further use
write10xCounts("~/Downloads/bam/filtered_gene_expression", filter_counts)
```
### ref
* https://bioconductor.org/packages/release/bioc/vignettes/DropletUtils/inst/doc/DropletUtils.html
* https://support.10xgenomics.com/single-cell-gene-expression/datasets/3.0.0/pbmc_1k_v3
