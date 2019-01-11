Welcome to the cirPipe wiki!
This is a pipeline for circRNAs detecting and analyzing. 

Users can import their raw read sequences in fastq format and their expected reference index files as the input files for the pipeline, if users don’t provide the reference index, our pipeline will use the Hg19 index files by default. 

First, our pipeline will proceed a step of quality control for the input raw reads, the decontaminated reads and the reference index files will be used as the input files for the next step. 

Our pipeline set in total six kinds of built-in software to detect circRNAs, including circexploere2, Find_circ, Mapsplice, CIRI, Segemehl and KNIFE. Users can choose one, several or all software as their own will. If users didn’t make a choice at the beginning, the pipeline will use all these five software to detect circRNAs by default. 

Then the pipeline will combine the results of each software and generate a matrix file and some plots. The plots will be presented in the final report. The pipeline will use the matrix file for the following analysis, including annotation, differential gene expression analysis and correlation analysis. All the results of these analysis will be presented as tables and plots in the final report. 

In the end, our pipeline will provide a final report to the users .For more details in pipeline using , please go on reading the other parts of the circPipe wiki.

Welcome to use our pipeline!