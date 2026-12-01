# Student Management System

A Spring Boot RESTful web application designed to manage students and courses, featuring Spring Security and JPA persistence.

## 📋 Table of Contents
- [Overview](#overview)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Getting Started](#getting-started)
- [Configuration](#configuration)
- [API Endpoints](#api-endpoints)
- [Running Tests](#running-tests)

## 📖 Overview
The **Student Management System** (`com.example.ucs067.studentmanagement`) provides a backend architecture for handling student records and course enrollments. It includes global exception handling, security configurations, and repository-based data access.

## 🛠 Tech Stack
* **Language:** Java
* **Framework:** Spring Boot
* **Build Tool:** Apache Maven (with Maven Wrapper included)
* **Security:** Spring Security
* **Data Persistence:** Spring Data JPA / Hibernate
* **Testing:** JUnit / Spring Boot Test

## 📁 Project Structure
```text
student-management-Uploadable/
├── .mvn/wrapper/                  # Maven wrapper files
├── src/
│   ├── main/
│   │   ├── java/com/example/ucs067/studentmanagement/
│   │   │   ├── config/
│   │   │   │   └── SecurityConfig.java          # Spring Security configuration
│   │   │   ├── controller/
│   │   │   │   └── HelloController.java         # REST API controllers
│   │   │   ├── exception/
│   │   │   │   └── GlobalExceptionHandler.java  # Centralized error handling
│   │   │   ├── repository/
│   │   │   │   ├── CourseRepository.java        # Data access for Courses
│   │   │   │   └── StudentRepository.java       # Data access for Students
│   │   │   ├── Course.java                      # Course Entity model
│   │   │   ├── Student.java                     # Student Entity model
│   │   │   └── StudentManagementApplication.java # Main entry point
│   │   └── resources/
│   │       ├── static/                          # Static web assets
│   │       ├── templates/                       # View templates (if applicable)
│   │       └── application.properties           # Application & DB configurations
│   └── test/
│       └── java/com/example/ucs067/studentmanagement/
│           └── StudentManagementApplicationTests.java # Application tests
├── HELP.md                        # Spring Boot generated reference guide
├── mvnw / mvnw.cmd                # Maven wrapper executables
└── pom.xml                        # Maven dependencies and build configuration
```

## ⚙️ Prerequisites
Before running this project, ensure you have the following installed:
* **Java Development Kit (JDK)** (Java 17 or higher recommended—check `pom.xml` for exact version)
* **Database** (e.g., MySQL, PostgreSQL, or H2—check `application.properties` for configured driver)
* **Git** (optional, for version control)

## 🚀 Getting Started

1. **Extract or Clone the Repository:**
   Unzip the project archive and navigate into the root directory:
   ```bash
   cd student-management-Uploadable
   ```

2. **Build the Project:**
   Use the included Maven Wrapper to download dependencies and build the application:
   * **Linux/macOS:**
     ```bash
     ./mvnw clean install
     ```
   * **Windows:**
     ```cmd
     mvnw.cmd clean install
     ```

3. **Run the Application:**
   * **Linux/macOS:**
     ```bash
     ./mvnw spring-boot:run
     ```
   * **Windows:**
     ```cmd
     mvnw.cmd spring-boot:run
     ```
   The application will start on the default port (`http://localhost:8080`) unless configured otherwise in `application.properties`.

## 🔧 Configuration
Check `src/main/resources/application.properties` to verify or update your environment settings, such as:
* Server port (`server.port`)
* Database connection URL, username, and password (`spring.datasource.*`)
* JPA / Hibernate DDL settings (`spring.jpa.hibernate.ddl-auto`)
* Security credentials (if configured via properties or `SecurityConfig.java`)

## 🔌 API Endpoints
*(Note: Update this section with exact routes from `HelloController.java`)*

| Method | Endpoint | Description |
| :--- | :--- | :--- |
| `GET` | `/api/students` | Retrieve all students |
| `POST` | `/api/students` | Create a new student record |
| `GET` | `/api/courses` | Retrieve all courses |
| `POST` | `/api/courses` | Create a new course |

## 🧪 Running Tests
To execute the test suite (`StudentManagementApplicationTests`), run:
```bash
./mvnw test
```
