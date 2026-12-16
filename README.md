A university ERP in Java and MySQL for students, instructors and admins. Built by a team of 4, Aug-Dec 2025.

## Features
- 9 MySQL tables across separate login and academic databases
- BCrypt password hashing, with a 10-minute lockout after 5 failed logins
- Role and ownership checks for students, instructors and admins
- Registration checks for section capacity, time clashes and drop deadlines

## Code layout
- `domain`: core classes such as Student, Course, Section and Grade
- `data`: database access and seed data
- `service`: login, access control, registration and grading

## My work
Domain model, data layer, login and access control.

**Note:** the Swing screens are not in this repository yet, so it does not compile as is.

d. README for medical-report-system. It opens with "Assumptions" and never says what the project is. Open README.md → pencil icon → paste this at the very top → Commit changes.
# Medical Report Processing System

A full-stack app that validates, de-duplicates and stores blood-test (CBC) CSV files, then flags results that need review.

- **Backend:** Python, FastAPI, SQLAlchemy, MySQL
- **Frontend:** React
- **Duplicates:** SHA-256 hashes of files and of normalised rows
- **Flags:** abnormal values, sudden changes between visits, and conflicting same-day results from different machines
