# A brief introduction of test dataset 


NOTE: A full packaged test data set can be downloaded from http://cancerbio.info/pub/circpipe/testdata.tar.gz

## Test data content 


```
			├── design.file
			├── Fastq
			│   ├── Normal_sample1_1.fastq.gz
			│   ├── Normal_sample1_2.fastq.gz
			│   ├── Normal_sample2_1.fastq.gz
			│   ├── Normal_sample2_2.fastq.gz
			│   ├── Normal_sample3_1.fastq.gz
			│   ├── Normal_sample3_2.fastq.gz
			│   ├── Normal_sample4_1.fastq.gz
			│   ├── Normal_sample4_2.fastq.gz
			│   ├── Normal_sample5_1.fastq.gz
			│   ├── Normal_sample5_2.fastq.gz
			│   ├── Tumor_sample1_1.fastq.gz
			│   ├── Tumor_sample1_2.fastq.gz
			│   ├── Tumor_sample2_1.fastq.gz
			│   ├── Tumor_sample2_2.fastq.gz
			│   ├── Tumor_sample3_1.fastq.gz
			│   ├── Tumor_sample3_2.fastq.gz
			│   ├── Tumor_sample4_1.fastq.gz
			│   ├── Tumor_sample4_2.fastq.gz
			│   ├── Tumor_sample5_1.fastq.gz
			│   └── Tumor_sample5_2.fastq.gz
			└── Genome
			    ├── chr22.fa
			    └── gencode_chr22.v25.annotation.gtf

```  
      
* `design.file` store the exprimental design for performing comparision   

```
				sample_id	Type
				Normal_sample1	Normal
				Normal_sample2	Normal
				Normal_sample3	Normal
				Normal_sample4	Normal
				Normal_sample5	Normal
				Tumor_sample1	Tumor
				Tumor_sample2	Tumor
				Tumor_sample3	Tumor
				Tumor_sample4	Tumor
				Tumor_sample5	Tumor

```  
* `Fastq` folder contains paired, compressed fastq files, also known as raw reads.   

* `Genome` folder contains several files explained below:  

     * `chr22.fa` genome reference of chromosome 22 with fasta format.  

     * `gencode_chr22.v25.annotation.gtf` GTP files grepped from [GENCODE](ftp://ftp.ebi.ac.uk/pub/databases/gencode/Gencode_human/release_27/gencode.v27.annotation.gtf.gz)