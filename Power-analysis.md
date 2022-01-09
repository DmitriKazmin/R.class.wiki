The key question in clinical studies is how many subjects we need to recruit to achieve the desired **statistical power**. 

Statistical power is defined as the probability of avoiding the type II error (making a false negative call when there is, in fact, a significant effect). 

_Power = 1 -  Pr(Type II error)_

Statistical power is related to the sample size, effect size and alpha level through a formula. 

Effect size is the magnitude of change that we want to detect. For instance, in the gene expression studies, we can postulate _a priori_ that we aim at detecting genes that change their expression by at least 50% relative to the baseline. 

Alpha level refers to the desired probability of making a type I error (detecting a false positive). Typically we set alpha at 0.05, although, when dealing with high throughput datasets, we need to consider the need for adjustment for multiple testing, so our real alpha level should be substantially smaller than 0.05. 

More information on statistical power can be found [here](https://en.wikipedia.org/wiki/Power_of_a_test). 