# 📈 Trading Platform – Full Stack Application

A full-stack Trading Platform built using Spring Boot (Backend) and React (Frontend) that allows users to view market data, manage authentication, and perform trading-related operations with secure payment integration.

---

## 🚀 Features

- 🔐 User Authentication & Authorization (JWT + OAuth2)
- 📊 Market data integration (CoinGecko API)
- 💳 Payment Gateway Integration  
  - Stripe  
  - Razorpay
- 📩 Email Notifications (Gmail SMTP)
- 🧾 Secure REST APIs
- 🎨 Modern React Frontend
- 🗄️ MySQL Database with JPA & Hibernate

---

## 🛠️ Tech Stack

### Backend
- Java 22
- Spring Boot 3.2.x
- Spring Security (JWT, OAuth2)
- Spring Data JPA
- Hibernate
- MySQL
- Maven

### Frontend
- React (Vite)
- JavaScript (ES6)
- Axios
- HTML5, CSS3

### Tools & Services
- Git & GitHub
- Stripe Payment Gateway
- Razorpay Payment Gateway
- CoinGecko API
- Gmail SMTP

---

## 📂 Project Structure

trading-platform
│
├── Source Code
│   ├── Backend-Spring boot
│   │   ├── src/main/java
│   │   └── src/main/resources
│   │
│   └── Frontend-React
│       ├── src
│       ├── public
│       └── package.json
│
├── .gitignore
├── README.md
└── application-example.properties

---

## ⚙️ How to Run Locally

### 🔹 Prerequisites
- Java 17+
- Node.js (LTS)
- MySQL
- Git

---

### 🔹 Backend Setup (Spring Boot)

1. Navigate to backend directory:
   cd Source Code/Backend-Spring boot

2. Create application.properties using application-example.properties as reference.

3. Configure database and API keys:
   spring.datasource.url=jdbc:mysql://localhost:3306/your_db  
   spring.datasource.username=root  
   spring.datasource.password=your_password  

4. Run backend:
   mvn spring-boot:run

Backend will start on:
http://localhost:5454

---

### 🔹 Frontend Setup (React)

1. Navigate to frontend directory:
   cd Source Code/Frontend-React

2. Install dependencies:
   npm install

3. Create .env file:
   VITE_API_BASE_URL=http://localhost:5454

4. Run frontend:
   npm run dev

Frontend will start on:
http://localhost:5173

---

## 🔐 Environment & Security

- Sensitive files are excluded using .gitignore
- Secrets are managed via:
  - application.properties
  - .env
- Example configuration files are provided for reference

---


## 👤 Author

Shorya Dalal  
B.Tech – Computer Science  
Full Stack Java Developer  


