# **Raw data - Spooky**
![](https://www.safaribooksonline.com/library/view/bioinformatics-with-r/9781783283132/graphics/3132OS_08_03.jpg)

After all the lab work, and some waiting time, one finally receives the raw data. This data should be in **fastq**, which is pretty unreadable, but it incapsulates but the sequences and the quality of each nucleotide.

If the sequence was pair ended (sequenced both forward and reverse) then one should have two files fastq: one with all sequences forward and other with the reverse sequences. Additionally, it must have at least one fasta file with the sequences of all adapters.

# **You got your raw reads - now what?** 

Ok, you got your data. But how much of the reads have quality high enough to be used? And How many of this reads are over or under represented? Do the reads have the right size? How to trim out the adapters?

**schema of the steps (with software example)**
https://lh5.googleusercontent.com/tYat6oQV6-k95GWZnQ7UWDH7-4TAS9dcMs_QzM9oeW8sDRTY_KGnfUGJDzKWaF7rikVYseZ7qQ_Ip2Y=w1440-h729
## **Trimmomatic to trim the adapter and**

**Brake the code per parts**

`trimmomatic PE -phred33´- starts trimmomatic for pair end sequencing, with quality code phred33


**The Full think**

´trimmomatic PE -phred33 ../example_files/single_sample/raw_reads/1085_R1.fastq ../example_files/single_sample/raw_reads/1085_R2.fastq trimmomatic_results/1085_clean_READ1.fastq trimmomatic_results/1085_clean_READ1-single.fastq trimmomatic_results/1085_clean_READ2.fastq trimmomatic_results/1085_clean_READ2-single.fastq ILLUMINACLIP:../example_files/single_sample/1085_adapters.fasta:2:30:10 SLIDINGWINDOW:4:15 LEADING:20 TRAILING:20 CROP:250 HEADCROP:0 MINLEN:40´


**The easy way - use secapr pipeline**

secapr clean_reads --input ../example_files/multi_sample/reads/ --config ../example_files/multi_sample/adapter_info.txt --output secapr_results_multi


**Quality control**

To check the quality control is done with fastqc and needs to be done individually per file.