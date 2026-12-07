# Job Feed API

A lightweight Python job feed that cleans, filters and serves 325 fictional job listings through an HTTP JSON API.

## Features

- Normalizes city names and common city aliases.
- Parses experience requirements and identifies fresher-eligible roles.
- Removes duplicate job listings.
- Supports filtering by city and job title.
- Returns results sorted by posting date, newest first.

## Requirements

- Python 3.10+
- No external runtime dependencies.

## Run the Project

Clone the repository and navigate to its root directory.

Start the API:

```bash
python server.py
```

The server runs locally at:

`http://127.0.0.1:8000`

## API Usage

**Endpoint:** `GET /jobs`

| Parameter | Description |
|---|---|
| `city` | Optional city filter |
| `q` | Optional job-title keyword |

**Example request:**

```text
http://127.0.0.1:8000/jobs?city=Pune&q=analyst
```

The endpoint returns matching jobs as JSON. By default, only fresher-eligible listings are included.

Unknown routes return HTTP 404.

## Run Tests

```bash
python -m pytest -q
```

## Project Structure

```text
job-feed-starter/
├── data/
│   └── jobs.json
├── jobfeed/
│   ├── __init__.py
│   └── feed.py
├── tests/
│   └── test_feed.py
├── server.py
├── ISSUE.md
├── NOTES.md
└── README.md
```