# 🏦 Virtual Banking System

A Java-based Virtual Banking System developed using Spring Boot and MySQL. The project demonstrates backend application development, database integration and REST-based web application architecture.

## 🚀 Overview

The Virtual Banking System is a software development project designed around the concept of digital banking.

It uses Java and Spring Boot to build the backend application, Spring Data JPA for database interaction and MySQL for persistent data storage.

The project demonstrates how Java-based backend technologies can be used to develop and organize a banking application.

## ✨ Project Highlights

- **Spring Boot Backend:** Java-based backend application.
- **Database Integration:** MySQL database connectivity.
- **Spring Data JPA:** Database interaction and persistence.
- **REST Web Application:** Backend development using Spring Web.
- **Lombok Integration:** Reduces repetitive Java boilerplate code.
- **Maven Build Management:** Dependency management and project building.
- **Layered Application Development:** Supports structured Java application development.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Java 17 | Backend programming language |
| Spring Boot 3.5.9 | Backend application framework |
| Spring Web | Web application development |
| Spring Data JPA | Database interaction |
| MySQL | Relational database |
| Hibernate | JPA implementation |
| Lombok | Reduces boilerplate code |
| Maven | Build and dependency management |
| Git & GitHub | Version control |

## 📂 Project Structure

```text
Virtual-BankingSystem/
│
└── VirtualBankingSystem-17/
    │
    ├── src/
    │   ├── main/
    │   │   ├── java/
    │   │   │   └── com/vbs/demo/
    │   │   │
    │   │   └── resources/
    │   │
    │   └── test/
    │
    ├── pom.xml
    └── README.md
```

## ⚙️ Installation and Setup

### Prerequisites

- Java Development Kit (JDK) 17
- MySQL Server
- Maven
- IDE such as IntelliJ IDEA, Eclipse or Visual Studio Code
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/Manasvi1708/Virtual-BankingSystem.git
```

### 2. Navigate to the Project Directory

```bash
cd Virtual-BankingSystem/VirtualBankingSystem-17
```

### 3. Configure MySQL

1. Start your MySQL server.
2. Create the database required by the application.
3. Open the project's Spring Boot configuration file.
4. Update the database URL, username and password according to your local MySQL configuration.

Example configuration:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/your_database_name
spring.datasource.username=your_mysql_username
spring.datasource.password=your_mysql_password

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

Replace the example values with the database settings required by your application. Keep credentials private and do not commit them to GitHub.

### 4. Build the Application

Using Maven:

```bash
mvn clean install
```

### 5. Run the Application

```bash
mvn spring-boot:run
```

Alternatively, run the main Spring Boot application class:

```text
VbsApplication.java
```

### 6. Access the Application

Once the Spring Boot application starts successfully, access the configured application endpoint through your browser or API testing tool.

The default Spring Boot HTTP port is 8080 unless configured differently.

## 🗄️ Database Integration

The application uses MySQL as its relational database.

Spring Data JPA is used to manage database interactions through Java persistence functionality.

Database configuration is maintained in the Spring Boot application configuration.

## 🏗️ Application Architecture

The application follows a Java Spring Boot backend architecture.

```text
       Client / API Request
                |
                v
       Spring Boot Application
                |
                v
          Spring Web
                |
                v
       Application Components
                |
                v
       Spring Data JPA
                |
                v
             MySQL
```

## 🧪 Testing

The project includes Spring Boot testing dependencies.

To execute the available tests using Maven:

```bash
mvn test
```

## 🔮 Future Enhancements

- Improved user authentication and authorization.
- Enhanced account management functionality.
- Transaction management and history.
- Improved input validation and error handling.
- Enhanced security features.
- Better reporting and dashboard functionality.
- Automated testing and performance improvements.

## 👩‍💻 Author

**Manasvi Mahesh Gome**

Computer Engineering Student

GitHub: [@Manasvi1708](https://github.com/Manasvi1708)

## 📄 License

Developed for educational and learning purposes.
