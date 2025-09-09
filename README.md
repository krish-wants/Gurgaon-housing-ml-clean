#  Gurgaon Housing Price Prediction

This project predicts **housing prices** for properties in Gurgaon using machine learning.  
It demonstrates data preprocessing, feature engineering, and model evaluation using **Python, Pandas, NumPy, and scikit-learn**.

---

##  Project Structure

gurgaon-housing-ml/
├── main.py # ML pipeline script
├── housing.csv # Dataset
├── requirements.txt # Python dependencies
├── README.md


---

##  Project Overview

The goal of this project is to predict the **median house value** using the available features. The project covers:

1. **Data Loading**  
   - Loaded the dataset using `pandas`.
   
2. **Exploratory Data Analysis (EDA)**  
   - Checked missing values, feature types, and distributions.  

3. **Stratified Sampling**  
   - Created stratified train/test sets based on income category to maintain representative distribution.

4. **Feature Engineering**  
   - Created new features as needed (optional depending on dataset).  
   - Handled categorical features (`ocean_proximity`) with One-Hot Encoding.  

5. **Data Preprocessing Pipelines**  
   - Numerical features: Imputation of missing values + StandardScaler.  
   - Categorical features: OneHotEncoder.  
   - Combined with `ColumnTransformer`.

6. **Model Training**  
   - Trained multiple models:  
     - Linear Regression  
     - Decision Tree Regression  
   - Evaluated using **Root Mean Squared Error (RMSE)**.

7. **Evaluation**  
   - RMSE calculated for each model to compare performance.  

---

##  Technologies & Libraries

- Python 3.x  
- Pandas  
- NumPy  
- scikit-learn  
- Jupyter Notebook / VS Code  

---

##  How to Run

1. Clone the repository:
```bash
git clone https://github.com/<your-username>/gurgaon-housing-ml-clean.git
pip install -r requirements.txt
python main.py
📌 Key Takeaways

Proper data preprocessing pipelines improve model reliability.

Stratified sampling ensures fair train/test splits for skewed features.

One-Hot Encoding is essential for categorical variables in ML models.

## Author
## Krish Tyagi – Aspiring Data Scientist
