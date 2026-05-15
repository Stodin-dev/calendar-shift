# 📅 CalendarShift — Shared Scheduling & Rotation Manager

> A smart shared calendar that automates fair and balanced shift rotation across weekends and public holidays.

---

## Overview

**FairShift** is a web application designed to manage shift scheduling where volunteers or team members can register their availability on predefined time slots. The system then **automatically selects one person per slot**, ensuring an equitable rotation based on each person's availability and usage rate.

The primary use case is **weekend and public holiday coverage**, typically split into morning and evening shifts.

---

## How It Works

1. **Admins create time slots** — morning and evening slots are generated for weekends and public holidays.
2. **Members register their availability** — each person indicates which slots they are available for.
3. **The system selects one person per slot** — selection is based on:
   - Declared availability
   - Current utilization rate (how many shifts a person has already been assigned)
4. **The schedule is published** — everyone can view their upcoming assignments.

The goal is to ensure **no one is over-solicited** and that the workload is distributed as fairly as possible over time.

---

## Key Features

- 📆 **Slot management** — create and manage morning/evening slots for weekends and public holidays
- ✋ **Availability registration** — members declare which slots they can cover
- ⚖️ **Fair auto-assignment** — intelligent selection algorithm balancing availability and usage history
- 📊 **Utilization tracking** — monitor shift distribution per person over time
- 🗓️ **Public holiday support** — automatic recognition of public holidays in the rotation
- 🔔 **Notifications** *(planned)* — notify members of their upcoming assignments

---

## Tech Stack

| Layer | Technology |
|---|---|
| **Backend** | C# / .NET 10 |
| **Frontend** | TBD (Blazor / Vue 3 / Angular) |
| **Database** | TBD |

---

## Project Status

🚧 **In early development** — architecture and technology choices are being finalized.

---

## Rotation Rules

Current rotation scope:

- **Weekends** — Saturday and Sunday, morning and evening slots
- **Public holidays** — morning and evening slots
- **Target coverage** — exactly **1 person per slot**
- **Selection criteria** — availability + lowest utilization rate (to ensure equity over time)

---

## Getting Started

> Setup instructions will be added once the initial architecture is in place.

---

## Repository

🔗 [https://github.com/Stodin-dev/calendar-shift](https://github.com/Stodin-dev/calendar-shift)

---

## Contributing

Contributions are welcome. Please open an issue to discuss any changes before submitting a pull request.

---

## License

This project is licensed under the [GNU General Public License v3.0](LICENSE).  
You are free to use, modify, and distribute this software under the terms of the GPL-3.0.
