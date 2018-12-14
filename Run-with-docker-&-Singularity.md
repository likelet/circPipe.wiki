# Docker
* Prepare input files as mentioned earlier.
* Modify the `docker.config` in mandatory section.
* Install docker and download the latest circPipe build

`  docker pull bioinformatist/circPipe`
* Run circPipe using the following command:
```
nextflow -c docker.config run main.nf
```

# Singularity
