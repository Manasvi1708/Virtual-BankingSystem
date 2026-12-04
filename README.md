# 🏦 Virtual Banking System

A full-stack Virtual Banking System developed using **Java Spring Boot, MySQL, and HTML, CSS, and JavaScript**. The application provides a digital banking experience with dedicated functionalities for customers and administrators, including account management, fund transfers, deposits, withdrawals, and transaction tracking.

---

## 📌 Project Overview

The Virtual Banking System is designed to simulate essential banking operations through a web-based application. It provides customers with an interface to manage their accounts and perform financial transactions, while administrators can manage customer accounts and monitor administrative activities.

The project follows a layered backend architecture using Spring Boot and Spring Data JPA, with MySQL for persistent data storage.

## ✨ Features

### 👤 Customer Module

- User Registration and Login
- Deposit Money
- Withdraw Money
- Transfer Funds to Another Customer
- View Account Balance
- View Account Details
- View Transaction History (Passbook)
- Update Personal Information
- Change Password

### 🛡️ Administrator Module

- Add New Customer Accounts
- Delete Customer Accounts
- View All Registered Customers
- Search Customer Records
- Sort Customers by Account Fields
- View Administrative History

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Java 17 | Backend Programming Language |
| Spring Boot 3.5.9 | Backend Framework |
| Spring Data JPA | Database Operations |
| MySQL | Relational Database |
| Lombok | Reducing Boilerplate Code |
| Maven | Build and Dependency Management |
| HTML5 | Frontend Structure |
| CSS3 | Frontend Styling |
| JavaScript | Frontend Functionality |

## 🏗️ Project Structure

```text
VirtualBankingSystem/
│
├── src/
│   ├── main/
│   │   ├── java/com/vbs/demo/
│   │   │   ├── controller/       # REST API Controllers
│   │   │   ├── dto/              # Request and Response Models
│   │   │   ├── models/           # JPA Entity Classes
│   │   │   ├── repositories/     # Database Repositories
│   │   │   └── VbsApplication.java
│   │   │
│   │   └── resources/
│   │       └── static/           # HTML, CSS and JavaScript Files
│   │
│   └── test/
│       └── java/com/vbs/demo/    # Test Classes
│
├── pom.xml                       # Maven Configuration
├── mvnw                          # Maven Wrapper (Linux/macOS)
├── mvnw.cmd                      # Maven Wrapper (Windows)
└── README.md
```

## ⚙️ Prerequisites

Before running the project, make sure you have installed:

- JDK 17 or later
- Maven 3.6 or later
- MySQL 8 or later
- Git
- An IDE such as IntelliJ IDEA, Eclipse, or VS Code

## 🗄️ Database Configuration

### Step 1: Create the Database

Open MySQL Workbench or your MySQL terminal and execute:

```sql
CREATE DATABASE vbs;
```

### Step 2: Configure Database Connection

Create the following file:

`src/main/resources/application.properties`

Add the following configuration:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/vbs
spring.datasource.username=YOUR_USERNAME
spring.datasource.password=YOUR_PASSWORD
spring.datasource.driver-class-name=com.mysql.cj.jdbc.Driver

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

**Note:** Replace `YOUR_USERNAME` and `YOUR_PASSWORD` with your local MySQL credentials. Do not upload actual database credentials to GitHub.

## 🚀 Installation and Setup

### Step 1: Clone the Repository

```bash
git clone https://github.com/varadbaraskar27-blip/VirtualBankingSystem.git
```

### Step 2: Navigate to the Project Directory

```bash
cd VirtualBankingSystem
```

### Step 3: Configure the Database

Create the `vbs` database and configure your MySQL credentials in `application.properties` as explained above.

### Step 4: Run the Application

**Windows:**

```bash
mvnw.cmd spring-boot:run
```

**Linux / macOS:**

```bash
./mvnw spring-boot:run
```

### Step 5: Access the Application

Once the application starts successfully, open your browser and visit:

```text
http://localhost:8080/home.html
```

## 🔗 API Overview

The application exposes REST APIs for customer and administrator operations.

| HTTP Method | Endpoint | Description |
|---|---|---|
| POST | `/register` | Register a new customer |
| POST | `/login` | Authenticate a user |
| GET | `/get-details/{id}` | Retrieve account details |
| POST | `/update` | Update account information |
| POST | `/deposit` | Deposit funds |
| POST | `/withdraw` | Withdraw funds |
| POST | `/transfer` | Transfer funds |
| GET | `/passbook/{id}` | Retrieve transaction history |
| GET | `/users` | Retrieve all customers |
| POST | `/add/{adminId}` | Add a customer as administrator |
| DELETE | `/delete-user/{userId}/admin/{adminId}` | Delete a customer |

## 🧪 Testing

To execute the available test suite, run:

**Windows:**

```bash
mvnw.cmd test
```

**Linux / macOS:**

```bash
./mvnw test
```

## 🔒 Security Notice

This project is developed for educational and learning purposes.

The current implementation has certain security limitations:

- Authentication credentials are stored and compared directly.
- CORS currently allows requests from all origins.
- API routes do not enforce server-side authorization.

Therefore, this application should not be used to process real financial data or deployed as a production banking system without implementing appropriate security measures.

Recommended improvements include:

- Password hashing using BCrypt.
- JWT-based authentication.
- Role-Based Access Control (RBAC).
- Server-side authorization.
- Input validation and secure error handling.
- Proper database transaction management.

## 🔮 Future Enhancements

- Implement secure authentication and authorization.
- Integrate OTP-based verification.
- Generate downloadable PDF transaction statements.
- Improve transaction security and validation.
- Enhance the user interface and dashboard.
- Add advanced transaction analytics.

## 👨‍💻 Author

**Manasvi Mahesh Gome**

Computer Engineering Student

GitHub: https://github.com/Manasvi1708

⭐ If you find this project interesting, consider giving the repository a star!

**Built with Java, Spring Boot, MySQL, and a passion for software development.**
