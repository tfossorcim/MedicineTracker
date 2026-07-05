# ABC Pharmacy — Medicine Tracker

A Single Page Application for ABC Pharmacy to track medicine stock and sales, built to match the coding assessment brief:

- **Backend:** ASP.NET Core Web API (.NET 8)
- **Frontend:** Vanilla JavaScript SPA served from the same app (no build step needed)
- **Storage:** JSON files on disk (`Data/medicines.json`, `Data/sales.json`) — no database

## Features

- **Medicine list grid** — shows every attribute except Notes (Notes appears as a hover tooltip on the ℹ icon)
- **Color-coded rows**
  - 🔴 Red background — expiry date is less than 30 days away
  - 🟡 Yellow background — quantity in stock is less than 10
- **Search** — filters the grid live by medicine name or brand
- **Add medicine** — slide-in form to add a new item to the shelf
- **Sale records** — "Record a sale" reduces the medicine's stock and logs a sale with date, quantity, and total; a running sales ledger is shown below the grid

## Project structure

```
MedicineTracker/
├── MedicineTracker.csproj
├── Program.cs                     # app startup, serves API + static SPA
├── Models/
│   ├── Medicine.cs
│   ├── Sale.cs
│   └── Dtos.cs
├── Services/
│   └── JsonDataStore.cs           # JSON file read/write, thread-safe
├── Controllers/
│   ├── MedicinesController.cs     # /api/medicines (GET, GET/{id}, POST, PUT, DELETE)
│   └── SalesController.cs         # /api/sales (GET, POST)
├── Data/                          # medicines.json / sales.json created on first run
└── wwwroot/                       # the SPA (index.html, css/, js/)
```

## How to run

You'll need the [.NET 8 SDK](https://dotnet.microsoft.com/download) installed.

```bash
# from inside the MedicineTracker folder
dotnet restore
dotnet run
```

The console output will show the URL Kestrel is listening on, typically:

```
Now listening on: http://localhost:5000
```

Open that URL in your browser — the SPA and the API are served from the same app, so there's nothing else to configure.

On first run, `Data/medicines.json` is seeded with 5 sample medicines (including one already low on stock and one already expiring soon) so you can see the color coding immediately. `Data/sales.json` starts empty.

## API reference

| Method | Route                        | Description                                  |
|--------|-------------------------------|-----------------------------------------------|
| GET    | `/api/medicines`              | List all medicines (`?search=` filters by name/brand) |
| GET    | `/api/medicines/{id}`         | Get one medicine                              |
| POST   | `/api/medicines`               | Add a medicine                                |
| PUT    | `/api/medicines/{id}`         | Update a medicine                             |
| DELETE | `/api/medicines/{id}`         | Remove a medicine                             |
| GET    | `/api/sales`                  | List all sale records                         |
| POST   | `/api/sales`                  | Record a sale (`{ medicineId, quantitySold }`) — decrements stock |

## Notes / assumptions

- Since the brief said "JavaScript framework of your choice," this uses plain JavaScript (no build tooling required) so the project runs with just the .NET SDK. It can be swapped for React/Angular/Vue against the same API if you'd prefer.
- If a medicine is both expiring soon **and** low on stock, the row is shown in red (expiry takes priority) with a "Low stock" fact still visible via the stamp label logic — expiry is treated as the more urgent condition. This priority order isn't specified in the brief and is easy to change in `wwwroot/js/app.js` (`renderGrid` function) if you'd rather prioritize stock level.
- Recording a sale validates that enough stock exists and returns a clear error if not.
