# 🌍 Climate Change Modeling Project

## 📌 Overview
This project analyzes climate change data from NASA's Climate Change Facebook page and models **social engagement metrics** (likes, comments) using **machine learning**.  
It performs **Exploratory Data Analysis (EDA)**, visualizes trends, trains a **Random Forest Regressor**, and generates predictions.  

The aim is to understand patterns in climate change discussions and predict user engagement levels.


## 📂 Project Structure
climate_change_modeling_project/
├── data/ # Raw and processed datasets
├── notebooks/ # Jupyter notebooks for analysis
├── outputs/ # Generated plots and visualizations
├── models/ # Saved ML models
├── docs/ # Documentation (README, requirements.txt)


## ⚙ Installation
### 1. Install Python (>= 3.8)
Download from: [Python.org](https://www.python.org/downloads/)

### 2. Install Required Libraries
Run:
```bash
pip install -r docs/requirements.txt
Or manually:

bash
Copy code
pip install pandas numpy matplotlib seaborn wordcloud scikit-learn jupyter joblib
▶ How to Run
Place dataset
Put climate_nasa.csv into the data/ folder.

Open the Notebook
Open:

bash
notebooks/climate_change_modeling.ipynb
in VS Code or Jupyter Notebook.

Run the Analysis
Run all cells step-by-step.

Outputs

Visualizations → saved in outputs/

Trained model → saved in models/ (if saving enabled)

📊 Features
Exploratory Data Analysis (EDA)

Target variable distribution

Boxplots, time-series trends, correlation heatmaps

Word cloud of user comments

Machine Learning Model

Random Forest Regressor

Feature scaling & preprocessing

Model evaluation (MAE, MSE, R² Score)

Future Predictions

Predict likes count from given comments count & month

📈 Model Evaluation
The model is evaluated using:

MAE (Mean Absolute Error)

MSE (Mean Squared Error)

R² Score (Coefficient of Determination)

🔮 Future Improvements
Use deep learning models (e.g., LSTMs for time-series)

Add more climate-related datasets (CO₂ emissions, temperature anomalies)

Deploy via Flask or Streamlit for interactive predictions

📜 License
This project is for educational purposes.
You are free to use and modify it with proper attribution.

👤 Author
Joyosmita Paul(internship project)
📧 joyosmitapaul@gmail.com
📅 2025



