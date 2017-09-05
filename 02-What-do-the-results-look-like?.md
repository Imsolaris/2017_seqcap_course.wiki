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

`trimmomatic PE -phred33`- starts trimmomatic for pair end sequencing, with quality code phred33

`../example_files/single_sample/raw_reads/1085_R1.fastq ../example_files/single_sample/raw_reads/1085_R2.fastq trimmomatic_results/1085_clean_READ1.fastq`
-path for the files with the forward and reverse reads

 `trimmomatic_results/1085_clean_READ1.fastq trimmomatic_results/1085_clean_READ1-single.fastq trimmomatic_results/1085_clean_READ2.fastq trimmomatic_results/1085_clean_READ2-single.fastq`
-specifies the output files

`LLUMINACLIP:../example_files/single_sample/1085_adapters.fasta:2:30:10`
-trims the adapters according to the fasta file with the adapters sequences **"1085_adapters.fasta"** acconding to some parameters (see bellow on the [Trimmomatic manual](http://www.usadellab.org/cms/uploads/supplementary/Trimmomatic/TrimmomaticManual_V0.32.pdf)

`SLIDINGWINDOW:4:15` - Uses a size window, that will be trimmed away if the average quality is inferior of what was specify 

LEADING:20` - removes low quality bases (base per base) , in this case the minimum threshold in quality was 20;

`CROP:250` - It removes sequences with size bigger than specified (250)

´TRAILING:20´ - removes low quality bases at the end. In this case all bases with quality less than 20.

`HEADCROP:0`-  removes a amount of nucleotides at the beginning of the sequence regardless quality. In this case it will not remove size the specified value was **o**

`MINLEN:40` - Removes reads with a length inferior of specified, in this case *40*

**Usage of some of the Tritommatic functions**

`ILLUMINACLIP:<fastaWithAdaptersEtc>:<seed mismatches>:<palindrome clip threshold>:<simple clip threshold>:<minAdapterLength>`

`SLIDINGWINDOW:<windowSize>:<requiredQuality>`

**The Full thing**

`trimmomatic PE -phred33 ../example_files/single_sample/raw_reads/1085_R1.fastq ../example_files/single_sample/raw_reads/1085_R2.fastq trimmomatic_results/1085_clean_READ1.fastq trimmomatic_results/1085_clean_READ1-single.fastq trimmomatic_results/1085_clean_READ2.fastq trimmomatic_results/1085_clean_READ2-single.fastq ILLUMINACLIP:../example_files/single_sample/1085_adapters.fasta:2:30:10 SLIDINGWINDOW:4:15 LEADING:20 TRAILING:20 CROP:250 HEADCROP:0 MINLEN:40`


## **The easy way - use SECARP pipeline**

**_Load SECARP_**

`source activate ` or `source activate secapr_env`


### **Running all the samples at once**

`secapr clean_reads --input ../example_files/multi_sample/reads/ --config ../example_files/multi_sample/adapter_info.txt --output secapr_results_multi*

**Note**:SECARP pipeline allow to do analyses of several samples in a simple line of code, making it easier to use than Trimmomatic it self. Check [here](https://github.com/AntonelliLab/seqcap_processor) for more information information

**Quality control**

To check the quality control is done with fastqc and needs to be done individually per file.

`fastqc -o quality_test_results -f fastq trimmomatic_results/1085_clean_READ1.fastq`

`fastqc -o quality_test_results -f fastq trimmomatic_results/*.fastq ` - well at least this one makes it for all fastq files in trimmomatic_results

Download the files resultant from fastqc analysis to your computer, in using the the command `spc`while using a new terminal. 


## **Genome Assembly (de Novo)**

## **_Looking for more informations on Bruijn graphs- any help would be nice_**

**Using AbySS Assembler**

`abyss-pe k=35 name=1085 in=‘../../trimmomatic_results/1085_clean_READ1.fastq ../../trimmomatic_results/1085_clean_READ2.fastq`


## **The easy way - use SECARP pipeline**

_Also assemble for many samples with fewer code lines_

`secapr assemble_reads -—input secapr_cleaning_results/ --output contigs_secapr --kmer 35`
