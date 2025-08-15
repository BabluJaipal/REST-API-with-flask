# Flask REST API - User Management

## 📌 Objective
Create a REST API using **Flask** to manage user data with basic CRUD (Create, Read, Update, Delete) operations.

---

## 🛠 Tools & Technologies
- **Python 3.x**
- **Flask** (Web framework)
- **Postman** or **cURL** (for testing API)
- In-memory list or dictionary (for storing user data)

---

## 🚀 Features
- **GET** `/users` → Retrieve all users
- **GET** `/users/<id>` → Retrieve a user by ID
- **POST** `/users` → Add a new user
- **PUT** `/users/<id>` → Update an existing user
- **DELETE** `/users/<id>` → Delete a user

---

## 📂 Project Structure
flask_rest_api/
│── app.py # Main Flask app
│── requirements.txt # Dependencies
└── README.md # Documentation

## 📦 Installation & Setup
1. **Clone the repository**
   
   git clone <repo-url>
   cd flask_rest_api


Create virtual environment & install dependencies:

python -m venv venv
source venv/bin/activate    # Linux/Mac
venv\Scripts\activate       # Windows
pip install -r requirements.txt


Run the Flask app

python app.py

📡 API Endpoints
1️⃣ Get all users
GET /users

2️⃣ Get user by ID
GET /users/<id>

3️⃣ Create a new user
POST /users
Content-Type: application/json
{
    "name": "John Doe",
    "email": "john@example.com"
}

4️⃣ Update a user
PUT /users/<id>
Content-Type: application/json
{
    "name": "John Smith",
    "email": "johnsmith@example.com"
}

5️⃣ Delete a user
DELETE /users/<id>

🧪 Testing

Use Postman or cURL:

curl -X GET http://127.0.0.1:5000/users


📖 Outcome

Learned Flask API fundamentals

Implemented CRUD operations

Practiced API testing with Postman/cURL
