# AI-Driven Deepfake Virtual Try-On System 👕🤖

An AI-powered web application that allows users to visualize clothing on themselves in real time by uploading an image.  
The system uses **Computer Vision**, **YOLOv8**, and **Generative AI (Google Gemini)** to perform realistic virtual clothing try-on.

This project was developed as a **final-year major project** in Computer Science and Engineering.

---

## 🚀 Features

- Upload user image and clothing image
- Person detection using **YOLOv8**
- AI-based clothing swap using **Generative AI**
- Real-time try-on visualization
- Web-based interface (Frontend + Backend)
- Secure API key handling using environment variables

---

## 🛠️ Tech Stack

### Frontend
- React (Vite)
- HTML, CSS, JavaScript
- Axios (API communication)

### Backend
- Python
- FastAPI
- Uvicorn
- OpenCV
- YOLOv8 (Ultralytics)
- Google Gemini (Generative AI)

---

## 📂 Project Structure

mp-main/
├── backend/
│ ├── app.py
│ ├── requirements.txt
│ ├── .env.example
│ └── utils/
├── frontend/
│ ├── src/
│ ├── package.json
│ └── vite.config.js
├── .gitignore
└── README.md

yaml
Copy code

---

## ⚙️ Setup Instructions

### 🔹 Prerequisites
- Python 3.10 or 3.11 (recommended)
- Node.js (LTS)
- Git

---

### 🔹 Backend Setup

```bash
cd backend
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
Create a .env file inside backend/:

env
Copy code
GOOGLE_API_KEY=your_api_key_here
Run backend server:

bash
Copy code
uvicorn app:app --reload
Backend will run at:

cpp
Copy code
http://127.0.0.1:8000
API documentation:

arduino
Copy code
http://127.0.0.1:8000/docs
🔹 Frontend Setup
Open a new terminal:

bash
Copy code
cd frontend
npm install
npm run dev
Frontend will run at:

arduino
Copy code
http://localhost:5173
🔐 Environment Variables
Sensitive data like API keys are not committed to GitHub.

Use .env.example as a reference to create your own .env file.

🧠 How It Works (High Level)
User uploads an image

YOLOv8 detects the human body

Clothing region is extracted

Gemini AI generates a realistic try-on image

Result is sent back to frontend

🎓 Academic Context
Project Type: Final Year Major Project

Domain: Artificial Intelligence, Computer Vision

Use Case: Virtual Fashion Try-On

⚠️ Disclaimer
This project is intended for educational and demonstration purposes only.
Generated images are AI-based simulations.

📌 Author
Karthik Wagle
Bachelor of Engineering – Computer Science and Engineering

⭐ Acknowledgements
Ultralytics YOLO

Google Gemini API

FastAPI Documentation