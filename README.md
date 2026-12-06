# Event sign-up web app

Course project in DAT108 at HVL, autumn 2024. A Spring MVC app where people sign up for an event. Users register and log in, and only logged-in users can see the list of participants.

Passwords are stored as salted PBKDF2 hashes, input is validated on the server, and the database login is read from the environment variables `DB_USER` and `DB_PASSWORD`.

Built with Java 17, Spring Boot, Spring MVC, Spring Data JPA, JSP and PostgreSQL.

## Running it

```bash
export DB_USER=... DB_PASSWORD=...
cd dat108-oblig4-del2
mvn spring-boot:run
```

Then open http://localhost:8080. The database schema is in `dat108-oblig4-del2/deltager.sql`.
