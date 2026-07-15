# Enterprise Identity & Access Management (IAM) Platform

A secure, enterprise-level Identity & Access Management (IAM) backend application built using **Java 21**, **Spring Boot 3.x**, **Spring Security**, **JWT Authentication**, **Role-Based Access Control (RBAC)**, and **MySQL**.

This project demonstrates modern authentication, authorization, session management, email verification, password reset, and secure REST API development following enterprise best practices.

---

## Features

### Authentication
- User Registration
- Secure Login
- JWT Authentication
- Refresh Token Authentication
- Secure Logout

### User Management
- View User Profile
- Update User Profile
- Password Encryption (BCrypt)

### Role-Based Access Control (RBAC)
- ROLE_ADMIN
- ROLE_USER
- Protected REST APIs
- Method-level Security

### Admin Features
- View All Users
- Lock User Account
- Unlock User Account

### Email Features
- Email Verification
- Forgot Password
- Reset Password

### Security
- Spring Security
- JWT Token Validation
- Refresh Token
- Password Encryption
- Session Management

### Validation
- Hibernate Validator
- DTO Pattern
- Global Exception Handling

### Database
- Spring Data JPA
- Hibernate ORM
- MySQL

---

# Technology Stack

- Java 21
- Spring Boot 3.x
- Spring Security
- Spring Data JPA
- Hibernate
- JWT
- MySQL
- Maven
- Lombok
- Jakarta Validation
- Spring Mail
- Swagger / OpenAPI
- JUnit 5
- Mockito
- Postman

---

# Project Structure

```
src
 ├── controller
 ├── service
 ├── service/impl
 ├── repository
 ├── entity
 ├── dto
 │     ├── request
 │     └── response
 ├── security
 ├── jwt
 ├── exception
 ├── email
 ├── config
 └── util
```

---

# Database Tables

- users
- roles
- user_roles
- refresh_tokens
- user_sessions
- email_verification_tokens
- password_reset_tokens

---

# Authentication Flow

```
Register
      ↓
Email Verification
      ↓
Login
      ↓
JWT Access Token
      ↓
Protected APIs
      ↓
Refresh Token
      ↓
Logout
```

---

# REST APIs

## Authentication

| Method | API |
|----------|---------------------------|
| POST | /api/auth/register |
| POST | /api/auth/login |
| POST | /api/auth/refresh |
| POST | /api/auth/logout |
| POST | /api/auth/verify-email |
| POST | /api/auth/forgot-password |
| POST | /api/auth/reset-password |

---

## User

| Method | API |
|----------|----------------------|
| GET | /api/user/profile |
| PUT | /api/user/profile |

---

## Admin

| Method | API |
|----------|------------------------|
| GET | /api/admin/users |
| PUT | /api/admin/users/{id}/lock |
| PUT | /api/admin/users/{id}/unlock |

---

# Security

- BCrypt Password Encryption
- JWT Authentication
- Refresh Token
- Spring Security Filter Chain
- Method-Level Authorization
- Role-Based Access Control

---

# Validation

- @NotBlank
- @Email
- @Size
- @Valid

---

# Exception Handling

- Global Exception Handler
- ResourceNotFoundException
- DuplicateResourceException
- Validation Exceptions
- Authentication Exceptions

---

# Testing

- Postman Collection
- Swagger UI
- JUnit 5
- Mockito

---

# Running the Project

## Clone

```bash
git clone https://github.com/yourusername/enterprise-iam-platform.git
```

## Configure MySQL

Create a database.

```sql
CREATE DATABASE enterprise_iam;
```

Update `application.properties`.

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/enterprise_iam
spring.datasource.username=root
spring.datasource.password=your_password
```

---

## Build

```bash
mvn clean install
```

---

## Run

```bash
mvn spring-boot:run
```

---

# Swagger

```
http://localhost:8080/swagger-ui/index.html
```

---

# Postman

Import the included Postman Collection and Environment.

---

# Future Enhancements

- Multi-Factor Authentication (OTP)
- OAuth2 Login
- Google Login
- GitHub Login
- Redis Session Store
- Docker Support
- Kubernetes Deployment
- CI/CD Pipeline
- Audit Logs
- Login History

---

# Author

Mohan

Java Backend Developer

Enterprise IAM Platform using Spring Boot 3.x
