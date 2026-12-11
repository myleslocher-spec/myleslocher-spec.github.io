---
title: "Events and Venues API Tutorial"
date: 2026-12-11
description: "How to use the Laravel REST API: endpoints, authentication, and examples"
draft: false
---

This API manages events and their venues with Laravel and MySQL. It has 10 resource endpoints:
5 for `/api/events` and 5 for `/api/venues`. The two `DELETE` endpoints require a Bearer token.
It started as a PHP API in Project 1 and now runs in Docker (see the
[deployment guide](/projects/docker-deployment/)).

## Changes from Project 1

| Project 1 (PHP) | Project 2 (Laravel) |
|---|---|
| `http://localhost:8000/events` | `http://localhost:8000/api/events` |
| `http://localhost:8000/venues` | `http://localhost:8000/api/venues` |
| Fixed token `admin-demo-token` | Token from `POST /api/login` (Sanctum) |
| Plain PHP and SQL | Routes, controllers, and Eloquent models |

## Endpoints

| # | Method | Endpoint | Auth |
|---|---|---|---|
| 1 | GET | `/api/events` | none |
| 2 | GET | `/api/events/{id}` | none |
| 3 | POST | `/api/events` | none |
| 4 | PUT | `/api/events/{id}` | none |
| 5 | DELETE | `/api/events/{id}` | Bearer token |
| 6 | GET | `/api/venues` | none |
| 7 | GET | `/api/venues/{id}` | none |
| 8 | POST | `/api/venues` | none |
| 9 | PUT | `/api/venues/{id}` | none |
| 10 | DELETE | `/api/venues/{id}` | Bearer token |

The API also includes `POST /api/login` and `POST /api/logout` for authentication.

## Database

Table `events`: id, name, description, event_date, venue_id.
Table `venues`: id, name, address, capacity.
Both tables also contain `created_at` and `updated_at`.

The tables are created by migrations and filled by seeders.
The `users` and `personal_access_tokens` tables are used for authentication.

## Authentication

Log in with a demo account to receive a token:

```bash
curl -X POST http://localhost:8000/api/login \
  -H "Accept: application/json" -H "Content-Type: application/json" \
  -d '{"email":"demo@example.com","password":"demo1234"}'
```

Response:

```json
{"token":"1|abc123...","token_type":"Bearer","expires_in":3600}
```

Save the returned token in a variable:

```bash
TOKEN='your-actual-token'
```

Send the token in the `Authorization` header on protected endpoints.
A missing or invalid token returns `401`. The token expires after one hour.

The examples below assume the API is running. Timestamps are omitted from the response examples for readability. Use the actual IDs returned when creating records for the PUT and DELETE requests.

## GET /api/events

```bash
curl -H "Accept: application/json" http://localhost:8000/api/events
```

```json
[
  {"id":1,"name":"Technology Conference","description":"A conference covering new technology.","event_date":"2027-02-15 10:00:00","venue_id":1},
  {"id":2,"name":"Community Fundraiser","description":"A fundraiser for the local community.","event_date":"2027-03-10 18:00:00","venue_id":2},
  {"id":3,"name":"Career Fair","description":"An event connecting students with employers.","event_date":"2027-04-20 09:00:00","venue_id":3}
]
```

## GET /api/events/{id}

```bash
curl -H "Accept: application/json" http://localhost:8000/api/events/1
```

```json
{"id":1,"name":"Technology Conference","description":"A conference covering new technology.","event_date":"2027-02-15 10:00:00","venue_id":1}
```

Returns `404` if the event doesn't exist.

## POST /api/events

```bash
curl -X POST http://localhost:8000/api/events \
  -H "Accept: application/json" -H "Content-Type: application/json" \
  -d '{"name":"NKU Fall Orientation","description":"Orientation for new students in the fall semester of 2027","event_date":"2027-08-21 08:00:00","venue_id":1}'
```

```json
{"id":4,"message":"Event created"}
```

Returns `201` when the event is created.

Invalid input returns `422` with the validation errors. The event date must
use the format `YYYY-MM-DD HH:MM:SS`, and the venue ID must exist.

Save the returned ID:

```bash
EVENT_ID=4
```

Replace `4` with the actual ID returned.

## PUT /api/events/{id}

```bash
curl -X PUT http://localhost:8000/api/events/$EVENT_ID \
  -H "Accept: application/json" -H "Content-Type: application/json" \
  -d '{"name":"Career Fair","description":"Spring Career Fair","event_date":"2027-04-12 12:00:00","venue_id":1}'
```

```json
{"id":4,"name":"Career Fair","description":"Spring Career Fair","event_date":"2027-04-12 12:00:00","venue_id":1}
```

Returns `404` if the event doesn't exist or `422` if the input is invalid.

## DELETE /api/events/{id} (protected)

```bash
curl -X DELETE http://localhost:8000/api/events/$EVENT_ID \
  -H "Accept: application/json" -H "Authorization: Bearer $TOKEN"
```

```json
{"message":"Event deleted successfully"}
```

Without a valid token the server returns `401` and the event is not deleted.

## GET /api/venues

```bash
curl -H "Accept: application/json" http://localhost:8000/api/venues
```

```json
[
  {"id":1,"name":"University Conference Center","address":"100 University Drive","capacity":250},
  {"id":2,"name":"Community Event Hall","address":"200 Main Street","capacity":150},
  {"id":3,"name":"Downtown Convention Center","address":"300 Central Avenue","capacity":500}
]
```

## GET /api/venues/{id}

```bash
curl -H "Accept: application/json" http://localhost:8000/api/venues/1
```

```json
{"id":1,"name":"University Conference Center","address":"100 University Drive","capacity":250}
```

Returns `404` if the venue doesn't exist.

## POST /api/venues

```bash
curl -X POST http://localhost:8000/api/venues \
  -H "Accept: application/json" -H "Content-Type: application/json" \
  -d '{"name":"Myles Music Hall","address":"400 Example Street","capacity":300}'
```

```json
{"id":4,"message":"Venue created"}
```

Returns `201` when the venue is created.

Invalid input returns `422` with the validation errors. Capacity must be an
integer between 1 and 999999.

Save the returned ID:

```bash
VENUE_ID=4
```

Replace `4` with the actual ID returned.

## PUT /api/venues/{id}

```bash
curl -X PUT http://localhost:8000/api/venues/$VENUE_ID \
  -H "Accept: application/json" -H "Content-Type: application/json" \
  -d '{"name":"NKU Auditorium","address":"200 Nunn Dr","capacity":1000}'
```

```json
{"id":4,"name":"NKU Auditorium","address":"200 Nunn Dr","capacity":1000}
```

Returns `404` if the venue doesn't exist or `422` if the input is invalid.

## DELETE /api/venues/{id} (protected)

```bash
curl -X DELETE http://localhost:8000/api/venues/$VENUE_ID \
  -H "Accept: application/json" -H "Authorization: Bearer $TOKEN"
```

```json
{"message":"Venue deleted successfully"}
```

Without a valid token the server returns `401` and the venue is not deleted.

As in Project 1, deleting a venue does not automatically delete its events.

## POST /api/logout (protected)

```bash
curl -X POST http://localhost:8000/api/logout \
  -H "Accept: application/json" -H "Authorization: Bearer $TOKEN"
```

```json
{"message":"Logged out"}
```

Logging out revokes the current token. The token can no longer be used on
protected endpoints.

## Testing

- `code/test_curl.sh`: command line tests for all endpoints
- `http://localhost:8000/test_client.html`: browser test client for all endpoints
