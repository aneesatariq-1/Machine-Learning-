# House Price Prediction (Machine Learning)

A **multiple linear regression** model that predicts house prices based on square footage, number of bedrooms, and house age — built with scikit-learn.

👤 **GitHub:** [aneesatariq-1](https://github.com/aneesatariq-1)

---

## ✨ Overview

This project trains a linear regression model on a synthetic dataset of 100 houses, then lets you interactively predict the price of a new house by entering its square footage, bedroom count, and age. The model is trained once and saved to disk, so predictions can be made instantly afterward without retraining.

**Features used:**
- `square_feet` — size of the house (800–3,500 sq ft)
- `bedrooms` — number of bedrooms (1–4)
- `age` — age of the house in years (0–50)

**Target:** `price` — estimated market price

## 🛠️ Built With

- Python
- [scikit-learn](https://scikit-learn.org/) (`LinearRegression`, `train_test_split`, evaluation metrics)
- [pandas](https://pandas.pydata.org/) / [NumPy](https://numpy.org/)
- [joblib](https://joblib.readthedocs.io/) for model persistence

## 📂 Project Structure

```
Machine-Learning/
├── house_price_model.py    # generates data, trains, evaluates, and saves the model
├── predict_price.py        # loads the saved model and predicts a price interactively
└── house_price_model.pkl   # pre-trained model (saved with joblib)
```

## 🚀 Getting Started

```bash
git clone https://github.com/aneesatariq-1/Machine-Learning-.git
cd Machine-Learning-

pip install pandas numpy scikit-learn joblib
```

### Train the model (optional — a trained model is already included)

```bash
python house_price_model.py
```

This generates a synthetic dataset, splits it 80/20 into train/test sets, fits a linear regression model, prints performance metrics (Mean Absolute Error, R² score) and the learned formula, and saves the model to `house_price_model.pkl`.

### Predict a price

```bash
python predict_price.py
```

You'll be prompted for square footage, bedrooms, and age, and the script will output an estimated price.

## 📈 Model Details

The model learns a formula of the form:

```
Price = intercept + (coef_sqft × square_feet) + (coef_bedrooms × bedrooms) + (coef_age × age)
```

Coefficients and performance metrics are printed each time `house_price_model.py` is run, since the synthetic training data is regenerated with a fixed random seed for reproducibility.

## ⚠️ Notes

- The training data is **synthetically generated**, not real housing market data, so predictions reflect the underlying synthetic formula rather than an actual real-estate market.
- Intended as a learning project demonstrating the ML workflow: data generation → train/test split → model training → evaluation → persistence → inference.

---

© 2026 Aneesa Tariq. All rights reserved.
