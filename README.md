# Electromart 🛒

A full-stack E-commerce web application built using **React (Vite)** for the frontend and **Spring Boot** for the backend.  
This project demonstrates how a modern frontend application communicates with backend REST APIs to manage and display products.

---

## 🚀 Tech Stack

### Frontend
- React (Vite)
- JavaScript (ES6+)
- Axios
- React Router DOM
- HTML5, CSS3

### Backend
- Java
- Spring Boot
- Spring Web (REST APIs)
- Spring Data JPA
- Hibernate

### Database
- MySQL

---

## 📂 Project Structure

electromart
│
├── frontend/ # React Vite frontend application
│ ├── src/
│ ├── public/
│ └── package.json
│
├── backend/ # Spring Boot backend application
│ ├── src/main/java
│ ├── src/main/resources
│ └── pom.xml
│
└── README.md # Project documentation

---

## ✨ Features

- Product listing
- Product details
- RESTful API integration
- Frontend–backend communication using Axios
- Modular project structure
- Clean separation of frontend and backend

---

## ⚙️ Prerequisites

Make sure you have the following installed:

- Node.js (v14 or above)
- npm
- Java JDK 17+
- Maven
- MySQL
- Git

---

## ▶️ How to Run the Project

### 🔹 Backend (Spring Boot)

1. Navigate to backend directory:

cd backend

2. Configure database in application.properties:

spring.datasource.url=jdbc:mysql://localhost:3306/electromart
spring.datasource.username=root
spring.datasource.password=your_password
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true

3. Build and run the backend:

mvn clean install
mvn spring-boot:run


4. Backend will run on:

http://localhost:8080

🔹 Frontend (React + Vite)

1. Navigate to frontend directory:

cd frontend


2. Install dependencies:

npm install


3. Start the development server:

npm run dev


4. Frontend will run on:

http://localhost:5173

🔗 API Integration

Frontend communicates with backend using REST APIs

Axios is used for handling HTTP requests

Backend exposes endpoints for product operations

📌 Sample API Endpoints
Method	Endpoint	Description
GET	/products	Get all products
GET	/products/{id}	Get product by ID
POST	/products	Add new product
PUT	/products/{id}	Update product
DELETE	/products/{id}	Delete product


🛠 Future Enhancements

User Authentication (JWT)

Shopping Cart functionality

Order Management

Payment Gateway Integration

Admin Dashboard

Cloud Deployment (AWS / Render / Railway)

👨‍💻 Author

Nagesh Babu R
Java Full Stack Developer

📜 License

This project is created for learning and demonstration purposes.


---

### ✅ Final Steps
1. Create a file **README.md**
2. Paste everything above
3. Run:
git add README.md
git commit -m "Added README file"
git push
