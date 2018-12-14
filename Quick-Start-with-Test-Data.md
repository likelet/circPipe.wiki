# Quick start with test data

Before running circPipe, users should check if all the required tools and databases are available on the system(that is, either on the local machine or on the HPC facility).circPipe accepts raw reads, annotations and genome reference as input to process the whole pipeline. At present, we mainly focus on human genom.

Here, we will exhibit step by step the usage of circPipe using our test data in a linux system as an example.

## Step 1. Download the test data set 
```
wegt http://cancerbio.info/pub/circpipe/testdata.tar.gz
tar -xvzf testdata.tar.gz
cd testdata
```

## Step 2. Get the lastest circPipe
```
 git clone https://github.com/likelet/circPipe.git
```

## Step 3. Run the analysis command
```
#(Make sure all the config files have got ready as our pipeline demand)
 nextflow -c nextflow.config main.nf
```

## Result content(expected result)
????????????????????????

## Run information
?????????????????????????

