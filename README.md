# House Price Prediction Using Machine Learning: A Case Study of Melbourne Housing Market

### Project Overview

This project was developed as part of CA2 for the Data Analytics module.

The project investigates residential property price prediction using machine learning and follows the CRISP-DM methodology.

### Research Question

How accurately can residential property prices in Melbourne be predicted using property characteristics, and does Random Forest Regression outperform Linear Regression?

### Dataset
- Dataset: Melbourne Housing Market
- Source: OpenML
- Observations: 13,580
- Period: January 2016 - September 2017

### Methodology

The project follows the six phase of CRISP-DM:
- Business Understanding
- Data Understanding
- Data Preparation
- Modelling
- Evaluation
- Deployment

### Machine Learning Models
- Linear Regression (comparative baseline)
- Random Forest Regressor
- Random Forest Regressor with hyperparameter tuning using GridSearchCV

An 80/20 train-test split was used with a random state of 42.

### Limitations
- Historical housing market data
- Missing values in several property characteristics
