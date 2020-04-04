`parse` method requires at least 1 fastq input and the configure file. The config is in JSON format, a simple demo is list below. CB is the tag name for cell barcode and UB is the tag name for UMI. Some technologies, such as single-cell combinatorial indexing RNA, require to combine multiple segments to construct the cell barcode. The cell barcode value in the JSON is an array, the location of each segment in the read can be put here. In this demo, the cell barcode consists of two segments from 1 to 10 bp and 17 to 26 bp of read 1. 
```
{
    "cell barcode tag":"CB",
    "cell barcode":[
	{
	    "location":"R1:1-10"
	},
	{
	    "location":"R1:17-26"
	},
    ],
    "UMI tag":"UB",
    "UMI":{
	"location":"R1:32-41",
    },
    "read 1":{
	"location":"R2:1-100",
    }
}
```

The UMI tag is optional. Some technologies such as SmartSeq or scATAC have no UMIs. The belowed config says cell barcode in the 1 to 16 bp of read 2, and convert 1 to 100 bp of raw read 2 into read 1.
```
{
    "cell barcode tag":"CB",
    "cell barcode":[
	{
	    "location":"R1:1-16"
	},
    ],
    "read 1":{
	"location":"R2:1-100",
    }
}
```

Predefined white-list is useful to correct barcodes and improve the number of reads per cell barcode. The "distance" and "white list" key in the config file are used to specify the cutoff distance and white-list barcodes. Barcode sequence not found at the white-list will be compared with each candidate in the white-list and the [levenshtein distance](https://en.wikipedia.org/wiki/Levenshtein_distance) will be calculated. Only the barcode has a smaller distance than the cutoff with a candidate will be correct. 

```
{
    "cell barcode tag":"CB",
    "cell barcode":[
	{
	    "location":"R1:1-10",
            "distance":"1",
            "white list":[
                "TAACAGCCAA",
                "CTAAGAGTCC",
                ...
                "GTCTTCGGCT"
            ]
	},
	{
	    "location":"R1:17-26"
            "distance":"1",
            "white list":[
                "TAACAGCCAA",
                "CTAAGAGTCC",
                ...
                "GTCTTCGGCT"
            ]
	},
    ],
    "UMI tag":"UB",
    "UMI":{
	"location":"R1:32-41",
    },
    "read 1":{
	"location":"R2:1-100",
    }
}
```

To understand how `PISA parse` works, download the demo fastqs and configure file from below links.
```
https://github.com/shiquan/PISA_docs/raw/master/example/read_1.fastq.gz
https://github.com/shiquan/PISA_docs/raw/master/example/read_2.fastq.gz
https://github.com/shiquan/PISA_docs/raw/master/example/demo_wl.json
```

Use the command below to parse the cell barcodes and UMIs from the demo file. And now we have `reads.fq` in FASTQ+ format. A short summary file has also been generated during this process.
```
PISA parse -config demo_wl.json -report fastq_parse.csv -1 reads.fq read_1.fastq.gz read_2.fastq.gz
```

The summary file contains the number of raw reads and reads after QC. 
```
$ cat fastq_parse.csv
Number of Fragments,55500
Fragments pass QC,55500
Fragments with Exactly Matched Barcodes,55500
Fragments with Failed Barcodes,0
Fragments Filtered on Low Quality,0
Fragments Filtered on Unknown Sample Barcodes,0
Q30 bases in Cell Barcode,97.7%
Q30 bases in Sample Barcode,0.0%
Q30 bases in UMI,97.2%
Q30 bases in Reads,93.7%
```

*Note*:
1. All the tag should be a SAM tag, which means only two characters are required. For more details of SAM tags, please visit [http://samtools.github.io/hts-specs/SAMtags.pdf](http://samtools.github.io/hts-specs/SAMtags.pdf)
2. Only cell barcodes support white-list correction
3. A list of support keys in config file list here.

key | comment
---- | ---
cell barcode tag | SAM tag for cell barcode, after corrected. "CB" is suggested.
cell barcode | JSON array for cell barcode segments
cell barcode raw tag | SAM tag for raw cell barcode
cell barcode raw qual tag | SAM tag for cell barcode sequence quality
distance | minimal Levenshtein distance
white list | white list for cell barcodes
location | location of sequence in read 1 or 2
sample barcode tag | SAM tag for sample barcode
sample barcode | SAM tag for sample barcode sequence quality
UMI tag | SAM tag for UMI, "UB" is suggested
UMI qual tag | SAM tag for UMI sequence quality
UMI | location value for the UMI
read 1 | read 1 location
read 2 | read 2 location