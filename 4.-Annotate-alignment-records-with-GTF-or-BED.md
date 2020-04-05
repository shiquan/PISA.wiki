`PISA anno` designed to tag the reads with functional annotations. This program support three methods, GTF for genes, BED for functional regions and chromosome binding list for the multi-species library.

## Method 1: Annotate gene and transcript with GTF
For the scRNA experiment, sequenced reads copy from the transcriptome. And the key step of the experiment is to evaluate the gene expression level by counting how many UMIs properly aligned on the transcript regions. Reads included in one exon with the same strand of a transcript will be tagged in default. An annotated record show below. "GN" tag is designed for gene name, "GX" tag for gene id, "TX" for transcript id, "RE" for exon or intron. People could also rename these tag names by use `-tags` option.

```
CL100127815L1C002R094_290047	16	21	5120852	255	100M	*	0	0	
TCCCTGGACAGTGACCAGGCAGGTCCTTAAGTGAGTGACTGTGGGTGGGGAGACAGAGGATTCCGATAGATCCTCATCCTTGTTCGGCTGACAGAACTCG	
'CBDEA>:DDB>AC8;DCEC6E>C>@%:7DE;EBEED=DCEEE1EECDCECACDDDEBCCE@DAEECEACA>BCD@CDEDDD0D>DBD@EBCCDC;CCBE	NH:i:1	HI:i:1	
AS:i:98	nM:i:0	UY:Z:TGTTTACTGT	CB:Z:AGTAGTAATAAGCACAGTTG	TX:Z:ENST00000624748	GN:Z:GATD3B	GX:Z:ENSG00000280071	
RE:A:E
```

However, for some experiments or research, people also use reads with a different strand of transcript, for example, SmartSeq. And sometimes, reads covered both exon and intron also be interesting. Two parameters are designed for these purposes. The following “cheatsheet” summarizes these functionalities.

![](https://github.com/shiquan/PISA_docs/raw/master/fig/anno.png)


## Method 2: Annotate functional regions with BED
To mark reads located or overlapped with functional regions, such as open chromatin regions or upstream of TSS, three-columns BED or four-columns BED is supported. Option `-tag` used to name the functional tag. For a standard 3-columns BED looks like `chr1  554304  554309`, the value of this tag will be an alias of region, `PK:Z:chr1:554304-554309`. For 4-columns BED like `chr1  554304  554309 ATAC_peak_1` , the value will be `PK:Z:ATAC_peak_1`.

## Method 3: Binding chromosome with species tag
Mix different species cells in one single-cell experiment usually be used to estimating multiplet rates. And reads will align with the concatenated references and the chromosome names will also be manually changed for identifying the original species.  Option `-chr-species` is designed to specify the binding list and `-btag` designed for the tag name. A new tag of species, "SP" in the below example, will be generated based on the chromosome name.
```
CL100127815L1C002R094_290047	16	GRCh38_chr21	5120852	255 ... SP:Z:Human
```

A binding list looks like,
```
GRCh38_chr1    Human
GRCh38_chr21   Human
mm10_chr21     Mouse
```