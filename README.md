# 🎬 Movie Hit/Flop Prediction

An end-to-end Machine Learning project that predicts the commercial success of a movie based on various features like budget, genre, cast popularity, and more. This project implements a production-style ML pipeline with a Random Forest classifier and a real-time web interface.

## 📌 Project Overview
- **Duration:** Oct 2025 – Nov 2025
- **Goal:** Predict whether a movie will be a "Hit" or "Flop" using ensemble learning techniques.
- **Dataset:** Large-scale movie records (simulated in this repo as `data/movies_100k.csv`) containing categorical and numerical attributes.
- **Model:** Random Forest Classifier with hyperparameter tuning.

## 🚀 Key Features
- **Data Engineering:** 
  - Handling categorical variables (`Genre`) using Label Encoding.
  - Scaling numerical inputs (`Budget`, `Director Score`, etc.) using Standard Scaler.
- **Model Performance:** Compared models using:
  - Precision, Recall, F1-score
  - ROC-AUC (Area Under the Curve)
  - Handling class imbalance
- **Deployment:** 
  - Real-time inference via **Streamlit** web app.
  - Model serialization using **Joblib**.

## 🛠️ Tech Stack
- **Language:** Python
- **Machine Learning:** Scikit-Learn (Random Forest), NumPy, Pandas
- **Web Framework:** Streamlit
- **Tools:** Joblib (Serialization), Git

## 📂 Project Structure
```
.
├── app.py                  # Main Streamlit application
├── requirements.txt        # Python dependencies
├── data/
│   └── movies_100k.csv     # Dataset file
└── src/
    ├── __init__.py
    ├── model.py            # Model training and prediction logic
    └── preprocess.py       # Data preprocessing pipeline
```

## 🎮 How to Run

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd movie-prediction
   ```

2. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

3. **Run the application**
   ```bash
   streamlit run app.py
   ```

4. **Use the App**
   - Select the movie genre.
   - Adjust sliders for Budget, Director Score, Runtime, etc.
   - Click **"Predict Success"** to see if the movie is predicted to be a **Hit** or **Flop**.

## 📊 Input Features
The model uses the following features for prediction:
- **Genre:** (Action, Comedy, Drama, etc.)
- **Budget:** (in million $)
- **Director Score:** (0-10)
- **Runtime:** (in minutes)
- **Cast Popularity:** (0-100)
- **Release Month:** (1-12)
- **Marketing Spend:** (in million $)
- **Sequel Status:** (Yes/No)

## 📈 Model Details
The project utilizes a **Random Forest Classifier**, an ensemble learning method, chosen for its robustness against overfitting and ability to handle non-linear relationships. The pipeline includes:
- **Preprocessing:** Standardization and Encoding.
- **Training:** `src/model.py` handles the training routine.
- **Inference:** The model is saved as a `.pkl` file and loaded for real-time predictions.

---
*Created by Arya Sumant*
