Most real-world clinical datasets are **incomplete** and contain **missing values**. 

This happens for several reasons: 

* Subjects missing their appointments 
* Subjects dropping out of study / lost to follow-up
* Technical issues with the collection of biomaterial (too little blood drawn)
* Technical issues with sample processing and data acquisition 

When a dataset contains missing values, we have two choices: 

* Drop the data point from the study. This results in the reduced number of data points in the analysis and further limits our statistical power. This is the most commonly used approach. 
* Impute a missing value with the most likely value, by extrapolating the existing data. This approach is dangerous and may result in spurious correlations. 