## Assignment Analysis - Questions to answer

Minimum one paragraph each.

> How did samples differ from each other in read count versus in read quality? Why does each matter for SNP calling?

`Both read count and read quality are important for SNP calling. Read count is how much reads that we have for each sample and this is important when we retrieve SNP, more counts provide more support for identifying genotypes. Meanwhile, read quality is also matter because it shows how confidence or reliable the sequencing is, minimizing the error. However, balance in both of them are the most important. High reads with high quality is the ideal condition so we can obtain stronger results. When we have sequence with high reads but poor quality, we will see the high false positive results. In contrast, when we have low coverage sequence but with high quality, it might still be a reliable result but also may be not sufficient.`

> What are the relative merits and drawbacks of filtering? Interpret the above chart in terms of the original quality issues, and how those yielded different outcomes. When is filtering a good idea vs when it is it a bad idea? Think specifically about false positives vs false negatives.

`Generally, sequences with good number of coverage and good quality (sample A) yielded more SNPs than sample with low coverage (sample B). Sample B with the lowest coverage among all samples, has highest both false positive and false negative results, indicating that many incorrect calls and missed variants. Sample C and D, although both have problems at the beginning (adapter & poly-G and low quality reads, respectively), after filtering, they recovered higher SNPs with the number close to sample A. However, they still carry some number of false positive results. Sample D or sample with low quality reads has pretty high false positive results.`

`Different mode of filtering process also impact in different results. Gentle filtering allows false positives decrease in sample B and sample D, but generally it increases the number of false negatives to all samples, indicating that more variants missed. Additionally, gentle filtering can also increase the precision or confidence of the results, although in sample D, we still see false positive. Meanwhile, strict filtering allows us to minimize the FP and precision, but also increase larger number of FN which means larger variants are missing. In this case, gentle filtering is a good idea, because it allows us to minimize the FP with not significant increase of FN, and we can still have higher precision.` 


> Pick **two false negatives** and **two false positives**, from any sample. For each, tell me the sample, tell me the chromosome and coordinate location, put in a screenshot of IGV or JBrowse, and explain the specific cause of the FN or FP call.

## False Positive 1
<img width="1920" height="930" alt="FP1" src="https://github.com/user-attachments/assets/e5e68f05-982e-4dc8-b386-eb653ebfc94a" />
This image shows FP from sample B at position NC_001136.10:139,214. Based on the truth file, no variant is found. However, we can see in the variant call file, there is variant T->A is shown with 3 sequences have T/T but if we zoom in to the sample B, apparently it has 66.7% of T and 33.3% of A. Thus, false positive happens.

## False Positive 2
<img width="1920" height="1006" alt="FP2" src="https://github.com/user-attachments/assets/95ff7431-75c1-45c9-8757-f9334dffa0b9" />
Another example of FP from sample B at position NC_001140.6:557,281. Based on the truth file, no variant is found but there is a variant G->C in the variant call file. Apparently, two samples in this site have G/G and one sample is unknown. Sample B shows C but with only 16.6% confidence. Thus, it should be filtered to avoid bias in the downstream analysis.

## False Negative 1
<img width="1920" height="995" alt="FN1" src="https://github.com/user-attachments/assets/27dfb829-23dc-4dc8-ac2b-880a69fbaed3" />
This image shows the FN from position NC_001133.9:164,538. Truth file shows a variant G->A but the variant call file does not show a record of this variant. 
## False Negative 2
<img width="1920" height="1004" alt="FN2" src="https://github.com/user-attachments/assets/e339c01f-2d0e-430d-8df0-a34a1aa0e89f" />
This image shows the FN from position NC_001133.9:160,949. Truth file also shows a variant G->A but the variant call file does not show a record of this variant.

[[AI Analysis - Pipeline Audit]]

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