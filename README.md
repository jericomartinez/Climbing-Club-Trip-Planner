# 🧗‍♂️ Climbing Club Trip Planner

An end-to-end relational database and workflow automation system built with **Airtable**, **Zapier**, and **Zite** to streamline multi-day outdoor climbing trip registrations, gear-based waitlist prioritization, safety tracking, and drag-and-drop carpool coordination.

> 🔗 **[Live Read-Only Airtable Base](https://airtable.com/appk8xJbhUzbOX8Dd/shrY7zjhYGnmkzHh1/tbl1mGy6MFb2h0Zw7/viwfqeYFiDOKepJM0?blocks=hide)** | **[Live Read-Only Airtable Interface](https://airtable.com/appk8xJbhUzbOX8Dd/shr6jFfcksGoFx1cv)** 📝 **[Zite Intake Form](https://vw4ycpcjjf.zite.so)**

---

## 📋 The Problem
Coordinating weekend outdoor climbing trips (such as trips to Skaha Bluffs) across university club members typically relies on messy spreadsheets and group chat threads, leading to:
1. **Manual Waitlist Triage:** When sign-ups exceed available car seats or equipment, organizers lack an objective way to prioritize registrants who can drive or contribute critical communal climbing and camping gear.
2. **Blind Spots in Group Gear & Seat Capacity:** Organizers struggle to tell at a glance if the group is short on helmets, harnesses, ropes, or open vehicle seats before departure.
3. **Fragmented Carpool & Safety Logistics:** Pairing drivers and riders across Metro Vancouver neighborhoods while tracking emergency contacts, climbing experience, and severe allergies is error-prone.

---

## 🏗️ System Architecture

```text
[Zite Web Intake Form]
        │ (Collects climber info, emergency contact, experience, driver capacity, gear, & allergies)
        ▼
[Airtable Database]
  ├── Stores normalized records across linked tables (Members, Trips, Registrations, Gear Inventory, Car Groups)
  ├── Auto-confirms registrants who can drive (unlocking vehicle seat capacity)
  └── Calculates weighted [Gear Score] & trip readiness rollups (deficits, seat counts, ratios)
        │
        ▼
[Zapier Automation]
        │ Ranks remaining registrants by [Gear Score] to prioritize confirmations over lower scores
        ▼
[Airtable Interface Dashboard]
  ├── Trip Planning Numbers (KPIs: Helmet/Harness Deficits, Confirmed Climbers, Open Seats, Ropes)
  ├── Carpool Kanban (Drag-and-drop passenger assignment by departure neighborhood)
  ├── Cars Breakdown (Grouped roster by vehicle with live Seats Remaining)
  ├── Meal Planning View (Filtered list of allergies & dietary restrictions)
  └── Safety & Emergency Lookup (Quick-access emergency contacts & climbing experience)
