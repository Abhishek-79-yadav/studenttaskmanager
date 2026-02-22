A production-ready, secure, and scalable RESTful backend built with Spring Boot that allows authenticated users to organize, track, 
and manage personal tasks efficiently. The application leverages JWT-based stateless authentication, robust password encryption with BCrypt, 
clean layered architecture, and centralized exception handling aligned with enterprise standards.

📌 Project Summary

The Smart Task Tracker API is a backend service designed to:
Securely register and authenticate users
Provide user-isolated task management
Secure endpoints using JWT authentication
Maintain relational data integrity
Follow scalable, maintainable architecture principles

This project highlights practical backend engineering concepts such as authentication workflows, authorization control,
REST API structuring, secure credential handling, relational mapping, and validation strategies.

🏛 Application Architecture
The system follows a structured layered architecture pattern:

Controller → Service → Repository → Database
Security Layer → JWT Filter → Authentication Manager

🔹 Layer Responsibilities
1️⃣ Controller Layer
Handles incoming HTTP requests
Exposes REST endpoints
Validates request payloads
Returns standardized API responses

2️⃣ Service Layer
Contains application business logic
Encrypts user passwords
Handles task ownership rules
Manages transactional operations

3️⃣ Repository Layer
Built with Spring Data JPA
Performs database interactions
Executes CRUD operations
Handles entity persistence

4️⃣ Security Layer
Configured with Spring Security
Implements JWT authentication
Applies request filtering for token validation
Ensures stateless session management

🔐 Security & Authentication Workflow
🟢 User Registration Process
Client submits username and password.
Password is encrypted using BCrypt hashing.
Encrypted password is stored in MySQL database.
Plain-text credentials are never persisted.

🔵 Login Process
User provides login credentials.
Stored hashed password is retrieved.
BCrypt matches() verifies password integrity.
If valid, JWT token is generated.
Token is returned to the client.

🟣 Request Authorization Process
Client includes JWT in the Authorization: Bearer <token> header.
JWT filter intercepts incoming request.
Token signature and expiration are validated.
Username is extracted from token claims.
Spring Security context is updated.
Protected resources become accessible.
This ensures a fully stateless and scalable authentication mechanism.

🔑 Core Functionalities
Secure user onboarding
JWT-based authentication & authorization
Role-based access control (USER / ADMIN)
Task CRUD operations (Create, Read, Update, Delete)
One-to-Many user-task relationship
Centralized exception handling
Input validation with Jakarta Bean Validation
Modular and maintainable project structure

🧠 Implemented Backend Concepts
🔹 BCrypt Encryption
Automatically generates unique salt
Multiple hashing rounds
One-way encryption
Protects against brute-force and rainbow table attacks

🔹 JSON Web Tokens (JWT)
Digitally signed tokens
Includes subject (username) and expiration
Eliminates server-side session storage
Enables horizontal scalability

🔹 Entity Relationship Mapping
One User → Multiple Tasks
JPA annotations for relational mapping
Foreign key constraints for integrity
Lazy loading strategy for optimization

🔹 Centralized Exception Handling
Custom exception classes
Global exception handler using @ControllerAdvice
Structured error response format
Clear and meaningful API error messages

🛠 Technology Stack
Java
Spring Boot
Spring Security
JWT (jjwt library)
Spring Data JPA
MySQL
Maven

Postman (API Testing)
