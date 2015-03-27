####Before starting

If you have not prepared the scripts to run, click [here](https://github.com/SamaZYX/odintifier/wiki/Requirements-to-run-scripts).

####Overview

There are two main scripts in _odintifier_; **phase\_gatk.sh** and **phase\_samtools\_gatk.sh**.
The main difference between these two scripts is that **phase\_samtools\_gatk.sh** phases the bam file and separates the reads in 2 bam files depending on the diploid phasing using samtools. And then, it uses the bam file with more similarity to a sequence used to compare (--compref) to phase it with the script **phase\_gatk.sh** .

#####Notes

Depending on your organellar genome, the abundance of paralogs sequences and the divergence between those paralogs you might want to try either **phase\_gatk.sh** or **phase\_samtools\_gatk.sh** .

####Creating phased consensus with GATK
The script requires some input files:
```
	-r|--ref		Reference sequence used in the mapping
	-b|--bam		BAM file (preferably without duplicates and realigned)
	-v|--vcf		VCF file
	-c|--compref		Sequence to compare the phasing blocks
	-o|--outbase		Output prefix
```
To run it:
```
./phase_gatk.sh -r ref.fasta -b realigned.sort.bam -v vcf_file.vcf -c ref_2.fasta -o phase_gatk
```

####Creating phased consensus with samtools and GATK
The script requires some input files:
```
	-r|--ref		Reference sequence used in the mapping
	-b|--bam		BAM file (preferably without duplicates and realigned)
	-c|--compref		Sequence to compare the phasing blocks
	-o|--outbase		Output prefix
```
To run it:
```
./phase_samtools_gatk.sh -r ref.fasta -b realigned.sort.bam -c ref_2.fasta -o phase_samtools
```