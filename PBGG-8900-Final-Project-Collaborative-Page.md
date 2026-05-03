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
## Updated version of master pipeline!

```
#!/bin/bash
#SBATCH --job-name=sweetgum_variant
#SBATCH --partition=batch
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=8
#SBATCH --mem=96G
#SBATCH --time=72:00:00
#SBATCH --output=sweetgum_variant.%j.out
#SBATCH --error=sweetgum_variant.%j.err
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=tm31024@uga.edu

set -euo pipefail
shopt -s nullglob

echo "===== SWEETGUM VARIANT CALLING PIPELINE STARTED: $(date) ====="

module purge
ml BWA/0.7.18-GCCcore-13.3.0
ml SAMtools/1.21-GCC-13.3.0
ml picard/3.3.0-Java-17
ml GATK/4.6.0.0-GCCcore-13.2.0-Java-17

PROJECT=/scratch/tm31024/FINAL_EXAM
REF=${PROJECT}/LSTgenome/Lst.genome.fasta
FASTQDIR=${PROJECT}/fastq_trimmed

MAPDIR=${PROJECT}/6_Mapping
GATKDIR=${PROJECT}/7_GATK
GVCFDIR=${PROJECT}/8_GVCF
GVCF_UNZIPPED_DIR=${PROJECT}/8_GVCF_unzipped
JOINTDIR=${PROJECT}/9_Joint_Genotyping
FINALDIR=${PROJECT}/10_Final_Filtered
INTERVALS=${PROJECT}/LSTgenome/intervals.list

mkdir -p "$MAPDIR" "$GATKDIR" "$GVCFDIR" "$GVCF_UNZIPPED_DIR" "$JOINTDIR" "$FINALDIR"

echo "Checking required inputs..."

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
    exit 1
fi

echo "Found ${#FASTQ_FILES[@]} trimmed FASTQ files."

cat > "$INTERVALS" <<EOF
Chr01
Chr02
Chr03
Chr04
Chr05
Chr06
Chr07
Chr08
Chr09
Chr10
Chr11
Chr12
Chr13
Chr14
Chr15
Chr16
EOF

echo "Using intervals:"
cat "$INTERVALS"

echo "===== STEP 1: Prepare reference ====="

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

echo "===== STEP 2: BWA alignment and BAM sorting ====="

for READ in "${FASTQ_FILES[@]}"; do
    SAMPLE=$(basename "$READ" _trimmed.fastq)
    SORTED_BAM="$MAPDIR/${SAMPLE}_sorted.bam"

    echo "Processing sample: $SAMPLE"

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

echo "===== STEP 3: Add read groups and mark duplicates ====="

BAM_FILES=("$MAPDIR"/*_sorted.bam)

for BAM in "${BAM_FILES[@]}"; do
    SAMPLE=$(basename "$BAM" _sorted.bam)

    RG_BAM="$GATKDIR/${SAMPLE}_readgroups.bam"
    DEDUP_BAM="$GATKDIR/${SAMPLE}_dedup.bam"

    echo "Processing sample: $SAMPLE"

    if [ ! -f "$RG_BAM" ]; then
        java -jar $EBROOTPICARD/picard.jar AddOrReplaceReadGroups \
            I="$BAM" \
            O="$RG_BAM" \
            RGID="$SAMPLE" \
            RGLB="$SAMPLE" \
            RGPL=ILLUMINA \
            RGPU="$SAMPLE" \
            RGSM="$SAMPLE"
    fi

    if [ ! -f "${RG_BAM}.bai" ]; then
        samtools index "$RG_BAM"
    fi

    if [ ! -f "$DEDUP_BAM" ]; then
        gatk MarkDuplicatesSpark \
            -I "$RG_BAM" \
            -O "$DEDUP_BAM" \
            -M "$GATKDIR/${SAMPLE}_dup_metrics.txt"
    fi

    if [ ! -f "${DEDUP_BAM}.bai" ]; then
        samtools index "$DEDUP_BAM"
    fi

    if [ ! -f "$GATKDIR/${SAMPLE}_alignment_metrics.txt" ]; then
        java -jar $EBROOTPICARD/picard.jar CollectAlignmentSummaryMetrics \
            R="$REF" \
            INPUT="$DEDUP_BAM" \
            OUTPUT="$GATKDIR/${SAMPLE}_alignment_metrics.txt"
    fi
done

echo "===== STEP 4: First-pass variant calling for BQSR ====="

DEDUP_BAMS=("$GATKDIR"/*_dedup.bam)

for BAM in "${DEDUP_BAMS[@]}"; do
    SAMPLE=$(basename "$BAM" _dedup.bam)

    RAW_VCF="$GATKDIR/${SAMPLE}_raw.vcf"
    RAW_SNP="$GATKDIR/${SAMPLE}_raw_SNP.vcf"
    RAW_INDEL="$GATKDIR/${SAMPLE}_raw_INDEL.vcf"
    FILT_SNP="$GATKDIR/${SAMPLE}_filtered_SNP.vcf"
    FILT_INDEL="$GATKDIR/${SAMPLE}_filtered_INDEL.vcf"
    BR_SNP="$GATKDIR/${SAMPLE}_BR_SNP.vcf"
    BR_INDEL="$GATKDIR/${SAMPLE}_BR_INDEL.vcf"

    echo "First-pass variant calling: $SAMPLE"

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

echo "===== STEP 5: BQSR and per-sample GVCF calling ====="

for BAM in "${DEDUP_BAMS[@]}"; do
    SAMPLE=$(basename "$BAM" _dedup.bam)

    RECAL_TABLE="$GATKDIR/${SAMPLE}_recal.table"
    BR_BAM="$GATKDIR/${SAMPLE}_BR_reads.bam"
    GVCF="$GVCFDIR/${SAMPLE}.g.vcf.gz"

    echo "BQSR and GVCF calling: $SAMPLE"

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

echo "===== STEP 6: Uncompress GVCFs and create .idx files ====="

GVCF_GZ_FILES=("$GVCFDIR"/*.g.vcf.gz)

if [ ${#GVCF_GZ_FILES[@]} -eq 0 ]; then
    echo "ERROR: No compressed GVCFs found in $GVCFDIR"
    exit 1
fi

for GZ in "${GVCF_GZ_FILES[@]}"; do
    SAMPLE=$(basename "$GZ" .g.vcf.gz)
    OUT_GVCF="$GVCF_UNZIPPED_DIR/${SAMPLE}.g.vcf"

    if [ ! -f "$OUT_GVCF" ]; then
        gunzip -c "$GZ" > "$OUT_GVCF"
    fi

    if [ ! -f "${OUT_GVCF}.idx" ]; then
        gatk IndexFeatureFile -I "$OUT_GVCF"
    fi
done

echo "===== STEP 7: Joint genotyping ====="

UNZIPPED_GVCFS=("$GVCF_UNZIPPED_DIR"/*.g.vcf)

if [ ${#UNZIPPED_GVCFS[@]} -eq 0 ]; then
    echo "ERROR: No uncompressed GVCFs found in $GVCF_UNZIPPED_DIR"
    exit 1
fi

SAMPLEMAP="$JOINTDIR/sample_map.txt"
rm -f "$SAMPLEMAP"

for GVCF in "${UNZIPPED_GVCFS[@]}"; do
    SAMPLE=$(basename "$GVCF" .g.vcf)
    echo -e "${SAMPLE}\t${GVCF}" >> "$SAMPLEMAP"
done

echo "Sample map contains:"
wc -l "$SAMPLEMAP"

DB="$JOINTDIR/my_database"

rm -rf "$DB"
rm -f "$JOINTDIR"/Final_All_sample.vcf.gz*

gatk GenomicsDBImport \
    --genomicsdb-workspace-path "$DB" \
    --sample-name-map "$SAMPLEMAP" \
    --reader-threads 4 \
    -L "$INTERVALS"

gatk GenotypeGVCFs \
    -R "$REF" \
    -V gendb://"$DB" \
    -O "$JOINTDIR/Final_All_sample.vcf.gz"

echo "===== STEP 8: Extract SNPs and INDELs ====="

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

echo "===== STEP 9: GATK SNP filtering ====="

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

echo "===== VARIANT CALLING PIPELINE FINISHED SUCCESSFULLY: $(date) ====="
echo "PASS SNP file ready for separate MAF/missingness filtering:"
echo "$FINALDIR/All_sample_final_SNP_PASS.vcf.gz"
```

**With the F_MISSING and MAF values used in class (0.5 and 0.05), we only recovered 35 SNPs. This felt unrealistic for an entire genome, so adjustments were made to the values. F_MISSING was filtered at 0.8, and MAF was filtered at 0.01; this yielded 3647 SNPs, which makes more biological sense, while still removing highly incomplete sites and extremely rare variants. Script below.**

```
#!/bin/bash
#SBATCH --job-name=filter_maf_missing
#SBATCH --partition=batch
#SBATCH --ntasks=1
#SBATCH --cpus-per-task=2
#SBATCH --mem=16G
#SBATCH --time=02:00:00
#SBATCH --output=filter_maf_missing.%j.out
#SBATCH --error=filter_maf_missing.%j.err
#SBATCH --mail-type=END,FAIL
#SBATCH --mail-user=tm31024@uga.edu

set -euo pipefail

echo "===== FINAL SNP FILTERING STARTED: $(date) ====="

module purge
ml BCFtools/1.21-GCC-13.3.0

PROJECT=/scratch/tm31024/FINAL_EXAM
FINALDIR=${PROJECT}/10_Final_Filtered

INPUT=${FINALDIR}/All_sample_final_SNP_PASS.vcf.gz

STRICT_OUT=${FINALDIR}/All_Sample_strict_MAF05_missing50.vcf.gz
RELAXED_OUT=${FINALDIR}/All_Sample_MAF01_missing80.vcf.gz

if [ ! -f "$INPUT" ]; then
    echo "ERROR: Input PASS SNP file not found: $INPUT"
    exit 1
fi

echo "Input file:"
echo "$INPUT"

echo "===== Strict filter: F_MISSING <= 0.5 and MAF >= 0.05 ====="

bcftools view \
    -i 'F_MISSING<=0.5 && MAF>=0.05' \
    "$INPUT" \
    -Oz \
    -o "$STRICT_OUT"

bcftools index "$STRICT_OUT"

STRICT_COUNT=$(bcftools view -H "$STRICT_OUT" | wc -l)

echo "Strict filtered SNP count:"
echo "$STRICT_COUNT"

echo "===== Relaxed filter: F_MISSING <= 0.8 and MAF >= 0.01 ====="

bcftools view \
    -i 'F_MISSING<=0.8 && MAF>=0.01' \
    "$INPUT" \
    -Oz \
    -o "$RELAXED_OUT"

bcftools index "$RELAXED_OUT"

RELAXED_COUNT=$(bcftools view -H "$RELAXED_OUT" | wc -l)

echo "Relaxed filtered SNP count:"
echo "$RELAXED_COUNT"

echo "===== SNPs per chromosome for relaxed dataset ====="

bcftools query -f '%CHROM\n' "$RELAXED_OUT" | sort | uniq -c

echo "===== FINAL SNP FILTERING FINISHED: $(date) ====="
echo "Strict output: $STRICT_OUT"
echo "Relaxed output: $RELAXED_OUT"
```

## PCA Plot

<img width="1098" height="894" alt="image" src="https://github.com/user-attachments/assets/e96f888a-4792-4d6c-890b-19b54f80c025" />

## Sarita: I also ran the PCA codes. I could not get a better picture. Whatever output I received, I posted here. I will email that to the group if it looks good. I did not know too much about PCA. 
I used PLINK to perform PCA on the filter file All_sample_MAF01_Missing80_Filtered.vcf.gz (with MAF 0.01 and Missing Values 0.8) and generated two files: Sweetgum_PCA.eigenval and Sweetgum_PCA.eigenvec. Using this, run the code in RStudio to generate PCA plots of P1 vs. P2.

<img width="1078" height="867" alt="Screenshot 2026-05-03 at 9 22 57 AM" src="https://github.com/user-attachments/assets/8f876b86-483a-499c-afe6-fb129d6f3455" />

Explanation: Principal component analysis (PCA) revealed a clear genetic structure among the sweetgum accessions. Samples that cluster closely together on the plot are genetically more similar, whereas those positioned farther apart are more genetically distinct. A tight cluster of samples is visible on the right side of the plot, suggesting that these individuals are highly related and may represent a genetically homogeneous group or shared lineage.

A broader cluster is observed in the central-to-left portion of the plot, indicating a more genetically diverse set of accessions. In addition, several samples appear as distinct outliers, separated from the main clusters, which suggests that these genotypes are genetically differentiated from the majority of the panel. Such outliers may represent unique germplasm, accessions from different origins, or potentially mislabeled or highly divergent individuals.

The first principal component (PC1) explains 19.65% of the total genetic variation, while the second principal component (PC2) explains 11.27%, together accounting for approximately 31% of the observed variation. Overall, the PCA indicates substantial genetic diversity and population structure within the sweetgum panel, with evidence of both closely related groups and distinct divergent accessions.
