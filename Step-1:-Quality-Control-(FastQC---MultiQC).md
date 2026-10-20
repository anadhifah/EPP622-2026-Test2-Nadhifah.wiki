## Step 1: Quality Control (FastQC + MultiQC)

Create a folder for fastqc work
```bash
mkdir 01_fastqc
```
Get symbolic links, which will also mean we don't need to specify an output directory.
```bash
ln -s ../raw_data_test2/*fastq.gz .
ls -l
```
### fastqc
fastqc is to look at the quality of our reads.
```bash
for file in *fastq.gz
do
    fastqc -t 2 $file
done
```
### multiqc
multiqc is used for evaluating the quality of multiple reads in a single file.
```bash
multiqc .
```
MultiQC gives a rounded number for total reads and does not report total bases per sample. We use this code to find out those numbers. 

```bash
for f in *.fastq.gz; do
  echo -ne "$f\t"
  zcat "$f" | awk 'NR%4==2{r++; b+=length($0)} END{printf "%d\t%d\t%.1f\n", r, b, b/r}'
done | column -t
```

This gives the total reads, then the total bases, then the average read length for each file.

### Results

MultiQC report path and name: `/lustre/isaac24/proj/UTK0505/anadhif1/test2/01_fastqc/multiqc_report01.html`
One sample has adapter and polyG issues, one sample has low quality, one sample has low coverage, and one is problem free. Label each sample below with its quality issues.
For each sample, report R1 + R2.

| Sample | Total reads | Total bases | Quality issues? |
| --- | --- | --- | --- |
| A | 1609300 | 241395000 | No issues/Good |
| B | 321860 | 48279000  | Low coverage |
| C | 1609300 | 241395000 | Adapter and polyG issues |
| D | 1609300 | 241395000 | Low quality |

[[Step 2: Read Trimming and Filtering (fastp)]]
