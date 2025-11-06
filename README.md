# Full Stack Expense Tracker

A full-featured **Personal Expense Management System** built using **Spring Boot** and **Thymeleaf**.  
This application allows users to **record**, **view**, **analyze**, and **manage** their expenses with helpful insights and data visualizations.

---

## 🚀 Features

### 🔐 Authentication
- User Registration (Secure password storage)
- User Login using Spring Security
- Session-based authentication & Logout

### 🏠 Dashboard
- Total Monthly Expense
- Number of Transactions this Month
- Top Spending Category
- Recently Added Transactions
- Category-wise Spending Chart (Pie / Bar)

### 💳 Transactions Module
- Add New Expense (category, amount, date & description)
- View All Transactions (with pagination)
- Edit & Delete Transactions

### 🏷 Categories
- View all categories
- View expenses category-wise
- Category total spending summary

### 📊 Reports & Analytics
- Filter by Date Range, Category, or Amount Range
- Daily & Monthly Expense Overview
- Comparison with Last Month
- Peak Spending Day
- Export Report as **PDF** / **Excel**

### 👤 Profile
- View User Account Details
- Total Transactions Count (monthly & lifetime)

---

## 🛠 Tech Stack

| Layer            | Technology                           |
|------------------|--------------------------------------|
| Frontend         | HTML, CSS, JavaScript, Thymeleaf     |
| Backend          | Java 17, Spring Boot                 |
| Security         | Spring Security                      |
| Database         | MySQL (JPA/Hibernate)                |
| Charts           | Chart.js                             |
| Build Tool       | Maven                                |
| Version Control  | Git & GitHub                         |

---

## 📁 Project Structure

src/
├─ main/
│ ├─ java/com/yourname/expensetracker/
│ │ ├─ controller/ # Web Controllers
│ │ ├─ service/ # Business Logic Layer
│ │ ├─ repository/ # Spring Data JPA Repositories
│ │ ├─ entity/ # Database Entities / Models
│ │ └─ ExpenseTrackerApplication.java # Main Spring Boot Application Class
│ │
│ └─ resources/
│ ├─ templates/ # Thymeleaf HTML Templates
│ ├─ static/ # CSS, JavaScript, Images
│ └─ application.properties # App Configurations (DB, Security, etc.)
│
└─ test/ # Unit & Integration Tests

## 🛠️ Configure the Database

```properties
spring.datasource.username=YOUR_USERNAME
spring.datasource.password=YOUR_PASSWORD
spring.jpa.hibernate.ddl-auto=update