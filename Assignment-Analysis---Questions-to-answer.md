## Assignment Analysis - Questions to answer

Minimum one paragraph each.

> How did samples differ from each other in read count versus in read quality? Why does each matter for SNP calling?

`Both read count and read quality are important for SNP calling. Read count is how much reads that we have for each sample and this is important when we retrieve SNP, more counts provide more support for identifying genotypes. Meanwhile, read quality is also matter because it shows how confidence or reliable the sequencing is, minimizing the error. However, balance in both of them are the most important. High reads with high quality is the ideal condition so we can obtain stronger results. When we have sequence with high reads but poor quality, we will see the high false positive results. In contrast, when we have low coverage sequence but with high quality, it might still be a reliable result but also may be not sufficient.`

> What are the relative merits and drawbacks of filtering? Interpret the above chart in terms of the original quality issues, and how those yielded different outcomes. When is filtering a good idea vs when it is it a bad idea? Think specifically about false positives vs false negatives.

`Generally, sequences with good number of coverage and good quality (sample A) yielded more SNPs than sample with low coverage (sample B). Sample B with the lowest coverage among all samples, has highest both false positive and false negative results, indicating that many incorrect calls and missed variants. Sample C and D, although both have problems at the beginning (adapter & poly-G and low quality reads, respectively), after filtering, they recovered higher SNPs with the number close to sample A. However, they still carry some number of false positive results. Sample D or sample with low quality reads has pretty high false positive results.`

`Different mode of filtering process also impact in different results. Gentle filtering allows false positives decrease in sample B and sample D, but generally it increases the number of false negatives to all samples, indicating that more variants missed. Additionally, gentle filtering can also increase the precision or confidence of the results, although in sample D, we still see false positive. Meanwhile, strict filtering allows us to minimize the FP and precision, but also increase larger number of FN which means larger variants are missing. In this case, gentle filtering is a good idea, because it allows us to minimize the FP with not significant increase of FN, and we can still have higher precision.` 


> Pick **two false negatives** and **two false positives**, from any sample. For each, tell me the sample, tell me the chromosome and coordinate location, put in a screenshot of IGV or JBrowse, and explain the specific cause of the FN or FP call.
<img width="1920" height="1140" alt="FP1" src="https://github.com/user-attachments/assets/a232b8b8-99a8-4053-9044-73b175861cb0" />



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