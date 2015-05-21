While in the _odintifier_ directory go inside **example/** .

```
cd example
```

***

#####Running phase_gatk.sh
```
../phase_gatk.sh -r test_ref.fasta -b test.realigned.sort.bam -v vcf_file.vcf -c test_ref_2.fasta -o test_phase_gatk
```
This command will give you back 4 files. The new consensus sequence (**1**), the chimeric consensus sequence with numts or other type of homologous sequence (**2**), the phased VCF file (**3**) and its index (**4**).

1. test_phase_gatk.phase_gatk.fasta
2. test_phase_gatk.phase_gatk.NOT.fasta
3. vcf_file.phase.vcf
4. vcf_file.phase.vcf.idx  
  
***

#####Running phase_samtools_gatk.sh
```
../phase_samtools_gatk.sh -r test_ref.fasta -b test.realigned.sort.bam -c test_ref_2.fasta -o test_phase_samtools
```
This command will give you back 10 files. The new consensus sequence (**1**), the chimeric consensus sequence with numts or other type of homologous sequence (**2**), the phased VCF file (**3**), its index (**4**), the normal VCF file (**5**), its index (**6**), samtools phase output (**7**), the BAM file without the reads from numts (**8**), its index (**9**) and the BAM file with the reads from numts.

1. test_phase_samtools.phase_samtools.phase_gatk.fasta
2. test_phase_samtools.phase_samtools.phase_gatk.NOT.fasta
3. test_phase_samtools.samtools_gatk.phase.vcf
4. test_phase_samtools.samtools_gatk.phase.vcf.idx
5. test_phase_samtools.samtools_gatk.vcf
6. test_phase_samtools.samtools_gatk.vcf.idx
7. test_phase_samtools.phase.out
8. test_phase_samtools.merge.all.sort.bam
9. test_phase_samtools.merge.all.sort.bam.bai
10. test_phase_samtools.phase.chimera.bam
