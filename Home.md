Single-cell RNA-seq protocols, such as multiplex barcoding or droplet-based, produce a lot of data. But at this moment, there is no such standard protocol to process all these kinds from fastq to cell verus gene expression matrix due to the different experimental designs and read structures. PISA is developed to process the fastq of a single-cell experiment to a gene count matrix independent from the library style. To understand how PISA works, please check the following wiki.

**CHANGLOG**
* v0.4  2020/07/14
  - sam2bam.c, add mapping quality adjustment method
  - rewrite UMI correction index structure to reduce memory use
  - Fix bugs.

* v0.4alpha  2020/05/2
  - bam_anno.c, use UCSC bin scheme instead of linear search for reads query gene regions. Fix the bug of misannotated antisense reads.
  - bam_count.c, use MEX output instead of plain cell vs gene table.

* v0.3  2020/03/26
  - Fix bugs and improve preformance.

* 0.0.0.9999  2019/05/19
  - Init.
