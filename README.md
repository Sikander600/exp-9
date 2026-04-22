# 🔐 Spring Boot JWT Authentication Project

## 📌 Project Overview

This project demonstrates **JWT (JSON Web Token) based authentication** using **Spring Boot, Spring Security, and MySQL**.

The application allows users to:

* Register a new account
* Login with credentials
* Receive a JWT token
* Access protected APIs using the token

This experiment shows how **JWT replaces traditional session-based authentication**.

---

# 🧠 What is JWT?

**JWT (JSON Web Token)** is a compact and secure way to transmit authentication data between a client and server.

Instead of storing sessions on the server, JWT stores authentication information inside a **signed token**.

A JWT token has **3 parts**:

```
HEADER.PAYLOAD.SIGNATURE
```

Example:

```
eyJhbGciOiJIUzM4NCJ9
.
eyJzdWIiOiJydXNmaTIiLCJpYXQiOjE3NzUxODU4MzUsImV4cCI6MTc3NTE4OTQzNX0
.
C1TB6Flp_oG5RWLJfwfz0ojreOVIP3eeS2hurhyKgVl8hfSotH0_Ujg_9GpK0Ydb
```

| Part      | Description                  |
| --------- | ---------------------------- |
| Header    | Algorithm used to sign token |
| Payload   | User data (username, expiry) |
| Signature | Verifies token integrity     |

---

# 🛠 Technologies Used

* Java 17
* Spring Boot
* Spring Security
* JWT (io.jsonwebtoken)
* MySQL
* Maven
* Postman (API Testing)

---

# 📁 Project Structure

```
src/main/java/com/example/security

├── Config
│     SecurityConfig.java
│
├── Controller
│     AuthController.java
│     HelloController.java
│
├── Entity
│     User.java
│
├── Filter
│     JwtFilter.java
│
├── Repository
│     UserRepository.java
│
├── Service
│     JwtService.java
│     UserDetailsServiceImpl.java
│
└── SecurityApplication.java
```

---

# ⚙️ System Requirements

* Java JDK 17+
* Maven
* MySQL Server
* IntelliJ / Eclipse
* Postman

---

# 🗄 Database Setup

### Step 1 — Create Database

```
CREATE DATABASE jwt_demo;
USE jwt_demo;
```

---

### Step 2 — Table (auto created by JPA)

The table will be generated automatically.

Example structure:

| id | username | password |
| -- | -------- | -------- |

Passwords are stored **encrypted using BCrypt**.

Example password in DB:

```
$2a$10$FM/sl5YzvskPr.yuYaHtIOZL8agd2qcRMGoqom0NIVoKEsTpL1MeO
```

---

# ⚙️ Application Properties

`src/main/resources/application.properties`

```
spring.datasource.url=jdbc:mysql://localhost:3306/jwt_demo
spring.datasource.username=root
spring.datasource.password=yourpassword

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true

jwt.secret=mysupersecretkeymysupersecretkeymysupersecretkey
jwt.expiration=3600000
```

`jwt.expiration = 3600000` → Token valid for **1 hour**

---

# 🚀 How to Run the Project

### Step 1

Open the project in **IntelliJ / Eclipse**

### Step 2

Run:

```
SecurityApplication.java
```

### Step 3

Server will start:

```
Tomcat started on port 8080
```

---

# 🌐 API Endpoints

Base URL

```
http://localhost:8080
```

---

# 1️⃣ Register User

### Endpoint

```
POST /auth/register
```

Full URL

```
http://localhost:8080/auth/register
```

### Request Body

```
{
 "username":"rusfi",
 "password":"1234"
}
```

### Response

```
User registered!
```

---

# 2️⃣ Login User

### Endpoint

```
POST /auth/login
```

### Request

```
{
 "username":"rusfi",
 "password":"1234"
}
```

### Response

JWT Token:

```
eyJhbGciOiJIUzM4NCJ9...
```

Save this token.

---

# 3️⃣ Access Protected API

### Endpoint

```
GET /auth/hello
```

URL

```
http://localhost:8080/auth/hello
```

### Headers

```
Authorization: Bearer <JWT_TOKEN>
```

Example

```
Authorization: Bearer eyJhbGciOiJIUzM4NCJ9...
```

### Response

```
Hi Fathimathu Rusfida 👋 JWT Working!
```

---

# 🔐 JWT Authentication Flow

```
User → Register
      ↓
User → Login
      ↓
Server → Generate JWT Token
      ↓
Client stores token
      ↓
Client sends token in request header
      ↓
JwtFilter validates token
      ↓
Server returns protected data
```

---

# 📊 How JWT Filter Works

1. Request comes to server
2. JwtFilter reads Authorization header
3. Extracts token
4. Validates token
5. Gets username
6. Authenticates user

Example code:

```
String authHeader = request.getHeader("Authorization");

if(authHeader != null && authHeader.startsWith("Bearer ")) {
    token = authHeader.substring(7);
}
```

---

# 🖼 Screenshot Section

![alt text](image.png)

![alt text](<Screenshot 2026-04-03 075934.png>)

![alt text](<Screenshot 2026-04-03 084048.png>)

![alt text](<Screenshot 2026-04-03 084308.png>)

![alt text](<Screenshot 2026-04-03 093830.png>)

![alt text](<Screenshot 2026-04-03 093939.png>)

![alt text](<Screenshot 2026-04-03 100047.png>)
---

# 🧪 Testing with Postman

Steps:

1. Open Postman
2. Create POST request
3. Test Register API
4. Test Login API
5. Copy JWT Token
6. Use token in Authorization header
7. Access protected API

---

# ❗ Common Errors & Fixes

### 403 Forbidden

Cause:

* Token missing
* Wrong header format

Fix:

```
Authorization: Bearer <token>
```

---

### Wrong Password

Cause:

Password stored without encoding.

Fix:

Clear table and register again.

```
TRUNCATE TABLE user;
```

---

### Duplicate Username

Cause:

Username already exists.

Fix:

Use a different username.

---

# 🎓 Learning Outcomes

After completing this experiment you will understand:

* JWT Authentication
* Spring Security filters
* Password encryption using BCrypt
* Stateless authentication
* REST API security

---

# 📚 Future Improvements

Possible enhancements:

* Role based authorization (ADMIN / USER)
* Refresh Tokens
* Logout functionality
* Token blacklist
* OAuth2 integration

---

# 👩‍💻 Author

**Fathimathu Rusfida**

Spring Boot JWT Authentication Project

---

# ⭐ Conclusion

This project successfully demonstrates **secure authentication using JWT in Spring Boot**.

JWT provides:

* Stateless authentication
* Better scalability
* Secure API access
* Modern authentication mechanism

This experiment helps beginners understand **how authentication works in real-world backend applications**.
