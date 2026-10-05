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

From `/lustre/isaac24/proj/UTK0505/anadhif1/test2` that holds all my analysis, here is the directory structure (paste the output of: `tree .`):

```
#output of tree command:
.
├── 01_fastqc
│   ├── Sample_A_R1.fastq.gz -> ../raw_data_test2/Sample_A_R1.fastq.gz
│   ├── Sample_A_R1_fastqc.html
│   ├── Sample_A_R1_fastqc.zip
│   ├── Sample_A_R2.fastq.gz -> ../raw_data_test2/Sample_A_R2.fastq.gz
│   ├── Sample_A_R2_fastqc.html
│   ├── Sample_A_R2_fastqc.zip
│   ├── Sample_B_R1.fastq.gz -> ../raw_data_test2/Sample_B_R1.fastq.gz
│   ├── Sample_B_R1_fastqc.html
│   ├── Sample_B_R1_fastqc.zip
│   ├── Sample_B_R2.fastq.gz -> ../raw_data_test2/Sample_B_R2.fastq.gz
│   ├── Sample_B_R2_fastqc.html
│   ├── Sample_B_R2_fastqc.zip
│   ├── Sample_C_R1.fastq.gz -> ../raw_data_test2/Sample_C_R1.fastq.gz
│   ├── Sample_C_R1_fastqc.html
│   ├── Sample_C_R1_fastqc.zip
│   ├── Sample_C_R2.fastq.gz -> ../raw_data_test2/Sample_C_R2.fastq.gz
│   ├── Sample_C_R2_fastqc.html
│   ├── Sample_C_R2_fastqc.zip
│   ├── Sample_D_R1.fastq.gz -> ../raw_data_test2/Sample_D_R1.fastq.gz
│   ├── Sample_D_R1_fastqc.html
│   ├── Sample_D_R1_fastqc.zip
│   ├── Sample_D_R2.fastq.gz -> ../raw_data_test2/Sample_D_R2.fastq.gz
│   ├── Sample_D_R2_fastqc.html
│   ├── Sample_D_R2_fastqc.zip
│   ├── multiqc_data
│   │   ├── fastqc-status-check-heatmap.txt
│   │   ├── fastqc_adapter_content_plot.txt
│   │   ├── fastqc_overrepresented_sequences_plot.txt
│   │   ├── fastqc_per_base_n_content_plot.txt
│   │   ├── fastqc_per_base_sequence_quality_plot.txt
│   │   ├── fastqc_per_sequence_gc_content_plot_Counts.txt
│   │   ├── fastqc_per_sequence_gc_content_plot_Percentages.txt
│   │   ├── fastqc_per_sequence_quality_scores_plot.txt
│   │   ├── fastqc_sequence_counts_plot.txt
│   │   ├── fastqc_sequence_duplication_levels_plot.txt
│   │   ├── fastqc_top_overrepresented_sequences_table.txt
│   │   ├── llms-full.txt
│   │   ├── multiqc.log
│   │   ├── multiqc.parquet
│   │   ├── multiqc_citations.txt
│   │   ├── multiqc_data.json
│   │   ├── multiqc_fastqc.txt
│   │   ├── multiqc_general_stats.txt
│   │   ├── multiqc_software_versions.txt
│   │   └── multiqc_sources.txt
│   └── multiqc_report01.html
├── 02_fastp
│   ├── Sample_A.fastp.html
│   ├── Sample_A.fastp.json
│   ├── Sample_A_R1.fastq.gz -> ../raw_data_test2/Sample_A_R1.fastq.gz
│   ├── Sample_A_R1.trimmed.fastq.gz
│   ├── Sample_A_R2.fastq.gz -> ../raw_data_test2/Sample_A_R2.fastq.gz
│   ├── Sample_A_R2.trimmed.fastq.gz
│   ├── Sample_B.fastp.html
│   ├── Sample_B.fastp.json
│   ├── Sample_B_R1.fastq.gz -> ../raw_data_test2/Sample_B_R1.fastq.gz
│   ├── Sample_B_R1.trimmed.fastq.gz
│   ├── Sample_B_R2.fastq.gz -> ../raw_data_test2/Sample_B_R2.fastq.gz
│   ├── Sample_B_R2.trimmed.fastq.gz
│   ├── Sample_C.fastp.html
│   ├── Sample_C.fastp.json
│   ├── Sample_C_R1.fastq.gz -> ../raw_data_test2/Sample_C_R1.fastq.gz
│   ├── Sample_C_R1.trimmed.fastq.gz
│   ├── Sample_C_R2.fastq.gz -> ../raw_data_test2/Sample_C_R2.fastq.gz
│   ├── Sample_C_R2.trimmed.fastq.gz
│   ├── Sample_D.fastp.html
│   ├── Sample_D.fastp.json
│   ├── Sample_D_R1.fastq.gz -> ../raw_data_test2/Sample_D_R1.fastq.gz
│   ├── Sample_D_R1.trimmed.fastq.gz
│   ├── Sample_D_R2.fastq.gz -> ../raw_data_test2/Sample_D_R2.fastq.gz
│   ├── Sample_D_R2.trimmed.fastq.gz
│   ├── fastp.sh
│   └── fastqc_trimmed
│       ├── Sample_A_R1.trimmed_fastqc.html
│       ├── Sample_A_R1.trimmed_fastqc.zip
│       ├── Sample_A_R2.trimmed_fastqc.html
│       ├── Sample_A_R2.trimmed_fastqc.zip
│       ├── Sample_B_R1.trimmed_fastqc.html
│       ├── Sample_B_R1.trimmed_fastqc.zip
│       ├── Sample_B_R2.trimmed_fastqc.html
│       ├── Sample_B_R2.trimmed_fastqc.zip
│       ├── Sample_C_R1.trimmed_fastqc.html
│       ├── Sample_C_R1.trimmed_fastqc.zip
│       ├── Sample_C_R2.trimmed_fastqc.html
│       ├── Sample_C_R2.trimmed_fastqc.zip
│       ├── Sample_D_R1.trimmed_fastqc.html
│       ├── Sample_D_R1.trimmed_fastqc.zip
│       ├── Sample_D_R2.trimmed_fastqc.html
│       ├── Sample_D_R2.trimmed_fastqc.zip
│       ├── multiqc_data
│       │   ├── fastqc-status-check-heatmap.txt
│       │   ├── fastqc_adapter_content_plot.txt
│       │   ├── fastqc_per_base_n_content_plot.txt
│       │   ├── fastqc_per_base_sequence_quality_plot.txt
│       │   ├── fastqc_per_sequence_gc_content_plot_Counts.txt
│       │   ├── fastqc_per_sequence_gc_content_plot_Percentages.txt
│       │   ├── fastqc_per_sequence_quality_scores_plot.txt
│       │   ├── fastqc_sequence_counts_plot.txt
│       │   ├── fastqc_sequence_duplication_levels_plot.txt
│       │   ├── fastqc_sequence_length_distribution_plot.txt
│       │   ├── llms-full.txt
│       │   ├── multiqc.log
│       │   ├── multiqc.parquet
│       │   ├── multiqc_citations.txt
│       │   ├── multiqc_data.json
│       │   ├── multiqc_fastqc.txt
│       │   ├── multiqc_general_stats.txt
│       │   ├── multiqc_software_versions.txt
│       │   └── multiqc_sources.txt
│       └── multiqc_report_trimmed.html
├── 03_bwamem2
│   ├── Sample_A.coverage.txt
│   ├── Sample_A.flagstat.txt
│   ├── Sample_A.sorted.bam
│   ├── Sample_A.sorted.bam.bai
│   ├── Sample_A.stats.txt
│   ├── Sample_B.coverage.txt
│   ├── Sample_B.flagstat.txt
│   ├── Sample_B.sorted.bam
│   ├── Sample_B.sorted.bam.bai
│   ├── Sample_B.stats.txt
│   ├── Sample_C.coverage.txt
│   ├── Sample_C.flagstat.txt
│   ├── Sample_C.sorted.bam
│   ├── Sample_C.sorted.bam.bai
│   ├── Sample_C.stats.txt
│   ├── Sample_D.coverage.txt
│   ├── Sample_D.flagstat.txt
│   ├── Sample_D.sorted.bam
│   ├── Sample_D.sorted.bam.bai
│   ├── Sample_D.stats.txt
│   ├── bamstats.sh
│   ├── bwa-mem2.sh
│   ├── multiqc_data
│   │   ├── llms-full.txt
│   │   ├── multiqc.log
│   │   ├── multiqc.parquet
│   │   ├── multiqc_citations.txt
│   │   ├── multiqc_data.json
│   │   ├── multiqc_general_stats.txt
│   │   ├── multiqc_samtools_coverage.txt
│   │   ├── multiqc_samtools_flagstat.txt
│   │   ├── multiqc_samtools_stats.txt
│   │   ├── multiqc_software_versions.txt
│   │   ├── multiqc_sources.txt
│   │   ├── samtools-coverage-table.txt
│   │   ├── samtools-coverage_BQ.txt
│   │   ├── samtools-coverage_Bases.txt
│   │   ├── samtools-coverage_Coverage.txt
│   │   ├── samtools-coverage_MQ.txt
│   │   ├── samtools-coverage_Mean_depth.txt
│   │   ├── samtools-coverage_Reads.txt
│   │   ├── samtools-flagstat-pct-table.txt
│   │   ├── samtools-flagstat-table.txt
│   │   ├── samtools-stats-dp.txt
│   │   ├── samtools_alignment_plot.txt
│   │   └── samtools_insert_size.txt
│   ├── multiqc_report_bwamem2.html
│   ├── sacCer3.fa -> /lustre/isaac24/proj/UTK0505/test2/ref/sacCer3.fa
│   ├── sacCer3.fa.0123
│   ├── sacCer3.fa.amb
│   ├── sacCer3.fa.ann
│   ├── sacCer3.fa.bwt.2bit.64
│   └── sacCer3.fa.pac
├── 04_bcftools
│   ├── bam_list.txt
│   ├── snp-calling.sh
│   ├── test2_data.filteredgentle.stats.txt
│   ├── test2_data.filteredgentle.vcf.gz
│   ├── test2_data.filteredstringent.stats.txt
│   ├── test2_data.filteredstringent.vcf.gz
│   ├── test2_data.raw.stats.txt
│   ├── test2_data.raw.vcf.gz
│   ├── test2_data_filteredgentle_evaluation
│   │   ├── Sample_A_strict_false_negatives.tsv
│   │   ├── Sample_A_strict_false_positives.tsv
│   │   ├── Sample_A_strict_genotype_confusion.tsv
│   │   ├── Sample_B_strict_false_negatives.tsv
│   │   ├── Sample_B_strict_false_positives.tsv
│   │   ├── Sample_B_strict_genotype_confusion.tsv
│   │   ├── Sample_C_strict_false_negatives.tsv
│   │   ├── Sample_C_strict_false_positives.tsv
│   │   ├── Sample_C_strict_genotype_confusion.tsv
│   │   ├── Sample_D_strict_false_negatives.tsv
│   │   ├── Sample_D_strict_false_positives.tsv
│   │   ├── Sample_D_strict_genotype_confusion.tsv
│   │   └── summary_all_runs.tsv
│   ├── test2_data_filteredstringent_evaluation
│   │   ├── Sample_A_strict_false_negatives.tsv
│   │   ├── Sample_A_strict_false_positives.tsv
│   │   ├── Sample_A_strict_genotype_confusion.tsv
│   │   ├── Sample_B_strict_false_negatives.tsv
│   │   ├── Sample_B_strict_false_positives.tsv
│   │   ├── Sample_B_strict_genotype_confusion.tsv
│   │   ├── Sample_C_strict_false_negatives.tsv
│   │   ├── Sample_C_strict_false_positives.tsv
│   │   ├── Sample_C_strict_genotype_confusion.tsv
│   │   ├── Sample_D_strict_false_negatives.tsv
│   │   ├── Sample_D_strict_false_positives.tsv
│   │   ├── Sample_D_strict_genotype_confusion.tsv
│   │   └── summary_all_runs.tsv
│   └── test2_data_raw_evaluation
│       ├── Sample_A_strict_false_negatives.tsv
│       ├── Sample_A_strict_false_positives.tsv
│       ├── Sample_A_strict_genotype_confusion.tsv
│       ├── Sample_B_strict_false_negatives.tsv
│       ├── Sample_B_strict_false_positives.tsv
│       ├── Sample_B_strict_genotype_confusion.tsv
│       ├── Sample_C_strict_false_negatives.tsv
│       ├── Sample_C_strict_false_positives.tsv
│       ├── Sample_C_strict_genotype_confusion.tsv
│       ├── Sample_D_strict_false_negatives.tsv
│       ├── Sample_D_strict_false_positives.tsv
│       ├── Sample_D_strict_genotype_confusion.tsv
│       └── summary_all_runs.tsv
└── raw_data_test2
    ├── Sample_A_R1.fastq.gz
    ├── Sample_A_R2.fastq.gz
    ├── Sample_B_R1.fastq.gz
    ├── Sample_B_R2.fastq.gz
    ├── Sample_C_R1.fastq.gz
    ├── Sample_C_R2.fastq.gz
    ├── Sample_D_R1.fastq.gz
    ├── Sample_D_R2.fastq.gz
    └── import_data.sh

12 directories, 214 files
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