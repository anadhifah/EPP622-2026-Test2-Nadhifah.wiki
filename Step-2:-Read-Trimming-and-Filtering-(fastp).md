## Step 2: Read Trimming and Filtering (fastp)

WARNING: Because these reads are simulated, fastp fails to identify that they need poly-G tail trimming. Turn that on with a flag.

ADVICE: Its easier to compare the reads pre and post trimming if you run multiqc on the results of fastqc of the trimmed files (and do not use the .json files from fastp).

### Commands

Set working directory to test2 and make a new directory for fastp analysis

```bash
cd ..
mkdir 02_fastp
cd 02_fastp
```
Symbolically link the input files

```bash
ln -s ../raw_data_test2/*fastq.gz .
ls -l
```
Make bash script to run fastp for all files 
```bash
nano fastp.sh
for R1 in *_R1.fastq.gz
do
    basename=$(echo "$R1" | sed 's/_R1.fastq.gz//')
    echo $R1
    echo $basename


    fastp   --in1 ${basename}_R1.fastq.gz \
        --out1 ${basename}_R1.trimmed.fastq.gz \
        --in2 ${basename}_R2.fastq.gz \
        --out2 ${basename}_R2.trimmed.fastq.gz \
        --detect_adapter_for_pe \
        --trim_poly_g \
        --thread 2 \
        --json ${basename}.fastp.json \
        --html ${basename}.fastp.html

done
# save file using Ctrl + O + Enter
# exit using Ctrl + X
# run bash script fastp.sh
bash fastp.sh
```
Run fastqc and multiqc on trimmed reads
```bash
mkdir fastqc_trimmed
for file in *trimmed.fastq.gz
do
    fastqc -t 2 $file -o fastqc_trimmed
done
cd fastqc_trimmed
multiqc .
```
MultiQC gives a rounded number for total reads and does not report total bases per sample. To Find out the total reads, the total bases, and the average read length :

```bash
cd ..
for f in *trimmed.fastq.gz; do
  echo -ne "$f\t"
  zcat "$f" | awk 'NR%4==2{r++; b+=length($0)} END{printf "%d\t%d\t%.1f\n", r, b, b/r}'
done | column -t
```

This gives the total reads, then the total bases, then the average read length for each file.

### Results

MultiQC report path and name: `/lustre/isaac24/proj/UTK0505/anadhif1/test2/02_fastp/fastqc_trimmed/multiqc_report_trimmed.html`

For each sample, report R1 + R2. Use the reference genome size above to calculate coverage.

| Sample | Reads before | Reads after | Mean length before | Mean length after |
| --- | --- | --- | --- | --- |
| A | 1609300 | 1609300 | 300 | 300 |
| B | 321860 | 321860 | 300 | 300 |
| C | 1609300 | 1577258 | 300 | 251.7 |
| D | 1609300 | 1609300 | 300 | 300 |



[[Step 3: Alignment (bwa-mem2 + samtools)]]