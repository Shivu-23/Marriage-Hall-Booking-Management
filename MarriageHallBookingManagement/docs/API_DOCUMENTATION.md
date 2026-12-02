# REST API Documentation

Base path: `/api/hall-bookings`
Content type for POST/PUT: `application/json`

## Booking JSON
```json
{
  "customerName": "Rahul Kumar",
  "hallName": "Grand Palace Hall",
  "eventDate": "2027-01-15",
  "hallCapacity": 500,
  "rentAmount": 75000.00,
  "bookingStatus": "CONFIRMED"
}
```
Use an event date that is in the future when you test.

## Endpoints
| Operation | Method | Path | Query/body | Success status |
|---|---|---|---|---|
| Add booking | POST | `/api/hall-bookings` | Booking JSON body | 201 Created |
| List bookings | GET | `/api/hall-bookings` | None | 200 OK |
| Get by ID | GET | `/api/hall-bookings/{id}` | Path ID | 200 OK |
| Update booking | PUT | `/api/hall-bookings/{id}` | Path ID + Booking JSON | 200 OK |
| Cancel booking | DELETE | `/api/hall-bookings/{id}` | Path ID | 204 No Content |
| Date report | GET | `/api/hall-bookings/reports/dates` | `start=YYYY-MM-DD&end=YYYY-MM-DD` | 200 OK |
| Capacity report | GET | `/api/hall-bookings/reports/capacity` | `minCapacity=200` | 200 OK |
| Status report | GET | `/api/hall-bookings/reports/status` | `status=CONFIRMED` | 200 OK |

## Error responses
- `400 Bad Request`: invalid/missing fields, date not in future, capacity <= 50, rent <= 0, unsupported status, or invalid date range.
- `404 Not Found`: requested booking ID does not exist.
- `409 Conflict`: another active booking already exists for the same hall and event date.

DELETE is a soft cancellation; it sets `BookingStatus` to `CANCELLED` and returns 204.
