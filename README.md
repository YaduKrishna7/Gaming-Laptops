# Gaming Laptop Price Prediction (Machine Learning)

## Author

**Yadu Krishna*

## Project Overview

This project focuses on analyzing and predicting gaming laptop prices using Machine Learning techniques. The dataset contains information about gaming laptops such as brand, price, reviews, ratings, discounts, and product descriptions.

The goal of this project is to clean the dataset, preprocess the data, train a machine learning model, and evaluate the prediction accuracy.

## Dataset

Dataset used in this project: **Gaming Laptops 2026**

Source: Kaggle

The dataset includes the following features:

* title
* brand
* price
* list_price
* discount_pct
* price_currency
* stars
* reviews_count
* breadCrumbs
* description

## Technologies Used

* Python
* Pandas
* NumPy
* Scikit-learn
* Jupyter Notebook / Kaggle Notebook

## Machine Learning Model

The model used for prediction:

**Random Forest Regressor**

Random Forest is an ensemble learning algorithm that combines multiple decision trees to improve prediction accuracy.

## Project Workflow

1. Data Loading
   The dataset was loaded using Pandas.

2. Data Cleaning

   * Removed duplicate records
   * Handled missing values

3. Data Preprocessing

   * Converted categorical data into numeric format using Label Encoding
   * Feature scaling using StandardScaler

4. Model Training
   The dataset was split into training and testing sets using train_test_split.

5. Prediction
   The Random Forest model was trained on the training data and used to predict laptop prices.

6. Model Evaluation
   The model performance was evaluated using:

   * R² Score (Accuracy)
   * Mean Absolute Error (MAE)

## Model Performance

Example output:

Model Accuracy (R² Score): **~0.90 – 0.95**

This indicates that the model explains about **90–95% of the variance in laptop price prediction**.

## Project Structure

```
gaming-laptop-price-prediction
│
├── dataset
│   └── gaming_laptops_2026_q1.csv
│
├── notebook
│   └── laptop_price_prediction.ipynb
│
├── README.md
```

## How to Run the Project

1. Clone the repository

```
git clone https://github.com/yourusername/gaming-laptop-price-prediction.git
```

2. Install required libraries

```
pip install pandas numpy scikit-learn
```

3. Run the notebook

```
jupyter notebook
```

Open the notebook and run all cells.

## Future Improvements

* Use advanced models like XGBoost or Gradient Boosting
* Perform feature engineering
* Add visualization and exploratory data analysis (EDA)
* Deploy the model using a web application

## Conclusion

This project demonstrates how machine learning can be used to analyze product datasets and predict prices accurately. The Random Forest model achieved strong performance, making it useful for price prediction tasks in e-commerce datasets.

## License

This project is for educational purposes.
