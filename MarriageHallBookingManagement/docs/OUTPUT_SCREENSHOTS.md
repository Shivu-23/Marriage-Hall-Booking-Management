# Lab Evaluation Output Screenshots

Capture actual application output (do not use mock screenshots) and save images in `docs/screenshots/`. Suggested evidence:

1. Spring Tools console showing successful Spring Boot startup.
2. Browser showing the frontend at `http://localhost:8080/`.
3. Add booking form and successful created booking (POST, 201).
4. All bookings list (GET, 200).
5. Get one booking by ID (GET, 200).
6. Updated booking details (PUT, 200).
7. Cancelled booking showing `CANCELLED` status (DELETE, 204 then GET).
8. Date range report (GET, 200).
9. Minimum capacity report (GET, 200).
10. Booking status report (GET, 200).
11. Invalid input response (400).
12. Missing booking ID response (404).
13. Duplicate active hall/date response (409).
14. MySQL Workbench table structure (`DESC MarriageHallBookings;`).
15. MySQL Workbench stored records (`SELECT * FROM MarriageHallBookings;`).

For each API screenshot, include the HTTP method, request URL, request body where relevant, and response status/body.
