## Step 3: Alignment (bwa-mem2 + samtools)

### Commands
Set working directory and make a new folder 03_bwamem2

```bash
/lustre/isaac24/proj/UTK0505/anadhif1/test2
mkdir 03_bwamem2
```
Index the reference genome
```bash
ln -s /lustre/isaac24/proj/UTK0505/test2/ref/sacCer3.fa .
bwa-mem2 index sacCer3.fa
```
Run bwa-mem2 and samtools for all files
Create bash script bwa-mem2.sh
```bash
nano bwa-mem2.sh
```
Copy this code into bash script
```bash
for R1 in ../02_fastp/*_R1.trimmed.fastq.gz
do
    # Get R2 name by switching R1 with R2, retaining the full path
    R2="${R1/_R1/_R2}"

    # Find the short sample name - no path
    # first, extract the filename from a full file path.
    # The ## tells Bash to find the longest possible match from
    # the beginning of the string and delete it.
    # The */ matches any text ending with a forward slash.
    SAMPLE="${R1##*/}"
    # second, remove _R1.trimmed.fastq.gz from the file name
    SAMPLE="${SAMPLE%_R1.trimmed.fastq.gz}"

    echo "$R1"
    echo "$R2"
    echo "$SAMPLE"

    bwa-mem2 mem \
        sacCer3.fa \
        -t 2 \
        $R1 \
        $R2 \
      | samtools sort \
        -@ 2 \
        -o $SAMPLE.sorted.bam \
        -

    ## Build an index
    samtools index "$SAMPLE.sorted.bam"

done
```
Stats
```bash
nano bamstats.sh
for bamfile in *bam
do
	# The ${VAR%pattern} syntax removes "pattern" from the END of the value.
	SAMPLE=${bamfile%.sorted.bam}
	echo $SAMPLE

	samtools stats -@ 2 $bamfile > $SAMPLE.stats.txt
	samtools flagstat -@ 2 $bamfile > $SAMPLE.flagstat.txt
	samtools coverage $bamfile > $SAMPLE.coverage.txt

done
```
Check multiqc
```bash
multiqc .
```

### Results

MultiQC report path and name: `/lustre/isaac24/proj/UTK0505/anadhif1/test2/03_bwamem2/mul
tiqc_report_bwamem2.html`

| Sample | % mapped | % properly paired | Mean depth |
| --- | --- | --- | --- |
| A | 100 | 100 | 20.0 x|
| B | 100 | 100 | 4.0 x|
| C | 100 | 100 | 16.4 x|
| D | 100 | 100 | 19.1 x |

## Step 4: Variant Calling (bcftools mpileup + call)

### Commands

Set working directory and make a new folder 03_bwamem2

```bash
/lustre/isaac24/proj/UTK0505/anadhif1/test2
mkdir 04_bcftools
cd 04_bcftools
```
Make file of bams
```bash
ls ../03_bwamem2/*bam > bam_list.txt
```
Run SNP calling
```bash
nano snp-calling.sh
bcftools mpileup \
  -Ou \
  -q 5 \
  -b bam_list.txt \
  -f /lustre/isaac24/proj/UTK0505/test2/ref/sacCer3.fa \
  -a AD,ADF,ADR,DP,SP | \
bcftools call \
  -m \
  -v \
  -Oz \
  -o test2_data.raw.vcf.gz
#run snp-calling.sh
bash snp-calling.sh
```
### Results

bcftools stats report path and name: `/lustre/isaac24/proj/UTK0505/anadhif1/test2/04_bcftools/test2_data.raw.stats.txt`

[[## Step 5: Filtering (bcftools filter)]]
