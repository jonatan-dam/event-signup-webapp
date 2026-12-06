# Event sign-up web app

Course project in DAT108 at HVL, autumn 2024. A web app for signing up participants to an event, built with Spring Boot, Spring MVC, Spring Data JPA, JSP and PostgreSQL.

## What it does

A visitor fills in a sign-up form with first name, last name, mobile number, gender and a password. The form is validated on the server, and invalid input sends the user back to the form with a message explaining what was wrong. After signing up, the participant is logged in and shown a confirmation page, and from there can see the list of everyone who has signed up. The list is only available to logged-in users. Participants can log out and log back in with their mobile number and password.

## How it is built

The app follows the usual Spring layering: controllers for sign-up, login, logout and the participant list, a service layer, and a JPA repository against a PostgreSQL table. Login state is kept in the HTTP session through a small helper class (`LoginUtil`).

Passwords are never stored in plain text. Each password gets a random 16-byte salt and is hashed with PBKDF2 (`PassordService`), and the hash and salt are stored with the participant. Input rules for names, mobile numbers and passwords are collected in `InputValidator`, which is covered by unit tests in `DeltagerValideringTest`.

The database username and password are not in the code. They are read from the environment variables `DB_USER` and `DB_PASSWORD`.

## Running it

You need Java 17, Maven and a PostgreSQL database. Create the table with `dat108-oblig4-del2/deltager.sql`, then:

```bash
export DB_USER=... DB_PASSWORD=...
cd dat108-oblig4-del2
mvn spring-boot:run
```

The app runs on http://localhost:8080.
