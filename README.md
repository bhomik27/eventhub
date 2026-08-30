# EventHub — Event Ticketing API

A backend API for a simplified event ticketing platform built with **Django** and **Django REST Framework (DRF)**. Users can browse events, reserve seats, and cancel reservations.

---

## 1. How to Run the Project

### Prerequisites
- Python 3.10+
- pip

### Steps

```bash
# 1. Clone the repository
git clone https://github.com/bhomik27/eventhub
cd eventhub

# 2. Create and activate a virtual environment
python3 -m venv venv
source venv/bin/activate        # Windows: venv\Scripts\activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Apply migrations (creates db.sqlite3 with the Event/Reservation tables)
python manage.py migrate

# 5. (Optional) create an admin user to browse data in /admin/
python manage.py createsuperuser

# 6. Run the development server
python manage.py runserver
```

The API is now available at `http://127.0.0.1:8000/api/`.

Every request/response cycle is logged to the terminal by `RequestLoggingMiddleware`, e.g.:
```
GET /api/events/ - 200 - 0.00s
POST /api/reservations/ - 201 - 0.01s
```

---

## 2. What Each Endpoint Does

Both resources are exposed through DRF's `DefaultRouter`, which is why each one automatically gets the full set of list/detail routes.

### Event Endpoints (`/api/events/`)

| Method | URL | Description |
|---|---|---|
| `GET` | `/api/events/` | List all events (ordered by date). Supports `?status=` and `?venue=` query params to filter. |
| `POST` | `/api/events/` | Create a new event. |
| `GET` | `/api/events/{id}/` | Retrieve a single event, including a computed `reservations_count`. |
| `PUT` / `PATCH` | `/api/events/{id}/` | Update an event (full or partial). |
| `DELETE` | `/api/events/{id}/` | Delete an event (also deletes its reservations, via `on_delete=CASCADE`). |

**Query param filters:**
- `?status=upcoming` — only events with that status (`upcoming`, `ongoing`, `completed`, `cancelled`)
- `?venue=Bangalore` — case-insensitive partial match on venue name

### Reservation Endpoints (`/api/reservations/`)

| Method | URL | Description |
|---|---|---|
| `GET` | `/api/reservations/` | List all reservations (newest first). Supports `?event_id=` to filter by event. |
| `POST` | `/api/reservations/` | Reserve seats for an event. Validates seat availability and event status, and deducts the seats from the event **in the same call**. |
| `GET` | `/api/reservations/{id}/` | Retrieve a single reservation. |
| `PUT` / `PATCH` | `/api/reservations/{id}/` | Update a reservation. |
| `DELETE` | `/api/reservations/{id}/` | Delete a reservation record outright (does **not** restore seats — use `cancel` for that). |
| `POST` | `/api/reservations/{id}/cancel/` | Custom action. Marks the reservation `cancelled` and **restores** the seats to the parent event. Returns `400` if already cancelled. |

**Query param filter:**
- `?event_id=1` — only reservations belonging to that event

---

## 3. Design Decision

**Decision:** Seat deduction happens inside `ReservationSerializer.create()`, right next to where the `Reservation` row is created, instead of in the view or as a separate step.

**Why:** Keeping "check availability → deduct seats → create reservation" in one method means there's a single place to read and reason about the whole reservation flow, and it keeps the view (`ReservationViewSet`) thin — it just delegates to the serializer, as taught in class. The trade-off is that this isn't safe under real concurrent load: two requests could both read `available_seats` before either has saved, and both could succeed, over-booking the event. In a production system this would be wrapped in `transaction.atomic()` combined with `select_for_update()` to lock the `Event` row for the duration of the transaction. That's flagged as a deliberate scope cut for this assignment (see the inline "Design Note" in the serializer) and would be the natural next iteration.

---

## 4. Project Structure

```
eventhub/
├── manage.py
├── requirements.txt
├── eventhub/
│   ├── settings.py       # INSTALLED_APPS, MIDDLEWARE, LOGGING
│   └── urls.py           # mounts events.urls at /api/
├── events/
│   ├── models.py         # Event, Reservation
│   ├── serializers.py    # EventSerializer, ReservationSerializer
│   ├── views.py          # EventViewSet, ReservationViewSet (+ cancel action)
│   ├── urls.py            # DefaultRouter registration
│   ├── middleware.py      # RequestLoggingMiddleware
│   └── migrations/
├── screenshots/           # Postman API test screenshots (see below)
└── db.sqlite3
```

---

## 5. Postman API Test Screenshots

Screenshots verifying the core API flows are in the [`/screenshots`](./screenshots) folder, including:

- **Successful reservation** — `POST /api/reservations/` returning `201 Created`
- **Overbooking failure** — `POST /api/reservations/` returning `400 Bad Request` with `"Only N seat(s) available."`
- **Successful cancellation** — `POST /api/reservations/{id}/cancel/` returning `200 OK` with `status: "cancelled"`

---

## 6. Manual Testing Checklist

All verified against a running local server (see [`/screenshots`](./screenshots) for proof of the key flows):

- [x] Create an event
- [x] List all events
- [x] Filter events by status
- [x] Filter events by venue
- [x] Create a reservation (seats deducted from event)
- [x] Overbooking attempt returns 400
- [x] Cancel a reservation (seats restored to event)
- [x] Filter reservations by event_id
- [x] Middleware logs appear in the terminal for every request
