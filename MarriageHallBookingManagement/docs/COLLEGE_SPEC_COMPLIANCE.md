# College General Specification Compliance

This project applies the general mini-project instructions to the Marriage Hall Booking domain.

## 1. REST / CRUD mapping

| CRUD | Operation | HTTP | Endpoint |
|---|---|---|---|
| Create | Add booking | POST | `/api/hall-bookings` |
| Read | List all bookings | GET | `/api/hall-bookings` |
| Read | Get booking by ID | GET | `/api/hall-bookings/{id}` |
| Update | Update booking | PUT | `/api/hall-bookings/{id}` |
| Delete | Cancel booking | DELETE | `/api/hall-bookings/{id}` |

DELETE is a domain-specific soft cancellation: it retains the database record, changes status to `CANCELLED`, and returns HTTP 204.

## 2. Core entity and schema

`MarriageHallBooking` is the primary domain entity. `bookingId` is an auto-generated integer primary key. Required columns are non-null; string columns have maximum lengths and rent uses `DECIMAL(10,2)`. The primary key is unique. Hall name is intentionally not globally unique because a hall may be booked on different dates.

## 3. Query / filter / report

- Date range: `GET /api/hall-bookings/reports/dates?start=YYYY-MM-DD&end=YYYY-MM-DD`
- Minimum capacity: `GET /api/hall-bookings/reports/capacity?minCapacity=200`
- Status: `GET /api/hall-bookings/reports/status?status=CONFIRMED`

These reports use Spring Data JPA repository methods and are accessible through frontend report controls.

## 4. Responsive UI controls

The UI is served from Spring Boot `src/main/resources/static/`: `index.html`, `css/style.css`, and `js/app.js`. It uses Bootstrap 5, a responsive booking table, create/edit modal, cancellation confirmation, search, status filter and report controls. Vanilla JavaScript calls the REST API using `fetch()`.

## 5. Validation and error handling

Client-side and backend validation cover required fields, future event date, hall capacity greater than 50, rent greater than zero, and allowed booking statuses. The API uses HTTP 200, 201, 204, 400, 404 and 409 as appropriate.

## 6. Audit and evidence checklist

Capture genuine screenshots from your own running environment:
1. STS console showing successful Spring Boot startup.
2. Browser dashboard at `http://localhost:8080/`.
3. Add booking form and newly created row.
4. GET all bookings and GET by ID in Postman.
5. Update and cancel operations.
6. Date, capacity and status reports.
7. MySQL `DESC MarriageHallBookings;` and `SELECT * FROM MarriageHallBookings;`.
8. Validation failure and duplicate active booking conflict responses.

Do not label expected examples as live screenshots. Save genuine evidence images in a project evidence folder if required by your instructor.
