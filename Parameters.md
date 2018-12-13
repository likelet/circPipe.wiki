# Parameters 
### Input file  

* `design.txt`  
sampleInfor presents the experimental design of your data set, it is just like a design file of `DESeq2` and `EdgeR` input.  

        Sample	Type
        P1003NA	N
        P1003TA	T
        P1162NA	N
        P1162TA	T
        P1408NA	N
        P1408TA	T
        P1527NA	N
        
* `compare.txt`
specify which group to compare in your differential expression analysis 
        
        T_vs_N
       
    `T` and `N` are the identical strings as the `Type` column in `design.txt`.


### command parameters 



* `--reads`  
    
    suffix of your raw reads file. For example, `*_{1,2}.fq.gz` for paired end reads file `sampleA_1.fq.gz` and `sampleA_2.fq.gz `  
    
* `--readssingleEnd`  
    
    suffix of your raw reads file. For example, `*.fq.gz` for single end reads file `sampleA.fq.gz` and `sampleB.fq.gz `  
    
* `--outdir`  
    
    path to the result output directory  

* `--starindex`  
    
    path to the STAR index directory

* `--segindex`  
    
    path to the Segemehl index directory

* `--bowtie2index`  
    
    path to the Bowtie2 index directory

* `--bowtieindex`  
    
    path to the Bowtie index directory

* `--bwaindex`  
    
    path to the BWA index directory

* `--designfile`  
    
    design file  
    
* `--comparefile`  
    
    compare file 
    
* `--gtffile`  
    
    gtf file for building your STAR index, running CIRI and Mapsplice, running annotation. For example, `gencode.v25.annotation.gtf`.

* `--genomefile`  
    
    whole genome reference sequence in `.fa` format for running CIRCexplorer2, CIRI, Segemehl, Find_circ.

* `--annotationfile`  
    
    annotation file of genome in `.txt` format for running CIRCexplorer2. For example, `hg38_gencode.txt`. 

* `--bedfile`  
    
    annotation file of genome in `.bed` format for running CIRCexplorer2. For example, `gencode.v25.annotation.bed`. 

* `--refmapsplice`  
    
    path to the reference files for Mapsplice directory

* `--refdir`  
    
    path to the directory including all reference genome files

* `--singleEnd`  
    
    `true` when using a single End reads input, default `false` 

* `--separate`  
    
    `true` when each selected pipelines producing its own results, default `true` 
     
* `--merge`   

    `true` when all results produced by selected pipelines merge together, default `true` 
    
* `--ciridir`  
    
    path to the CIRI scripts

* `--find_circdir`  
    
    path to the Find_circ scripts

* `--mapsdir`  
    
    path to the Mapsplice scripts

* `--condadir`  
    
    path to the environment of python3.6 built by conda

* `--conda2dir`  
    
    path to the environment of python2.7 built by conda

* `--otherTools`  
    
    path to the in house scripts
 