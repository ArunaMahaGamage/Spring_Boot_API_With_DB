
---

```markdown
# Spring Boot API With Database

A simple **Spring Boot REST API** project demonstrating database integration using **Spring Data JPA** and **MySQL**.  
This application provides REST endpoints to manage **Book** records.

---

## 📌 Features

- Spring Boot REST API
- MySQL database integration
- Spring Data JPA
- Maven-based project
- Basic CRUD operations
- Clean layered architecture

---

## 🛠️ Technologies Used

- Java
- Spring Boot
- Spring Data JPA
- MySQL
- Maven

---

## 📁 Project Structure

```

Spring_Boot_API_With_DB
├── src
│   └── main
│       ├── java
│       │   └── com.aruna.apidb
│       │       ├── controller
│       │       ├── model
│       │       └── repository
│       └── resources
│           └── application.properties
├── pom.xml
└── .gitignore

````

---

## 🚀 Getting Started

### 1️⃣ Clone the Repository

```bash
git clone https://github.com/ArunaMahaGamage/Spring_Boot_API_With_DB.git
cd Spring_Boot_API_With_DB
````

---

### 2️⃣ Database Configuration

Create a MySQL database:

```sql
CREATE DATABASE springdb;
```

Update `application.properties`:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/springdb
spring.datasource.username=YOUR_USERNAME
spring.datasource.password=YOUR_PASSWORD
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
```

---

### 3️⃣ Run the Application

```bash
mvn clean install
mvn spring-boot:run
```

Application will start at:

```
http://localhost:8080
```

---

## 🔗 API Endpoints

### ➕ Add Book

**POST**

```
/geek/addbook
```

**Request Body (JSON):**

```json
{
  "bookName": "Spring Boot Guide",
  "isbnNumber": "9781234567890"
}
```

---

### 📚 Get All Books

**GET**

```
/geek/books
```

---

## 🧪 Testing

You can test the API using:

* Postman
* Insomnia
* curl

Example:

```bash
curl http://localhost:8080/geek/books
```

---

## 📌 Notes

* Uses `@RestController` and `@RequestBody`
* Spring Data JPA handles database operations
* Easy to extend for full CRUD support

---
