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

**Created a master batch script picking up on the read groups step.**

The master batch script includes all steps from adding read groups to filtering VCF and MAF. I used code from what Sarita had done so it should align with work already completed for consistency. 

```
#!/bin/bash
#SBATCH --job-name=sweetgum_master
#SBATCH --partition=batch
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=8
#SBATCH --mem=96G
#SBATCH --time=72:00:00
#SBATCH --output=sweetgum_master.%j.out
#SBATCH --error=sweetgum_master.%j.err
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=tm31024@uga.edu

set -euo pipefail
shopt -s nullglob

echo "===== PIPELINE STARTED: $(date) ====="

# -----------------------------
# Load modules
# -----------------------------
module purge

ml BWA/0.7.18-GCCcore-13.3.0
ml SAMtools/1.21-GCC-13.3.0
ml picard/3.3.0-Java-17
ml GATK/4.6.0.0-GCCcore-13.2.0-Java-17
ml BCFtools/1.21-GCC-13.3.0

# -----------------------------
# Paths
# -----------------------------
PROJECT=/scratch/tm31024/FINAL_EXAM
REF=${PROJECT}/LSTgenome/Lst.genome.fasta
FASTQDIR=${PROJECT}/fastq_trimmed

MAPDIR=${PROJECT}/6_Mapping
GATKDIR=${PROJECT}/7_GATK
GVCFDIR=${PROJECT}/8_GVCF
JOINTDIR=${PROJECT}/9_Joint_Genotyping
FINALDIR=${PROJECT}/10_Final_Filtered

mkdir -p "$MAPDIR" "$GATKDIR" "$GVCFDIR" "$JOINTDIR" "$FINALDIR"

# -----------------------------
# Preflight checks
# -----------------------------
echo "Checking paths..."
echo "PROJECT: $PROJECT"
echo "REF: $REF"
echo "FASTQDIR: $FASTQDIR"

if [ ! -f "$REF" ]; then
    echo "ERROR: Reference genome not found: $REF"
    exit 1
fi

if [ ! -d "$FASTQDIR" ]; then
    echo "ERROR: FASTQ directory not found: $FASTQDIR"
    exit 1
fi

FASTQ_FILES=("$FASTQDIR"/*_trimmed.fastq)

if [ ${#FASTQ_FILES[@]} -eq 0 ]; then
    echo "ERROR: No *_trimmed.fastq files found in $FASTQDIR"
    echo "Directory contents:"
    ls -lh "$FASTQDIR"
    exit 1
fi

echo "Found ${#FASTQ_FILES[@]} FASTQ files."
echo "First few FASTQ files:"
printf '%s\n' "${FASTQ_FILES[@]}" | head

# -----------------------------
# Prepare reference
# -----------------------------
echo "Preparing reference genome..."

if [ ! -f "${REF}.bwt" ]; then
    bwa index "$REF"
fi

if [ ! -f "${REF}.fai" ]; then
    samtools faidx "$REF"
fi

DICT=${REF%.fasta}.dict

if [ ! -f "$DICT" ]; then
    gatk CreateSequenceDictionary -R "$REF"
fi

# -----------------------------
# Step 1: Alignment
# -----------------------------
echo "===== STEP 1: BWA alignment ====="

for READ in "${FASTQ_FILES[@]}"; do
    SAMPLE=$(basename "$READ" _trimmed.fastq)

    echo "Aligning sample: $SAMPLE"
    echo "Input read: $READ"

    SORTED_BAM="$MAPDIR/${SAMPLE}_sorted.bam"

    if [ ! -f "$SORTED_BAM" ]; then
        bwa mem -t 8 "$REF" "$READ" | \
            samtools sort -@ 8 -o "$SORTED_BAM"
    else
        echo "Skipping alignment; exists: $SORTED_BAM"
    fi

    if [ ! -f "${SORTED_BAM}.bai" ]; then
        samtools index "$SORTED_BAM"
    fi

    samtools flagstat "$SORTED_BAM" > "$MAPDIR/${SAMPLE}_sorted.stats"
done

# -----------------------------
# Step 2: Read groups + duplicates
# -----------------------------
echo "===== STEP 2: Read groups and duplicate marking ====="

BAM_FILES=("$MAPDIR"/*_sorted.bam)

if [ ${#BAM_FILES[@]} -eq 0 ]; then
    echo "ERROR: No sorted BAM files found in $MAPDIR"
    exit 1
fi

for BAM in "${BAM_FILES[@]}"; do
    SAMPLE=$(basename "$BAM" _sorted.bam)

    echo "Processing sample: $SAMPLE"

    RG_BAM="$GATKDIR/${SAMPLE}_readgroups.bam"
    DEDUP_BAM="$GATKDIR/${SAMPLE}_dedup.bam"

    if [ ! -f "$RG_BAM" ]; then
        java -jar $EBROOTPICARD/picard.jar AddOrReplaceReadGroups \
            I="$BAM" \
            O="$RG_BAM" \
            RGID="$SAMPLE" \
            RGLB="$SAMPLE" \
            RGPL=ILLUMINA \
            RGPU="$SAMPLE" \
            RGSM="$SAMPLE"
    else
        echo "Skipping read groups; exists: $RG_BAM"
    fi

    if [ ! -f "${RG_BAM}.bai" ]; then
        samtools index "$RG_BAM"
    fi

    if [ ! -f "$DEDUP_BAM" ]; then
        gatk MarkDuplicatesSpark \
            -I "$RG_BAM" \
            -O "$DEDUP_BAM" \
            -M "$GATKDIR/${SAMPLE}_dup_metrics.txt"
    else
        echo "Skipping duplicate marking; exists: $DEDUP_BAM"
    fi

    if [ ! -f "${DEDUP_BAM}.bai" ]; then
        samtools index "$DEDUP_BAM"
    fi

    java -jar $EBROOTPICARD/picard.jar CollectAlignmentSummaryMetrics \
        R="$REF" \
        INPUT="$DEDUP_BAM" \
        OUTPUT="$GATKDIR/${SAMPLE}_alignment_metrics.txt"
done

# -----------------------------
# Step 3: First-pass variant calling for BQSR
# -----------------------------
echo "===== STEP 3: First-pass variant calling ====="

DEDUP_BAMS=("$GATKDIR"/*_dedup.bam)

for BAM in "${DEDUP_BAMS[@]}"; do
    SAMPLE=$(basename "$BAM" _dedup.bam)

    echo "First-pass variant calling: $SAMPLE"

    RAW_VCF="$GATKDIR/${SAMPLE}_raw.vcf"
    RAW_SNP="$GATKDIR/${SAMPLE}_raw_SNP.vcf"
    RAW_INDEL="$GATKDIR/${SAMPLE}_raw_INDEL.vcf"
    FILT_SNP="$GATKDIR/${SAMPLE}_filtered_SNP.vcf"
    FILT_INDEL="$GATKDIR/${SAMPLE}_filtered_INDEL.vcf"
    BR_SNP="$GATKDIR/${SAMPLE}_BR_SNP.vcf"
    BR_INDEL="$GATKDIR/${SAMPLE}_BR_INDEL.vcf"

    if [ ! -f "$RAW_VCF" ]; then
        gatk HaplotypeCaller \
            -R "$REF" \
            -I "$BAM" \
            -O "$RAW_VCF"
    fi

    if [ ! -f "$RAW_SNP" ]; then
        gatk SelectVariants \
            -R "$REF" \
            -V "$RAW_VCF" \
            -select-type SNP \
            -O "$RAW_SNP"
    fi

    if [ ! -f "$RAW_INDEL" ]; then
        gatk SelectVariants \
            -R "$REF" \
            -V "$RAW_VCF" \
            -select-type INDEL \
            -O "$RAW_INDEL"
    fi

    if [ ! -f "$FILT_SNP" ]; then
        gatk VariantFiltration \
            -R "$REF" \
            -V "$RAW_SNP" \
            -O "$FILT_SNP" \
            -filter-name "QD_filter" -filter "QD < 2.0" \
            -filter-name "FS_filter" -filter "FS > 60.0" \
            -filter-name "MQ_filter" -filter "MQ < 40.0" \
            -filter-name "SOR_filter" -filter "SOR > 4.0"
    fi

    if [ ! -f "$FILT_INDEL" ]; then
        gatk VariantFiltration \
            -R "$REF" \
            -V "$RAW_INDEL" \
            -O "$FILT_INDEL" \
            -filter-name "QD_filter" -filter "QD < 2.0" \
            -filter-name "FS_filter" -filter "FS > 200.0" \
            -filter-name "SOR_filter" -filter "SOR > 10.0"
    fi

    if [ ! -f "$BR_SNP" ]; then
        gatk SelectVariants \
            --exclude-filtered \
            -V "$FILT_SNP" \
            -O "$BR_SNP"
    fi

    if [ ! -f "$BR_INDEL" ]; then
        gatk SelectVariants \
            --exclude-filtered \
            -V "$FILT_INDEL" \
            -O "$BR_INDEL"
    fi
done

# -----------------------------
# Step 4: BQSR and GVCF calling
# -----------------------------
echo "===== STEP 4: BQSR and GVCF calling ====="

for BAM in "${DEDUP_BAMS[@]}"; do
    SAMPLE=$(basename "$BAM" _dedup.bam)

    echo "BQSR and GVCF calling: $SAMPLE"

    RECAL_TABLE="$GATKDIR/${SAMPLE}_recal.table"
    BR_BAM="$GATKDIR/${SAMPLE}_BR_reads.bam"
    GVCF="$GVCFDIR/${SAMPLE}.g.vcf.gz"

    if [ ! -f "$RECAL_TABLE" ]; then
        gatk BaseRecalibrator \
            -R "$REF" \
            -I "$BAM" \
            --known-sites "$GATKDIR/${SAMPLE}_BR_SNP.vcf" \
            --known-sites "$GATKDIR/${SAMPLE}_BR_INDEL.vcf" \
            -O "$RECAL_TABLE"
    fi

    if [ ! -f "$BR_BAM" ]; then
        gatk ApplyBQSR \
            -R "$REF" \
            -I "$BAM" \
            -bqsr "$RECAL_TABLE" \
            -O "$BR_BAM"
    fi

    if [ ! -f "${BR_BAM}.bai" ]; then
        samtools index "$BR_BAM"
    fi

    if [ ! -f "$GVCF" ]; then
        gatk HaplotypeCaller \
            -R "$REF" \
            -I "$BR_BAM" \
            -O "$GVCF" \
            -ERC GVCF
    fi
done

# -----------------------------
# Step 5: Joint genotyping
# -----------------------------
echo "===== STEP 5: Joint genotyping ====="

SAMPLEMAP="$JOINTDIR/sample_map.txt"
rm -f "$SAMPLEMAP"

GVCFS=("$GVCFDIR"/*.g.vcf.gz)

if [ ${#GVCFS[@]} -eq 0 ]; then
    echo "ERROR: No GVCF files found in $GVCFDIR"
    exit 1
fi

for GVCF in "${GVCFS[@]}"; do
    SAMPLE=$(basename "$GVCF" .g.vcf.gz)
    echo -e "${SAMPLE}\t${GVCF}" >> "$SAMPLEMAP"
done

echo "Sample map:"
cat "$SAMPLEMAP"

DB="$JOINTDIR/my_database"
rm -rf "$DB"

gatk GenomicsDBImport \
    --genomicsdb-workspace-path "$DB" \
    --sample-name-map "$SAMPLEMAP" \
    --reader-threads 4 \
    --intervals Chromosome_1 \
    --intervals Chromosome_2 \
    --intervals Chromosome_3 \
    --intervals Chromosome_4 \
    --intervals Chromosome_5 \
    --intervals Chromosome_6 \
    --intervals Chromosome_7 \
    --intervals Chromosome_8 \
    --intervals Chromosome_9 \
    --intervals Chromosome_10

gatk GenotypeGVCFs \
    -R "$REF" \
    -V gendb://"$DB" \
    -O "$JOINTDIR/Final_All_sample.vcf.gz"

# -----------------------------
# Step 6: Final SNP/INDEL extraction and filtering
# -----------------------------
echo "===== STEP 6: Final filtering ====="

gatk SelectVariants \
    -R "$REF" \
    -V "$JOINTDIR/Final_All_sample.vcf.gz" \
    -select-type SNP \
    -O "$FINALDIR/All_sample_final_SNP.vcf.gz"

gatk SelectVariants \
    -R "$REF" \
    -V "$JOINTDIR/Final_All_sample.vcf.gz" \
    -select-type INDEL \
    -O "$FINALDIR/All_sample_final_INDEL.vcf.gz"

gatk VariantFiltration \
    -R "$REF" \
    -V "$FINALDIR/All_sample_final_SNP.vcf.gz" \
    -O "$FINALDIR/All_sample_final_SNP_filtered.vcf.gz" \
    -filter-name "QD_filter" -filter "QD < 2.0" \
    -filter-name "FS_filter" -filter "FS > 60.0" \
    -filter-name "MQ_filter" -filter "MQ < 40.0" \
    -filter-name "SOR_filter" -filter "SOR > 4.0"

gatk SelectVariants \
    --exclude-filtered \
    -V "$FINALDIR/All_sample_final_SNP_filtered.vcf.gz" \
    -O "$FINALDIR/All_sample_final_SNP_PASS.vcf.gz"

bcftools view \
    -i 'F_MISSING<=0.5 && MAF>=0.05' \
    "$FINALDIR/All_sample_final_SNP_PASS.vcf.gz" \
    -Oz \
    -o "$FINALDIR/All_Sample_50_MAF_filtered.vcf.gz"

bcftools index "$FINALDIR/All_Sample_50_MAF_filtered.vcf.gz"

echo "===== PIPELINE FINISHED SUCCESSFULLY: $(date) ====="
```
