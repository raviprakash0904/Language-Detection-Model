🌍 Language Detection Web App
📌 Project Overview

This is a Machine Learning based Language Detection Web Application built using Flask (Python).
The application takes user input text and predicts the language of the given text using a trained ML model.

It combines:

Machine Learning (Scikit-learn model)
Flask backend
HTML, CSS frontend
REST API for prediction

🚀 Features

Detects the language of user input text
Clean and simple web interface
REST API endpoint (/predict)
Uses pre-trained ML model
Cross-Origin enabled (CORS supported)
Automatically opens browser on server start

🛠️ Tech Stack
🔹 Backend

Python
Flask
Flask-CORS
Joblib
NumPy
Scikit-learn (for model training)

🔹 Frontend

HTML
CSS
JavaScript (for API calls)

🔹 Machine Learning

CountVectorizer (cv.pkl)
Trained Classification Model (model.pkl)

📂 Project Structure

Language Translation Project/
│
├── backend/
│   ├── app.py
│   ├── static/
│   │   └── style.css
│   ├── templates/
│   │   └── index.html
│   └── venv/
│
├── model/
│   ├── model.pkl
│   └── cv.pkl
│
└── .git/

🧠 How It Works

User enters text in the input field.
Frontend sends a POST request to /predict.
Flask backend receives the text.
Text is transformed using the saved CountVectorizer (cv.pkl).
Transformed data is passed to the trained ML model (model.pkl).
Model predicts the language.
Result is returned as JSON response.

Frontend displays the detected language.

🔌 API Endpoint
POST /predict
Request Body (JSON)

{
  "text": "Bonjour tout le monde"
}

Response (JSON)
{
  "language": "French"
}

Error Response Example
{
  "error": "No text provided"
}

⚙️ Installation & Setup
1️⃣ Clone the Repository
git clone <your-repo-link>
cd "Language Translation Project"

2️⃣ Create Virtual Environment (Recommended)
python -m venv venv


Activate it:

Windows

venv\Scripts\activate
Mac/Linux
source venv/bin/activate

3️⃣ Install Dependencies
pip install flask flask-cors joblib numpy scikit-learn

4️⃣ Update Model Path (Important)

In app.py, update this line:
PROJECT_ROOT = r"C:\Users\aksha\OneDrive\Desktop\Language Translation Project"
Change it to your local project directory path.
OR better: modify the code to use relative paths.

5️⃣ Run the Application

python app.py
The browser will automatically open:
http://127.0.0.1:5000/

💡 Important Notes

The model and vectorizer must exist in the model/ folder.
If model fails to load, the API will return a 500 error.
Make sure correct file paths are used.
This project runs in debug mode (for development only).

📈 Possible Improvements

Convert absolute paths to relative paths
Add more language support
Add probability score output
Deploy using:
Render
Railway
Heroku
AWS

Improve UI design
Add Docker support
Add unit tests
Add logging system

🎯 Learning Outcomes

From this project, you learn:
How to integrate Machine Learning model with Flask
How to serve HTML using Flask templates
How to build REST APIs
How to load .pkl models using Joblib
How frontend and backend communicate using JSON
Basic production-ready ML deployment structure

👨‍💻 Author

Ravi Prakash
FullStack Developer | Python Developer | ML Enthusiast

📜 License

This project is for educational and learning purposes.