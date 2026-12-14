# Machine Learning with Orange

Visual machine-learning pipelines for tabular and image data, built in Orange Data Mining.

## Overview

The final project for the Computer Applications course at MIU (2024/2025), built by Zeiad Ahmed, Farah Ahmed and Menna Diaa.

The main pipeline predicts loan approval from a credit-risk dataset with 14 columns, from age and income to credit score and past defaults. The source dataset on Kaggle has about 45,000 rows. We cut it down in Excel to about 1,500 rows, keeping the two classes close to even (the included file has 775 rejected and 724 approved cases). The pipeline goes from the raw CSV to five trained models, then to predictions on new applicants.

A second pipeline does the same with images: five sports from a 100-sport image dataset, about 100 photos each, turned into feature vectors and classified.

In both cases the analysis, the modelling and the prediction live in separate workflow files, so each step can be opened and rerun on its own.

## Technical deep dive

**Look at the data first.** The analysis workflow runs Distributions, Feature Statistics, Correlations and FreeViz over the CSV to check the class split, missing values, and which columns move with the target before any model sees it.

**Clean, then split.** The modelling workflow passes the data through Impute, Preprocess (normalise to [0, 1]) and Outliers before a Data Sampler makes an 80/20 train/test split.

**Five models side by side.** kNN, Stochastic Gradient Descent, Naive Bayes, Logistic Regression and Random Forest all feed one Test and Score widget, with a Confusion Matrix for each. The model with the highest classification accuracy goes on to Predictions and Save Model.

**Images through embeddings.** The image workflow imports the photos, turns each one into a feature vector with Image Embedding, and trains SVM, kNN, Naive Bayes and SGD on those vectors, with the same Test and Score and Save Model steps as the tabular pipeline.

**Prediction kept apart from training.** Each pipeline has its own prediction workflow that loads the saved model and scores data it has never seen: a small held-out CSV of new applicants, and unseen sports photos shown in an Image Grid.

## Features

- Two pipelines: loan-approval CSV data and sports images
- Data exploration before modelling
- Cleaning stage: impute, normalise, remove outliers
- Five models compared on the tabular data, four on the images
- Saved models reloaded by separate prediction workflows
- Excel data preparation, a written report and a presentation

## Tech

Orange Data Mining · kNN · Random Forest · Logistic Regression · Naive Bayes · SGD · SVM · Image Embedding · Microsoft Excel

## At a glance

- About 1,500 rows, 14 columns
- 5 models compared on tabular data, 4 on images
- 5 Orange workflows

## How to run

Install [Orange](https://orangedatamining.com/) and open any `.ows` file. Image Embedding and Image Grid come from the Image Analytics add-on (Options → Add-ons).

The workflows point at file paths on the machine they were built on, so re-select the CSV or image folder in the import widget the first time you open each one. The sports photos are not included in this repo. Download them from the Kaggle dataset linked below.

## Repo contents

- `Orange Workflow Files/CSV Dataset/`: analysis, modelling and prediction workflows, plus the saved model
- `Orange Workflow Files/Image Dataset/`: image training and prediction workflows, plus the saved model
- `Microsoft Excel/`: the trimmed training dataset and the held-out test rows
- `Microsoft Word/Final Report.docx`: the written report
- `Microsoft Powerpoint/Presentation.pptx`: the presentation

## Data sources

- [Loan Approval Classification Data](https://www.kaggle.com/datasets/taweilo/loan-approval-classification-data) on Kaggle
- [Sports Classification](https://www.kaggle.com/datasets/gpiosenka/sports-classification) on Kaggle

---

Part of [Zeiad Abogebba's portfolio](https://github.com/zeiadabogebba). The full write-up is on the portfolio site.
