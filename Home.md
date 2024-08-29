*** 

EPP622_Test2 - SNP-Calling

***

## Preliminary Steps

### Make a personal directory in `/pickett_shared/teaching/EPP622_Fall2022/analysis_test2/`
```
cd ../../pickett_shared/teaching/EPP622_Fall2022/analysis_test2/
mkdir zsmith10
```
---
## FastQC v0.11.9 : Assess Quality of Sequence Reads.

#### 1. Make a new `fastqc` analysis directory in `/pickett_shared/teaching/EPP622_Fall2022/analysis_test2/zsmith10` and change into it.
```
mkdir 1_fastqc
cd 1_fastqc
```

#### 2. Symbolically link _Solenopsis invicta_ sequence files to `1_fastqc` directory.
```
ln -s ../../../raw_data/solenopsis_invicta_test2/*fastq .
```

#### 3. Load `fastqc` in `spack`.
```
spack load fastqc
```

#### 4. Process `.fastq` files into `.fastqc` files.
```
for file in *.fastq
do
    fastqc $file
done
```

#### 5. Secure copy files to your computer to view `.html` versions of your `.fastqc` files.
##### 5a. Open a new local terminal.
```
cd desktop
mkdir test2_1_fastqc
cd test2_1_fastqc
scp 'zsmith10@sphinx.ag.utk.edu:/pickett_shared/teaching/EPP622_Fall2022/analysis_test2/zsmith10/1_fastqc/*html' .
```

##### 5b. View files in a browser to check quality, then return to the sphinx terminal.

## Skewer v0.2.2 : Trim Sequence Reads of Adapter Sequences.

#### 1. Make a new `skewer` analysis directory in `/pickett_shared/teaching/EPP622_Fall2022/analysis_test2/zsmith10` and change into it.
```
cd ../
mkdir 2_skewer
cd 2_skewer
```

#### 2. Symbolically link `.fastq` files in the `2_skewer` file.
```
ln -s ../../../raw_data/solenopsis_invicta_test2/*fastq .
```

#### 3. Search for synthetic adapter sequences in each file using the `grep` command. The `-c` flag will print counts of occurrences. 
##### Note: Illumina adapter sequence: AGATCGGAAGAGCGGTTCAGCAGGAATGCCGAGACCGATCTCGTATGCCGTCTTCTGCTTG
```
grep -c 'AGATCGGAAGAGCGGTTCAGCAGGAATGCCGAGACCGATCTCGTATGCCGTCTTCTGCTTG' *.fastq
```
###### Example: adapters found in each respective file for this test: 3459, 1106, 3105, and 964.

#### 4. Trim all `.fastq` files of remaining synthetic adapter sequences using a for loop. Note: `skewer` is natively installed on the server and is not loaded using `spack`.
```
for f in *fastq
do
    BASE=$( basename $f | sed 's/_1.fastq//g')
    echo $BASE

    /sphinx_local/software/skewer/skewer -t 2 -l 95 -Q 30 -x AGATCGGAAGAGCGGTTCAGCAGGAATGCCGAGACCGATCTCGTATGCCGTCTTCTGCTTG $f -o $BASE
done
```
* the `BASE=$( basename $f | sed 's/_1.fastq//g')` function will define the basename of a file and remove `_1.fastq` from all file names using the `sed` command. `skewer` will automatically add `-trimmed.fastq` to the base file names after analysis.
* The `-t` flag defines the number of threads for Skewer to use.
* The `-l` flag defines minimum sequence lengths to keep.
* The `-Q` flag defines the minimum Phred quality score for sequences.

#### 5. Run `fastqc` on trimmed `.fastq` files to generate `.fastqc` files in `.html` format.
```
fastqc *trimmed.fastq
```

#### 6. Secure copy trimmed `.fastqc.html` files to your local computer.
##### 6a. Open a new local terminal on your computer.
```
cd desktop
mkdir test2_2_skewer
cd test2_2_skewer
scp 'zsmith10@sphinx.ag.utk.edu:/pickett_shared/teaching/EPP622_Fall2022/analysis_test2/zsmith10/2_skewer/*html' .
```
##### 6b. View files in a browser to check quality and ensure sequences were removed, then return to the sphinx terminal.



## BWA v0.7.17 : Burrows-Wheeler Alignment (Aligning Sequences to a Reference)

#### 1. Create a directory in `/pickett_shared/teaching/EPP622_Fall2022/analysis_test2/zsmith10` for `bwa` analyses and change directories to it.
```
cd ../
mkdir 3_bwa
cd 3_bwa
```

#### 2. Create a directory to house the reference genome and all pre-indexed files, then symbolically link them.
```
mkdir solenopsis_genome_index
cd solenopsis_genome_index
ln -s ../../../../raw_data/solenopsis_invicta/genome/UNIL_Sinv_3.0.fasta* .
```

#### 3. Return to the `3_bwa` directory and symbolically link trimmed `.fastq` files from the `2_skewer` directory.
```
cd ../
ln -s ../2_skewer/*-trimmed.fastq .
```

#### 4. Load `bwa` v0.7.17 and `samtools` v1.9 using `spack`
```
spack load bwa
spack load samtools@1.9%gcc@8.4.1
```

#### 5. Create a new script file (file extension = .sh) using `nano`. You may need to load `nano` using `spack`.
```
spack load nano
nano bwa.sh
```

#### 6. Here, we will use a for loop to: 
1) Define basenames for our `.fastq` files by removing the ".fastq" text and print to the terminal using `echo`.
2) Load `bwa` and `samtools` using `spack`.
3) Run `bwa` to align _S. invicta_ sequences to the reference genome, producing SAM files.
4) Pipe `bwa` SAM file output into `samtools` to convert files into BAM format (BAM files are in binary format and, thus, take up less storage).
#### In the open `nano` file, enter the following script:
```
for file in *.fastq
do
    basename=$(echo "$file" | sed 's/.fastq//')
    echo $file
    echo $basename

    spack load bwa
    spack load samtools@1.9%gcc@8.4.1

    bwa mem -t 6 \
    solenopsis_genome_index/UNIL_Sinv_3.0.fasta \
    ${basename}.fastq \
    | samtools view -bSh \
    | samtools sort \
    -@ 3 -m 4G \
    -o ${basename}_sorted.bam
done
```
* the `-t` flag specified the number of threads for `bwa` to use.
* the `-bSh` flag in `samtools` converts large SAM files into smaller, binary BAM files with headers.
* the `-@` flag designates threads for the job in `samtools`.
* the `-m` flag designates memory for the job in `samtools`.

#### 7. Run the script, which will produce sorted BAM files, using `bash` with the following command:
```
bash bwa.sh
```

#### 8. To assess number of mapped and supplemental reads, and create a script with the following for loop to create read-mapping stats files with `samtools`. Use `bc`'s calculator tool to divide by 4 to correct the number of mapped reads and print them to the terminal using `echo`.
```
nano samtools_flagstat.sh
```
```
spack load samtools@1.9
spack load bc%gcc@8.4.1

for file in *_sorted.bam
do
        basename=$(echo $file | sed 's/-trimmed_sorted.bam//')
        samtools flagstat $basename-trimmed_sorted.bam > $basename-trimmed_sorted.stats
	
	echo $basename
        echo $(cat $basename-trimmed.fastq | wc -l)/4 | bc

done
```

#### 9. Add read groups to all BAM files for processing in `gatk` using Picard Tools and `samtools`. First, load `java` (for Picard Tools) and `samtools`. 
```
spack load openjdk@11.0.8_10%gcc@8.4.1
spack load samtools@1.9
```

#### 10. Now, add read groups to each sample and index them using Picard Tools by creating a `picardtools.sh` script and entering the following for loop inside. Note: the Read Group Platform Unit `RGPU` argument does not require meaningful input, so we are using our sample name as a placeholder. 
```
nano picardtools.sh
```
```
for f in *_sorted.bam
do
        BASE=$( basename $f | sed 's/_sorted.bam*//g' )
        echo "BASE $BASE"
        
	java -jar /pickett_shared/software/picard-2.27.4/picard.jar \
		AddOrReplaceReadGroups \
		I=${BASE}_sorted.bam \
		O=${BASE}_sorted.RG.bam \
		RGSM=$BASE \
		RGLB=$BASE \
		RGPL=illumina \
		RGPU=$BASE
	samtools index ${BASE}_sorted.RG.bam
done
```  

#### 11. Exit the `nano` text file and run the script using `bash`.
```
bash picardtools.sh
```

#### 12. Double check that BAM files with read groups ( `.RG.bam` files ) actually had read groups added by checking the size of both `.bam` and their corresponding `.RG.bam` files. Add the flag `-lh` to view files in a list with human-readable sizes.
```
ls -lh *bam
```


## 4. GATK v4.1.8.1 : Variant Calling

#### 1. Return to your personal directory (`/pickett_shared/teaching/EPP622_Fall2022/analysis_test2/zsmith10`), make a new directory for your `gatk` analyses, and change into it.
```
cd ../
mkdir 4_gatk
cd 4_gatk
```
#### 2. Next, symbolically link the _Solenopsis invicta_ reference genome, BAM files with read groups (`.RG.bam` files), and indexed bam files with read groups (`.RG.bam.bai` files) to the `4_gatk` directory.
```
ln -s /pickett_shared/teaching/EPP622_Fall2022/raw_data/solenopsis_invicta/genome/UNIL_Sinv_3.0.fasta .
ln -s ../3_bwa/*RG.bam* .
```
#### 3. Create a reference genome sequence dictionary (a `.dict` file) using `gatk`. Note: `gatk` is natively installed on the server and is not loaded using `spack`.
```
/pickett_shared/software/gatk-4.2.6.1/gatk CreateSequenceDictionary -R UNIL_Sinv_3.0.fasta
```
#### 4. Index the reference genome `.dict` file using `samtools`, which creates an indexed `.fasta` file with the `.fasta.fai` file type.
```
samtools faidx UNIL_Sinv_3.0.fasta
```

#### 5. Now, write a script in `nano` to call SNPs and indels using the `gatk HaplotypeCaller` to compare variants by creating a `gatk_haplotypecaller.sh` script and entering the following for loop. 
Note: Files will be output in VCF and GVCF format. Standard VCF files only report detected variant calls, while GVCF files will allow us to recall SNPs/indels by combining across samples as they record all loci regardless of detected variants.
```
nano gatk_haplotypecaller.sh
```
```
for f in *_sorted.RG.bam
do
        BASE=$( basename $f | sed 's/-trimmed_sorted.RG.bam*//g' )
        echo "BASE $BASE"

        /pickett_shared/software/gatk-4.2.6.1/gatk HaplotypeCaller \
        -R UNIL_Sinv_3.0.fasta \
        -I ${BASE}-trimmed_sorted.RG.bam \
        -O ${BASE}.vcf

        /pickett_shared/software/gatk-4.2.6.1/gatk HaplotypeCaller \
        -R UNIL_Sinv_3.0.fasta \
        -I $f \
        -O ${BASE}.g.vcf \
        -ERC GVCF \
        -bamout ${BASE}_sorted.RG.realigned.bam
done
```

#### 6. Exit the `nano` text file and run the script using `bash`.
```
bash gatk_haplotypecaller.sh
```

#### 7. Use `bcftools`'s stats tool to generate stats files for each sample using a for loop. 
Note: the loop below creates stats files for both GVCF and VCF files. I have added an extra command to automatically delete GVCF stats files in the script because we are only interested in VCF stats files here. 
```
nano bcftools_stats.sh
```
```
for f in *.vcf
do
        BASE=$( basename $f | sed 's/.vcf//g' )
        echo "BASE $BASE"

        bcftools stats $BASE.vcf > $BASE.vcf.stats.txt
done

rm *g.vcf.stats.txt
```

#### 8. Use `grep` to retrieve SNP counts from the `.stats` files.
```
grep 'number of SNPs:' SRR*vcf.stats.txt
```
SNPs Output:
```
SRR6922141.vcf.stats.txt:SN     0       number of SNPs: 27332
SRR6922185.vcf.stats.txt:SN     0       number of SNPs: 19653
SRR6922187.vcf.stats.txt:SN     0       number of SNPs: 25630
SRR6922236.vcf.stats.txt:SN     0       number of SNPs: 18112
```

#### 9. Use grep to retrieve indel counts from the `.stats` files.
```
grep 'number of indels:' SRR*vcf.stats.txt
```
Indels Output:
```
SRR6922141.vcf.stats.txt:SN     0       number of indels:       3838
SRR6922185.vcf.stats.txt:SN     0       number of indels:       3159
SRR6922187.vcf.stats.txt:SN     0       number of indels:       3466
SRR6922236.vcf.stats.txt:SN     0       number of indels:       2955
```

#### 10. Copy the reference genome, reference genome index, all `RG.bam` and `RG.bam.bai` files, and all VCF files to your computer using your local terminal.
```
cd desktop
mkdir test2_4_gatk
cd test2_4_gatk
scp 'zsmith10@sphinx.ag.utk.edu:/pickett_shared/teaching/EPP622_Fall2022/analysis_test2/zsmith10/4_gatk/SRR*' .
scp 'zsmith10@sphinx.ag.utk.edu:/pickett_shared/teaching/EPP622_Fall2022/analysis_test2/zsmith10/4_gatk/UNIL*' .
```

#### 11. View these files on IGV (igv.org) web app. IGV allows you to visualize whether SNPs in the VCF files are supported, as well as visualize multiple read alignments. The steps for importing files into IGV are as follows.
1. Import the `.fasta` and `.fai` files for the reference genome under the 'Genome' tab at the same time.

2. Import the `.bam` and `.bai` files for the sample under the 'Track' tab at the same time.

3. Enter the a chromosome and SNP basepair location in the search bar in the following format chromosome:SNP location (example used below: NC_052664.1:5759024), then compare visualized SNPs and indel alignments to your VCF file to see whether SNPs are well-supported based on coverage, genotype likelihoods, etc. **The chromosome identifier is found in the first column, and the basepair location of the SNP is in the second column.** 

4. To refer back to a specific SNP in a VCF file, you can use `grep` to search the basepair at which a SNP occurs, which will yield the entire line of the VCF file containing the SNP.
```
grep '5759024' SRR6922141.vcf
```
SNP information from `grep`.
```
NC_052664.1     5759024 .       T       A       210.96  .       AC=2;AF=1.00;AN=2;DP=17;ExcessHet=0.0000;FS=0.000;MLEAC=2;MLEAF=1.00;MQ=60.00;QD=30.24;SOR=3.611 GT:AD:DP:GQ:PL  1/1:0,5:5:15:225,15,0
```


## 5. GATK v4.1.8.1 : Combining GVCFs and calling SNPs across sample groups

#### 1. Return to your personal directory (`/pickett_shared/teaching/EPP622_Fall2022/analysis_test2/zsmith10`), make a new directory for combined `gatk` analyses, and change into it.
```
cd ../
mkdir 5_gatk_combine
cd 5_gatk_combine
```

#### 2. Symbolically link all reference genome files.
```
ln -s /pickett_shared/teaching/EPP622_Fall2022/raw_data/solenopsis_invicta/genome/UNIL_Sinv_3.0.fasta .
ln -s ../4_gatk/UNIL_Sinv_3.0.fasta.fai .
ln -s ../4_gatk/UNIL_Sinv_3.0.dict .
```

#### 3. Link all VCF and GVCF files from the 4_gatk directory.
```
ln -s /pickett_shared/teaching/EPP622_Fall2022/analysis_test2/zsmith10/4_gatk/*vcf .
```

#### 4. Write a script named `gatk_combine_gvcf_create.text.sh` by opening a new file in `nano` and entering the following for loop to generate a script containing the text input required to combine GVCF files using the `gatk` CombineGVCF tool.

* Define your reference as the _Solenopsis invictus_ reference genome using the `-R` flag in `gatk`'s CombineGVCFs tool. 

* Append each echo command to the new script file ( `gatk_combine_gvcf_run.sh` ) using `>>`. This will save the text output into a new, ready-to-run script to generate a combined GVCF. (Warning: extra spaces and tabs will break the script!)

```
nano gatk_combine_gvcf_create.text.sh
```
```
echo "/pickett_shared/software/gatk-4.2.6.1/gatk CombineGVCFs \\
-R UNIL_Sinv_3.0.fasta \\" >> gatk_combine_gvcf_run.sh

for f in *g.vcf
do
        echo "-variant $f \\" >> gatk_combine_gvcf_run.sh
done

echo "-O solenopsis_combined.g.vcf.gz" >> gatk_combine_gvcf_run.sh

```

#### 5. Now that you have created your `gatk_combined_gvcf_create.txt.sh` script, run it using `bash` to automatically create a script with your GVCF input text files and the `gatk` CombineGVCFs tool commands.
```
bash gatk_combine_gvcf_create.text.sh
```

#### 6. Now that your `gatk_combine_gvcf_run.sh` script has been generated. Use `nano` to ensure the new script reads as intended, and run it using `bash` to generate a combined GVCF file using the `gatk` CombineGVCFs tool.
```
bash gatk_combine_gvcf_run.sh
```
*Copy of `gatk_combined_gvcf_create.txt.sh` script output text contained in the secondary `gatk_combine_gvcf_run.sh` script.
```
/pickett_shared/software/gatk-4.2.6.1/gatk CombineGVCFs \
-R UNIL_Sinv_3.0.fasta \
-variant SRR6922141.g.vcf \
-variant SRR6922185.g.vcf \
-variant SRR6922187.g.vcf \
-variant SRR6922236.g.vcf \
-O solenopsis_combined.g.vcf.gz
```

#### 7. Now call variants again using the GenotypeGVCFs tool in `gatk` to generate a combined VCF file.
```
/pickett_shared/software/gatk-4.2.6.1/gatk --java-options "-Xmx10g" GenotypeGVCFs \
   -R UNIL_Sinv_3.0.fasta  \
   -V solenopsis_combined.g.vcf.gz \
   -O solenopsis_combined.vcf.gz
```

#### 8. Check the number of SNPs using `bcftools` to create a `.stats.txt` file. Make sure to load `bcftools` in `spack`.
```
spack load bcftools
bcftools stats solenopsis_combined.vcf.gz > solenopsis_combined.vcf.stats.txt
```
* Variant information in the file output appears so:
```
SN      0       number of samples:      4
SN      0       number of records:      59869
SN      0       number of no-ALTs:      0
SN      0       number of SNPs: 52557
SN      0       number of MNPs: 0
SN      0       number of indels:       7442
SN      0       number of others:       0
SN      0       number of multiallelic sites:   1235
SN      0       number of multiallelic SNP sites:       137
```

#### 9. Before filtering, unzip the `solenopsis_combined.vcf.gz` file in order to view files and ensure filters are working properly along the way.
```
gunzip solenopsis_combined.vcf.gz
```

#### 10. Filter for sequence depth and quality using manual parameters in the `gatk` VariantFiltration tool.
```
/pickett_shared/software/gatk-4.2.6.1/gatk VariantFiltration \
        -R UNIL_Sinv_3.0.fasta  \
        -V solenopsis_combined.vcf \
        -O solenopsis_combined.Basicfilters.vcf \
        -filter-name "basic_filter" -filter "QUAL > 20.0 && DP > 5"
```

#### 11. Check how many SNPs there are in the `Basicfilters` file using `bcftools` to create a `.stats.txt` file. Load `bcftools` using `spack`, if necessary.
```
spack load bcftools
bcftools stats solenopsis_combined.Basicfilters.vcf > solenopsis_combined.Basicfilters.vcf.stats.txt
```

#### 12. Now, filter using the 'gatk' recommended filtering parameters to compare filtering. `gatk` filters help with strand bias, filtering for quality based upon depth, etc.
Note: There is no need to check total SNP counts using `bcftools` because no information is actually removed by filtering, only flagged differently. Thus, output parameters, such as SNP counts, will be identical.

```
/pickett_shared/software/gatk-4.2.6.1/gatk VariantFiltration \
        -R UNIL_Sinv_3.0.fasta  \
        -V solenopsis_combined.vcf \
        -O solenopsis_combined.GATKfilters.vcf \
        -filter-name "QD_filter" -filter "QD < 2.0" \
        -filter-name "FS_filter" -filter "FS > 60.0" \
        -filter-name "MQ_filter" -filter "MQ < 40.0" \
        -filter-name "SOR_filter" -filter "SOR > 4.0" \
        -filter-name "MQRankSum" -filter "MQRankSum < -12.5" \
        -filter-name "ReadPosRankSum" -filter "ReadPosRankSum < -8.0" 
```
#### 13. Gzip the following GVCF files to reduce their storage size:
* solenopsis_combined.vcf 

* solenopsis_combined.Basicfilters.vcf 

* solenopsis_combined.GATKfilters.vcf 
```
gzip solenopsis_combined.vcf
gzip solenopsis_combined.Basicfilters.vcf
gzip solenopsis_combined.GATKfilters.vcf
```

#### 14. Compare filtered and unfiltered files using `bcftools`.
```
bcftools stats -f "PASS,." solenopsis_combined.vcf.gz >solenopsis_combined.vcf.stats.txt
bcftools stats -f "PASS,." solenopsis_combined.Basicfilters.vcf.gz >solenopsis_combined.Basicfilters.vcf.stats.txt
bcftools stats -f "PASS,." solenopsis_combined.GATKfilters.vcf.gz >solenopsis_combined.GATKfilters.vcf.stats.txt
```

#### 15. Search for the number of SNPs in each `.stats.txt` file using `grep`.
```
grep 'number of SNPs:' *stats.txt
```
SNP Output:
```
solenopsis_combined.Basicfilters.vcf.stats.txt:SN       0       number of SNPs: 3194
solenopsis_combined.GATKfilters.vcf.stats.txt:SN        0       number of SNPs: 36851
solenopsis_combined.vcf.stats.txt:SN                    0       number of SNPs: 52557
```

#### 16. Search for the number of indels in each `.stats.txt` file using `grep`.
```
grep 'number of indels:' *stats.txt
```
Indel Output:
```
solenopsis_combined.Basicfilters.vcf.stats.txt:SN       0       number of indels:       333
solenopsis_combined.GATKfilters.vcf.stats.txt:SN        0       number of indels:       5130
solenopsis_combined.vcf.stats.txt:SN                    0       number of indels:       7442
```


***

# EPP622_Test3

***

## Preliminary Step
### 1. Install `Miniconda3` to your home directory (if necessary). 
```
wget https://repo.anaconda.com/miniconda/Miniconda3-py39_4.12.0-Linux-x86_64.sh
```
### 2. Run the following bash script to activate `Conda`, then relog to finish installation.
```
bash Miniconda3-latest-Linux-x86_64.sh
```
### 3. Add the following channels to `Conda` to install dependencies for `Bioconda`. 
```
conda config --add channels defaults
conda config --add channels bioconda
conda config --add channels conda-forge
```
### 4. Create a personal directory in `/pickett_shared/teaching/EPP622_Fall2022/analysis_test3/` and change into it.
```
cd /pickett_shared/teaching/EPP622_Fall2022/analysis_test3/
mkdir zsmith10
cd zsmith10
```

## LongQC v1.2.0c: 
### 1. Make a directory to house `longqc` files and change into it.
```
mkdir 1_longqc
cd 1_longqc
```
### 2. Download and install copy of `LongQC` and `minimap2` to your `1_longqc` directory with the following commands. The local program in `Sphinx` lacks the modified version of `minimap2` named `minimap2-coverage`, which is required to run `LongQC`. Installing a copy of the program will fix pathing issues when calling the `LongQC` program.
```
git clone https://github.com/yfukasawa/LongQC.git
cd LongQC/minimap2-coverage && make
``` 
### 3. Set up a conda environment using a `.yml` file and enter the following information. A conda environment will allow you to run programs in an isolated environments without worrying about conflicting interactions with other programs or dependencies.
```
nano longqc_env.yml
```
```
name: longqc_env

channels:
- bioconda

dependencies:
- numpy=1.21
- scipy=1.7
- matplotlib=3.5
- scikit-learn=1.0
- pandas=1.3
- jinja2=3.0
- h5py=3.6
- pysam=0.15
- edlib=1.2
- python-edlib=1.3
```
### 4. Create the conda environment and activate it using the following commands.
```
conda env create -f longqc_env.yml
conda activate longqc_env
```
### 5. To ensure that the environment is properly installed, you can call on the help menu. If it appears, your environment should be running correctly.
```
python /sphinx_local/software/LongQC/longQC.py --help
```
### 6. Symbolically link `.fastq` files from your raw data directory to your current directory (`1_longqc`). In this case, we are only looking at chromosome 4 from _Microcitrus australasica_.
```
ln -s /pickett_shared/teaching/EPP622_Fall2022/raw_data/citrus_test2/microcitrus_australasica_nanopore.4.fastq .
```
### 7. Create a script to run your `.fastq` files through `longqc` by creating a script file in `nano` and entering the following for loop. 
```
nano longqc_fastq_run.sh
```
```
python /pickett_shared/teaching/EPP622_Fall2022/analysis_test3/zsmith10/1_longqc/LongQC/longQC.py sampleqc \
    -x ont-ligation \
    -p 10 \
    -d \
    -o microcitrus_australasica_nanopore.4_longqc_output \
    microcitrus_australasica_nanopore.4.fastq
```
#### Arguments
* `-x` selects the mode to run longqc in (select your specific data type. In this case, we have nanopore data). Another user on the `LongQC` github suggest `-x ont-ligation` as the flag for PrometheION data.
* `-p` selects the number of threads/cores to use.
* `-d` makes longqc run in parallel, splitting its work between cores.
* `-o` names the output folder by removing _nanopore_ and appending _output to the end of the filename.
### 7. Run your `longqc_fastq_run.sh` script using bash.
```
bash longqc_fastq_run.sh
```
### 8. Deactivate your `longqc_env` conda environment.
```
conda deactivate
```

### 9a. Check the number of input reads and basic quality statistics by viewing the `.json` file in the `microcitrus_australasica_nanopore.4_longqc_output` file. In this case, we have 253650 reads.
```
less microcitrus_australasica_nanopore.4_longqc_output/QC_vals_longQC_sampleqc.json
```
* Number of input reads: `"Num_of_reads": 253650`
### 9b. Alternatively, you check the `.fastq` summary information and figures by secure copying the `.html` output files to a designated folder and opening them in a web browser using a local terminal. Below, I have copied my files to a desktop directory created to house output files from this test.
```
cd desktop
mkdir test3
cd test3
scp `zsmith10@sphinx.ag.utk.edu://pickett_shared/teaching/EPP622_Fall2022/analysis_test3/zsmith10/1_longqc/*html` .
open web_summary.html
```

## Flye v2.9.1: Assembler Test #1
Flye Github: https://github.com/fenderglass/Flye

### 1. Create a new directory in `/pickett_shared/teaching/EPP622_Fall2022/analysis_test3/zsmith10` and change into it.
```
mkdir 2_flye
cd 2_flye
```
### 2. Install `Flye` using `conda` by cloning `Flye` into your system. This will create a `Flye` directory to house the program. Note: this is a new directory, nested within the `2_flye` directory.
```
git clone https://github.com/fenderglass/Flye
cd Flye
python setup.py install
```
### 3. Run a test while within the `Flye` directory to ensure that installation was successful.
```
python flye/tests/test_toy.py
```
### 4. Return to the `2_flye` directory, then symbolically link the `microcitrus_australasica_nanopore.4.fastq` file.
```
cd ../
ln -s /pickett_shared/teaching/EPP622_Fall2022/raw_data/citrus_test2/microcitrus_australasica_nanopore.4.fastq
```
### 5. Create a script to run `Flye` on your `.fastq` file using `nano` and entering the following command.
```
nano flye.sh
```
```
flye --nano-raw microcitrus_australasica_nanopore.4.fastq \
        --out-dir microcitrus_australasica_flye_outputs \
        --scaffold \
        --threads 20
```
Arguments:
* `--nano-raw` defines the read type.
* `--out-dir` defines the output directory
* `--scaffold` enables scaffolding.
* `-t 20` sets the number of threads to 20.
### 6. Use `screen` to create a detached terminal named flye_microcitrus.
```
screen -S flye_microcitrus
```
### 7. Run the `flye.sh` bash script in this screen session, then detach using CTRL + a + d.
```
bash flye.sh
```
* Note: you can reattach (reconnect to) your detached screens at any time using the `screen -r <session_name>` or `screen -x <session_ID>` command.

### 8. After finishing, the assembly stats will print to the terminal. In this case, the program noted the following statistics. Note: the scaffold and N50 statistics directly from `Flye` differ from those calculated with `BBmap`, so do not rely on these values.
```
Total length:   36738234
Fragments:      747
Fragments N50:  195657
Largest frg:    1639922
Scaffolds:      3
Mean coverage:  30

```


## Smartdenovo (no version available): Assembly Test #2
Smartdenovo Github: https://github.com/ruanjue/smartdenovo

### 1. Create a new directory in `/pickett_shared/teaching/EPP622_Fall2022/analysis_test3/zsmith10` and change into it.
```
mkdir 3_smartdenovo
cd 3_smartdenovo
```

### 2. We can call on `Smartdenovo` directly because it is already installed on the server. To call up syntax for the program, use the following command.
```
/pickett_shared/software/smartdenovo/smartdenovo.pl --help
```

### 3. Create a .mak file using `Smartdenovo` to create a file with desired assembly parameters.
```
/pickett_shared/software/smartdenovo/smartdenovo.pl -t 15 -c 1 -p m_australasica /pickett_shared/teaching/EPP622_Fall2022/raw_data/citrus_test2/microcitrus_australasica_nanopore.4.fastq > m_australasica.mak
```
* `-t` defines the number of threads.
* `-c` defines the number of consensuses to generate. 
* `-p` defines the file prefix.

### 4. Then use the `make -f` function to run your assembly.
```
make -f m_australasica.mak
```
*Note: these commands engage the following script with program defaults. Do not run this script.
```
/pickett_shared/software/smartdenovo/wtpre -J 5000 /pickett_shared/teaching/EPP622_Fall2022/raw_data/citrus_test2/microcitrus_australasica_nanopore.4.fastq | gzip -c -1 > m_australasica.fa.gz
/pickett_shared/software/smartdenovo/wtzmo -t 15 -i m_australasica.fa.gz -fo m_australasica.dmo.ovl -k 16 -z 10 -Z 16 -U -1 -m 0.1 -A 1000
```
### 5. Your results will print to a `.dmo.cns` file, in this case, `m_australasica.dmo.cns`, which acts similarly to a `.fasta`.

## BUSCO v5.3.2: Benchmarking Universal Single-Copy Orthologs

### 1. Create a new directory in /pickett_shared/teaching/EPP622_Fall2022/analysis_test3/zsmith10 and change into it.
```
mkdir 4_busco
cd 4_busco
```

### 2. Install `BUSCO` using conda (if applicable).
```
conda create -n busco -c conda-forge -c bioconda busco=5.3.2
```

### 3. Symbolically link and rename each respective assembly from `Flye` and `Smartdenovo` from their assembly directories. We can perform this in one command per file by linking the file and piping the linked file into the `mv` command.
* Reminder: the `Smartdenovo` assembly is output in `.cns` format. You can change this filetype to a `.fasta` when renaming the file.
```
ln -s /pickett_shared/teaching/EPP622_Fall2022/analysis_test3/zsmith10/2_flye/microcitrus_australasica_flye_outputs/assembly.fasta . | mv assembly.fasta m_australasica_flye_assembly.fasta
ln -s /pickett_shared/teaching/EPP622_Fall2022/analysis_test3/zsmith10/3_smartdenovo/m_australasica.dmo.cns . | mv m_australasica.dmo.cns m_australasica_smartdenovo_assembly.fasta
```
### 4. Create a `screen` for the `Flye` assembly and begin running `BUSCO`.
```
screen -S busco_flye
conda activate busco
busco -i m_australasica_flye_assembly.fasta -m genome -l embryophyta -c 12 --out microcitrus_australasica.4_flye.BUSCO
```
* `-i` defines the input file.
* `-m` defines the mode, in this case, genome.
* `-l` defines the lineage of the organism.
* `-c` defines the number of cores.
* `--out` defines the output file name.

** Detach this screen using CTRL + a + d.

### 5. Create a second `screen` for the `Smartdenovo` assembly begin running `BUSCO`. After running these commands, deactivate `BUSCO`.
```
screen -S busco_smartdenovo
busco -i m_australasica_smartdenovo_assembly.fasta -m genome -l embryophyta -c 12 --out microcitrus_australasica.4_smartdenovo.BUSCO
conda deactivate
```
** Detach this screen using CTRL + a + d.

### 6. After running `BUSCO` on each `.fasta`, change into each of the created `.BUSCO` directories and view the associated `short_summary...` text files that house the `BUSCO` stat outputs.
### 6a. For `Flye`:
```
cd microcitrus_australasica.4_flye.BUSCO
less short_summary.specific.embryophyta_odb10.microcitrus_australasica.4_flye.BUSCO.txt
```
### Output
```
***** Results: *****

        C:10.0%[S:9.3%,D:0.7%],F:1.4%,M:88.6%,n:1614
        161     Complete BUSCOs (C)
        150     Complete and single-copy BUSCOs (S)
        11      Complete and duplicated BUSCOs (D)
        22      Fragmented BUSCOs (F)
        1431    Missing BUSCOs (M)
        1614    Total BUSCO groups searched
```
### 6b. For `Smartdenovo`:
```
cd ../
cd microcitrus_australasica.4_smartdenovo.BUSCO
less short_summary.specific.embryophyta_odb10.microcitrus_australasica.4_smartdenovo.BUSCO.txt
```
### Output
```
***** Results: *****

        C:9.5%[S:9.3%,D:0.2%],F:1.0%,M:89.5%,n:1614
        154     Complete BUSCOs (C)
        150     Complete and single-copy BUSCOs (S)
        4       Complete and duplicated BUSCOs (D)
        16      Fragmented BUSCOs (F)
        1444    Missing BUSCOs (M)
        1614    Total BUSCO groups searched
```
### *A Comment on BUSCO: For these assemblies, we expect numerous missing BUSCOs because we are only looking at a single chromosome. In a full assembly, we would hope to capture all universal single-copy orthologs.

## BBmap v38.95: Assembly Statistics

### 1. Make a new directory for `BBmap` outputs and change into it.
```
mkdir 5_bbmap
cd 5_bbmap
```

### 2. First, symbolically link both assembly `.fasta` files. We will use the same method to link and rename the files that we used in the `BUSCO` section.
```
ln -s /pickett_shared/teaching/EPP622_Fall2022/analysis_test3/zsmith10/2_flye/microcitrus_australasica_flye_outputs/assembly.fasta . | mv assembly.fasta m_australasica_flye_assembly.fasta
ln -s /pickett_shared/teaching/EPP622_Fall2022/analysis_test3/zsmith10/3_smartdenovo/m_australasica.dmo.cns . | mv m_australasica.dmo.cns m_australasica_smartdenovo_assembly.fasta
```

### 3. Before running `BBmap`, we have to activate `java` using `spack`.
```
spack load /wgx2dcw
```

### 4. Use `BBmap` to view contig and scaffold statistics about each assembly. `BBmap` is already installed on the server, so we can call it directly. Note the `>` symbol to output statistics into a text file. First, we will create the `.stats.txt` file for our `Flye` assembly.
```
/sphinx_local/software/bbmap/stats.sh -Xmx20g \
in=m_australasica_flye_assembly.fasta \
> m_australasica_flye_assembly.fasta_bbmap.stats.txt
```

### 5. Repeat this process for the `Smartdenovo` assembly.
```
/sphinx_local/software/bbmap/stats.sh -Xmx20g \
in=m_australasica_smartdenovo_assembly.fasta \
> m_australasica_smartdenovo_assembly.fasta_bbmap.stats.txt
```

### 6. To view contig and scaffold statistics for both files, we can `grep` for "contig" and "scaffold", respectively, to pull out statistics for contigs and scaffolds individually.
```
grep 'contig' *.txt
grep 'scaffold' *.txt
```

### Contig outputs:
```
m_australasica_flye_assembly.fasta_bbmap.stats.txt:Main genome contig total:            750
m_australasica_flye_assembly.fasta_bbmap.stats.txt:Main genome contig sequence total:   36.738 MB       0.001% gap
m_australasica_flye_assembly.fasta_bbmap.stats.txt:Main genome contig N/L50:            45/185.774 KB
m_australasica_flye_assembly.fasta_bbmap.stats.txt:Main genome contig N/L90:            291/19.609 KB
m_australasica_flye_assembly.fasta_bbmap.stats.txt:Max contig length:                   1.64 MB
m_australasica_smartdenovo_assembly.fasta_bbmap.stats.txt:Main genome contig total:             149
m_australasica_smartdenovo_assembly.fasta_bbmap.stats.txt:Main genome contig sequence total:    27.007 MB       0.000% gap
m_australasica_smartdenovo_assembly.fasta_bbmap.stats.txt:Main genome contig N/L50:             10/461.296 KB
m_australasica_smartdenovo_assembly.fasta_bbmap.stats.txt:Main genome contig N/L90:             78/59.325 KB
m_australasica_smartdenovo_assembly.fasta_bbmap.stats.txt:Max contig length:                    2.459 MB

```
### Scaffold outputs:
```
m_australasica_flye_assembly.fasta_bbmap.stats.txt:Main genome scaffold total:          747
m_australasica_flye_assembly.fasta_bbmap.stats.txt:Main genome scaffold sequence total: 36.738 MB
m_australasica_flye_assembly.fasta_bbmap.stats.txt:Main genome scaffold N/L50:          42/195.657 KB
m_australasica_flye_assembly.fasta_bbmap.stats.txt:Main genome scaffold N/L90:          288/19.609 KB
m_australasica_flye_assembly.fasta_bbmap.stats.txt:Max scaffold length:                 1.64 MB
m_australasica_flye_assembly.fasta_bbmap.stats.txt:Number of scaffolds > 50 KB:         145
m_australasica_flye_assembly.fasta_bbmap.stats.txt:% main genome in scaffolds > 50 KB:  78.09%
m_australasica_smartdenovo_assembly.fasta_bbmap.stats.txt:Main genome scaffold total:           149
m_australasica_smartdenovo_assembly.fasta_bbmap.stats.txt:Main genome scaffold sequence total:  27.007 MB
m_australasica_smartdenovo_assembly.fasta_bbmap.stats.txt:Main genome scaffold N/L50:           10/461.296 KB
m_australasica_smartdenovo_assembly.fasta_bbmap.stats.txt:Main genome scaffold N/L90:           78/59.325 KB
m_australasica_smartdenovo_assembly.fasta_bbmap.stats.txt:Max scaffold length:                  2.459 MB
m_australasica_smartdenovo_assembly.fasta_bbmap.stats.txt:Number of scaffolds > 50 KB:          96
m_australasica_smartdenovo_assembly.fasta_bbmap.stats.txt:% main genome in scaffolds > 50 KB:   93.62%
```
### 7. Finish by killing any unnecessary `screen` sessions with the following command.
```
screen -X -S [session # you want to kill] kill
```
### Final Thoughts: Neither assembler did a great job of assembling this chromosome. `Flye` produced 750 contigs and 747 scaffolds, while only placing 78.09% of the genome in scaffolds. `Flye` did however place 36.738 MB into main genome scaffolds. On the other hand, `Smartdenovo` placed 93.62% of the main genome in "scaffolds", yet the "scaffold" sequence total was only 27.007 MB. `Smartdenovo` however does not truly scaffold, so these values are actually just contigs. The total number of contigs for `Smartdenovo` was 149.

***

EPP622_Test3_Part2

***

# 6. Minimap 2: Aligning Long Reads to a Reference
#### 1. Make a new directory to house your `minimap2` alignment analyses.
```
mkdir 1_minimap2
cd 1_minimap2
```

#### 2. Symbolically link your reference genome and raw reads to this folder.
```
ln -s /pickett_shared/teaching/EPP622_Fall2022/raw_data/citrus_test2/Maustralasica_genome.4.fasta
ln -s /pickett_shared/teaching/EPP622_Fall2022/raw_data/citrus_test2/microcitrus_australasica_pacbio.4.fastq
ln -s /pickett_shared/teaching/EPP622_Fall2022/raw_data/citrus_test2/microcitrus_australasica_nanopore.4.fastq
```

#### 3. Create a `minimap2` alignment script in `nano` to align each set of reads to the chromosome 4 reference genome subset.
##### Arguments:
* `-ax` the `a` denotes that the input file will be in SAM format, while the `x` denotes the type of sequence data being mapped.
* `--eqx` writes =/X CIGAR operators into the output file.
* `-o` denotes the output file names
* `-t` denotes the number of threads
* line 6 is the reference
* line 7 is the input (raw reads)
* `>& minimap2_output` denotes the output file for logs, metadata, etc.
#### 3a. Nanopore
```
nano nanopore_alignment.sh
```
```
/sphinx_local/software/minimap2-2.24_x64-linux/minimap2 \
        -ax map-ont \
        --eqx \
        -o m_australasica.4_nanopore_alignment.sam \
        -t 12 \
        Maustralasica_genome.4.fasta \
        microcitrus_australasica_nanopore.4.fastq \
        >& minimap2_output
```
#### 3b. PacBio Hifi
```
nano hifi_alignment.sh
```
```
/sphinx_local/software/minimap2-2.24_x64-linux/minimap2 \
        -ax map-hifi \
        --eqx \
        -o m_australasica.4_pacbio_alignment.sam \
        -t 12 \
        Maustralasica_genome.4.fasta \
        microcitrus_australasica_pacbio.4.fastq \
        >& minimap2_output
```
#### 4. Run each script using `bash` in its separate screen.
```
screen -S hifi_alignment
bash hifi_alignment.sh
```
* CTRL + a + d to detach the screen.
```
screen -S nanopore_alignment
bash nanopore_alignment.sh
```
* CTRL + a + d to detach the screen.

#### 5. Load samtools to convert SAM files from minimap2 into BAM files to save space.
```
spack load /r67sol
```

#### 6. Convert SAM files into BAM files to save storage space, then sort and index each BAM file to prepare it for sniffles. We will achieve this by creating a single for loop script in `nano`.
```
nano samtools_sam2bam.sh
```
```
for file in *sam
do
        basename=$(echo $file | sed 's/.sam//')
        samtools view -b -@ 2 $basename.sam > $basename.bam
        samtools sort -@ 2 $basename.bam -o $basename.sorted.bam
        samtools index $basename.sorted.bam

        echo $basename
done
```

#### 7. Run your script with `bash`.
```
bash samtools_sam2bam.sh
```

#### 8. Remove SAM files to save space.
```
rm *sam
```

7. Sniffles: Calling Structural Variants

#### 1. Make a directory to run `sniffles` and change into it.
```
mkdir 2_sniffles
cd 2_sniffles
```

#### 2. Copy all `.bam` and `.bam.bai` files from `1_minimap2` to this directory.
```
cp ../1_minimap2/*.bam .
cp ../1_minimap2/*.bai .
```

#### 5. Create a `sniffles` environment (if needed).
```
conda create -n sniffles
conda activate sniffles
conda install sniffles=2.0
``` 

#### 5. Prepare a script to call structural variants (SVs) on the indexed BAM files using another for loop to run `sniffles`. These will be output into a VCF file. 
```
nano sniffles.sh
```
```
for file in *sorted.bam
do
        basename=$(echo $file | sed 's/.sorted.bam//')
        sniffles --input $basename.sorted.bam --vcf $basename.vcf -t 4
done
```
#### 6. Activate your `sniffles environment.
```
conda activate sniffles
```
#### 7. Run your `sniffles` script in `bash`.
```
bash sniffles.sh
```
#### 8. Deactivate your `sniffles` conda environment.
``` 
conda deactivate
```
#### 9. Create a `tabix` environment (if necessary) to calculate VCF stats and activate it.
```
conda create -n tabix -c bioconda tabix 
conda activate tabix
```
#### 10. Tabix requires `vcf` files to be compressed into `vcf.gz` files. `Tabix` does not play nicely with gzipped files, so `bgzip` them instead.
```
bgzip *.vcf
```
#### 11. Write a quick for loop in a text file (`nano`) to run tabix on your files.
```
nano tabix.sh
```
```
for file in *vcf.gz
do
        tabix $file
done
```
#### 12. Deactivate your `Tabix` conda environment.
```
conda deactivate
```

***

# EPP622_Test4

***

# 1. STAR: Read Mapping
#### 1. Make a directory in the test 4 analysis folder and change into it.
```
cd /lustre/isaac/proj/UTK0208/test4/analysis
mkdir zsmith10
cd zsmith10
````

#### 2. QC has already been completed (because we did it in class), so we will begin with our mapping our reads. Let's start with STAR. Make a new STAR directory, change into it, and copy the FASTQ files from `/lustre/isaac/proj/UTK0208/test4/raw_data`. 
```
mkdir 1_star
cd 1_star
cp /lustre/isaac/proj/UTK0208/test4/raw_data/*fastq .
```

#### 3. Gzip the copied fastq files.
```
gzip *fastq
```

#### 4. Link the indexed peach reference genome from the `/lustre/isaac/proj/UTK0208/rnaseq/raw_data/STAR_idx`. This is optional, but I prefer to have links to all my files within the analysis folder.
```
ln -s /lustre/isaac/proj/UTK0208/rnaseq/raw_data/STAR_gtf_idx
```

#### 5. Write a batch script to map reads and produce gene counting statistics with STAR. 
```
STAR_map.qsh
```
```
#!/bin/bash
#SBATCH -J star-map
#SBATCH --nodes=1
#SBATCH --ntasks=12
#SBATCH -A ISAAC-UTK0208
#SBATCH -p condo-epp622
#SBATCH -q condo
#SBATCH -t 00:60:00
#SBATCH --mem-per-cpu=8G
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=zsmith10@vols.utk.edu

module load star

for f in *fastq.gz
do
    BASE=$( basename $f | sed 's/.fastq.gz//')
    echo "BASE $BASE"

    time \
    STAR \
        --genomeDir /lustre/isaac/proj/UTK0208/test4/analysis/zsmith10/1_star/STAR_gtf_idx \
        --runThreadN 12 \
        --readFilesIn $BASE.fastq.gz \
        --readFilesCommand zcat \
        --outFileNamePrefix $BASE \
        --outSAMtype BAM SortedByCoordinate
        --quantMode GeneCounts
done
```

#### 6. Run the script using `sbatch` to send it to `slurm`.
```
sbatch STAR_run.qsh
```

# Read Analysis
#### 1. Print your STAR statistics of choice to a text file for easier viewing by creating a script to seek out information of interest. Here, we are looking at
* uniquely mapped reads %
* % of reads mapped to multiple loci
* % of reads mapped to too many loci
* % of reads unmapped: too many mismatches
* % of reads unmapped: too short
* % of reads unmapped: other
* % of chimeric reads
```
nano make_STAR_readmapping_outputs.sh
```
```
echo 1. Uniquely mapped reads % | \
cat >> STAR_readmapping_outputs.txt | \
grep 'Uniquely mapped reads %' *.final.out | \
sed 's/Log.final.out//' | \
sed 's/Uniquely mapped reads number//' | \
sed 's/ //g' | \
cat >> STAR_readmapping_outputs.txt

echo  2. % of reads mapped to multiple loci | \
cat >> STAR_readmapping_outputs.txt | \
grep '% of reads mapped to multiple loci' *Log.final.out | \
sed 's/Log.final.out//' | \
sed 's/% of reads mapped to multiple loci//' | \
sed 's/ //g' | \
cat >> STAR_readmapping_outputs.txt

echo 3. % of reads mapped to too many loci | \
cat >> STAR_readmapping_outputs.txt | \
grep '% of reads mapped to too many loci' *Log.final.out | \
sed 's/Log.final.out//' | \
sed 's/% of reads mapped to too many loci//' | \
sed 's/ //g' | \
cat >> STAR_readmapping_outputs.txt

echo 4. % of reads unmapped: too many mismatches | \
cat >> STAR_readmapping_outputs.txt | \
grep '% of reads unmapped: too many mismatches' *Log.final.out | \
sed 's/Log.final.out//' | \
sed 's/% of reads unmapped: too many mismatches//' | \
sed 's/ //g' | \
cat >> STAR_readmapping_outputs.txt

echo 5. % of reads unmapped: too short | \
cat >> STAR_readmapping_outputs.txt | \
grep '% of reads unmapped: too short' *Log.final.out | \
sed 's/Log.final.out//' | \
sed 's/% of reads unmapped: too short//' | \
sed 's/ //g' | \
cat >> STAR_readmapping_outputs.txt

echo 6. % of reads unmapped: other | \
cat >> STAR_readmapping_outputs.txt | \
grep '% of reads unmapped: other' *Log.final.out | \
sed 's/Log.final.out//' | \
sed 's/% of reads unmapped: other//' | \
sed 's/ //g' | \
cat >> STAR_readmapping_outputs.txt

echo 7. % of chimeric reads | \
cat >> STAR_readmapping_outputs.txt | \
grep '% of chimeric reads' *Log.final.out | \
sed 's/Log.final.out//' | \
sed 's/% of chimeric reads//' | \
sed 's/ //g' | \
cat >> STAR_readmapping_outputs.txt
```
```
bash make_STAR_readmapping_outputs.sh
```
* STAR Read Mapping Outputs:
```
1. Uniquely mapped reads %
Badami_LB_400CH_Clone14:Uniquelymappedreads%|   47.16%
Badami_LB_400CH_Clone15:Uniquelymappedreads%|   69.39%
Badami_LB_400CH_Clone16:Uniquelymappedreads%|   71.36%
Badami_LB_800CH_Clone14:Uniquelymappedreads%|   63.94%
Badami_LB_800CH_Clone15:Uniquelymappedreads%|   64.40%
Badami_LB_800CH_Clone16:Uniquelymappedreads%|   71.81%
Bergeron_LB_400CH_Clone10:Uniquelymappedreads%| 55.46%
Bergeron_LB_400CH_Clone8:Uniquelymappedreads%|  65.99%
Bergeron_LB_400CH_Clone9:Uniquelymappedreads%|  62.63%
Bergeron_LB_800CH_Clone10:Uniquelymappedreads%| 41.15%
Bergeron_LB_800CH_Clone8:Uniquelymappedreads%|  72.92%
Bergeron_LB_800CH_Clone9:Uniquelymappedreads%|  71.71%
2. % of reads mapped to multiple loci
Badami_LB_400CH_Clone14:|       14.16%
Badami_LB_400CH_Clone15:|       6.72%
Badami_LB_400CH_Clone16:|       4.94%
Badami_LB_800CH_Clone14:|       10.99%
Badami_LB_800CH_Clone15:|       7.74%
Badami_LB_800CH_Clone16:|       5.26%
Bergeron_LB_400CH_Clone10:|     11.46%
Bergeron_LB_400CH_Clone8:|      5.83%
Bergeron_LB_400CH_Clone9:|      4.74%
Bergeron_LB_800CH_Clone10:|     14.57%
Bergeron_LB_800CH_Clone8:|      5.80%
Bergeron_LB_800CH_Clone9:|      5.29%
3. % of reads mapped to too many loci
Badami_LB_400CH_Clone14:|       21.17%
Badami_LB_400CH_Clone15:|       16.86%
Badami_LB_400CH_Clone16:|       14.46%
Badami_LB_800CH_Clone14:|       15.68%
Badami_LB_800CH_Clone15:|       15.84%
Badami_LB_800CH_Clone16:|       12.72%
Bergeron_LB_400CH_Clone10:|     18.49%
Bergeron_LB_400CH_Clone8:|      16.00%
Bergeron_LB_400CH_Clone9:|      16.49%
Bergeron_LB_800CH_Clone10:|     28.93%
Bergeron_LB_800CH_Clone8:|      9.45%
Bergeron_LB_800CH_Clone9:|      10.50%
4. % of reads unmapped: too many mismatches
Badami_LB_400CH_Clone14:|       0.00%
Badami_LB_400CH_Clone15:|       0.00%
Badami_LB_400CH_Clone16:|       0.00%
Badami_LB_800CH_Clone14:|       0.00%
Badami_LB_800CH_Clone15:|       0.00%
Badami_LB_800CH_Clone16:|       0.00%
Bergeron_LB_400CH_Clone10:|     0.00%
Bergeron_LB_400CH_Clone8:|      0.00%
Bergeron_LB_400CH_Clone9:|      0.00%
Bergeron_LB_800CH_Clone10:|     0.00%
Bergeron_LB_800CH_Clone8:|      0.00%
Bergeron_LB_800CH_Clone9:|      0.00%
5. % of reads unmapped: too short
Badami_LB_400CH_Clone14:|       7.62%
Badami_LB_400CH_Clone15:|       5.54%
Badami_LB_400CH_Clone16:|       6.12%
Badami_LB_800CH_Clone14:|       7.77%
Badami_LB_800CH_Clone15:|       10.98%
Badami_LB_800CH_Clone16:|       7.21%
Bergeron_LB_400CH_Clone10:|     12.78%
Bergeron_LB_400CH_Clone8:|      9.83%
Bergeron_LB_400CH_Clone9:|      12.06%
Bergeron_LB_800CH_Clone10:|     9.53%
Bergeron_LB_800CH_Clone8:|      11.18%
Bergeron_LB_800CH_Clone9:|      8.78%
6. % of reads unmapped: other
Badami_LB_400CH_Clone14:|       9.88%
Badami_LB_400CH_Clone15:|       1.48%
Badami_LB_400CH_Clone16:|       3.13%
Badami_LB_800CH_Clone14:|       1.63%
Badami_LB_800CH_Clone15:|       1.04%
Badami_LB_800CH_Clone16:|       3.01%
Bergeron_LB_400CH_Clone10:|     1.81%
Bergeron_LB_400CH_Clone8:|      2.36%
Bergeron_LB_400CH_Clone9:|      4.08%
Bergeron_LB_800CH_Clone10:|     5.82%
Bergeron_LB_800CH_Clone8:|      0.65%
Bergeron_LB_800CH_Clone9:|      3.72%
7. % of chimeric reads
Badami_LB_400CH_Clone14:|       0.00%
Badami_LB_400CH_Clone15:|       0.00%
Badami_LB_400CH_Clone16:|       0.00%
Badami_LB_800CH_Clone14:|       0.00%
Badami_LB_800CH_Clone15:|       0.00%
Badami_LB_800CH_Clone16:|       0.00%
Bergeron_LB_400CH_Clone10:|     0.00%
Bergeron_LB_400CH_Clone8:|      0.00%
Bergeron_LB_400CH_Clone9:|      0.00%
Bergeron_LB_800CH_Clone10:|     0.00%
Bergeron_LB_800CH_Clone8:|      0.00%
Bergeron_LB_800CH_Clone9:|      0.00%
```
#### 2. Create a script to print stats on genes of interest from the `ReadsPerGene` files to a new file.
```
nano make_STAR_genecounts.sh
```
```
for file in *ReadsPerGene.out.tab
do
BASE=$( echo $file | sed 's/.out.tab//')
echo $BASE >> STAR_genecounts.txt
echo Gene_ID Total_Mapped Strand_1 Strand_2 >> STAR_genecounts.txt

grep 'Prupe.6G364900' $BASE.out.tab | \
cat >> STAR_genecounts.txt

grep 'Prupe.1G531100' $BASE.out.tab | \
cat >> STAR_genecounts.txt

grep 'Prupe.1G531400' $BASE.out.tab | \
cat >> STAR_genecounts.txt

grep 'Prupe.1G549600' $BASE.out.tab | \
cat >> STAR_genecounts.txt
done
```
* STAR Reads per Gene Output
```
Badami_LB_400CH_Clone14ReadsPerGene
Gene_ID Total_Mapped Strand_1 Strand_2
Prupe.6G364900.v2.1     146     0       146
Prupe.1G531100.v2.1     73      3       70
Prupe.1G531400.v2.1     752     63      689
Prupe.1G549600.v2.1     3       1       2
Badami_LB_400CH_Clone15ReadsPerGene
Gene_ID Total_Mapped Strand_1 Strand_2
Prupe.6G364900.v2.1     203     1       202
Prupe.1G531100.v2.1     122     7       115
Prupe.1G531400.v2.1     880     112     768
Prupe.1G549600.v2.1     6       0       6
Badami_LB_400CH_Clone16ReadsPerGene
Gene_ID Total_Mapped Strand_1 Strand_2
Prupe.6G364900.v2.1     207     1       208
Prupe.1G531100.v2.1     114     1       113
Prupe.1G531400.v2.1     670     35      635
Prupe.1G549600.v2.1     0       0       0
Badami_LB_800CH_Clone14ReadsPerGene
Gene_ID Total_Mapped Strand_1 Strand_2
Prupe.6G364900.v2.1     56      0       56
Prupe.1G531100.v2.1     25      0       25
Prupe.1G531400.v2.1     219     1       218
Prupe.1G549600.v2.1     5       0       5
Badami_LB_800CH_Clone15ReadsPerGene
Gene_ID Total_Mapped Strand_1 Strand_2
Prupe.6G364900.v2.1     28      0       28
Prupe.1G531100.v2.1     28      1       27
Prupe.1G531400.v2.1     131     5       126
Prupe.1G549600.v2.1     4       0       4
Badami_LB_800CH_Clone16ReadsPerGene
Gene_ID Total_Mapped Strand_1 Strand_2
Prupe.6G364900.v2.1     71      0       71
Prupe.1G531100.v2.1     35      1       35
Prupe.1G531400.v2.1     188     7       181
Prupe.1G549600.v2.1     16      0       16
Bergeron_LB_400CH_Clone10ReadsPerGene
Gene_ID Total_Mapped Strand_1 Strand_2
Prupe.6G364900.v2.1     115     0       115
Prupe.1G531100.v2.1     42      5       37
Prupe.1G531400.v2.1     333     45      288
Prupe.1G549600.v2.1     7       0       7
Bergeron_LB_400CH_Clone8ReadsPerGene
Gene_ID Total_Mapped Strand_1 Strand_2
Prupe.6G364900.v2.1     196     0       197
Prupe.1G531100.v2.1     62      2       60
Prupe.1G531400.v2.1     421     48      373
Prupe.1G549600.v2.1     5       0       5
Bergeron_LB_400CH_Clone9ReadsPerGene
Gene_ID Total_Mapped Strand_1 Strand_2
Prupe.6G364900.v2.1     161     1       162
Prupe.1G531100.v2.1     45      2       43
Prupe.1G531400.v2.1     344     18      326
Prupe.1G549600.v2.1     4       1       3
Bergeron_LB_800CH_Clone10ReadsPerGene
Gene_ID Total_Mapped Strand_1 Strand_2
Prupe.6G364900.v2.1     3       0       3
Prupe.1G531100.v2.1     2       0       2
Prupe.1G531400.v2.1     34      4       30
Prupe.1G549600.v2.1     0       0       0
Bergeron_LB_800CH_Clone8ReadsPerGene
Gene_ID Total_Mapped Strand_1 Strand_2
Prupe.6G364900.v2.1     33      0       33
Prupe.1G531100.v2.1     17      1       16
Prupe.1G531400.v2.1     115     5       110
Prupe.1G549600.v2.1     23      0       23
Bergeron_LB_800CH_Clone9ReadsPerGene
Gene_ID Total_Mapped Strand_1 Strand_2
Prupe.6G364900.v2.1     87      0       87
Prupe.1G531100.v2.1     15      0       15
Prupe.1G531400.v2.1     120     1       119
Prupe.1G549600.v2.1     47      0       47
```

# 2. Salmon: Read Mapping

#### 1. Make a new directory in your personal analysis directory.
```
cd ../
mkdir 2_salmon
cd 2_salmon
```

#### 2. Copy the zipped fastq files from your 1_star directory and symbolically link the `salmon` genome index.
```
cp ../1_star/*fastq.gz .
ln -s /lustre/isaac/proj/UTK0208/rnaseq/raw_data/salmon_transcripts_index/ .
```
#### 3. Create a script to map and quantify sequence reads using `salmon`. `Salmon` differs from `STAR` in that it maps to transcripts, not to genes. 
```
nano salmon_map.qsh
```
```

#!/bin/bash
#SBATCH -J star-map
#SBATCH --nodes=1
#SBATCH --ntasks=12
#SBATCH -A ISAAC-UTK0208
#SBATCH -p condo-epp622
#SBATCH -q condo
#SBATCH -t 00:60:00
#SBATCH --mem-per-cpu=8G
#SBATCH --mail-type=BEGIN,END,FAIL
#SBATCH --mail-user=zsmith10@vols.utk.edu

module load star

for f in *fastq.gz
do
    BASE=$( basename $f | sed 's/.fastq.gz//')
    echo "BASE $BASE"

    time \
    /lustre/isaac/proj/UTK0208/rnaseq/software/salmon-1.9.0_linux_x86_64/bin/salmon \
        quant \
        -i /lustre/isaac/proj/UTK0208/test4/analysis/zsmith10/2_salmon/salmon_transcripts_index \
        -l IU \
        -r $BASE.fastq.gz \
        --validateMappings \
        -o $BASE.transcript_quant \
        --threads 4
done
```

## Salmon
#### 1. Print your Salmon statistics of choice to a text file for easier viewing. Here, we are looking at:
* Number of mappings discarded because of alignment score (= Mapping_Discards)
* Number of fragments entirely discarded because of alignment score (= Frag_Discards_AlignmentScore)
* Number of fragments discarded because they are best-mapped to decoys (= Frag_Discards_Mapped2Decoys)
* Number of fragments discarded because they have only dovetail (discordant) mappings to valid targets (= Frag_Discards_DiscordantMapping)
* Mapping rate (= Mapping_Rate)
```
nano make_salmon_readmapping_outputs.sh
```
```
echo Sample_ID \
Mapping_Discards \
Frag_Discards_AlignmentScore \
Frag_Discards_Mapped2Decoys \
Frag_Discards_DiscordantMapping \
Mapping_Rate >> salmon_readmapping_outputs.txt

for dir in *.transcript_quant/
do
BASE=$( echo $dir | cut -d . -f1)

echo $BASE | tr '\n' '\t' >> salmon_readmapping_outputs.txt

grep 'Number of mappings discarded because of alignment score' $BASE.transcript_quant/logs/salmon_quant.log | \
cut -d : -f4 | \
cat | tr '\n' '\t' >> salmon_readmapping_outputs.txt

grep 'Number of fragments entirely discarded because of alignment score' $BASE.transcript_quant/logs/salmon_quant.log | \
cut -d : -f4 | \
cat | tr '\n' '\t' >> salmon_readmapping_outputs.txt

grep 'Number of fragments discarded because they are best-mapped to decoys' $BASE.transcript_quant/logs/salmon_quant.log | \
cut -d : -f4 | \
cat | tr '\n' '\t' >> salmon_readmapping_outputs.txt

grep 'Number of fragments discarded because they have only dovetail (discordant) mappings to valid targets' $BASE.transcript_quant/logs/salmon_quant.log | \
cut -d : -f4 | \
cat | tr '\n' '\t' >> salmon_readmapping_outputs.txt

grep 'Mapping rate' $BASE.transcript_quant/logs/salmon_quant.log | \
cut -d = -f2 | \
cat >> salmon_readmapping_outputs.txt
done
```

* Salmon Read Mapping Outputs
```
Sample_ID Mapping_Discards Frag_Discards_AlignmentScore Frag_Discards_Mapped2Decoys Frag_Discards_DiscordantMapping Mapping_Rate
Badami_LB_400CH_Clone14  205,857,087     4,574,890       1,861,825       0       27.8655%
Badami_LB_400CH_Clone15  43,298,735      1,080,852       597,469         0       48.2626%
Badami_LB_400CH_Clone16  30,001,636      777,868         397,852         0       50.5475%
Badami_LB_800CH_Clone14  111,272,146     2,497,059       1,098,713       0       42.9052%
Badami_LB_800CH_Clone15  44,623,923      1,090,677       609,426         0       44.8319%
Badami_LB_800CH_Clone16  34,591,074      864,153         459,936         0       51.0876%
Bergeron_LB_400CH_Clone10        118,152,251     2,655,728       1,193,557       0       35.1606%
Bergeron_LB_400CH_Clone8         27,042,730      729,748         373,094         0       46.0375%
Bergeron_LB_400CH_Clone9         30,312,088      777,403         411,150         0       43.7757%
Bergeron_LB_800CH_Clone10        127,397,710     2,783,569       1,005,090       0       25.3279%
Bergeron_LB_800CH_Clone8         27,625,759      719,575         372,274         0       52.0612%
Bergeron_LB_800CH_Clone9         39,660,692      962,418         523,580         0       50.8857%
```
#### 2. Write a script to print reads mapped to your transcripts of choice into a new text file. While the following files refer to gene counts, we are _actually_ looking at transcripts. We are interested in the following transcripts: 
* Prupe.6G364900.1
* Prupe.1G531100.1
* Prupe.1G531100.2
* Prupe.1G531400.1
* Prupe.1G549600.1
* Prupe.1G549600.2
* Prupe.1G549600.3
```
nano make_genecounts.sh
```
```
for dir in *.transcript_quant/
do
BASE=$( echo $dir | cut -d . -f1)
echo $BASE >> genecounts.txt
sed -n '1p' $BASE.transcript_quant/quant.sf >> genecounts.txt

grep 'Prupe.6G364900.1' $BASE.transcript_quant/quant.sf | \
cat >> genecounts.txt

grep 'Prupe.1G531100.1' $BASE.transcript_quant/quant.sf | \
cat >> genecounts.txt

grep 'Prupe.1G531100.2' $BASE.transcript_quant/quant.sf | \
cat >> genecounts.txt

grep 'Prupe.1G531400.1' $BASE.transcript_quant/quant.sf | \
cat >> genecounts.txt

grep 'Prupe.1G549600.1' $BASE.transcript_quant/quant.sf | \
cat >> genecounts.txt

grep 'Prupe.1G549600.2' $BASE.transcript_quant/quant.sf | \
cat >> genecounts.txt

grep 'Prupe.1G549600.3' $BASE.transcript_quant/quant.sf | \
cat >> genecounts.txt
done
```
* Salmon Gene Outputs
```
Badami_LB_400CH_Clone14
Name    Length  EffectiveLength TPM     NumReads
Prupe.6G364900.1        1205    955.000 17.195512       88.000
Prupe.1G531100.1        1183    933.000 48.047668       240.225
Prupe.1G531100.2        1379    1129.000        0.518850        3.139
Prupe.1G531400.1        714     464.000 84.001815       208.867
Prupe.1G549600.1        1400    1150.000        0.000000        0.000
Prupe.1G549600.2        1184    934.000 0.199797        1.000
Prupe.1G549600.3        1008    758.000 0.000000        0.000
Badami_LB_400CH_Clone15
Name    Length  EffectiveLength TPM     NumReads
Prupe.6G364900.1        1205    955.000 15.652690       132.000
Prupe.1G531100.1        1183    933.000 75.102438       618.753
Prupe.1G531100.2        1379    1129.000        0.427725        4.264
Prupe.1G531400.1        714     464.000 83.289731       341.264
Prupe.1G549600.1        1400    1150.000        0.000000        0.000
Prupe.1G549600.2        1184    934.000 0.727483        6.000
Prupe.1G549600.3        1008    758.000 0.000000        0.000
Badami_LB_400CH_Clone16
Name    Length  EffectiveLength TPM     NumReads
Prupe.6G364900.1        1205    955.000 18.785456       156.000
Prupe.1G531100.1        1183    933.000 71.846222       582.888
Prupe.1G531100.2        1379    1129.000        0.547832        5.378
Prupe.1G531400.1        714     464.000 76.979277       310.593
Prupe.1G549600.1        1400    1150.000        0.000000        0.000
Prupe.1G549600.2        1184    934.000 0.000000        0.000
Prupe.1G549600.3        1008    758.000 0.000000        0.000
Badami_LB_800CH_Clone14
Name    Length  EffectiveLength TPM     NumReads
Prupe.6G364900.1        1205    955.000 4.853145        37.000
Prupe.1G531100.1        1183    933.000 7.810527        58.175
Prupe.1G531100.2        1379    1129.000        0.121322        1.093
Prupe.1G531400.1        714     464.000 22.746501       84.257
Prupe.1G549600.1        1400    1150.000        0.335897        3.084
Prupe.1G549600.2        1184    934.000 0.000000        0.000
Prupe.1G549600.3        1008    758.000 0.316671        1.916
Badami_LB_800CH_Clone15
Name    Length  EffectiveLength TPM     NumReads
Prupe.6G364900.1        1205    955.000 2.362023        20.000
Prupe.1G531100.1        1183    933.000 8.904188        73.658
Prupe.1G531100.2        1379    1129.000        0.210255        2.105
Prupe.1G531400.1        714     464.000 15.038562       61.868
Prupe.1G549600.1        1400    1150.000        0.000000        0.000
Prupe.1G549600.2        1184    934.000 0.000000        0.000
Prupe.1G549600.3        1008    758.000 0.595180        4.000
Badami_LB_800CH_Clone16
Name    Length  EffectiveLength TPM     NumReads
Prupe.6G364900.1        1205    955.000 5.533046        53.000
Prupe.1G531100.1        1183    933.000 7.936287        74.269
Prupe.1G531100.2        1379    1129.000        0.295044        3.341
Prupe.1G531400.1        714     464.000 18.692768       86.996
Prupe.1G549600.1        1400    1150.000        0.166010        1.915
Prupe.1G549600.2        1184    934.000 0.000000        0.000
Prupe.1G549600.3        1008    758.000 1.589548        12.085
Bergeron_LB_400CH_Clone10
Name    Length  EffectiveLength TPM     NumReads
Prupe.6G364900.1        1205    955.000 12.707513       73.000
Prupe.1G531100.1        1183    933.000 32.024847       179.733
Prupe.1G531100.2        1379    1129.000        0.303134        2.059
Prupe.1G531400.1        714     464.000 76.611149       213.830
Prupe.1G549600.1        1400    1150.000        1.156467        8.000
Prupe.1G549600.2        1184    934.000 0.000000        0.000
Prupe.1G549600.3        1008    758.000 0.000000        0.000
Bergeron_LB_400CH_Clone8
Name    Length  EffectiveLength TPM     NumReads
Prupe.6G364900.1        1205    955.000 18.833562       145.000
Prupe.1G531100.1        1183    933.000 42.548789       320.038
Prupe.1G531100.2        1379    1129.000        0.464077        4.224
Prupe.1G531400.1        714     464.000 81.023512       303.083
Prupe.1G549600.1        1400    1150.000        0.647461        6.003
Prupe.1G549600.2        1184    934.000 0.000000        0.000
Prupe.1G549600.3        1008    758.000 0.000000        0.000
Bergeron_LB_400CH_Clone9
Name    Length  EffectiveLength TPM     NumReads
Prupe.6G364900.1        1205    955.000 15.357968       111.000
Prupe.1G531100.1        1183    933.000 47.898029       338.209
Prupe.1G531100.2        1379    1129.000        0.369571        3.158
Prupe.1G531400.1        714     464.000 75.347604       264.590
Prupe.1G549600.1        1400    1150.000        0.000000        0.000
Prupe.1G549600.2        1184    934.000 0.000000        0.000
Prupe.1G549600.3        1008    758.000 0.522957        3.000
Bergeron_LB_800CH_Clone10
Name    Length  EffectiveLength TPM     NumReads
Prupe.6G364900.1        1205    955.000 0.392442        2.000
Prupe.1G531100.1        1183    933.000 3.718397        18.514
Prupe.1G531100.2        1379    1129.000        0.000000        0.000
Prupe.1G531400.1        714     464.000 10.724607       26.555
Prupe.1G549600.1        1400    1150.000        0.488846        3.000
Prupe.1G549600.2        1184    934.000 0.000000        0.000
Prupe.1G549600.3        1008    758.000 0.000000        0.000
Bergeron_LB_800CH_Clone8
Name    Length  EffectiveLength TPM     NumReads
Prupe.6G364900.1        1205    955.000 2.686744        24.000
Prupe.1G531100.1        1183    933.000 3.030448        26.447
Prupe.1G531100.2        1379    1129.000        0.101296        1.070
Prupe.1G531400.1        714     464.000 22.557736       97.903
Prupe.1G549600.1        1400    1150.000        1.192668        12.829
Prupe.1G549600.2        1184    934.000 0.000000        0.000
Prupe.1G549600.3        1008    758.000 0.870951        6.175
Bergeron_LB_800CH_Clone9
Name    Length  EffectiveLength TPM     NumReads
Prupe.6G364900.1        1205    955.000 6.261206        62.000
Prupe.1G531100.1        1183    933.000 2.827932        27.358
Prupe.1G531100.2        1379    1129.000        0.097355        1.140
Prupe.1G531400.1        714     464.000 20.132312       96.859
Prupe.1G549600.1        1400    1150.000        1.275900        15.214
Prupe.1G549600.2        1184    934.000 2.456084        23.786
Prupe.1G549600.3        1008    758.000 0.000000        0.000

```

#### Analyze the pattern of reads mapped by STAR to single genes vs the reads mapped salmon to transcripts. Are more reads overall being mapped by STAR or Salmon? For the two genes with more than one transcript, is there a dominant transcript across samples?

STAR mapped a total of 6213 reads to genes, while salmon mapped a total of 5696.91 reads to transcripts. Prupe.6G364900, Prupe.1G531400, and Prupe.1G549600 were all mapped at a higher frequency in STAR than salmon. However, STAR mapped fewer total average reads for the Prupe.1G531100 gene. In terms of read occurrence, Prupe.1G541100 had a dominant transcript (the 1st isoform of the transcript; Prupe.1G531100.1), which occurs, on average, at 2 orders of magnitude greater quantities than the other isoform. In addition, Prupe.1G531400 had low levels of mapping in both STAR as a single gene and salmon across all 3 transcripts. Thus, it is not apparent whether a transcript is "dominant." However, the mean mapping of the Prupe.1G531400.1 transcript isoform mapped the most frequently at a mean of 4.17 transcripts per sample, while 2nd and 3rd isoform reads mapped at a mean frequency of 2.57 and 2.26 reads per individual, respectively.

***
# Test 4 Final Spreadsheet:
***
#### Read mapping statistics for STAR and salmon can be found either under the respective software wiki page or in the spreadsheet below.
[Test 4 - Zane Smith.xlsx](https://github.com/zanecolesmith/EPP622_Test4/files/10232724/Test.4.-.Zane.Smith.1.xlsx)


