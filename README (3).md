# InkWell — Blog Platform with Comments

A full-stack blogging application built with Java 17, Spring Boot, Spring Security, Spring Data JPA, MySQL, HTML, CSS and JavaScript.

## Features

- User registration and login
- BCrypt password hashing
- Server-side session authentication using an HttpOnly cookie
- Public post browsing
- Create, edit and delete your own posts
- Add comments to posts
- Edit and delete your own comments
- Ownership checks on all write operations
- Request validation and API error responses
- Responsive frontend

## Requirements

- JDK 17 or later
- Maven 3.8+
- MySQL 8+
- IntelliJ IDEA, Eclipse or VS Code (optional)

## Run locally

1. Start MySQL.
2. Create the database:

   ```sql
   CREATE DATABASE blog_platform;
   ```

3. Open this project folder in your IDE.
4. Configure database credentials in `src/main/resources/application.properties`, or set environment variables:

   - `DB_URL` (default: `jdbc:mysql://localhost:3306/blog_platform?...`)
   - `DB_USERNAME` (default: `root`)
   - `DB_PASSWORD` (default: empty)

5. Run the application:

   ```bash
   mvn spring-boot:run
   ```

6. Open **http://localhost:8080** in your browser.

Hibernate creates/updates the tables from the entity classes (`spring.jpa.hibernate.ddl-auto=update`). `database/schema.sql` is also included as a manual schema reference. Do not use `ddl-auto=update` as a production migration strategy; use Flyway or Liquibase for production.

## REST API

All request and response bodies use JSON. The browser frontend and API are served from the same origin. Login creates a server-side session; the browser sends the session cookie automatically.

| Method | Endpoint | Access | Purpose |
|---|---|---|---|
| POST | `/api/auth/register` | Public | Register |
| POST | `/api/auth/login` | Public | Login |
| GET | `/api/auth/me` | Authenticated | Current user |
| POST | `/api/auth/logout` | Authenticated | Logout |
| GET | `/api/posts` | Public | List posts |
| GET | `/api/posts/{id}` | Public | Get one post |
| POST | `/api/posts` | Authenticated | Create post |
| PUT | `/api/posts/{id}` | Owner | Update post |
| DELETE | `/api/posts/{id}` | Owner | Delete post and its comments |
| GET | `/api/posts/{postId}/comments` | Public | List comments |
| POST | `/api/posts/{postId}/comments` | Authenticated | Add comment |
| PUT | `/api/comments/{commentId}` | Owner | Update comment |
| DELETE | `/api/comments/{commentId}` | Owner | Delete comment |

### Example requests

Register:

```json
{
  "name": "Asha",
  "email": "asha@example.com",
  "password": "password123"
}
```

Login:

```json
{
  "email": "asha@example.com",
  "password": "password123"
}
```

Create a post:

```json
{
  "title": "My first blog",
  "content": "This is my first post on InkWell."
}
```

Add a comment:

```json
{
  "content": "Great post!"
}
```

## Project structure

```text
blog-platform/
├── database/
│   └── schema.sql
├── src/main/java/com/example/blogplatform/
│   ├── config/       # Spring Security configuration
│   ├── controller/  # REST endpoints
│   ├── dto/          # Request and response records
│   ├── entity/       # JPA entities
│   ├── repository/  # Spring Data repositories
│   ├── service/      # Business logic and ownership checks
│   └── BlogPlatformApplication.java
├── src/main/resources/
│   ├── static/
│   │   ├── css/
│   │   ├── js/
│   │   └── index.html
│   └── application.properties
└── pom.xml
```

## Security and production notes

- Passwords are stored as BCrypt hashes, never as plain text.
- Content changes are restricted to the author.
- The session cookie is configured as HttpOnly and SameSite=Lax.
- This starter disables CSRF to keep the same-origin JSON demo straightforward. Before internet-facing production deployment, enable CSRF protection (or use a carefully designed stateless token strategy), enforce HTTPS, add rate limiting, configure secure cookie settings, add database migrations, and review logging and validation.
- Use a strong database password and keep credentials outside source control.
