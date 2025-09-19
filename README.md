📧 Scam Detection App 🔍

A Flask-based web application that uses Google Gemini AI to detect whether an email/text content is Real or Scam, and classify URLs as benign, phishing, malware, or defacement.

🚀 Features

✅ Upload PDF / TXT files → Extracts text & detects if content is Scam or Legitimate
✅ Enter a URL → Classifies as benign / phishing / malware / defacement
✅ Uses Google Gemini (Generative AI) for classification
✅ Simple Flask web app with HTML frontend
✅ Supports local file extraction with PyPDF2

📂 Project Structure
Scam_Detection/
│── main.py              # Flask app (backend logic)
│── templates/
│   └── index.html       # Frontend template
│── static/              # (optional) for CSS/JS/images
│── requirements.txt     # Dependencies
│── README.md            # Project documentation

⚙️ Installation

Clone the repository

git clone https://github.com/your-username/scam-detection-app.git
cd scam-detection-app


Create & activate virtual environment

# Windows
python -m venv venv
venv\Scripts\activate

# Mac/Linux
python3 -m venv venv
source venv/bin/activate


Install dependencies

pip install -r requirements.txt


Set up Google API Key

Get your API Key from Google AI Studio
.

In main.py, set:

os.environ["GOOGLE_API_KEY"] = "YOUR_API_KEY_HERE"

▶️ Run the App
python main.py


Now open 👉 http://127.0.0.1:5000
 in your browser.

📌 Example Usage
🔹 Email / Text Detection

Upload a .pdf or .txt file

Output → Scam ❌ or Legitimate ✅

🔹 URL Detection

Enter: http://secure-login.paypa1.com

Output → phishing

📦 Requirements

requirements.txt should include:

flask
google-generativeai
PyPDF2

📸 Screenshots

👉 (Add screenshots of your app UI here)

👩‍💻 Author

👤 Janhvi Singh

MCA | AI/ML & Full-Stack Developer

💼 LinkedIn

📧 your.email@example.com

⭐ Contribute

Want to improve this project?

Fork the repo 🍴

Create a branch 🌱

Commit changes 💡

Make a Pull Request 🔥

📜 License

This project is licensed under the MIT License.
