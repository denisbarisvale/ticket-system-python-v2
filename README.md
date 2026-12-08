# Ticket Management & Database System (v2

An upgraded version of [ticket-system-python](https://github.com/denisbarisvale/ticket-system-python) that integrates an **SQLite** relational database to provide persistent storage for generated tickets.

## Overview
Building upon the core validation and pricing logic of `v1`, this release introduces data persistence using Python's built-in `sqlite3` module. Instead of processing transactions solely in memory, the application writes and stores structured ticket records locally.

## Key Features
* **SQLite Database Integration:** Automatically initializes a local SQLite database and stores validated ticket records (user details, student status, and calculated price).
* **Input Validation:** Enforces strict checks on user name, age, and student status before database insertion.
* **Rule-Based Pricing Logic:** Applies conditional discount rules accurately across user categories.
* **Modular Codebase:** Organized into dedicated functions separating database operations, business logic, and CLI presentation.

## How to Run
```bash
python ticket_system_v2.py