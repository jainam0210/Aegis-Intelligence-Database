# Aegis Intelligence Database (AID)

A web-based intelligence system built with Flask and MySQL, modeling the One Piece universe. The project demonstrates end-to-end database design and a production-style CRUD + analytics interface using parameterized raw SQL.

## Overview

- 19 operations: 7 Intelligence queries, 3 Tactical analytics, 9 Command (CRUD)
- Role-based access; secure, parameterized queries (no ORM)
- Transaction-safe multi-table updates; referential integrity via foreign keys
- Version tracking (bounties) and composite keys (ship logs)

## Tech Stack

- Python (Flask, Jinja2)
- MySQL 8.0
- HTML/CSS/JS templates

## Setup

Prerequisites: Python 3.8+, MySQL 8.0, pip

```bash
# Install dependencies
pip install -r src/requirements.txt

# Initialize database (run in MySQL shell)
source src/schema.sql
source src/populate.sql

# Start the app
cd src
python app.py
```

Visit http://127.0.0.1:5000 in your browser.

Optional sample login: MARINE_HQ / SEAGULL

## Relational Schema

The data model and relational schema on which this database is constructed are documented in `phase3.pdf` (repository root).

## Key Features

- Clean separation of hubs: Intelligence, Tactical Analysis, Command Operations
- Aggregations, filtering, and admin utilities for viewing tables and managing records
- Practical demonstrations of ISA hierarchies, weak entities, and XOR constraints

## Repository Layout

- `src/app.py` — Flask application
- `src/schema.sql` — DDL for schema creation
- `src/populate.sql` — Sample data
- `src/templates/` — UI templates
- `phase3.pdf` — Relational schema documentation
- `README.md` — This file

## Authors

Team Big Three — DnA Course Project (Phase 4, Nov 2025)
- Meet Parekh (2024101122)
- Jainam Modi (2024101057)
- Divya Padariya (2024113010)


## 📋 Complete Application Features - 19 Operations
