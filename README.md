# Cricket Win Probability Prediction

## Project Overview
Predict the probability of winning an IPL cricket match using ball-by-ball match data and machine learning.

## Dataset
- Source: Cricsheet IPL ball-by-ball data
- Matches: 1226
- Deliveries: 291,825

## Project Structure

01_data_exploration.ipynb
02_build_master_dataset.ipynb
03_modeling_and_evaluation.ipynb

## Current Results

Logistic Regression
- Accuracy: 0.6246
- ROC-AUC: 0.6831

XGBoost
- Accuracy: 0.6180
- ROC-AUC: 0.6726

## Future Work

- Chase context features
- Player strength features
- Probability calibration
- Real-time prediction pipeline
- Computer vision integration