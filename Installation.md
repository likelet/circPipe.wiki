To run cirPipe you will need to install Nextflow , several dependent software and some additional tools.You can install these software following the directions below.
# Install with `Conda`
Get Fastp
```
#note: the fastp version in bioconda may be not the latest.
conda install -c bioconda fastp
```
Get CIRCexplorer2
```
conda install CIRCexplorer2
```
Get Bowtie2
```
conda install bowtie2
```

Get Find_circ
```
#note:find_circ needs Python 2.7
conda create -n tools_in_python2 python=2.7
```
Get Mapsplice
```
#note: Segemehl needs python 3.6 
conda create -n tools_in_python3 python=3.6
source activate tools_in_python3
conda install mapsplice
source deactivate
```

Get Segemehl
```
#note: Segemehl needs python 3.6 
conda create -n tools_in_python3 python=3.6
source activate tools_in_python3
conda install segemehl
source deactivate
```

# Installation
Get Fastp
```
download binary (only for Linux systems, http://opengene.org/fastp/fastp)
# this binary was compiled on CentOS, and tested on CentOS/Ubuntu
wget http://opengene.org/fastp/fastp
chmod a+x ./fastp

compile from source
# get source (you can also use browser to download from master or releases)
git clone https://github.com/OpenGene/fastp.git
# build
cd fastp
make
# Install
sudo make install
```

Get STAR
```
# Get latest STAR source from releases
wget https://github.com/alexdobin/STAR/archive/2.6.0a.tar.gz
tar -xzf 2.6.0a.tar.gz
cd STAR-2.6.0a
# Get STAR source using github
git clone https://github.com/alexdobin/STAR.git
```

Get BWA
```
git clone https://github.com/lh3/bwa.git
```

Get CIRI
```
wget http://sourceforge.net/projects/ciri/files/CIRI-full/CIRI-full_v2.0.zip
unzip CIRI-full_v2.0.zip 
```
Get Find_circ
```
pip install pysam
pip install numpy
git clone http://github.com/marvin-jens/find_circ.git
```