

##  **Standard Operating Procedure (SOP): For Bioinfomatics tools

### **Purpose**

This SOP describes how to set up a conda environment and perform quality control and trimming of FASTQ sequencing data using **FastQC**, **MultiQC**, and **Trimmomatic**.

**First step**: **1. Install Conda**

If you don’t already have Conda installed, install **Miniconda**:
# Download Miniconda installer (Linux)
wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-x86_64.sh
# Run installer
bash Miniconda3-latest-Linux-x86_64.sh
# Follow the prompts, then activate
source ~/.bashrc

**Check installation**:
conda --version

**Second Step**: **2. Create and Activate a Conda Environment**

Create an environment for your bioinformatics tools:
**for example**
conda create -n mlst_env

**Activate it**:
conda activate mlst_env

**Third step**: **3. Install Required Tools**

Install **FastQC**, **MultiQC**, and **Trimmomatic** from Bioconda:

conda install -c bioconda fastqc multiqc trimmomatic -y

**Verify installation**:

fastqc --version or fastqc -h
multiqc --version or multiqc -h
trimmomatic -version or trimmomatic -h

**4. FastQC for Quality Check**

mkdir -p fastqc_result #this will make a directory called fastqc_result
fastqc fastq_data/*.fastq.gz -o fastqc_result/ #this command will run QC and direct the output to fastqc_result directory


**5. MultiQC**

Run MultiQC to combine all FastQC reports into a single HTML file:

multiqc ./  #This command will run for all the individual QC and aggregate the result into a single HTML QC report


**6. Trimming Low-Quality Reads with Trimmomatic**
for single file paired-end
 trimmomatic PE ../fastq_data/Sample_3cc326fantam_R1.fastq.gz ../fastq_data/Sample_3cc326fantam_R2.fastq.gz Sample_3cc326fantam_R1_paired.fastq.gz Sample_3cc326fantam_R1_unpaired.fastq.gz Sample_3cc326fantam_R2_paired.fastq.gz Sample_3cc326fantam_R2_unpaired.fastq.gz ILLUMINACLIP:TruSeq3-PE.fa:2:30:10:2:True LEADING:5 TRAILING:5 MINLEN:25
**for the multiple files**
I looped through using a bash script

#!/bin/bash

# Create an output directory for trimmed reads
mkdir -p trimmed_result

for R1 in fastq_data/*_R1.fastq.gz #Provinding the relative path
do
    # Matching R2 file
    R2=${R1/_R1/_R2} #Using string substitution without mentioning each R2

    # Extracting the sample names  
    base=$(basename "$R1" _R1.fastq.gz)

    echo "Running Trimmomatic for $base ..."

    # Running Trimmomatic 
    trimmomatic PE -threads 4 \
        "$R1" "$R2" \
        trimmed_result/${base}_R1_paired.fastq.gz trimmed_result/${base}_R1_unpaired.fastq.gz \
        trimmed_result/${base}_R2_paired.fastq.gz trimmed_result/${base}_R2_unpaired.fastq.gz \
        ILLUMINACLIP:TruSeq3-PE.fa:2:30:10 \
        LEADING:3 TRAILING:3 MINLEN:36
done

**Save the script**
CTRL + X and select y

**Make it executable**:
chmod +x trimmed.sh

**Running the script**
./trimmed.sh


**7. Run FastQC and MultiQC Again (Post-Trimming)**
Check the quality of trimmed reads:

mkdir trimmed_fastqc && fastqc *.fastq.gz -o trimmed_fastqc/

multiqc ./ # This will take all the trimmed fastqc and aggregate them


 **Author**

**Ahmad Abdulhadi**
Microbiology Laboratory/AMR Research Unit, Kano Independent Research Centre Trust
ahmad.abdulhadi@kirct.com




Would you like me to make this a ready-to-upload **README.md file** (with Markdown formatting and emojis for GitHub display)?
I can also include a **"Usage Example"** section showing sample output and command workflow.
