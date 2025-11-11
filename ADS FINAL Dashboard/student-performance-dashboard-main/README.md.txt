🎓 AI Student Performance Dashboard

An advanced Streamlit-based analytics dashboard that helps teachers, institutes, and administrators analyze student performance, visualize class insights, and generate quick reports.
This project includes Firebase Authentication, automated performance insights, AI-powered prediction, and an elegant, modern UI.

✅ Key Features
📊 Performance Analytics

Upload multiple class-wise Excel files

Auto-merge data from multiple sheets/files

Subject-wise average marks

Student total marks, percentage & grade

Class-wise ranking and Top 3 students

Weak student detection (marks < 40)

Quick filters for class & student name

📈 Interactive Visualizations

Bar charts for subject-wise averages

Score distribution histograms

Class-level comparisons:

Subject-wise averages across classes

Student strength per class

Pass percentage (all subjects ≥ 40)

🤖 AI Performance Prediction

Predict a student's expected score using:

Study time

Absences

Parental education/support

Sports participation

Age & behaviour indicators

Outputs:

✅ Expected Percentage

✅ Predicted Grade

Built with a clean heuristic model for demonstration.

🔐 Secure Login System

Powered by Firebase Email/Password Auth:

User signup

Login

Email verification

Password reset

Token refresh

Session handling

Supports Firebase Emulator for local use.

📥 Downloadable Reports

One-click exports for:

Subject Averages (XLSX)

Top 3 Students (XLSX)

Weak Students (XLSX)

Full Class Report (multi-sheet Excel)

🎨 Modern & Responsive UI

Sticky custom header

Light theme enforced

Feature/Benefit/How It Works cards

Clean tables & metrics

Smooth user flow

🧰 Tech Stack

Frontend & Backend

Streamlit

Python

Data Processing

Pandas

OpenPyXL

Visualization

Plotly Express

Authentication

Firebase Identity Toolkit (REST API)

🚀 Run Locally
1️⃣ Clone the Repository
git clone https://github.com/pavitarkumar/AI-Student-Performance-Dashboard.git
cd AI-Student-Performance-Dashboard

2️⃣ Create a Virtual Environment (Optional but Recommended)
python -m venv venv


Activate it:

Windows:

venv\Scripts\activate


Linux/Mac:

source venv/bin/activate

3️⃣ Install Dependencies
pip install -r requirements.txt

4️⃣ Add Firebase Config

Create a file named firebase_config.json next to app.py:

{
  "apiKey": "",
  "authDomain": "",
  "projectId": "",
  "storageBucket": "",
  "messagingSenderId": "",
  "appId": ""
}

5️⃣ Run the App
streamlit run app.py


Then open:
👉 http://localhost:8501

📂 Example Excel Format

Your sheets must include:

Reg.no	Name	Class	OOPs C++	DSA C++	Mathematics	Applied Data Science	Embedded Systems	Cloud Management
🌍 Deployment
✅ Best & Easiest Hosting

Streamlit Cloud (recommended):

Push your repo to GitHub

Go to https://streamlit.io/cloud

Connect GitHub → select repository

Set main file = app.py

Add Firebase keys in Secrets

Deploy ✅

✨ Author

👤 Pavitar Kumar
Full-stack developer • Data enthusiast • Ethical hacking learner
📧 Email: pavitarrukhaya65@gmail.com

🌐 GitHub: https://github.com/pavitarkumar

🔗 LinkedIn: https://www.linkedin.com/in/pavitar-kumar-915b79325