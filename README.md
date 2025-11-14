# 🏠 Dragon Real Estate - Housing Price Predictor

This project is a machine learning solution to predict housing prices using the Boston Housing dataset. The model is trained and deployed using a Jupyter Notebook and includes a saved model file for future predictions.

## 📁 Project Structure

```
├── Dragon Real Estate .ipynb     # Main notebook with full workflow
├── data.csv                      # Dataset used (cleaned or raw)
├── housing.data                  # Original Boston Housing dataset
├── housing.names                 # Description of dataset attributes
├── Dragon.joblib                 # Trained model saved using joblib
└── README.md                     # Project overview (you are here)
```

## 📊 Dataset

The dataset includes housing data from various neighborhoods in Boston. Attributes include:

- CRIM: Crime rate
- ZN: Proportion of residential land zoned
- INDUS: Non-retail business acres
- CHAS: Charles River dummy variable
- NOX: Nitric oxides concentration
- RM: Average number of rooms per dwelling
- AGE: Proportion of owner-occupied units built before 1940
- DIS: Distances to employment centers
- RAD: Index of accessibility to highways
- TAX: Property tax rate
- PTRATIO: Pupil-teacher ratio
- LSTAT: % lower status population
- MEDV: Median value of owner-occupied homes (target)

More details can be found in the `housing.names` file.

## ⚙️ Features

- 📦 Data loading and preprocessing (handling missing values, feature scaling)
- 📈 Model training (Linear Regression or other)
- 🧠 Model evaluation
- 💾 Model saving with `joblib`
- 🧪 Test predictions

## 🚀 How to Run

1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/dragon-real-estate.git
   cd dragon-real-estate
   ```

2. Install dependencies (recommended: use a virtual environment):
   ```bash
   pip install -r requirements.txt
   ```

3. Run the Jupyter Notebook:
   ```bash
   jupyter notebook "Dragon Real Estate .ipynb"
   ```

4. To use the saved model:
   ```python
   import joblib
   model = joblib.load("Dragon.joblib")
   prediction = model.predict(your_data)
   ```

## 🛠 Requirements

- Python 3.8+
- NumPy
- Pandas
- Scikit-learn
- Jupyter Notebook
- Joblib

> Add a `requirements.txt` file using:  
> `pip freeze > requirements.txt`

## 📜 License

This project is for educational purposes only. Feel free to modify and use it for your own learning!

## 🙌 Acknowledgements

- [Scikit-Learn Documentation](https://scikit-learn.org/)
- [UCI Machine Learning Repository - Boston Housing](https://archive.ics.uci.edu/ml/datasets/Housing)
