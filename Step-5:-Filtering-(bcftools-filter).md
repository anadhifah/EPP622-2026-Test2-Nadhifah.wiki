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
bcftools stats test2_data.filteredgentle.vcf.gz > test2_data.filteredstringent.stats.txt
```

### Results

bcftools stats report path and name for gentle filtering: `/lustre/isaac24/proj/UTK0505/anadhif1/test2/04_bcftools/test2_data.filteredgentle.stats.txt`

bcftools stats report path and name: for stringent filtering: `/lustre/isaac24/proj/UTK0505/anadhif1/test2/04_bcftools/test2_data.filteredstringent.stats.txt`

| VCF | number of SNPs |
| --- | --- |
| raw | 4920 |
| gentle | 4869 |
| stringent | 4869 |

## Step 6: Evaluation Against the Truth Set

### Commands

Link to the provided evaluate_snps_v4.py and truth_snps.vcf. Find the precision, recall and F1 for gently filtered and stringently filtered SNP sets.

```bash
#raw
python3 /lustre/isaac24/proj/UTK0505/test2/check/evaluate_snps_v4.py \
    --truth /lustre/isaac24/proj/UTK0505/test2/check/truth_snps.vcf --calls test2_data.raw.vcf.gz \
    --all-samples --tag strict --outdir test2_data_raw_evaluation
#gentle
python3 /lustre/isaac24/proj/UTK0505/test2/check/evaluate_snps_v4.py \
    --truth /lustre/isaac24/proj/UTK0505/test2/check/truth_snps.vcf --calls test2_data.filteredgentle.vcf.gz \
    --all-samples --tag strict --outdir test2_data_filteredgentle_evaluation
#stringent
python3 /lustre/isaac24/proj/UTK0505/test2/check/evaluate_snps_v4.py \
    --truth /lustre/isaac24/proj/UTK0505/test2/check/truth_snps.vcf --calls test2_data.filteredstringent.vcf.gz \
    --all-samples --tag strict --outdir test2_data_filteredstringent_evaluation
```

## Directory structure

From `this folder` that holds all my analysis, here is the directory structure (paste the output of: `tree .`):

```
#output of tree command:
```

### Results

| Sample | Filter | TP | FP | FN | Precision | Recall | F1 |
| --- | --- | --- | --- | --- | --- | --- | --- |
| A | raw | 4875 | 0 | 125 | 1.0000 | 0.975 | 0.9873 |
| A | gentle | 4864 | 0 | 136 | 1.0000 | 0.9728 | 0.9862 |
| A | strict | 4772 | 0 | 228 | 1.0000 | 0.9544 | 0.9767 |
| B | raw | 4422 | 23 | 578 | 0.9948 | 0.8844 | 0.9364 |
| B | gentle | 4419 | 0 | 581 | 1.0000 | 0.8838 | 0.9383 |
| B | strict | 4347 | 0 | 653 | 1.0000 | 0.8694 | 0.9301 |
| C | raw | 4871 | 2 | 129 | 0.9996 | 0.9742 | 0.9867 |
| C | gentle | 4865 | 0 | 135 | 1.0000 | 0.9730 | 0.9863 |
| C | strict | 4772 | 0 | 228 | 1.0000 | 0.9544 | 0.9767 |
| D | raw | 4859 | 15 | 141 | 0.9969 | 0.9718 | 0.9842 |
| D | gentle | 4851 | 1 | 149 | 0.9998 | 0.9702 | 0.9848 |
| D | strict | 4761 | 0 | 239 | 1.0000 | 0.9522 | 0.9755 |

## Assignment Analysis - Questions to answer

Minimum one paragraph each.

> How did samples differ from each other in read count versus in read quality? Why does each matter for SNP calling?

> What are the relative merits and drawbacks of filtering? Interpret the above chart in terms of the original quality issues, and how those yielded different outcomes. When is filtering a good idea vs when it is it a bad idea? Think specifically about false positives vs false negatives.

> Pick **two false negatives** and **two false positives**, from any sample. For each, tell me the sample, tell me the chromosome and coordinate location, put in a screenshot of IGV or JBrowse, and explain the specific cause of the FN or FP call.

## AI Analysis - Pipeline Audit

This is an evaluation of the pipeline you generated at the beginning of the learning module. Provide full sentences and thoughtful rationale.

Model used:

Date generated:

Exact prompt:

Minimum one paragraph each.

> Three things it got right.

> Three things you don't understand and would want to learn more about before using. Or do you understand all of it? If so be ready to answer questions about it.

> How specifically would you assess the results of this pipeline for accuracy?

> What did the labs teach you that turned out to matter for evaluating the AI-generated code?

> What is the value of learning about a computational genomics task before using AI for it — or is there none?


[[hi]] next page