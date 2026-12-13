<!-- coderabbit-ai-generated:v1 -->

# LSDI College Portal

A Node.js and SQLite college portal with separate student and administrator access. Requires Node.js 22.13 or newer.

## Start

Run `npm start` and open `http://localhost:3000`. The database is created at `data/portal.sqlite`; set `DATA_DIR` to use another directory and `PORT` to change the port.

A fresh database contains example data and these demonstration accounts:

- Student: `LSDI-COL-000001` / `student123`
- Administrator: `admin` / `admin123`

Students can view courses, schedules and announcements, and update their email. Administrators can create student accounts and publish or delete announcements. New student accounts start without courses.

The included accounts and data are for demonstration. Before any real deployment, replace the seeded accounts and credentials, use HTTPS, and add production account management, password recovery, and login rate limiting. Keep the SQLite data directory backed up and private.
