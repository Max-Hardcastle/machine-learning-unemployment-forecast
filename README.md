\# UK Unemployment Forecasting with Machine Learning During Economic Shocks

\## Overview

This repository contains the code for an MSc Independent Research Project that trains, tests and evaluates three machine learning models. The performance of Elastic Net, XGBoost, and an Artificial Neural Network is compared when forecasting UK unemployment during economic shocks.

\## Motivation and findings

The project trained models on data from a stable economic period, and tested them on data from volatile periods, allowing an assessment of generalisability.

Findings show that none of the models could accurately forecast unemployment during volatile periods when volatility was absent from the training data.

\## Example output

The figure below shows actual versus predicted UK unemployment rates during the two volatile test periods.

![Actual vs predicted unemployment rates](actual_vs_predicted.png)


\## Setup Instructions

This project requires:

* Python 3.10+
* pandas
* numpy
* xgboost
* matplotlib
* scikit-learn
* openpyxl

\## How to Run

This project is designed to be run via Jupyter Notebook rather than the command line.

1. Open Jupyter Notebook.
2. Open the notebook 'run\_all.ipynb' located in the notebooks folder.
3. Run all cells to execute the full workflow:

* The first notebook prepares and saves processed data into the '/data/processed' folder.
* The second notebook loads that data, trains models, tests models, and saves outputs to the 'outputs' folder.

\## Outputs

After running, the following files will be generated in the 'outputs' folder:

* actual\_forecast\_comp\_test1.xlsx

(A comparison between actual and forecasted unemployment rates for Test Set 1)

* actual\_forecast\_comp\_test2.xlsx

(A comparison between actual and forecasted unemployment rates for Test Set 2)

* actual\_forecast\_comp\_training.xlsx

(A comparison between actual and forecasted unemployment rates for the Training Set)

* graph\_test1.png

(A line graph of actual and forecasted unemployment rates for Test Set 1)

* graph\_test2.png

(A line graph of actual and forecasted unemployment rates for Test Set 2)

* graph\_training.png

(A line graph of actual and forecasted unemployment rates for the Training Set)

* performance\_metrics\_ann.xlsx

(Performance metric results for ANN model)

* performance\_metrics\_elastic\_net.xlsx

(Performance metric results for Elastic Net model)

* performance\_metrics\_xgboost.xlsx

(Performance metric results for XGBoost model)

These outputs were used to compare model performance across stable and volatile economic periods.

Note - despite using a consistent random\_state variable, model outputs may vary slightly across executions due to the non-deterministic nature of certain models.

