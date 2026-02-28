# 🎨 CardHub

CardHub is a Flask-based web application for creating and customizing greeting cards.

## 🚀 Features

- User Authentication (Login / Register)
- Card Templates Gallery
- Card Editor
- Profile Management
- Reviews & Discover Section

## 🛠 Tech Stack

- Python (Flask)
- HTML, CSS, JavaScript
- SQLite Database
- Gunicorn (for deployment)

## 📂 Project Structure

cardhub/
│── app.py  
│── requirements.txt  
│── cardhub.db  
│  
├── static/  
│   ├── css/styles.css  
│   ├── js/editor.js  
│   ├── js/main.js  
│   ├── img/floral_frame.jpg  
│   ├── img/logo.png  
│  
└── templates/  
    ├── base.html  
    ├── index.html  
    ├── about.html  
    ├── editor.html  
    ├── discover.html  
    ├── profile.html  
    ├── reviews.html  
    ├── template_detail.html  
    ├── templates_gallery.html  
    ├── auth_login.html  
    └── auth_register.html  

## ⚙️ Installation (Local Setup)

1. Clone the repository
2. Create virtual environment
3. Install dependencies:

pip install -r requirements.txt

4. Run the app:

python app.py

## 🌍 Deployment

Recommended platform: Render

Start Command:
gunicorn app:app
