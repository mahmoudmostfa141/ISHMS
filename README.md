# ISHMS — Hospital Management API

REST API for managing patients inside a hospital, from admission to discharge:
bed assignment, vital signs with automatic NEWS-based triage, role-based workflows
for receptionists, nurses and doctors, ISBAR shift-handover reports, and
drug-interaction checks.

Built with ASP.NET Core 8, EF Core and SQL Server.

## Features

- **Authentication & authorization** — ASP.NET Core Identity + JWT, four roles
  (Admin, Doctor, Nurse, Receptionist) with a policy on every endpoint.
- **Patient lifecycle** — reception creates the patient and assigns a bed, nurse
  records background/medication history and vital signs, doctor records the
  current treatment, then discharge.
- **Automatic triage** — a NEWS-style score is computed from heart rate, oxygen
  saturation, temperature, respiratory rate and blood pressure, and the patient's
  status moves between Stable / Unstable / Critical on its own.
- **ISBAR handover** — generates a structured Situation / Background / Assessment /
  Recommendation report per patient for shift handover, with the recommendation
  chosen from the NEWS score.
- **Drug interaction check** — sends the patient's current medications plus the new
  one to an external interaction service and returns the conflicts.
- **Wards, rooms and beds** — occupancy tracking and available-bed lookup.
- **Analytics & alerts** — ward-level dashboards and real-time notifications
  over SignalR.
- **EF Core migrations** — full schema history, roles seeded on startup, and a
  test-patient seeder for demo data.

## Tech stack

| Layer | Technology |
|---|---|
| Framework | .NET 8, ASP.NET Core Web API |
| Data | EF Core 8, SQL Server, code-first migrations |
| Identity | ASP.NET Core Identity + JWT Bearer |
| Docs | Swagger / OpenAPI with Bearer auth |
| Realtime | SignalR |
| Tests | xUnit *(planned — see Roadmap)* |

## Architecture

Four projects, dependencies point inwards:
