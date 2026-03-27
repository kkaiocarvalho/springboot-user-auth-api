# Spring Boot User Auth API

REST API for user authentication and management built with Spring Boot, Spring Security, JWT and JPA.

This project simulates a real-world backend scenario, focusing on secure authentication, role-based access control and clean architecture.

---

## 🚀 Features

* User registration and authentication (JWT)
* Secure login with token generation
* Role-based authorization (ADMIN / USER)
* User profile endpoint (`/me`)
* List users (admin only)
* Get user by ID
* Delete user
* Password encryption with BCrypt

---

## 🧠 Architecture

The project follows a layered architecture:

* **Controller** → Handles HTTP requests
* **Service** → Business rules and logic
* **Repository** → Data access (JPA)
* **Security** → Authentication and authorization with JWT

---

## ⚙️ Tech Stack

* Java 17
* Spring Boot 3
* Spring Security
* JWT (JSON Web Token)
* Spring Data JPA
* H2 Database (in-memory)

---

## 🔐 Authentication Flow

1. User registers via `/auth/register`
2. User logs in via `/auth/login`
3. API returns a JWT token
4. Token must be sent in requests:

```http
Authorization: Bearer <token>
```

---

## 📡 Example Requests

You can test the API using curl or tools like Postman.

### Register

```bash
curl -X POST http://localhost:8080/auth/register \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Kaio",
    "email": "kaio@email.com",
    "password": "123456"
  }'
```

### Login

```bash
curl -X POST http://localhost:8080/auth/login \
  -H "Content-Type: application/json" \
  -d '{
    "email": "kaio@email.com",
    "password": "123456"
  }'
```

### Get current user

```bash
curl http://localhost:8080/users/me \
  -H "Authorization: Bearer <token>"
```

---

## 📦 Endpoints

### Auth

* `POST /auth/register`
* `POST /auth/login`

### Users

* `GET /users/me`
* `GET /users`
* `GET /users/{id}`
* `DELETE /users/{id}`

---

## ▶️ Running the project

### Requirements

* Java 17+
* Maven

### Run

```bash
mvn spring-boot:run
```

Application will start at:

```
http://localhost:8080
```

---

## 🗄️ Database

* Uses H2 in-memory database
* Automatically created on startup
* Reset on every restart

Optional H2 console (if enabled):

```
http://localhost:8080/h2-console
```

---

## 📈 Future Improvements

* PostgreSQL integration
* Refresh tokens
* Pagination and filtering
* Update user endpoint
* Unit and integration tests
* API documentation (Swagger)

---