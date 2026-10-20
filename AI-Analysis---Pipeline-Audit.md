## AI Analysis - Pipeline Audit

This is an evaluation of the pipeline you generated at the beginning of the learning module. Provide full sentences and thoughtful rationale.

Model used: `gpt-5.2`

Date generated: `9/16/2026`

Exact prompt:
`Please give a step by step process for complete short-read SNP calling pipeline of Illumina ddRadSeq for a haploid fungal genome, starting from paired FASTQ and ending at a filtered VCF. I am a beginner and working with the Windows System for Linux.`

Minimum one paragraph each.

> Three things it got right.

1. Installing required environment and packages
Generally, AI provides the basic requirements for SNP calling, including installing samtools, bcftools, and conda environment.
2. Quality control using fastqc
3. Indexing reference genome using bwa and align using bwa-mem

> Three things you don't understand and would want to learn more about before using. Or do you understand all of it? If so be ready to answer questions about it.
1. bcftools vs GATK. What are the main differences and when should I choose them?
Although general steps are quite same with the lecture, using my prompt, AI provides me to call SNPs using GATK instead. Because it is totally different from what I learned from the class, I might need brief explanation about GATK including grouping reads, mark the duplicates using picards, parameters for calling using GATK as well as filtering parameters.
2. What is Picard for?
3. I do not think I learned command `tabix`

> How specifically would you assess the results of this pipeline for accuracy?

Well, in my case since this pipeline is different from the lab (using GATK instead of bcftools), I might run bcftools for confidence. At least, I will run until the SNP calling step to see if there is any significant difference in the results or coverage.

> What did the labs teach you that turned out to matter for evaluating the AI-generated code?

The important thing is that labs is a work under the supervision of experienced expert and we could discuss the problem directly. By practicing codes and solving problems in labs, I could evaluate the general steps of calling SNP, which step I understand and step that I need to learn more. Lab is also helpful, providing the background of each step before doing the practice as well as during the practice. 

> What is the value of learning about a computational genomics task before using AI for it — or is there none?

It is super helpful if we had prior knowledge of computational genomics before using AI. Based on my experience, although I could run the analysis "supervised" by AI, it was like walking guided by someone but with my eyes closed. I arrived at the destination but I never knew whether the road was too far, dangerous, or actually I could take the shortcut. AI sometimes provide too complicated codes that usually just trash and we do not need them. To be honest, after taking this class, I re-evaluate my codes generated from AI and re-run my bioinformatics steps from the beginning effectively.