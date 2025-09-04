# Parking App

An application built with **Vue.js** (frontend) and **Python Flask** (backend) that allows users to book and use parking spots. It supports user management, real-time booking, email notifications, and background task handling with Celery.

---

## Features
- User authentication and management  
- Book and release parking spots in real-time  
- Manage lots, spots, and transactions  
- Email notifications (via `mail.py`)  
- Background jobs with Celery (e.g., reminders, reports)  
- Database models for users, vehicles, lots, and bookings  

---

## Tech Stack
- **Frontend:** Vue.js  
- **Backend:** Flask (Python)  
- **Database:** SQLite(Configurable via `database.py`)  
- **Task Queue:** Celery with Redis  

---

## Getting Started

### Prerequisites
- Python 3.8+  
- Node.js and npm (for Vue frontend)  
- Redis (for Celery)  

### Setup
```bash
# Create virtual environment
python -m venv venv

# Install dependencies
pip install -r requirements.txt

# celery worker and beat (in seperate terminal)
celery -A app.celery worker --beat --events --loglevel=info

# Run the Flask app
python app.py
