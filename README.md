# 📈 Online News Popularity Prediction

## 📝 Overview

This project is a comprehensive machine learning endeavor focused on predicting the popularity of online news articles. Popularity is measured by the number of shares an article receives. Using a dataset from Mashable, this project explores various regression models to accurately forecast article engagement. The entire workflow, from data exploration and cleaning to feature engineering and model evaluation, is documented in the `news_popularity_prediction.ipynb` notebook.

---

## 📊 Dataset

The project utilizes the **Online News Popularity Data Set** from the UCI Machine Learning Repository, which is also available on [Kaggle](https://www.kaggle.com/datasets/srikaranelakurthy/online-news-popularity).

The dataset consists of 39,644 articles and 61 features, including:
- **Content Features**: Number of words, number of images/videos, average word length.
- **Topical Features**: Binary flags for different news categories (e.g., lifestyle, technology, business).
- **Temporal Features**: Day of the week the article was published.
- **Target Variable**: `shares` (the number of shares in social media).

---

## 🛠️ Project Workflow

The project follows a standard machine learning pipeline:

### 1. **Exploratory Data Analysis (EDA)**
- Loaded the dataset and performed an initial inspection of its structure and features.
- Analyzed the distribution of the target variable (`shares`) and applied a logarithmic transformation (`log(shares)`) to handle its right-skewed nature, which helps in stabilizing variance and improving model performance.
- Investigated correlations between different features and the target variable.

### 2. **Data Preprocessing and Feature Engineering**
- **Outlier Removal**: Identified and removed outliers based on the number of words in the content to create a more robust training set.
- **Feature Selection**: Selected the most relevant features for the regression task based on insights from EDA. Dropped non-predictive columns like the URL.
- **Data Splitting**: Split the data into training (80%) and testing (20%) sets.
- **Standardization**: Applied `StandardScaler` to scale numerical features, ensuring that all features contribute equally to the model's training.

### 3. **Model Training and Evaluation**
Several regression models were trained and evaluated to find the best predictor for news popularity:

- **Linear Regression**: A baseline model to establish initial performance.
- **Ridge Regression**: A regularized linear model to handle potential multicollinearity.
- **Lasso Regression**: Another regularized model that can also perform feature selection.
- **ElasticNet**: A combination of Ridge and Lasso regularization.

The models were evaluated using the following metrics:
- **Mean Absolute Error (MAE)**
- **Mean Squared Error (MSE)**
- **R-squared ($R^2$) Score**

---

## 🚀 Results

The performance of the models on the test set was compared to determine the most effective approach. The results highlighted the effectiveness of regularized models in this prediction task.

*(شما می‌توانید در اینجا خلاصه‌ای از بهترین نتایج یا مدلی که بهترین عملکرد را داشت اضافه کنید.)*

---

## 💻 Technologies Used

- Python 3
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## ⚙️ How to Run

1.  Clone this repository to your local machine:
    ```bash
    git clone [https://github.com/arsalankhd/Online-News-Popularity-Prediction.git](https://github.com/arsalankhd/Online-News-Popularity-Prediction.git)
    ```
2.  Navigate to the project directory:
    ```bash
    cd Online-News-Popularity-Prediction
    ```
3.  Ensure you have the required libraries installed:
    ```bash
    pip install pandas numpy scikit-learn matplotlib seaborn jupyterlab
    ```
4.  Open the `news_popularity_prediction.ipynb` file in Jupyter Notebook or JupyterLab.
