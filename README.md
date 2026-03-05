# Student Management System - Backend

## 📌 Project Description

This project is a **Student Management System Backend API** built using **Spring Boot**.
It provides REST APIs to manage students and users with authentication and role-based access.

The system supports operations like:

* Adding students
* Viewing student details
* Updating student information
* Deleting students
* User authentication using JWT

---

## 🚀 Technologies Used

* Java
* Spring Boot
* Spring Security
* JWT Authentication
* Maven
* MySQL
* Swagger (API Documentation)

---

## 📂 Project Structure

```
SpringbootCRUD
│
├── src/main/java/com/coding/SpringbootCRUD
│   ├── controller
│   ├── service
│   ├── repository
│   ├── entity
│   ├── security
│   └── exception
│
├── src/main/resources
│   └── application.properties
│
├── pom.xml
└── README.md
```

---

## ⚙️ Setup Instructions

### 1️⃣ Clone the Repository

```
git clone https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
```

### 2️⃣ Navigate to Project Folder

```
cd YOUR_REPO_NAME
```

### 3️⃣ Build the Project

```
mvn clean install
```

### 4️⃣ Run the Application

```
mvn spring-boot:run
```

The application will start on:

```
http://localhost:8080
```

---

## 🔐 Authentication

This project uses **JWT Authentication** for securing APIs.

Users must login to obtain a **JWT token**, which is then used to access protected endpoints.

---

## 📖 API Documentation

Swagger UI is available at:

```
http://localhost:8080/swagger-ui.html
```

or

```
http://localhost:8080/swagger-ui/index.html
```

---

## 📌 Example API Endpoints

| Method | Endpoint       | Description      |
| ------ | -------------- | ---------------- |
| POST   | /auth/login    | Login user       |
| GET    | /students      | Get all students |
| POST   | /students      | Add new student  |
| PUT    | /students/{id} | Update student   |
| DELETE | /students/{id} | Delete student   |

---

## 👨‍💻 Author

**Chaitanya Pawar**

Java Backend Developer
Spring Boot | REST APIs | MySQL

---

## ⭐ If you like this project

Give it a **star on GitHub** ⭐
