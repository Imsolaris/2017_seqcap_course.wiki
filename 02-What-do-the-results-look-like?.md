No idea, I am student too.

To whom is reading this right now, feel free to fill this up.



## **Trimmomatic to trim the adapter and **

**Brake the code per parts**

`trimmomatic PE -phred33´- starts trimmomatic for pair end sequencing, with quality code phred33


**The Full think**

´trimmomatic PE -phred33 ../example_files/single_sample/raw_reads/1085_R1.fastq ../example_files/single_sample/raw_reads/1085_R2.fastq trimmomatic_results/1085_clean_READ1.fastq trimmomatic_results/1085_clean_READ1-single.fastq trimmomatic_results/1085_clean_READ2.fastq trimmomatic_results/1085_clean_READ2-single.fastq ILLUMINACLIP:../example_files/single_sample/1085_adapters.fasta:2:30:10 SLIDINGWINDOW:4:15 LEADING:20 TRAILING:20 CROP:250 HEADCROP:0 MINLEN:40´


**The easy way - use secapr pipeline**

secapr clean_reads --input ../example_files/multi_sample/reads/ --config ../example_files/multi_sample/adapter_info.txt --output secapr_results_multi


**Quality control**

To check the quality control is done with fastqc and needs to be done individually per file.