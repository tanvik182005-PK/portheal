# 🚢 PortHeal

PortHeal is a healthcare and communication platform designed to improve medical assistance and coordination for maritime environments. It helps connect patients, crew members, doctors, and support teams through digital health services and multilingual communication.

The platform focuses on making healthcare support more accessible during offshore or remote situations where quick communication and medical coordination are critical.

---

## ✨ Features

### 🌐 Multilingual Translation

* Real-time text translation between different languages
* Helps communication between:

  * Patients
  * Crew members
  * Doctors
  * Shore support teams

### 🏥 Healthcare Support

* Digital health assistance system
* Doctor and patient communication support
* Organized medical information flow

### 🔐 Secure Backend Architecture

* FastAPI-based backend
* REST API architecture
* Modular router structure for scalability

### 💻 User-Friendly Frontend

* Interactive web interface
* Easy access to healthcare and communication features

---

## 🛠️ Tech Stack

### Frontend

* HTML
* CSS
* JavaScript

### Backend

* Python
* FastAPI
* Uvicorn
* Pydantic

### APIs & Services

* Translation API integration
* RESTful API communication

### Development Tools

* Git & GitHub
* VS Code

---

## 📂 Project Structure

```
PortHeal/
│
├── backend/
│   ├── app/
│   │   ├── main.py
│   │   ├── routers/
│   │   │   ├── translate.py
│   │   │   ├── health.py
│   │   │   ├── auth.py
│   │   │   └── doctors.py
│   │   └── __init__.py
│   │
│   └── requirements.txt
│
├── frontend/
│   └── index.html
│
└── README.md
```

---

## ⚙️ Installation & Setup

### 1. Clone the repository

```bash
git clone <repository-url>
cd portheal
```

---

## Backend Setup

Navigate to backend:

```bash
cd backend
```

Create virtual environment:

```bash
python -m venv venv
```

Activate environment:

Windows:

```bash
venv\Scripts\activate
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Run backend:

```bash
python -m uvicorn app.main:app --reload
```

Backend will run at:

```
http://127.0.0.1:8000
```

API documentation:

```
http://127.0.0.1:8000/docs
```

---

## Frontend Setup

Open the frontend folder and run:

```
index.html
```

or use a local development server.

---

## 🔌 API Endpoints

### Health Check

```
GET /health
```

Response:

```json
{
  "status": "OK"
}
```

---

### Translation

```
POST /translate/
```

Request:

```json
{
  "text": "Hello",
  "target_lang": "fr"
}
```

Response:

```json
{
  "translated_text": "Bonjour"
}
```

---

## 🚀 Future Improvements

* Real-time voice translation
* AI-based medical assistance
* Doctor appointment scheduling
* Patient health history management
* WebSocket-based live communication
* Mobile application support
* Cloud deployment

---

## 👩‍💻 Developed By

**Tanvi Kamble**

Built as a healthcare technology solution focused on improving communication and medical accessibility in maritime environments.
