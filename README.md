# Snippet Manager

A full-stack application for saving, managing and sharing code snippets. Users sign up, log in with JWT authentication, keep a personal library of snippets, and share snippets with other users with **Read** or **Write** access. Collaborators with write access see each other's edits **in real time** over WebSockets (STOMP over SockJS).

**Backend:** Java 17 · Spring Boot 3.4 · Spring Security · Spring Data JPA (Hibernate) · WebSocket (STOMP) · MySQL · JWT
**Frontend:** Next.js 15 · React 19 · Tailwind CSS · Monaco Editor

---

## ✨ Features

- **User registration and login** with form validation
- **JWT authentication**: every `/api/**` endpoint except register and login requires a valid token
- **Snippet management**: create, edit and delete code snippets, tagged by language
- **Code editor**: snippets are written and edited in the Monaco editor (the editor used in VS Code)
- **Sharing with permissions**: share a snippet with any number of users and give each one `Read` or `Write` access
- **Real-time collaboration**: when a collaborator edits a shared snippet, the change is broadcast to everyone viewing it over WebSockets
- **Dashboard** with three views: my snippets, snippets I've shared, and snippets shared with me
- **Search** across both language and code content
- **Pagination** on every dashboard list
- **Toast notifications** for success and error feedback

---

## 📸 Screenshots

| Login | Register (with validations) |
|---|---|
| ![Login](screenshots/Login%20Page.png) | ![Register validations](screenshots/Register%20Page%20validations.png) |

| Dashboard | Add a snippet |
|---|---|
| ![Dashboard](screenshots/User%20Dashboard%20with%20multiple%20entries.png) | ![Add snippet](screenshots/Add%20new%20snippet.png) |

| Search (language and code) | Read-only access for collaborators |
|---|---|
| ![Search](screenshots/Search%20function%20(searches%20across%20language%20and%20code).png) | ![Read only](screenshots/read%20only%20permission%20access.png) |

**Demo videos:**
- [Real-time collaborative updates](screenshots/Real%20time%20collaborative%20updates.mov)
- [WebSocket implementation](screenshots/WebSocket%20Implementation.mov)
- [JWT authentication](screenshots/JWT%20basic%20authentication.mov)

More screenshots are in the [`screenshots`](screenshots) folder.

---

## 🏗️ Architecture

```
Next.js frontend (localhost:3000)
   │  REST calls (axios) with  Authorization: Bearer <JWT>
   │  WebSocket (STOMP over SockJS) at /ws
   ▼
Spring Boot backend (localhost:8080)
   ├── JwtAuthFilter      validates the token on every /api/** request
   ├── Controllers        UserController, SnippetController, WebSocketController
   ├── Services           UserService, SnippetService
   └── Repositories       Spring Data JPA
   ▼
MySQL (snippet_manager database)
```

**Real-time flow:** a user editing a shared snippet sends the new code to `/app/editSnippet`. The server broadcasts it to `/topic/snippets/{snippetId}`, and every client subscribed to that topic updates its editor.

---

## 📚 Tech Stack

### Backend
- Java 17
- Spring Boot 3.4 (Web, Security, Data JPA, Validation, WebSocket)
- Hibernate (JPA implementation)
- MySQL (run locally via XAMPP / phpMyAdmin)
- JWT (`jjwt`)
- Lombok
- Maven

### Frontend
- Next.js 15 (App Router) and React 19
- Tailwind CSS
- Monaco Editor (`@monaco-editor/react`)
- STOMP over SockJS (`@stomp/stompjs`, `sockjs-client`)
- Axios
- React Toastify

### Tools
- IntelliJ IDEA / Eclipse, VS Code
- Postman
- Git & GitHub
- XAMPP / phpMyAdmin

---

## 📁 Project Structure

```
snippet_manager/                      ← repository root
├── snippet_manager/                  ← Spring Boot backend
│   ├── pom.xml
│   └── src/main/java/com/example/snippet_manager/
│       ├── config/
│       │   ├── SecurityConfig.java       security rules, CORS
│       │   └── WebSocketConfig.java      STOMP endpoint and message broker
│       ├── controller/
│       │   ├── UserController.java
│       │   ├── SnippetController.java
│       │   └── WebSocketController.java
│       ├── dto/
│       │   ├── UserDTO.java
│       │   ├── LoginDTO.java
│       │   ├── SnippetDTO.java
│       │   ├── SharedSnippetDTO.java
│       │   └── SnippetEditRequest.java
│       ├── model/
│       │   ├── User.java
│       │   ├── Snippet.java
│       │   └── SharedSnippet.java
│       ├── repository/
│       │   ├── UserRepository.java
│       │   ├── SnippetRepository.java
│       │   └── SharedSnippetRepository.java
│       ├── security/
│       │   └── JwtAuthFilter.java
│       ├── service/
│       │   ├── UserService.java
│       │   └── SnippetService.java
│       ├── util/
│       │   └── JwtUtil.java
│       └── SnippetManagerApplication.java
├── snippet_manager_frontend/         ← Next.js frontend
│   └── src/
│       ├── app/
│       │   ├── login/
│       │   ├── register/
│       │   ├── user/dashboard/
│       │   └── snippets/edit/
│       └── services/websocket.js
├── screenshots/
└── snippet_manager.sql               ← database schema and demo data
```

---

## 🗄️ Database

Three tables:

| Table | Purpose |
|---|---|
| `users` | Registered users (email is unique) |
| `snippets` | Code snippets. Each has an owner (`user_id`), a `language`, the code, and a `collaboration` flag (`Yes`/`No`) |
| `shared_snippets` | One row per user a snippet is shared with: `snippet_id`, `shared_user_id`, and `permission` (`Read` or `Write`) |

---

## ⚙️ Setup Instructions

### Prerequisites
- Java 17 or higher
- Node.js and npm
- XAMPP (with MySQL)
- Git

Maven doesn't need to be installed separately. The backend includes the Maven wrapper (`mvnw`).

### 1. Clone the repository

```bash
git clone https://github.com/shreya-raii/snippet_manager.git
cd snippet_manager
```

### 2. Set up the database

1. Start **Apache** and **MySQL** from the XAMPP control panel.
2. Open http://localhost/phpmyadmin.
3. Create a database named `snippet_manager`.
4. Load the tables in one of two ways:
   - **With demo data (recommended):** select the database, go to **Import**, and import `snippet_manager.sql` from the repository root.
   - **Empty:** skip the import. Hibernate creates the tables automatically on first run (`spring.jpa.hibernate.ddl-auto=update`).

### 3. Configure the backend

Open `snippet_manager/src/main/resources/application.properties` and check the database settings:

```properties
spring.datasource.url=jdbc:mysql://localhost:3307/snippet_manager
spring.datasource.username=root
spring.datasource.password=
```

> The project uses MySQL on port **3307**. XAMPP's default is **3306**, so change the port in the URL if your MySQL runs on 3306.

**Set the JWT secret.** The key used to sign login tokens is read from an environment variable so it isn't stored in the code:

```properties
jwt.secret=${JWT_SECRET}
```

Set `JWT_SECRET` to any long random string before starting the backend:

```bash
# macOS / Linux
export JWT_SECRET=your_long_random_secret_key

# Windows (Command Prompt)
set JWT_SECRET=your_long_random_secret_key
```

In IntelliJ, you can instead add it under **Run → Edit Configurations → Environment variables**.

### 4. Run the backend

```bash
cd snippet_manager
./mvnw spring-boot:run        # on Windows: mvnw.cmd spring-boot:run
```

The API starts on **http://localhost:8080**.

### 5. Run the frontend

In a new terminal, from the repository root:

```bash
cd snippet_manager_frontend
npm install
npm run dev
```

The app opens on **http://localhost:3000**.

### 6. Log in

If you imported `snippet_manager.sql`, you can log in with a demo account, for example `shreya@gmail.com` / `12345678`. Otherwise, register a new user.

---

## 📊 API Reference

All endpoints except `/api/register` and `/api/login` need this header:

```
Authorization: Bearer <JWT token>
```

### Users

| Method | Endpoint        | Description                         |
|--------|-----------------|-------------------------------------|
| POST   | `/api/register` | Register a new user                 |
| POST   | `/api/login`    | Log in and receive a JWT token      |
| GET    | `/api/users`    | List users (used to pick collaborators) |

### Snippets

| Method | Endpoint                                 | Description                                   |
|--------|------------------------------------------|-----------------------------------------------|
| GET    | `/api/snippets/user/{userId}`            | Snippets owned by the user                    |
| GET    | `/api/snippets/collaborated/{userId}`    | The user's snippets that are shared with others |
| GET    | `/api/snippets/shared/{userId}`          | Snippets other users have shared with this user |
| POST   | `/api/snippets/create`                   | Create a snippet (and its collaborators)      |
| POST   | `/api/snippets/update`                   | Update a snippet                              |
| POST   | `/api/snippets/delete`                   | Delete a snippet (send its `id` in the body)  |
| POST   | `/api/snippets/getCollaborators`         | List a snippet's collaborators (send its `id`) |

### WebSocket (STOMP over SockJS)

| Item | Value | Purpose |
|------|-------|---------|
| Connection endpoint | `/ws` | Open the SockJS connection |
| Send edits to | `/app/editSnippet` | Body: `{ "snippetId": "...", "code": "..." }` |
| Subscribe to | `/topic/snippets/{snippetId}` | Receive live edits for one snippet |

---

## 🧪 Trying the API in Postman

1. Send `POST /api/login` with:
   ```json
   { "email": "shreya@gmail.com", "password": "12345678" }
   ```
2. Copy the token from the response.
3. In Postman, open **Authorization**, choose **Bearer Token**, and paste the token.
4. Call any snippet endpoint, for example `GET /api/snippets/user/1`.

---

## 🚀 Contribution

Pull requests are welcome. For major changes, please open an issue first to discuss what you would like to change.
