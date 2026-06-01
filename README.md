# Phonebook Backend

A robust Node.js and Express REST API built as part of the [Full Stack Open](https://fullstackopen.com/en/part3/node_js_and_express) curriculum. This backend manages a collection of phonebook entries, serving data to a frontend application and handling full CRUD functionality.

---

## Features Implemented (Exercises 3.1 - 3.8)
* **Data Fetching:** Serves a hardcoded list of phonebook entries at `/api/persons`.
* **Individual Lookup:** Fetch individual entries dynamically by their unique ID.
* **Deletion:** Securely delete phonebook records via HTTP `DELETE` requests.
* **Data Validation:** Prevents adding new entries if the name is missing, phone number is missing, or the name already exists in the phonebook.
* **Custom Logging Middleware:** Integrated `morgan` to log incoming server requests, including custom formatting to inspect incoming `POST` data payload bodies in development.

---

## Tech Stack & Tools
* **Runtime Environment:** Node.js
* **Backend Framework:** Express.js
* **Logging Middleware:** Morgan
* **API Testing:** VS Code REST Client (`.rest` files included in the `/requests` folder)

---

## How to Run Locally

### 1. Clone the repository
```bash
git clone https://github.com/praveen299k/phonebook-backend.git
cd phonebook-backend
