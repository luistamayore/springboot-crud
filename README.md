# User CRUD — Spring Boot 3 + H2 + MVC

A fully working REST API for User CRUD operations built with:
- **Spring Boot 3.2** / **Java 17**
- **Spring MVC** (REST Controllers)
- **Spring Data JPA** (Repository layer)
- **H2 Embedded Database** (in-memory)
- **Bean Validation** (jakarta.validation)
- **Lombok**
- **Maven**

---

## Project Structure

```
src/main/java/com/example/usercrud/
├── UserCrudApplication.java       # Entry point
├── controller/
│   └── UserController.java        # MVC Controller (REST endpoints)
├── service/
│   ├── UserService.java           # Service interface
│   └── UserServiceImpl.java       # Business logic
├── repository/
│   └── UserRepository.java        # JPA Repository
├── model/
│   └── User.java                  # JPA Entity
├── dto/
│   ├── UserRequestDTO.java        # Input DTO (with validation)
│   ├── UserResponseDTO.java       # Output DTO
│   └── ApiResponse.java           # Generic response wrapper
└── exception/
    ├── ResourceNotFoundException.java
    ├── DuplicateResourceException.java
    └── GlobalExceptionHandler.java
```

---

## Running the App

### Prerequisites
- Java 17+
- Maven 3.8+

### Start
```bash
mvn spring-boot:run
```

The server starts at **http://localhost:8080**

### H2 Console
Access the database browser at: **http://localhost:8080/h2-console**
- JDBC URL: `jdbc:h2:mem:usercruddb`
- Username: `sa`
- Password: *(leave blank)*

---

## API Endpoints

| Method | URL                        | Description              |
|--------|----------------------------|--------------------------|
| GET    | `/api/users`               | Get all users            |
| GET    | `/api/users?name=alice`    | Search users by name     |
| GET    | `/api/users/{id}`          | Get user by ID           |
| GET    | `/api/users/email/{email}` | Get user by email        |
| POST   | `/api/users`               | Create a new user        |
| PUT    | `/api/users/{id}`          | Update an existing user  |
| DELETE | `/api/users/{id}`          | Delete a user            |

---

## Request / Response Examples

### Create User
```http
POST /api/users
Content-Type: application/json

{
  "name": "Jane Doe",
  "email": "jane@example.com",
  "age": 27
}
```

**Response 201 Created:**
```json
{
  "success": true,
  "message": "User created successfully",
  "data": {
    "id": 1,
    "name": "Jane Doe",
    "email": "jane@example.com",
    "age": 27,
    "createdAt": "2024-01-01T10:00:00",
    "updatedAt": "2024-01-01T10:00:00"
  },
  "timestamp": "2024-01-01T10:00:00"
}
```

### Validation Error
```json
{
  "success": false,
  "message": "Validation failed",
  "data": {
    "email": "Email must be valid",
    "name": "Name is required"
  }
}
```

---

## Running Tests
```bash
mvn test
```
