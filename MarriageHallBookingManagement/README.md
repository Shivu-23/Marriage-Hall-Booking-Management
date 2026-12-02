# Marriage Hall Booking Management System

A full-stack mini-project following the college general instructions: semantic HTML5, Bootstrap 5 and Vanilla JavaScript (`fetch`) served from Spring Boot `static/`; layered Spring Boot REST API; Spring Data JPA; and MySQL persistence.

## Technology stack
- Java 17, Spring Boot 3.3.5, Maven
- Spring Web, Spring Data JPA, Jakarta Bean Validation
- MySQL 8+
- HTML5, Bootstrap 5, Vanilla JavaScript (`fetch`)

## Project structure
```text
MarriageHallBookingManagement/
├── backend/
│   ├── pom.xml
│   └── src/main/
│       ├── java/com/marriagehall/
│       │   ├── controller/
│       │   ├── dto/
│       │   ├── entity/
│       │   ├── exception/
│       │   ├── repository/
│       │   ├── service/
│       │   └── MarriageHallApplication.java
│       └── resources/
│           ├── application.properties
│           └── static/
│               ├── index.html
│               ├── css/style.css
│               └── js/app.js
├── database/marriage_hall.sql
└── docs/
    ├── API_DOCUMENTATION.md
    └── OUTPUT_SCREENSHOTS.md
```

## Database setup
1. Start MySQL.
2. Run `database/marriage_hall.sql` in MySQL Workbench.
3. Configure environment variables if your MySQL credentials differ from the local defaults:
   - `DB_USERNAME` (default `root`)
   - `DB_PASSWORD` (default blank)
   - `DB_URL` (default points to `marriage_hall_db`)

Do not commit real database passwords or other secrets.

## Run in Spring Tools for Eclipse (STS)
1. Import the `backend` folder using **File → Import → Maven → Existing Maven Projects**.
2. Wait for Maven dependencies to finish downloading.
3. Confirm MySQL is running and the database has been created.
4. Run `MarriageHallApplication.java` using **Run As → Java Application** or **Spring Boot App**.
5. Open `http://localhost:8080/` in your browser. The frontend is served by Spring Boot itself.
6. REST API base URL: `http://localhost:8080/api/hall-bookings`.

## Business rules and validation
- Customer name and hall name are required (maximum 100 characters).
- Event date must be in the future.
- Hall capacity must be greater than 50.
- Rent amount must be greater than zero.
- Booking status must be `CONFIRMED`, `PENDING`, or `CANCELLED`.
- The same hall cannot have more than one active (`CONFIRMED` or `PENDING`) booking on the same event date.
- Cancellation is a soft delete: the record remains in the database with status `CANCELLED`.
- Client-side form checks and backend DTO validation are both applied.

## API and testing
See [`docs/API_DOCUMENTATION.md`](docs/API_DOCUMENTATION.md) for endpoint paths, sample JSON, response codes and report query parameters. Use Postman or the frontend to test.

## Output evidence
See [`docs/OUTPUT_SCREENSHOTS.md`](docs/OUTPUT_SCREENSHOTS.md) for the screenshots to capture for lab evaluation. Store your actual screenshots in a local `docs/screenshots/` folder before submitting your practical record.
