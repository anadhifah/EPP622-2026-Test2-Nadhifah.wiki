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

[[Step 5: Filtering (bcftools filter)]]