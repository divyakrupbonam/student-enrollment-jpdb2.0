# Student Enrollment Form using JsonPowerDB

A single-page web form that stores and updates student records in a JsonPowerDB database. Built with HTML, CSS, JavaScript and jQuery in NetBeans, as the micro project for the Login2Explore course *Introduction to JsonPowerDB - V2.0*.

## Table of Contents

- [Description](#description)
- [Benefits of using JsonPowerDB](#benefits-of-using-jsonpowerdb)
- [Scope of Functionalities](#scope-of-functionalities)
- [How to Run](#how-to-run)
- [Database Details](#database-details)
- [Release History](#release-history)
- [Project Status](#project-status)
- [Sources](#sources)

## Description

The form manages student enrollment data in the `STUDENT-TABLE` relation of the `SCHOOL-DB` database. It has six fields:

| Field | Notes |
|---|---|
| Roll-No | Primary key |
| Full-Name | |
| Class | |
| Birth-Date | |
| Address | |
| Enrollment-Date | |

The form talks directly to JsonPowerDB's REST API from the browser using AJAX. No separate backend server is needed.

## Benefits of using JsonPowerDB

- **Serverless and simple:** the database is reached through a REST API, so a web page can read and write data without a custom backend.
- **Schema-free:** the database and relation are created on the first save, and fields can change without migrations.
- **JSON in, JSON out:** requests and responses are plain JSON, which fits JavaScript naturally.
- **Fast development:** a working data-entry form needs only a few API calls (`GET_BY_KEY`, `PUT`, `UPDATE`).
- **Multi-mode database:** supports document, key-value and relational styles in one system.
- **Works with any language:** anything that can send an HTTP request can use it.

## Scope of Functionalities

- On page load, or after any button click, the form shows empty. Only the Roll No. field is enabled and has the cursor. All other fields and buttons are disabled.
- **New Roll No.:** Save and Reset are enabled, and the cursor moves to the next field.
- **Existing Roll No.:** the saved data is shown in the form, the Roll No. field is locked, and Update and Reset are enabled.
- **Validation:** Save and Update refuse to run while any field is empty and show which field is missing.
- **Save** stores a new record, **Update** changes an existing one, and **Reset** returns the form to its starting state.

## How to Run

1. Clone or download this repository.
2. Open `index.html` in a browser, or open the folder as an HTML5/JS project in NetBeans and click **Run**.
3. In `index.html`, set `connToken` to your own JsonPowerDB connection token.
4. An internet connection is required to reach the JsonPowerDB API.

## Database Details

| Setting | Value |
|---|---|
| Base URL | `https://api.login2explore.com:5577` |
| Read endpoint | `/api/irl` |
| Write endpoint | `/api/iml` |
| Database | `SCHOOL-DB` |
| Relation | `STUDENT-TABLE` |

JsonPowerDB commands used: `GET_BY_KEY` (look up a Roll No.), `PUT` (save a new record) and `UPDATE` (change an existing record).

## Release History

| Version | Date | Notes |
|---|---|---|
| 1.0.0 | 2026-11-30 | Student Enrollment Form with Save, Update, Reset, validation and primary-key lookup using JsonPowerDB |

## Project Status

Complete. This is a course micro project and is not intended for production use, because the connection token is stored in the page's JavaScript.

## Sources

- [JsonPowerDB documentation](http://login2explore.com/jpdb/index.html)
- Login2Explore course: *Introduction to JsonPowerDB - V2.0*
- jQuery 3.6.0

## Author

Divya Krupa Bonam
