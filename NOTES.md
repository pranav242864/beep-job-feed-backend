# Engineering Notes

- **City normalization — `jobfeed/feed.py` (Lines 4–17):** Case-sensitive matching caused inconsistent city names; added case-insensitive aliases and standardized city formatting, including Bangalore, Gurgaon, Delhi, New Delhi and Navi Mumbai.
- **Experience parsing — `jobfeed/feed.py` (Lines 18–24):** Selecting the highest number in experience ranges excluded eligible freshers; changed parsing to use the lowest stated requirement and treat fresher/internship roles as zero years.
- **Duplicate detection — `jobfeed/feed.py` (Lines 30–42):** Case and city-format differences allowed duplicate listings; updated the comparison key to use lowercase company/title values and normalized city names.
- **Fresher feed and search — `jobfeed/feed.py` (Lines 44–65):** Added `search()` with optional city and role filters, fresher-only default, deduplication and newest-first sorting. Fresher filtering runs before deduplication to preserve eligible listings.
- **HTTP API — `server.py` (Lines 2–9):** Added standard-library HTTP, URL parsing and JSON utilities, plus a reliable path to the job dataset.
- **Endpoint implementation — `server.py` (Lines 12–38):** Added `GET /jobs`, parsed `city` and `q` query parameters, reused the search function, returned JSON with appropriate headers, and handled unknown routes with HTTP 404.
- **Server startup — `server.py` (Lines 41–44):** Configured the local server on port 8000; used Python's standard library to avoid adding an external framework dependency.
- **Verification:** Kept the supplied tests unchanged; all three pass. Manually tested the API, filtering and newest-first ordering.
- **Time Taken:** Approximately 1 hour 40 minutes.