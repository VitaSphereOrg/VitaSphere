# 🏥 VitaSphere — Hospital Management System

> A modern, scalable Hospital Management System built using **Spring Boot Microservices** and **React.js** to simplify and digitize hospital operations.

![VitaSphere](https://img.shields.io/badge/VitaSphere-Hospital%20Management%20System-blue)
![Java](https://img.shields.io/badge/Java-17-orange)
![Spring%20Boot](https://img.shields.io/badge/Spring%20Boot-3.x-brightgreen)
![React](https://img.shields.io/badge/React-18-blue)
![MySQL](https://img.shields.io/badge/MySQL-8.0-blue)
![Microservices](https://img.shields.io/badge/Architecture-Microservices-purple)

---

## 📌 About The Project

**VitaSphere** is a full-stack Hospital Management System designed to manage and streamline various hospital operations through a centralized digital platform.

The application follows a **microservices architecture**, where different functionalities are divided into independent services. The frontend is developed using **React.js**, while the backend is powered by **Spring Boot**.

The system provides a scalable architecture that allows hospital staff and administrators to manage users, profiles, appointments, patients, doctors, and other hospital-related operations efficiently.

---

## 🎯 Objectives

* Digitize hospital management processes
* Reduce manual paperwork
* Centralize hospital-related information
* Provide secure and role-based access
* Build a scalable microservices-based backend
* Provide a responsive and user-friendly frontend
* Improve communication between different hospital modules

---

## ✨ Key Features

### 👤 User Management

* User registration and login
* User authentication
* Role-based access
* User profile management
* Secure API access

### 🏥 Hospital Management

* Manage hospital-related information
* Manage doctors and patients
* Manage user profiles
* Centralized hospital data

### 📅 Appointment Management

* Schedule appointments
* View appointment details
* Manage appointment status
* Track doctor-patient appointments

### 👨‍⚕️ Doctor Management

* Doctor profile management
* Doctor information
* Patient association
* Appointment management

### 🧑‍🤝‍🧑 Patient Management

* Patient profile management
* Patient information
* Appointment history
* Patient-related records

### 🔐 Authentication & Authorization

* Secure login
* Token-based authentication
* Role-based authorization
* Protected APIs

### ⚙️ Microservices Architecture

* Independent services
* Service discovery using Eureka
* API Gateway
* Scalable backend architecture
* Communication between services

---

# 🏗️ System Architecture

VitaSphere follows a **Microservices Architecture**.

```text
                    ┌─────────────────────┐
                    │     React.js UI     │
                    │      Frontend       │
                    └──────────┬──────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │     API Gateway     │
                    │      GatewayMS      │
                    └──────────┬──────────┘
                               │
              ┌────────────────┼────────────────┐
              │                │                │
              ▼                ▼                ▼
       ┌─────────────┐  ┌─────────────┐  ┌─────────────┐
       │   UserMS    │  │  ProfileMS  │  │ Other       │
       │             │  │             │  │ Services    │
       └──────┬──────┘  └──────┬──────┘  └──────┬──────┘
              │                │                │
              └────────────────┼────────────────┘
                               │
                               ▼
                    ┌─────────────────────┐
                    │       MySQL         │
                    │      Database       │
                    └─────────────────────┘

                    ┌─────────────────────┐
                    │   Eureka Server     │
                    │  Service Discovery  │
                    └─────────────────────┘
```

---

# 🧩 Microservices

| Service           | Responsibility                              |
| ----------------- | ------------------------------------------- |
| **Eureka Server** | Service discovery and registration          |
| **GatewayMS**     | API Gateway and request routing             |
| **UserMS**        | User registration, login and authentication |
| **ProfileMS**     | User/doctor/patient profile management      |
| **Frontend**      | React-based user interface                  |

> Additional services can be added independently as the system grows.

---

# 🛠️ Tech Stack

## Frontend

* React.js
* JavaScript
* HTML5
* CSS3
* Bootstrap
* Axios
* React Router

## Backend

* Java
* Spring Boot
* Spring Web
* Spring Data JPA
* Spring Security
* REST APIs
* Hibernate
* Maven

## Microservices

* Spring Cloud
* Eureka Server
* Spring Cloud Gateway
* Service Discovery

## Database

* MySQL

## Development Tools

* IntelliJ IDEA / Eclipse
* Visual Studio Code
* Postman
* MySQL Workbench
* Git
* GitHub

---

# 📂 Project Structure

```text
VitaSphere/
│
├── Backend/
│   │
│   ├── EurekaServer/
│   │
│   ├── GatewayMS/
│   │
│   ├── UserMS/
│   │
│   └── ProfileMS/
│
├── Frontend/
│   │
│   └── vitasphere-frontend/
│
├── database/
│   └── database.sql
│
└── README.md
```

---

# 🚀 Getting Started

Follow these steps to run VitaSphere locally.

## 1️⃣ Prerequisites

Make sure you have the following installed:

* Java JDK 17+
* Maven
* Node.js
* npm
* MySQL
* Git
* IDE such as IntelliJ IDEA or Eclipse
* Postman (optional)

---

# 🔧 Backend Setup

### Step 1 — Clone the Repository

```bash
git clone https://github.com/YOUR-USERNAME/VitaSphere.git
```

```bash
cd VitaSphere
```

---

### Step 2 — Configure MySQL

Create the required database in MySQL.

```sql
CREATE DATABASE vitasphere;
```

Update the database configuration in each microservice's:

```text
application.properties
```

Example:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/vitasphere
spring.datasource.username=root
spring.datasource.password=YOUR_PASSWORD

spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

---

### Step 3 — Start Eureka Server

Navigate to:

```text
EurekaServer/
```

Run:

```bash
mvn spring-boot:run
```

The Eureka Server should start before the other microservices.

---

### Step 4 — Start UserMS

Navigate to:

```text
UserMS/
```

Run:

```bash
mvn spring-boot:run
```

---

### Step 5 — Start ProfileMS

Navigate to:

```text
ProfileMS/
```

Run:

```bash
mvn spring-boot:run
```

---

### Step 6 — Start GatewayMS

Navigate to:

```text
GatewayMS/
```

Run:

```bash
mvn spring-boot:run
```

The frontend communicates with the backend through the API Gateway.

---

# 💻 Frontend Setup

Navigate to the React project:

```bash
cd Frontend/vitasphere-frontend
```

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm start
```

The application will be available at:

```text
http://localhost:3000
```

---

# 🔄 Application Flow

The basic request flow is:

```text
User
  │
  ▼
React Frontend
  │
  ▼
API Gateway
  │
  ▼
Eureka Service Discovery
  │
  ├──────────────► UserMS
  │
  └──────────────► ProfileMS
                         │
                         ▼
                       MySQL
```

---

# 🔐 Security

The application implements authentication and authorization mechanisms to protect backend APIs.

Security features include:

* User authentication
* Token-based authentication
* Protected REST APIs
* Role-based authorization
* Request filtering
* Secure password handling

> **Important:** Never commit passwords, API keys, JWT secrets, database credentials, or other sensitive information to GitHub. GitHub recommends using security features such as secret scanning and push protection for repositories.

---

# 📡 API Testing

APIs can be tested using **Postman**.

Example request flow:

```text
React Frontend
      ↓
API Gateway
      ↓
Microservice
      ↓
Database
```

Example API categories:

```text
POST   /api/users/register
POST   /api/users/login
GET    /api/users/{id}

GET    /api/profile/{id}
PUT    /api/profile/{id}
POST   /api/profile
```

> Update the endpoints above according to the actual endpoints implemented in your project.

---

# 📸 Screenshots

Add screenshots of your application here.

Example:

```markdown
## 📸 Screenshots

### Login Page

![Login](screenshots/login.png)

### Dashboard

![Dashboard](screenshots/dashboard.png)

### Patient Management

![Patients](screenshots/patients.png)
```

Recommended screenshots:

* Login page
* Registration page
* Dashboard
* Patient management
* Doctor management
* Appointment page
* Profile page

---

# 📊 Future Enhancements

The following features can be added in future versions:

* 💊 Medicine and pharmacy management
* 🧪 Laboratory management
* 💳 Billing and payment management
* 📋 Electronic medical records
* 📧 Email notifications
* 📱 Mobile application
* 📊 Hospital analytics dashboard
* ☁️ Cloud deployment
* 🐳 Docker containerization
* 🔄 CI/CD pipeline

---

# 👨‍💻 Team

VitaSphere was developed as a collaborative full-stack project.

### Contributors

| Name             | Role                 |
| ---------------- | -------------------- |
| **Harsh Prasad** | Full Stack Developer |
| Team Member 2    | Backend Developer    |
| Team Member 3    | Frontend Developer   |
| Team Member 4    | Backend Developer    |
| Team Member 5    | Full Stack Developer |

> Replace the placeholder team-member names and roles with your actual team details.

---

# 📚 Learning Outcomes

Through this project, we gained practical experience in:

* Java development
* Spring Boot
* Spring Security
* REST API development
* Microservices architecture
* Service discovery
* API Gateway
* React.js
* MySQL
* Git & GitHub
* API testing with Postman
* Frontend-backend integration
* Team-based software development

---

# 🤝 Contributing

Contributions are welcome.

1. Fork the repository
2. Create a new branch

```bash
git checkout -b feature/your-feature
```

3. Commit your changes

```bash
git add .
git commit -m "Add your feature"
```

4. Push the branch

```bash
git push origin feature/your-feature
```

5. Create a Pull Request

---

# 📄 License

This project is developed for educational and demonstration purposes.

---

# ⭐ Support

If you find this project useful, consider giving the repository a ⭐ on GitHub.

---

## 🏥 VitaSphere

**Smart Healthcare. Connected Services. Better Management.**

Built with ❤️ using **Java, Spring Boot, Microservices, React.js and MySQL**.
