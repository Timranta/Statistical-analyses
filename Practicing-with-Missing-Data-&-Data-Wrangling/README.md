Practicing with Missing Data & Data Wrangling

This branch contains five assignments related to missing data, imputation methods and data wrangling. The exercises use several datasets to explore missingness, identify possible patterns and practise different approaches to handling missing values.

The analyses were carried out in R using packages such as mice, VIM, visdat and ggplot2.


Assignment 1 – Practicing with FIML

Practicing with Full Information Maximum Likelihood (FIML) using the Air Quality and EVS/WVS datasets.

The work includes descriptive analyses and attempts to locate missing values and identify possible patterns of missingness in the datasets.


Assignment 2 – Visualizing Missing Data

Trying different ways of visualizing missing data using the visdat, ggplot2 and VIM packages.

The exercises use several datasets of different sizes. The visualizations are used to examine the distribution of missing values and to look for possible patterns in the missingness.


Assignment 3 – Different Methods for Handling Missing Data

Practicing with different methods for handling missing data, including:

Listwise deletion (complete-case analysis) and pairwise deletion (available-case analysis).

Mean and mode imputation.

Regression imputation.

Single imputation.

The aim is to try different approaches and consider which methods might be suitable for different missing data mechanisms (MCAR, MAR and MNAR).


Assignment 4 – Multiple Imputation with MICE

Practicing with multiple imputation using the mice package.

The work includes examining possible patterns of missingness and trying to find suitable imputation methods. Linear regression models are then fitted using multiply imputed data and compared with models fitted without handling the missing data.

The results of the models are compared to examine how the imputation affects the analysis.


Assignment 5 – Data Wrangling and Missing Data Methods

Practicing with variable recoding and data wrangling, alongside different methods for handling missing data.

The methods include listwise deletion, FIML (Full Information Maximum Likelihood) and the Expectation-Maximization (EM) algorithm.

Correlation matrices are created using datasets with different proportions of missing values (20%, 40%, etc.). Finally, boxplots are used to visualize the results after applying the EM algorithm.
