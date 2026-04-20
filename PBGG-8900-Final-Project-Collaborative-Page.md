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

## Step 2 and Step 3: Trimming Using `fastp` followed by `fastqc` on `trim_fastqc.sh` `/scratch/sp66927/final_exam_2026`
```
#!/bin/bash
#SBATCH --job-name=Fastp_FastQC
#SBATCH --partition=batch
#SBATCH --mail-type=ALL
#SBATCH --mail-user=sp66927@uga.edu
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=4
#SBATCH --mem=64gb
#SBATCH --time=08:00:00
#SBATCH --output=fastp_fastqc.%j.out
#SBATCH --error=fastp_fastqc.%j.err

# ─────────────────────────────────────────────
# Load required modules
# ─────────────────────────────────────────────
module load fastp/0.23.4-GCC-13.2.0
module load FastQC/0.12.1-Java-11

# ─────────────────────────────────────────────
# Define all paths
# ─────────────────────────────────────────────
INPUTDIR=/scratch/sp66927/final_exam_2026/1_Fasta
TRIMDIR=/scratch/sp66927/final_exam_2026/1_Fastap_Trim_Raw
FASTQCDIR=/scratch/sp66927/final_exam_2026/2_Fastqc_Trim

# ─────────────────────────────────────────────
# Create output directories
# ─────────────────────────────────────────────
mkdir -p ${TRIMDIR}
mkdir -p ${FASTQCDIR}

echo "=========================================="
echo "  Starting fastp trimming + FastQC pipeline"
echo "  Date: $(date)"
echo "  Input dir: ${INPUTDIR}"
echo "  Trim output: ${TRIMDIR}"
echo "  FastQC output: ${FASTQCDIR}"
echo "=========================================="
# ─────────────────────────────────────────────
# LOOP 1: Trim reads with fastp (single-end)
# ─────────────────────────────────────────────
echo ""
echo ">>> STEP 1: Running fastp trimming..."
echo ""

for fastq in ${INPUTDIR}/*.fq.gz; do
    sample=$(basename "$fastq" .fq.gz)

    echo "  Trimming: $sample"

    fastp \
        -i "$fastq" \
        -o ${TRIMDIR}/${sample}_trimmed.fq.gz \
        -j ${TRIMDIR}/${sample}_fastp.json \
        -h ${TRIMDIR}/${sample}_fastp.html \
        --adapter_sequence AGATCGGAAGAGCACACGTCTGAACTCCAGTCA \
        --trim_front1 5 \
        --low_complexity_filter \
        --qualified_quality_phred 20 \
        --length_required 30 \
        --thread 4

    echo "  Done trimming: $sample"
    echo ""
done

echo "=========================================="
echo "  All fastp trimming complete!"
echo "  Date: $(date)"
echo "=========================================="

# ─────────────────────────────────────────────
# LOOP 2: Run FastQC on trimmed reads
# ─────────────────────────────────────────────
echo ""
echo ">>> STEP 2: Running FastQC on trimmed reads..."
echo ""

for trimmed in ${TRIMDIR}/*_trimmed.fq.gz; do
    sample=$(basename "$trimmed" _trimmed.fq.gz)

    echo "  Running FastQC: $sample"

    fastqc \
        "$trimmed" \
        --outdir ${FASTQCDIR} \
        --threads 4

    echo "  Done FastQC: $sample"
    echo ""
done

echo "=========================================="
echo "  All FastQC complete!"
echo "  Date: $(date)"
echo "  Pipeline finished successfully!"
echo "=========================================="


```
### I ran the code above to trim, and the trimmed data looks good. I can share them on OneDrive. I also tried using `cutadapt` with a value of 30, but I could not find any changes.

## I have kept the trimmed `fastq` files in the following folder
```
/scratch/sp66927/final_exam_2026/1_Fastap_Trim_Raw/FASTQ_TRIM
```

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
## Step 6: Read alignment / mapping

```
#!/bin/bash
#SBATCH --job-name=bwa_single
#SBATCH --partition=batch
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=8
#SBATCH --mem=32gb
#SBATCH --time=24:00:00
#SBATCH --output=bwa_single.%j.out
#SBATCH --error=bwa_single.%j.err
#SBATCH --mail-type=ALL
#SBATCH --mail-user=sp66927@uga.edu

# Load modules
ml BWA/0.7.18-GCCcore-13.3.0
ml SAMtools/1.19.2-GCC-13.2.0

# Paths
REF="/scratch/sp66927/final_exam_2026/Lst.genome.fasta"
INPUTDIR="/scratch/sp66927/final_exam_2026/1_Fastap_Trim_Raw/FASTQ_TRIM"
OUTDIR="/scratch/sp66927/final_exam_2026/6_Mapping"

# Create output directory
mkdir -p "$OUTDIR"

# Index reference genome (only runs if not already done)
if [ ! -f "${REF}.bwt" ]; then
    echo "Indexing reference genome..."
    bwa index "$REF"
fi

echo "Starting alignment at $(date)"

# Loop through all single-end .fq.gz files
for READ in "$INPUTDIR"/*.fq.gz; do
    [ -e "$READ" ] || continue

    SAMPLE=$(basename "$READ" .fq.gz)

    echo "Processing sample: $SAMPLE"

    bwa mem -t 8 "$REF" "$READ" | samtools sort -@ 8 -o "$OUTDIR/${SAMPLE}_sorted.bam"

    samtools index "$OUTDIR/${SAMPLE}_sorted.bam"
done

echo "Alignment completed at $(date)"
```
## Aligned and sorted `sorted.bam` and `sorted.bam.bai` 76 files are in the following folder
```
/scratch/sp66927/final_exam_2026/6_Mapping
```
## Count the number of bam and bam.bai
```
ls /scratch/sp66927/final_exam_2026/6_Mapping/*_sorted.bam | wc -l 
ls /scratch/sp66927/final_exam_2026/6_Mapping/*_sorted.bam.bai | wc -l
```
## Step 7 and Step 8: Make a new folder for GATK, copy the .bam file into it, and look at the percentage of mapped reads.
```
#!/bin/bash
#SBATCH --job-name=flagstat
#SBATCH --partition=batch
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=4
#SBATCH --mem=16gb
#SBATCH --time=02:00:00
#SBATCH --output=flagstat.%j.out
#SBATCH --error=flagstat.%j.err
#SBATCH --mail-user=sp66927@uga.edu

# Load samtools module
ml SAMtools/1.21-GCC-13.3.0

# Define directory containing BAM files
BAMDIR=/scratch/sp66927/final_exam_2026/6_Mapping

# Move to directory
cd $BAMDIR

echo "Starting flagstat analysis..."
echo "Timestamp: $(date)"

# Loop through all sorted BAM files
for bam in *_sorted.bam; do
    echo "Processing $bam"

    # Create output filename
    out="${bam%.bam}.stats"

    # Run samtools flagstat
    samtools flagstat "$bam" > "$out"
done

echo "All flagstat analyses completed."
echo "Timestamp: $(date)"
```
### The output files, such as `UFGain5_trimmed_sorted.stats`, are located in the following folder. We can examine them to determine the mapped percentage.
```
/scratch/sp66927/final_exam_2026/6_Mapping
```
## Output sample of one file `UFGain5_trimmed_sorted.stats` with `91.82 %` mapped
```
2299554 + 0 in total (QC-passed reads + QC-failed reads)
2271286 + 0 primary
0 + 0 secondary
28268 + 0 supplementary
0 + 0 duplicates
0 + 0 primary duplicates
2113838 + 0 mapped (91.92% : N/A)
2085570 + 0 primary mapped (91.82% : N/A)
0 + 0 paired in sequencing
0 + 0 read1
0 + 0 read2
0 + 0 properly paired (N/A : N/A)
0 + 0 with itself and mate mapped
0 + 0 singletons (N/A : N/A)
0 + 0 with mate mapped to a different chr
0 + 0 with mate mapped to a different chr (mapQ>=5)
```
## While another with 98.57% mapped in ` Va3_trimmed_sorted.stats`
```
1795655 + 0 in total (QC-passed reads + QC-failed reads)
1785518 + 0 primary
0 + 0 secondary
10137 + 0 supplementary
0 + 0 duplicates
0 + 0 primary duplicates
1770033 + 0 mapped (98.57% : N/A)
1759896 + 0 primary mapped (98.57% : N/A)
0 + 0 paired in sequencing
0 + 0 read1
0 + 0 read2
0 + 0 properly paired (N/A : N/A)
0 + 0 with itself and mate mapped
0 + 0 singletons (N/A : N/A)
0 + 0 with mate mapped to a different chr
0 + 0 with mate mapped to a different chr (mapQ>=5)
```
## Step 9: Adding Read Groups