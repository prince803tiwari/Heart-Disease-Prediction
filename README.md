# 💓 Heart Disease Prediction using Machine Learning
!
 ProjectLink - https://heart-disease-prediction-c.streamlit.app/

A Machine Learning web application that predicts the risk of heart disease based on user-provided health parameters. The application uses the **K-Nearest Neighbors (KNN)** algorithm and provides predictions through an interactive Streamlit interface.

## 🚀 Features

- Predicts heart disease risk using a trained KNN model.
- Interactive user interface built with Streamlit.
- Takes multiple health-related inputs such as age, cholesterol, resting blood pressure, and maximum heart rate.
- Uses a pre-trained scaler for input preprocessing.
- Automatically handles missing feature columns and maintains the expected input order.
- Displays prediction results directly on the web interface.

## 🛠️ Technologies Used

- Python
- Pandas
- Scikit-learn
- Streamlit
- Joblib
- Machine Learning (KNN Algorithm)

## 📂 Project Files

- `app.py` – Main Streamlit application.
- `KNN_heart.pkl` – Trained KNN model.
- `scaler.pkl` – Saved feature scaler.
- `columns.pkl` – Expected feature columns.

## ⚙️ Installation & Setup

1. Clone this repository:

   ```bash
   git clone https://github.com/prince803tiwari/Heart-Disease-Prediction.git
   ```

2. Navigate to the project folder:

   ```bash
   cd heart-disease-prediction
   ```

3. Install the required libraries:

   ```bash
   pip install streamlit pandas scikit-learn joblib
   ```

4. Run the application:

   ```bash
   streamlit run app.py
   ```

## ⚠️ Disclaimer

This project is developed for educational and learning purposes only. Its predictions are not medical diagnoses and should not be used as a substitute for professional medical advice.

## 👨‍💻 Author

**Prince Tiwari**

B.Tech CSE | Aspiring AI/ML Engineer

[GitHub](https://github.com/prince803tiwari)
