🟦 DibiTeas – Diabetes Prediction & Health Analyzer

AI-Powered Smart Health Platform
(Machine Learning + Health Score + User Dashboard)

🩺 📌 Project Overview

DibiTeas is an AI-powered diabetes prediction system that uses 8 key health parameters to predict diabetes risk using Random Forest Classifier.
It also includes:

✅ Smart Health Analyzer
✅ ML Probability Score
✅ Beautiful UI Pages
✅ Signup/Login System
✅ Auto-Generated Health Tips
✅ Data Visualization Graphs

🌟 Tech Stack Used
Layer	Technology
Backend	Flask
ML Model	RandomForestClassifier
Processing	NumPy, Pandas
Visualization	JavaScript Charts
Storage	JSON-based DB
Automation	Threading
🚀 Features
🔹 1. Diabetes ML Predictor

Uses 8 medical parameters:

Pregnancies

Glucose

Blood Pressure

Skin Thickness

Insulin

BMI

Diabetes Pedigree Function

Age

Returns:

Prediction

Probability Score

🔹 2. Smart Health Analyzer (AI-Based)

Calculates Health Risk Score using:

Age

BMI

Glucose

Outputs:

🔥 Low / Medium / High Risk

🎨 Color Indicator

💡 Health Tips

📄 Explanation

🔹 3. Secure User Authentication

Signup

Login

JSON-based database

Error validations

🔹 4. Frontend Pages

🏠 Home

📝 Signup

🔐 Login

❤️ Health Analyzer

🗂️ Project Folder Structure
DibiTeas/
│── app.py
│── requirements.txt
│── README.md
│── database.json
│── diabetes.csv
│── templates/
│     ├── home.html
│     ├── signup.html
│     ├── login.html
│     └── health.html
│── static/
      ├── css/
      ├── js/
      └── images/
🛠️ Installation Guide
✔️ Create Virtual Environment
python -m venv myenv
myenv\Scripts\activate
✔️ Install Requirements
pip install -r requirements.txt
✔️ Run Project
python app.py
✔️ Auto-Opens Browser

Your app opens automatically at:
👉 http://127.0.0.1:5000/

💛 Run Prediction API
POST /predict

JSON Body:

{
  "Pregnancies": 2,
  "Glucose": 150,
  "BloodPressure": 70,
  "SkinThickness": 20,
  "Insulin": 80,
  "BMI": 26.5,
  "DiabetesPedigreeFunction": 0.4,
  "Age": 35
}
💖 Special Credits

✨ Developed by Aakanksha
✨ Powered by Flask + Machine Learning
