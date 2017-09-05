No idea, I am student too.

To whom is reading this right now, feel free to fill this up.



## **Trimmomatic to trim the adapter and **

**Brake the code per parts**

`trimmomatic PE -phred33´- starts trimmomatic for pair end sequencing, with quality code phred33


**Full think**

´trimmomatic PE -phred33 ../example_files/single_sample/raw_reads/1085_R1.fastq ../example_files/single_sample/raw_reads/1085_R2.fastq trimmomatic_results/1085_clean_READ1.fastq trimmomatic_results/1085_clean_READ1-single.fastq trimmomatic_results/1085_clean_READ2.fastq trimmomatic_results/1085_clean_READ2-single.fastq ILLUMINACLIP:../example_files/single_sample/1085_adapters.fasta:2:30:10 SLIDINGWINDOW:4:15 LEADING:20 TRAILING:20 CROP:250 HEADCROP:0 MINLEN:40´

