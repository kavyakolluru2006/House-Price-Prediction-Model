# House Price Prediction Model

## Project Overview
This project uses Machine Learning to predict house prices based on various housing features. A Linear Regression model is trained on a housing dataset to predict prices and evaluate model performance.

## Objective
- Train a Linear Regression model.
- Predict house prices.
- Evaluate the model using R² Score.
- Visualize actual prices vs predicted prices.

## Technologies Used
- Python
- Pandas
- Matplotlib
- Scikit-learn
- Google Colab

## Dataset
The dataset is obtained from the Kaggle House Prices dataset.

It contains various house-related features such as:
- Lot Area
- Overall Quality
- Living Area
- Garage Area
- Year Built
- Bedroom Count
- Other numerical housing features

**Target Variable:** `SalePrice`

## Algorithm
### Linear Regression
Linear Regression is a supervised machine learning algorithm used to predict continuous numerical values. It learns the relationship between input features and house prices.

## Project Workflow
1. Import required libraries.
2. Upload and load the CSV dataset.
3. Select numerical features.
4. Handle missing values.
5. Split the dataset into training and testing data.
6. Train the Linear Regression model.
7. Predict house prices.
8. Evaluate the model using R² Score.
9. Plot actual vs predicted prices.

## Evaluation Metric
### R² Score
R² Score measures how well the model explains the variation in house prices. A score closer to 1 indicates a better fit to the test data.

## Visualization
A scatter plot is used to compare actual house prices with predicted house prices.

- X-axis: Actual House Prices
- Y-axis: Predicted House Prices

## How to Run the Project
1. Open Google Colab.
2. Upload the project notebook or create a new notebook.
3. Run the code cells.
4. Upload the housing CSV dataset when prompted.
5. View the model evaluation results and graph.

## Output
- Predicted house prices
- Actual vs predicted price comparison
- R² Score
- Scatter plot visualization

## Conclusion
The project demonstrates how Linear Regression can be used to predict house prices using housing data. The model is trained and evaluated using a test dataset, and the results are visualized to understand prediction performance.

