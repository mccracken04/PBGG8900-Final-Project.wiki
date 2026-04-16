# Collaborative Page for PBGG8900 Final Exam on Variant Calling using Sweetgum GBS Data

## Copy data from instructor folder

```
cp /work/pbgg8900/instructor_data/Final_Exam_Data_PBGG8900/*.fq.gz .

#Copied into my FINAL_EXAM directory /scratch/tm31024/FINAL_EXAM
```

## Unzip the files

```
gunzip *.fq.gz

#moved these into a fastq directory within FINAL_EXAM
```

## Execute fastqc on all .fastq files to see where trimming is required

```
vim sweetgumfastqc.sh


#!/bin/bash
#SBATCH --job-name=fastqc
#SBATCH --partition=batch
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=4
#SBATCH --mem=60G
#SBATCH --time=12:00:00
#SBATCH --output=sweetgumfastqc%j.out
#SBATCH --error=weetgumfastqc%j.err
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=tm32104@uga.edu


ml FastQC/0.12.1-Java-11
ml Java/17.0.6
ml SRA-Toolkit/3.2.0-gompi-2024a
interact
fastqc –o sweetgumresults *.fastq
```

**Execute script**

```
sbatch sweetgumfastqc.sh
```

**Moved .html fastqc files into own directory**

```
cp path_to_directory/html_files
```

Checked HTML files; most need to be trimmed

## Cut adapt on all .fastq files, doing 20 bp

.sh file

```
#!/bin/bash
#SBATCH --job-name=fastq_cutadapt
#SBATCH --partition=batch
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=4
#SBATCH --mem=50G
#SBATCH --time=12:00:00
#SBATCH --output=fastq_cutadapt%j.out
#SBATCH --error=fastq_cutadapt%j.err
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=tm32104@uga.edu

for f in *.fastq; do
    sample="${f%.fastq}"
    cutadapt \
        -a AGATCGGAAGAGCACACGTCTGAACTCCAGTCA \
        -q 20,20 \
        -m 20 \
        -o ${sample}_trimmed.fastq \
        $f
done
```

**Conducted fastqc again on trimmed files to make sure they are good for the next step.**

**Will be doing a 30 bp trim.**

## Index Reference Genome

```
#!/bin/bash
#SBATCH --job-name=index
#SBATCH --partition=batch
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=4
#SBATCH --mem=50G
#SBATCH --time=12:00:00
#SBATCH --output=index%j.out
#SBATCH --error=index%j.err
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=tm31024@uga.edu

ml BWA/0.7.18-GCCcore-13.3.0

bwa index Lst.genome.fasta
```
