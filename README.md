# CampusPad

A web platform where students find off-campus accommodation, book a time slot to view it, and leave honest end-of-semester / end-of-year reviews—while accommodation managers can see how many students are booked per slot so they are never overwhelmed.

**Status:** Planning stage (no application code built yet)  
**Planning started:** 2026-11-04  
**Owner:** Mzwakhe

---

## Core Features

- **Listings:** Photos, descriptions, pricing, deposits, amenities, exact location, and distance to campus.
- **Viewing Scheduler:** Students browse available viewing time slots (full slots greyed out) and book a slot with an optional note.
- **Capacity Tracking:** Managers define weekly viewing rules and maximum students per slot (`maxStudents`) to prevent overcrowding.
- **Manager Dashboard:** View today's and this week's viewings, see slot capacity (e.g., `3 of 5 booked`), approve/decline requests (if enabled), block out unavailable dates, and mark outcomes (`completed` / `no-show`).
- **Semester & Year-End Reviews:** Students rate and review accommodation at the end of a semester or academic year to help future students make informed decisions.

---

## Architecture & Planned Tech Stack

> **Note:** No tech stack is finalized yet. Below are the current recommendations under consideration.

- **Front end:** HTML, CSS, JavaScript (framework such as React `[TBD]`)
- **Back end:** Python + Django (recommended) — alternatives: Node/Next.js, Laravel, or a no-code builder `[TBD]`
- **Database:** SQLite while learning; PostgreSQL before real users
- **Maps & Distance:** OpenStreetMap + Leaflet (free) or Google Maps `[TBD]`
- **Notifications:** Email or SMS provider `[TBD]`
- **Photo Storage:** Local folder or cloud storage `[TBD]`
- **Hosting / Domain:** `[TBD]`

### Planned Data Model (Core Entities)
1. `User` (`student` / `manager` role)
2. `StudentProfile`
3. `ManagerProfile`
4. `Campus`
5. `Listing`
6. `ListingPhoto`
7. `AvailabilityRule`
8. `TimeSlot`
9. `Booking`
10. `Review` *(added for semester/year-end reviews)*

---

## Repository Structure

```text
campuspad/
├── README.md
├── .env.example
├── .gitignore
├── docs/
│   ├── diagrams/       # draw.io files and exports
│   ├── user-flows/     # Student and manager journeys
│   └── decisions/      # Short notes recording each architecture/product decision
├── frontend/
│   ├── pages/          # Student pages & manager/ dashboard pages
│   ├── components/     # Reusable UI (listing-card, slot-picker, capacity-badge, etc.)
│   ├── services/       # Single place that communicates with the back end
│   └── assets/         # Logo, icons, fonts, styles
├── backend/
│   ├── routes/         # auth, listings, slots, bookings, manager
│   ├── logic/          # distance-to-campus, slot-generation, capacity-check, booking-status
│   ├── models/         # Database models matching the class diagram
│   ├── permissions/    # Student vs. manager access rules
│   ├── notifications/  # Confirmation and reminder messages
│   └── settings/       # Configuration loading
├── database/
│   ├── schema/
│   ├── migrations/     # Dated history of table changes
│   └── sample-data/    # Fake listings and users for testing
├── storage/            # Uploaded photos (or pointer to cloud storage)
└── tests/              # booking-rules, permissions, distance-calculation
