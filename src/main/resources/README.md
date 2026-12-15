# Student Management CRUD Application

A RESTful Student Management application developed using Java and Spring Boot, demonstrating CRUD operations, layered architecture, Spring Data JPA and H2 database connectivity.

## Technologies Used

- Java
- Spring Boot
- Spring Data JPA
- Hibernate ORM
- H2 Database
- Maven
- Postman

## Project Architecture

The application follows a three-layer architecture.

```text
src/main/java/com/example/studentcrud/
│
├── controller/
│   └── StudentController.java
│
├── service/
│   └── StudentService.java
│
├── repository/
│   └── StudentRepository.java
│
├── entity/
│   └── Student.java
│
└── StudentcrudApplication.java
```

## CRUD Operations

| Method | Endpoint | Description |
|---|---|---|
| POST | /api/students | Create student |
| GET | /api/students | Retrieve all students |
| GET | /api/students/{id} | Retrieve student by ID |
| PUT | /api/students/{id} | Update student |
| DELETE | /api/students/{id} | Delete student |

## Database Configuration

This project currently uses the H2 in-memory database.

H2 Console:

```text
http://localhost:8080/h2-console
```

JDBC URL:

```text
jdbc:h2:mem:studentdb
```

Username: `sa`

Password: Empty

## How to Run the Project

1. Clone this repository.

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

2. Open the project in IntelliJ IDEA.

3. Allow Maven to download the dependencies.

4. Run `StudentcrudApplication.java`.

5. Test the REST APIs using Postman.

## Sample Request

POST `/api/students`

```json
{
  "name": "Praveen",
  "email": "praveen@gmail.com",
  "department": "CSE",
  "age": 22
}
```

## Learning Outcomes

- Understanding Spring Boot layered architecture.
- Implementing REST APIs.
- Working with Dependency Injection.
- Using Spring Data JPA and Hibernate.
- Connecting Spring Boot with H2 Database.
- Testing CRUD APIs using Postman.

---

**Project:** Student Management CRUD Application

**Author:** Praveen Kumar S
