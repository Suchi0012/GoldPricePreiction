# Gold Price Prediction 📈 (Random Forest)

This project predicts the **price of Gold (GLD)** using a **Random Forest Regressor** model trained on historical data.  
The dataset includes financial indicators such as:

- **SPX** – S&P 500 index price  
- **USO** – United States Oil Fund price  
- **SLV** – iShares Silver Trust price  
- **EUR/USD** – EUR/USD exchange rate  
- **GLD** – Gold price (target variable)

---

## 📂 Dataset

The dataset used is **`gld_price_data.csv`**, which contains historical daily data with the following columns:

- `Date` – Date of observation  
- `SPX` – S&P 500 index price  
- `GLD` – Gold price (Target variable)  
- `USO` – United States Oil Fund price  
- `SLV` – iShares Silver Trust price  
- `EUR/USD` – EUR/USD exchange rate  

---

## ⚙️ Project Workflow

1. **Importing Libraries** – Load necessary Python libraries  
2. **Data Collection & Processing** – Load dataset, check missing values, explore data  
3. **Correlation Analysis** – Use a heatmap to analyze feature correlation with Gold price  
4. **Splitting Data** – Separate features (X) and target (Y), then split into training & testing sets  
5. **Model Training** – Train a `RandomForestRegressor` on training data  
6. **Model Evaluation** – Use **R² score** and visualize **Actual vs Predicted** GLD prices  
7. **Feature Importance** – Analyze the most influential factors in predicting Gold price  

---

## 🛠 Requirements

Install the following libraries before running the project:

git clone https://github.com/your-username/gold-price-prediction.git
cd gold-price-prediction

gld_price_data.csv

python gold_price_prediction.py


```bash
pip install pandas numpy matplotlib seaborn scikit-learn joblib
