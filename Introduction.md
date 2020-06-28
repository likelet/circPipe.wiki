Welcome to the cirPipe Wiki!
This is a pipeline for  data exploration of circRNAs. 

Our pipeline begins with raw sequencing reads in fastq format. Users can provide reference index files as an input for the pipeline, and Hg19 is the default. 

Our pipeline will proceed a step of quality control for the input raw reads firstly, then the decontaminated reads and reference index files will be used as input files for the next step. 

Our pipeline set in total six kinds of built-in software to detect circRNAs, including circexploere2, Find_circ, Mapsplice, CIRI, Segemehl and KNIFE. Users can choose one, several or all software as their own will. If users didn’t make a choice at the beginning, the pipeline will use all these five software to detect circRNAs by default. 

Then the pipeline will combine the results of each software and generate a matrix file and some plots. The plots will be presented in the final report. The pipeline will use the matrix file for the following analysis, including annotation, differential gene expression analysis and correlation analysis. All the results of these analysis will be presented as tables and plots in the final report. 

In the end, our pipeline will provide a final report to the users .For more details in pipeline using , please go on reading the other parts of the circPipe wiki.

Welcome to use our pipeline!