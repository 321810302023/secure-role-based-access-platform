# Secure Role-Based Access Platform

A secure, full-stack web application built with **Django REST Framework** and **React**, implementing **Role-Based Access Control (RBAC)** and **JWT authentication**.  
This application demonstrates backend API security, protected frontend routing, and scalable deployment structure.

---

## 🔐 Key Features

| Feature | Description |
|--------|-------------|
| **JWT Authentication** | Secure login using access & refresh tokens |
| **Role-Based Access Control (RBAC)** | Admin and Standard User permissions |
| **Django REST API** | Structured, secure API endpoints |
| **React Frontend** | Auth state stored using Redux for protected UI |
| **Secure Password Hashing** | Uses Django's built-in PBKDF2 hashing |
| **Production-Ready Structure** | Can be containerized and deployed via CI/CD |

---

## 🛠️ Tech Stack

| Layer | Technology |
|------|------------|
| Backend | Django, Django REST Framework |
| Frontend | React.js + Redux |
| Authentication | JWT (JSON Web Tokens) |
| Database | PostgreSQL / SQLite (local dev) |
| DevOps (Optional) | Docker, GitHub Actions, AWS ECS / RDS |

---

## 📂 Project Structure


backend/ (Django API)
src/ (React Frontend App)
home/settings/ (Dev & Prod configuration)
manage.py
requirements.txt
package.json

## ▶️ Running the Project (Local Setup)

### Backend
```bash
pip install -r requirements.txt
python manage.py migrate
python manage.py runserver

npm install
npm start

Future Enhancements (Discussable in Interview)
	•	Deploy to AWS ECS with load balancing
	•	Redis caching layer for performance
	•	CI/CD pipeline using GitHub Actions
	•	S3 secure storage & signed file access
	•	Logging & monitoring with ELK stack
