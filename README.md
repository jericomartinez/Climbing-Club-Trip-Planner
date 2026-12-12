# 🧗‍♂️ Climbing Club Trip Planner

An end-to-end relational database and workflow automation system built with **Airtable**, **Zapier**, and **Zite** to streamline multi-day outdoor climbing trip registrations, gear-based waitlist prioritization, safety tracking, and drag-and-drop carpool coordination.

> 🔗 **[Live Read-Only Airtable Base](https://airtable.com/appXact9t9bkalGhs/shrKnzn9Epzi3zk0N)** | **[Live Read-Only Dashboard](https://airtable.com/appXact9t9bkalGhs/shrWyyj005n2eR0xx)** | **[Live Read-Only Gear List Interface](https://airtable.com/appXact9t9bkalGhs/shrhdSKPV32VoJ5iD)** | **[Live Read-Only Contact List](https://airtable.com/appXact9t9bkalGhs/shrfHxp4u4Py1kWyH)** | **[Interactive Carpool Map](https://airtable.com/appXact9t9bkalGhs/shrasaNCSBVyN5mQY)** 📝 **[Airtable Intake Form](https://airtable.com/appXact9t9bkalGhs/pagUoOCii6OPMWPZd/form)**

---

## 📋 The Problem
Coordinating weekend outdoor climbing trips (such as trips to Skaha Bluffs) across university club members typically relies on messy spreadsheets and group chat threads, leading to:
1. **Manual Waitlist:** When sign-ups exceed available car seats or equipment, organizers lack an objective way to prioritize registrants who can drive or contribute critical communal climbing and camping gear.
2. **Blind Spots in Group Gear & Seat Capacity:** Organizers struggle to tell at a glance if the group is short on helmets, harnesses, ropes, or open vehicle seats before departure.
3. **Fragmented Carpool & Safety Logistics:** Pairing drivers and riders across Metro Vancouver neighborhoods while tracking emergency contacts, climbing experience, and severe allergies is error-prone.

---

## 🏗️ System Architecture

```text
[Airtable Intake Form]
        │ (Collects climber info, emergency contact, experience, driver capacity, gear, & allergies)
        ▼
[Airtable Database]
  ├── Stores normalized records across linked tables (Trips, Registrants, Gear Inventory, Car Groups)
  ├── Auto-confirms registrants who can drive (unlocking vehicle seat capacity)
  └── Calculates weighted [Gear Score] & trip readiness rollups (deficits, seat counts, ratios)
        │
        ▼
[Zapier Automation]
        │ Ranks remaining registrants by [Gear Score] to prioritize confirmations over lower scores
        ▼
[Airtable Interface Dashboard]
  ├── Trip Planning Numbers (Helmet/Harness Deficits, Confirmed Climbers, Tent Space, Open Seats, Ropes, etc.)
  ├── Carpool Kanban (Manual drag-and-drop passenger assignment)
  ├── Cars Driver View (List of all drivers, their info, departure time, and departure location)
  ├── Climbing Experience Statistics (Numbers, pie charts, list of climbers and their experience and belay certifications)
  ├── Meal Planning View (Filtered list of allergies & dietary restrictions)
  └── Safety & Emergency Lookup (Quick-access emergency contacts)
