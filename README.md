# PROJECT_BREAK_ML
Clinical Trial Completion Prediction using Machine Learning 
Clinical Trial Completion Prediction using Machine Learning
Project Overview

Clinical trials are a critical phase in the development of new medical treatments, but they are also extremely costly and time-consuming. A significant proportion of trials terminate prematurely, leading to financial losses and delays in drug development.

The goal of this project is to analyze historical clinical trial data and develop a Machine Learning model capable of predicting whether a clinical trial will be completed or terminated early.

By identifying patterns in historical data, the model aims to estimate the probability of trial completion based on key study characteristics.

Dataset

The dataset contains information on approximately 1300 clinical trials obtained from publicly available registries.

Main variables used in the analysis include:

Study Status – final status of the clinical trial

Phases – phase of the clinical study

Enrollment – number of participants

Study Type – type of clinical study

These variables describe important aspects of the design of clinical trials and may influence their probability of completion.

Business Problem

Clinical trials represent one of the most expensive stages in pharmaceutical research.

If a trial is terminated prematurely, the resources invested in it may be lost.

A predictive model capable of estimating the likelihood of trial completion could help:

identify higher-risk studies

improve planning of clinical trials

support decision-making in pharmaceutical research

Exploratory Data Analysis (EDA)

The exploratory analysis revealed several relevant patterns in the dataset.

Dataset distribution

Out of approximately 1300 clinical trials:

550 trials were completed

173 trials were terminated prematurely

This confirms that premature termination of clinical trials is a significant issue.

Enrollment distribution

Statistical analysis of the number of participants showed:

Mean enrollment: 305 participants

Median enrollment: 68 participants

The large difference between the mean and median indicates a right-skewed distribution, meaning that most trials involve relatively few participants while a small number of large trials increase the average.

Outliers

A boxplot analysis revealed the presence of extreme outliers, with some trials including more than 30,000 participants. These correspond to large multicenter clinical studies.

Relationship between enrollment and trial outcome

Trials that were completed had an average of 302 participants, while trials that were terminated early had approximately 128 participants.

This suggests that larger trials may have a higher probability of being successfully completed, possibly due to greater resources or better planning.

Machine Learning Approach

The machine learning pipeline follows these steps:

Data preprocessing

Target variable creation

Train-test split

Model training

Model evaluation

Target variable

A binary classification problem was defined:

Completed trials → 1
Terminated / Withdrawn trials → 0
Train-test split

The dataset was divided into:

80% training data

20% test data

The training set is used to train the model, while the test set evaluates the model's ability to generalize to unseen data.

Models Used
Baseline model

Logistic Regression

A logistic regression model was used as a baseline because it is simple, interpretable and commonly used for classification problems.

Final model

Random Forest

Random Forest is an ensemble method based on multiple decision trees.

Each tree learns patterns from different subsets of the data, and the final prediction is obtained by combining the predictions of all trees.

This approach allows the model to capture more complex relationships between variables compared to linear models.

Model Evaluation

The model was evaluated using:

Classification report

Confusion matrix

ROC Curve

The ROC Curve measures the model's ability to distinguish between completed and prematurely terminated trials.

A model with no predictive power would produce a diagonal line.

In our results, the ROC curve lies above this diagonal, indicating that the model successfully captures meaningful patterns in the data.
