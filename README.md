# Authentication Experiment - 9
## Implement Authentication using JWT in Flask

---

## Aim

To implement different authentication mechanisms in a Flask backend application including:

- Basic Authentication
- Custom Header Token Authentication
- JWT (JSON Web Token) Authentication

---

## Technologies Used

- Python
- Flask
- Flask-JWT-Extended
- Postman
- GitHub
- Render (Deployment)

---

## Project Structure

Authentication-Experiment-9/
│
├── app.py
├── requirements.txt
├── README.md
└── screenshots/

---

## Authentication Methods Implemented

### 1. Basic Authentication
- Uses username and password
- Sent via Authorization Header
- Base64 encoded credentials

### 2. Simple Token Authentication
- Token generated after login
- Token sent via custom header:
  x-auth-token

### 3. JWT Authentication
- Secure JSON Web Token
- Sent via:
  Authorization: Bearer <access_token>
- Stateless authentication mechanism

---

## Setup Instructions

1. Create virtual environment:
   python3 -m venv venv
   source venv/bin/activate

2. Install dependencies:
   pip install -r requirements.txt

3. Run the application:
   python app.py

Server runs at:
http://localhost:5001

---

## API Endpoints

GET    /basic-protected  
POST   /token-login  
GET    /token-protected  
POST   /jwt-login  
GET    /jwt-protected  

---

## Testing

All APIs were tested using Postman.

---

## Author

Rajveer Arora