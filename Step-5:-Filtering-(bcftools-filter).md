## Step 5: Filtering (bcftools filter)

### Commands

I am going to try a gentle filtering and more stingent filtering. (WARNING: These are different filters than what we have seen in class.)

Gentle: exclude variants with a QUAL less than 20 or less than 5 total read depth across all samples.

Stringent: exclude variants with a QUAL less than 30 or less than 10 total read depth across all samples or a site level mapping quality (root mean square) of less than 40

```bash
#filtering gentle
bcftools filter -i 'TYPE="snp" & QUAL>=20 & INFO/DP>=5' -o test2_data.filteredgentle.vcf.gz test2_data.raw.vcf.gz
bcftools stats test2_data.filteredgentle.vcf.gz > test2_data.filteredgentle.stats.txt

#filtering stringent
bcftools filter -i 'TYPE="snp" & QUAL>=30 & INFO/DP>=10 & INFO/MQ>=40' -o test2_data.filteredstringent.vcf.gz test2_data.raw.vcf.gz
bcftools stats test2_data.filteredstringent.vcf.gz > test2_data.filteredstringent.stats.txt
```

### Results

bcftools stats report path and name for gentle filtering: `/lustre/isaac24/proj/UTK0505/anadhif1/test2/04_bcftools/test2_data.filteredgentle.stats.txt`

bcftools stats report path and name: for stringent filtering: `/lustre/isaac24/proj/UTK0505/anadhif1/test2/04_bcftools/test2_data.filteredstringent.stats.txt`

| VCF | number of SNPs |
| --- | --- |
| raw | 4920 |
| gentle | 4869 |
| stringent | 4774 |

[[Assignment Analysis - Questions to answer]]