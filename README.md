# API Incident Triage Suite

An automated Postman & Newman diagnostic suite built for rapid **L2 Application Support** incident triage. It runs 10 targeted requests with 42 assertions in ~3.6 seconds to verify API availability, rate-limit quotas, dynamic request chaining, authentication behavior, payload integrity, proxy `5xx` responses, and latency SLAs — while printing sanitized, L3-ready log snapshots for any `4xx`/`5xx` failure.

## Features

- **Zero-Secret Public Setup:** Uses the public [GitHub REST API](https://api.github.com) and [Postman Echo](https://postman-echo.com) so anyone can clone and run the suite immediately without registering API keys.
- **L3-Ready Triage Logging:** A collection-level post-response script automatically emits a single-line `[SNAPSHOT]` containing a **UTC timestamp**, HTTP method/URL, masked `Authorization` header (`Bearer [REDACTED]`), status code, and `x-github-request-id` for every `4xx`/`5xx` response.
- **Dynamic Request Chaining:** Captures `repo_name` and `default_branch` from the user's repository list and validates them in a downstream request.
- **Real-World Proxy Handling:** Enforces strict `application/json` validation on `< 500` responses while allowing `text/html` or `application/json` on `5xx` gateway errors (e.g., Cloudflare/Nginx HTML error pages on `502 Bad Gateway`).
- **Rate-Limit Early Warning:** Checks remaining GitHub Core API quota (`> 5`) and logs the quota reset time in UTC.

## Project Structure

```text
api-incident-triage-suite/
├── collections/
│   └── api_triage.postman_collection.json
├── environments/
│   └── public.postman_environment.json
├── docs/
│   └── newman_output.png
├── reports/
│   └── .gitkeep
├── .gitignore
└── README.md
```

## What It Checks (10 Requests / 42 Assertions)

| Folder | Request | Method & Endpoint | Key Validations |
| :--- | :--- | :--- | :--- |
| `01_Health_and_Chaining` | `01 - API Root Health` | `GET {{github_base_url}}/` | `200 OK`, `x-github-request-id` header present, core payload contract |
| `01_Health_and_Chaining` | `02 - List User Repos` | `GET {{github_base_url}}/users/{{target_user}}/repos?per_page=5&sort=updated` | `200 OK`, non-empty array, extracts `repo_name` & `default_branch` |
| `01_Health_and_Chaining` | `03 - Get Repo Details` | `GET {{github_base_url}}/repos/{{target_user}}/{{repo_name}}` | `200 OK`, verifies chained repo `full_name` and required metadata keys |
| `01_Health_and_Chaining` | `04 - Check Rate Limit Quota` | `GET {{github_base_url}}/rate_limit` | `200 OK`, remaining core quota `> 5`, logs reset time |
| `02_Auth_and_Negative_Cases` | `05 - Unauthorized` | `GET {{github_base_url}}/user` | `401 Unauthorized`, `"Bad credentials"`, logs masked `[SNAPSHOT]` |
| `02_Auth_and_Negative_Cases` | `06 - Resource Not Found` | `GET {{github_base_url}}/users/nonexistent-to-check-999999` | `404 Not Found`, expected error message, logs `[SNAPSHOT]` |
| `02_Auth_and_Negative_Cases` | `07 - Forbidden Status Check` | `GET {{echo_base_url}}/status/403` | `403 Forbidden`, logs `[SNAPSHOT]` |
| `03_Payload_and_SLA_Simulation` | `08 - Echo POST JSON Payload` | `POST {{echo_base_url}}/post` | `200 OK`, server echoes exact JSON body and `Authorization: Bearer` header |
| `03_Payload_and_SLA_Simulation` | `09 - Bad Gateway Detection` | `GET {{echo_base_url}}/status/502` | `502 Bad Gateway`, accepts `text/html` or `application/json`, logs `[SNAPSHOT]` |
| `03_Payload_and_SLA_Simulation` | `10 - Latency SLA Check` | `GET {{echo_base_url}}/delay/1` | `200 OK`, simulated delay echoed (`1s`), latency `>= 900ms` and `< {{max_response_ms}}` |

> **Note:** Negative cases (`401`, `403`, `404`, `502`) assert their expected failure codes so the suite stays green during routine health verification while still exercising incident-logging scripts.

## Prerequisites

- [Node.js](https://nodejs.org/) (v18+ recommended)
- [Newman](https://www.npmjs.com/package/newman) CLI runner:

```bash
npm install -g newman
```

*(Optional)* Install the HTML report plugin:

```bash
npm install -g newman-reporter-htmlextra
```

## How to Run

1. Clone the repository:

```bash
git clone https://github.com/<your-username>/api-incident-triage-suite.git
cd api-incident-triage-suite
```

2. Run the suite with Newman:

```bash
newman run collections/api_triage.postman_collection.json \
  -e environments/public.postman_environment.json
```

3. *(Optional)* Generate an HTML triage report:

```bash
newman run collections/api_triage.postman_collection.json \
  -e environments/public.postman_environment.json \
  -r cli,htmlextra \
  --reporter-htmlextra-export reports/triage_report.html
```

To simulate an SLA latency breach, temporarily override `max_response_ms`:

```bash
newman run collections/api_triage.postman_collection.json \
  -e environments/public.postman_environment.json \
  --env-var "max_response_ms=500"
```

## Sample Output

![Newman Run Output](docs/newman_output.png)

Example sanitized triage snapshots printed to the console for L3 escalation (Jira):

```text
[SNAPSHOT] | UTC: 2026-12-14T11:05:25.352Z | Request: GET https://api.github.com/user | Auth: Bearer [REDACTED] | Status: 401 Unauthorized | Request-ID: DE06:17A6:7185B67:AAFFC9D:6B1FCD72
[SNAPSHOT] | UTC: 2026-12-14T11:15:41.284Z | Request: GET https://api.github.com/users/nonexistent-to-check-999999 | Auth: None | Status: 404 Not Found | Request-ID: F109:783D0:1EC06CA0:2F158576:6B1FCFDA
[SNAPSHOT] | UTC: 2026-12-14T11:15:42.124Z | Request: GET https://postman-echo.com/status/502 | Auth: None | Status: 502 Bad Gateway | Request-ID: N/A
```

## Limitations & Security Notes

- **GitHub API Rate Limit:** Unauthenticated requests are limited to **60 requests/hour per IP** (roughly 10–12 full suite runs per hour).
- **No Real Secrets:** `public.postman_environment.json` contains only placeholder values (`invalid_demo_token_000`). Any `Authorization` header logged by the triage script is automatically masked as `Bearer [REDACTED]`.
- **Proxy `502` Responses:** `postman-echo.com/status/502` may return a Cloudflare HTML error page instead of JSON; the suite handles both formats cleanly to mirror production reverse-proxy behavior.
