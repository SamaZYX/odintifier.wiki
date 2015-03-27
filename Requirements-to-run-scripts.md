#####These programs need to be installed in your machine before running the scripts:
* [samtools](http://samtools.sourceforge.net/) (bcftools/vcfutils.pl)
* [bwa](http://bio-bwa.sourceforge.net/)
* [gatk](https://www.broadinstitute.org/gatk/) (version < 3.0)
* [bedtools](https://github.com/arq5x/bedtools2)
* [picard](http://broadinstitute.github.io/picard/)
* [R](http://www.r-project.org/)
	* library(Biostrings)
* python
	* import re
	* import argparse

#####Preparing the scripts
```
git clone https://github.com/SamaZYX/odintifier.git
cd odintifier
chmod 755 *[Rhy]
```
Open the scripts **phase\_gatk.sh** and **phase\_samtools\_gatk.sh** and add in line 8 how you call GATK in your machine.

Example:
```
GenomeAnalysisTK="/home/usr/bin/GenomeAnalysisTK"
```




