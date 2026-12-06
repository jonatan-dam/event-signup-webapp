# Event sign-up web app (Spring MVC)

A web app for signing up participants for an event. It has user registration, login/logout, server-side input validation and a participant list that only logged-in users can see. University group assignment (DAT108, HVL, autumn 2024).

## Highlights
- **Secure password storage:** a random 16-byte salt per user plus PBKDF2 hashing (`PassordService`). Passwords are never stored in plain text.
- **Validation:** Bean Validation plus a custom `InputValidator` for names, phone numbers and passwords, with unit tests
- **Session-based login** through a small `LoginUtil` helper, so protected pages redirect when no one is logged in
- **No credentials in code:** database login is read from the `DB_USER` / `DB_PASSWORD` environment variables

## Tech
Java 17 · Spring Boot · Spring MVC · Spring Data JPA · PostgreSQL · JSP/JSTL · JUnit · Maven

## Running
```bash
export DB_USER=... DB_PASSWORD=...
cd dat108-oblig4-del2
./mvnw spring-boot:run   # then open http://localhost:8080
```
The database schema is in `dat108-oblig4-del2/deltager.sql`.

## Screenshots
<!-- Add 2 screenshots: sign-up form and participant list -->
