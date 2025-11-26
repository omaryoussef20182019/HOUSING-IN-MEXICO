# Mexico City Apartment Price Prediction

## Project Overview

This project is an end-to-end machine learning solution designed to **predict the sale price of apartments in Mexico City**. It utilizes a supervised learning approach, specifically **Ridge Regression**, to model the relationship between apartment features (such as size, location coordinates, and borough) and their selling price.

## Repository Contents

* **`HOUSING IN MEXICO (2).ipynb`**: The main Jupyter Notebook containing all steps of the project: data wrangling, exploratory data analysis (EDA), feature engineering, model training using a pipeline, model evaluation, and a final prediction function.
* **`mexico-city-real-estate-data.csv`** (Assumed): The dataset containing real estate listings used for training the model.

## Methodology

### Data Wrangling and EDA
The analysis begins with a custom `wrangle` function designed to clean the real estate data, focusing on:
1.  Reading the data safely.
2.  Filtering the dataset to include only apartment listings in Mexico City.
3.  Cleaning and standardizing feature names.
4.  Initial exploration of key features like `'surface_covered_in_m2'`, `'lat'`, `'lon'`, and `'borough'`.

### Modeling Pipeline
A robust Scikit-learn pipeline was constructed to ensure consistent data preparation and modeling:
1.  **Feature Selection:** Using `'surface_covered_in_m2'`, `'lat'`, `'lon'`, and `'borough'` as features to predict `'price'`.
2.  **Pipeline Steps:**
    * **OneHotEncoder:** To transform the categorical feature `'borough'` into numerical columns.
    * **SimpleImputer:** To handle any potential missing values.
    * **Ridge Regression:** The final linear model used for prediction, chosen for its ability to handle collinear features.

### Evaluation and Prediction
* The model was evaluated using the **Mean Absolute Error (MAE)** to quantify prediction accuracy.
* The trained model's intercept and coefficients were extracted to derive a linear equation for interpreting the feature importance.
* A user-friendly function, `make_prediction(area, lat, lon, borough)`, was created to predict prices based on user input.

## Key Technologies and Libraries

* **Python**
* **pandas**: For data manipulation and the `wrangle` function.
* **scikit-learn (sklearn)**: For building the pipeline, including `Ridge`, `OneHotEncoder`, `SimpleImputer`, and calculating `mean_absolute_error`.
* **category\_encoders**: For specialized categorical encoding within the pipeline.
* **plotly.express** and **seaborn/matplotlib**: For data visualization (scatter plots, heatmaps, etc.).

## Results

* **Model Performance (MAE):** [Insert your specific MAE value here]
* **Prediction Equation:** The coefficients were used to generate a clear, interpretable equation for the predicted price.
* The final `make_prediction` function is ready to use for new apartment listings.
