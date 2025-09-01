# Project Title
`Apartment Rental Price Prediction Model`
`Owner: Sam`

`This program that prepares and processes a dataset apartments_for_rent_classified_100K.csv that contains information about apartments available for rent from www.archive.ics.uci.edu. The purpose of this program is to predict on apartment rental prices.`

## Repository Outline

1. apartments_for_rent_classified_100K.csv - Raw data from www.archive.ics.uci.edu
2. best_random_forest_model.pkl - Best random forest model
3. Apartment_Rental_Price_Prediction_Model_Sam_inf.ipynb - Notebook containing data inference
4. Apartment_Rental_Price_Prediction_Model_Sam.ipynb - Notebook containing data processing with python
5. README.md - Project overview explanation
6. url.txt - links for deployment and dataset
7. LICENSE - MIT license
8. deployment - contains files for deployment
   - eda.py - Huggingface EDA
   - prediction.py - Huggingface model inference
   - streamlit_app.py - Huggingface main home to access both eda.py & prediction.py
   - requirements.txt - libraries for open streamlit_app.py, eda.py, and prediction.py

## Problem Background
`Welcome to Rental Connect, a leading platform revolutionizing the apartment rental experience across the USA. At Rental Connect, we understand that finding the perfect home can be a complex journey, and our mission is to simplify it for both renters and property owners. We pride ourselves on offering a comprehensive and transparent service that ensures you find the ideal apartment that fits your lifestyle and budget.`

`To further enhance our services and provide valuable insights, Rental Connect is developing a sophisticated Machine Learning model using a regression-based algorithm to predict apartment rental prices. This model will leverage the extensive dataset of classified apartment listings to provide accurate and real-time price estimations.`

`Rental Connect aims to improve the accuracy and reliability of its apartment rental price estimations by developing and comparing different Machine Learning regression models. The goal is to predict apartment rental prices based on relevant features such as the number of bedrooms, bathrooms, square footage, amenities, and location information. By developing and evaluating models like K-Nearest Neighbors, Support Vector Regression, Decision Tree, Random Forest, and Gradient Boosting Regressor, Rental Connect seeks to identify the best performing model to provide accurate and real-time price estimations for its users and property owners.`

## Project Output
`The primary output of this project is a machine learning-based regression model that predicts apartment rental prices in the USA using features such as:`

 `- Property attributes (bedrooms, bathrooms, square footage, amenities)`

 `- Location data (neighborhood, city, state)`

 `- Other relevant factors (e.g., availability, listing age)`

## Data
`The dataset apartments_for_rent_classified_100K.csv contains information about apartments available for rent.`

`Overall, it has 14 categoricals Dtype and 8 numericals Dtype with 14 strings, 5 floats, and 3 integers. There are 11 columns with missing values:'bedrooms', 'bathrooms', 'price', 'latitude', 'longitude', 'amenities', 'pets_allowed', 'price_display', 'address', 'cityname', & 'state' columns`


## Method
`In this Apartment Rental Price Prediction project, We used a Random Forest Regression model, comparing both untuned (default parameters) and tuned (hyperparameter-optimized) versions. Other models were also in used KNN, SVM, Decision Tree, and Gradient Boosting Regressor.`

## Stacks
`I am using python on VS Code and Huggingface to visualize the data. I am also using libraries python: pandas, numpy, scipy, seaborn, matplotlib, Pipeline, RandomForestRegressor, etc.. to help me modelization, analyze and visualize the data.`

## Reference
`https://archive.ics.uci.edu/dataset/555/apartment+for+rent+classified - dataset`
`https://huggingface.co/spaces/Sam837/Milestone_2 - Huggingface`