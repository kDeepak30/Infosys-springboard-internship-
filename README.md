
# 🏏 AI-Based Cricket Player Performance Prediction (IPL)

## 📌 Project Overview
Cricket generates massive volumes of player and match data, yet many decisions are still based on intuition and basic averages.  
This project applies **Artificial Intelligence and Machine Learning** to historical **IPL ball-by-ball data** to predict **individual player performance** (runs for batsmen and wickets for bowlers) in upcoming matches.

The system enables **data-driven decision making** for analysts, coaches, and fantasy cricket enthusiasts.

---

## 🎯 Objectives
- Collect and preprocess IPL historical data
- Engineer meaningful cricket-specific features
- Train and evaluate ML models for performance prediction
- Interpret predictions using explainable AI techniques
- Deploy an interactive prediction dashboard

---

## 📂 Project Scope
- **Format:** Indian Premier League (IPL – T20)
- **Dataset:** Ball-by-ball and match summary data (2008–latest)
- **Predictions:**
  - Runs scored by a batsman
  - Wickets taken by a bowler
- **Out of Scope:**
  - ODI/Test matches
  - Injury prediction
  - Live match win probability

---

## 🧠 System Architecture
1. **Data Ingestion & Preprocessing**
   - Data collected from Kaggle IPL datasets
   - Cleaning, normalization, and handling missing values
2. **Feature Engineering**
   - Recent form (rolling averages)
   - Venue-specific performance
   - Opponent strength
   - Career statistics
3. **Model Training & Evaluation**
   - Baseline rolling average model
   - Random Forest, XGBoost, LightGBM
   - Evaluation using RMSE, MAE, R²
4. **Model Explainability**
   - SHAP for feature importance and interpretability
5. **Deployment**
   - Streamlit dashboard for interactive predictions

---

## 🛠️ Technology Stack
- **Language:** Python 3.x
- **Data Processing:** pandas, numpy
- **Visualization:** matplotlib, seaborn, plotly
- **Machine Learning:** scikit-learn, XGBoost, LightGBM
- **Explainability:** SHAP
- **Deployment:** Streamlit
- **Version Control:** Git & GitHub

---

## 📊 Models Used
- Baseline (Rolling Average)
- Random Forest Regressor
- XGBoost Regressor
- LightGBM Regressor

---

## 📈 Evaluation Metrics
- RMSE (Root Mean Squared Error)
- MAE (Mean Absolute Error)
- R² Score

---

## 🖥️ Dashboard Features
- Player selection
- Opponent and venue selection
- Performance prediction output
- Form trend visualization
- SHAP-based feature importance

---

## 📁 Project Structure
```
├── data/
│   ├── raw/
│   ├── processed/
├── notebooks/
│   ├── 01_EDA.ipynb
│   ├── 02_FeatureEngineering.ipynb
│   ├── 03_ModelTraining.ipynb
├── models/
│   ├── best_model.joblib
│   ├── feature_pipeline.pkl
├── streamlit_app.py
├── requirements.txt
├── README.md
```

---

## 🚀 How to Run the Project
1. Clone the repository  
   ```bash
   git clone https://github.com/your-username/cricket-performance-prediction.git
   ```
2. Install dependencies  
   ```bash
   pip install -r requirements.txt
   ```
3. Run the Streamlit app  
   ```bash
   streamlit run streamlit_app.py
   ```

---

## 📌 Key Learnings
- Real-world data preprocessing
- Feature engineering using domain knowledge
- Model training and evaluation
- Explainable AI using SHAP
- End-to-end ML deployment

---

## 🔮 Future Enhancements
- Add pitch and weather data
- Extend to ODI and Test formats
- Improve predictions for new players
- Team-level performance prediction

---

## 👤 Author
**Deepak Chary**  
Computer Science Engineering  
AI / Machine Learning Enthusiast

---

## ⭐ Acknowledgements
- Kaggle IPL Dataset
- Open-source Machine Learning community
