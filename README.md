# Snippet Manager

A full-stack application for saving, managing and sharing code snippets securely. Users sign up, log in with JWT-based authentication, manage their personal snippets, and collaborate on shared snippets in real time over WebSockets with read or write permissions.

**Backend:** Java 17 · Spring Boot · Spring Security · JPA (Hibernate) · WebSocket · MySQL · JWT
**Frontend:** Next.js

---

## ✨ Features

- User registration and login
- JWT-based authentication for all protected endpoints
- Create, read, update and delete personal code snippets
- **Collaborative snippets**: share a snippet with other users and give each one `read` or `write` access
- **Real-time collaboration**: edits to shared snippets are pushed to collaborators over WebSockets
- Request validation and centralised error handling
- MySQL schema with foreign keys and cascading deletes

---

## 📚 Tech Stack

### Backend
- Java 17+
- Spring Boot (Web, Security, Data JPA, Validation, WebSocket)
- Hibernate (JPA implementation)
- MySQL 8 (run locally via XAMPP / phpMyAdmin)
- JWT (JSON Web Tokens)
- Lombok
- Maven

### Frontend
- Next.js
- npm (v10.9.2)

### Tools
- IntelliJ IDEA / Eclipse
- Postman
- Git & GitHub
- XAMPP / phpMyAdmin

---

## ⚙️ Setup Instructions

### Prerequisites
- Java 17 or higher
- Maven (or use the included Maven wrapper, `./mvnw`)
- Node.js with npm
- XAMPP (with MySQL)
- Git

### 1. Clone the repository

```bash
git clone https://github.com/shreya-raii/snippet_manager.git
cd snippet_manager
```

### 2. Set up the MySQL database

1. Start **Apache** and **MySQL** from the XAMPP control panel.
2. Open http://localhost/phpmyadmin.
3. Create the database:

```sql
CREATE DATABASE snippet_manager;
```

You can then create the tables in one of two ways:

- **Option A: let Hibernate create them.** With `spring.jpa.hibernate.ddl-auto=update` (set in step 3), the tables are created or updated automatically the first time the application starts.
- **Option B: create them manually** by running the SQL below in phpMyAdmin:

```sql
USE snippet_manager;

CREATE TABLE users (
  id INT AUTO_INCREMENT PRIMARY KEY,
  first_name VARCHAR(50) NOT NULL,
  last_name VARCHAR(50) NOT NULL,
  email VARCHAR(100) NOT NULL UNIQUE,
  password VARCHAR(255) NOT NULL
);

CREATE TABLE snippets (
  id INT AUTO_INCREMENT PRIMARY KEY,
  user_id INT NOT NULL,
  language VARCHAR(50) NOT NULL,
  code TEXT NOT NULL,
  FOREIGN KEY (user_id) REFERENCES users(id) ON DELETE CASCADE
);

CREATE TABLE collaborated_snippets (
  cs_id INT AUTO_INCREMENT PRIMARY KEY,
  language VARCHAR(100),
  code TEXT,
  collaborated_by INT NOT NULL,           -- user who created the snippet
  collaborated_with TEXT,                 -- comma-separated user IDs, e.g. "3,5,9"
  permission_type ENUM('read', 'write') DEFAULT 'read',
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

### 3. Configure Spring Boot

Update `src/main/resources/application.properties`:

```properties
spring.datasource.url=jdbc:mysql://localhost:3306/snippet_manager
spring.datasource.username=root
spring.datasource.password=
spring.jpa.hibernate.ddl-auto=update
spring.jpa.show-sql=true
spring.jpa.properties.hibernate.dialect=org.hibernate.dialect.MySQL8Dialect
```

> The empty password is XAMPP's default for the `root` user. Change it if your MySQL setup uses a password.

### 4. Run the backend

```bash
./mvnw spring-boot:run
```

The API starts on **http://localhost:8080** by default.

### 5. Run the frontend

```bash
cd <frontend-folder>
npm install
npm run dev
```

The frontend starts on **http://localhost:3000** by default.

---

## 📋 Folder Structure (Backend)

```
snippet_manager/
├── controller/
│   ├── SnippetController
│   └── UserController
├── dto/
│   ├── UserDTO
│   ├── LoginDTO
│   └── SnippetDTO
├── model/
│   ├── Snippet
│   └── User
├── repository/
│   ├── UserRepository
│   └── SnippetRepository
├── service/
│   ├── UserService
│   └── SnippetService
├── config/
│   └── SecurityConfig
├── SnippetManagerApplication.java
└── application.properties
```

---

## 📊 API Endpoints

All endpoints except register and login require the header:

```
Authorization: Bearer <JWT token>
```

### Authentication

| Method | Endpoint        | Description                     |
|--------|-----------------|---------------------------------|
| POST   | `/api/register` | Register a new user             |
| POST   | `/api/login`    | Log in and receive a JWT token  |

### Snippets

| Method | Endpoint                    | Description                  |
|--------|-----------------------------|------------------------------|
| GET    | `/api/snippets`             | List the user's snippets     |
| POST   | `/api/snippets/create`      | Create a new snippet         |
| PUT    | `/api/snippets/update/{id}` | Update a snippet             |
| DELETE | `/api/snippets/delete/{id}` | Delete a snippet             |

### Collaboration

| Method | Endpoint                     | Description                                  |
|--------|------------------------------|----------------------------------------------|
| <METHOD> | `<collaboration-endpoint>` | Share a snippet with users (read/write)      |
| <METHOD> | `<collaboration-endpoint>` | List snippets shared with the current user   |

### WebSocket

| Endpoint          | Description                                      |
|-------------------|--------------------------------------------------|
| `<ws-endpoint>`   | Real-time updates for collaborative snippets     |

---

## 🧪 Testing with Postman

1. Call `POST /api/register` to create a user.
2. Call `POST /api/login` and copy the token from the response.
3. In Postman, set **Authorization → Bearer Token** to that token.
4. Call the snippet endpoints.

---

## 🚀 Contribution

Pull requests are welcome. For major changes, please open an issue first to discuss what you would like to change.
