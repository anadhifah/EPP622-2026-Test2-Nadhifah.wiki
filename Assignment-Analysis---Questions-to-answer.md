## Assignment Analysis - Questions to answer

Minimum one paragraph each.

> How did samples differ from each other in read count versus in read quality? Why does each matter for SNP calling?

`Both read count and read quality are important for SNP calling. Read count is how much reads that we have for each sample and this is important when we retrieve SNP, more counts provide more support for identifying genotypes. Meanwhile, read quality is also matter because it shows how confidence or reliable the sequencing is, minimizing the error. However, balance in both of them are the most important. High reads with high quality is the ideal condition so we can obtain stronger results. When we have sequence with high reads but poor quality, we will see the high false positive results. In contrast, when we have low coverage sequence but with high quality, it might still be a reliable result but also may be not sufficient.`

> What are the relative merits and drawbacks of filtering? Interpret the above chart in terms of the original quality issues, and how those yielded different outcomes. When is filtering a good idea vs when it is it a bad idea? Think specifically about false positives vs false negatives.
Filtering process can help us to 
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