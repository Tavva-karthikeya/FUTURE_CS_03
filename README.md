# FUTURE_CS_03 – API Security Risk Analysis Report 

(Task 3)

- `API Security Risk Analysis Report (Task 3).pdf`: final report

Author: Tavva Karthikeya

## API tested
JSONPlaceholder (`https://jsonplaceholder.typicode.com`), a public demo API built for testing and learning. It holds fake data. The review was written as a mock client engagement and rated as if it were a real SaaS API.

## Scope
- Safe, read-only GET requests and three harmless test POST requests to a demo endpoint that only simulates saving data
- Header, token and response inspection
- Not done: exploitation, bypass attempts, flooding / denial-of-service, testing of private or production systems

## Tools used
- Postman: API requests and screenshots
- Postman response header viewer

## Methodology
1. Called the API with no login and checked whether data came back.
2. Changed the record ID to see whether other users' data could be read.
3. Sent a made-up Bearer token to check whether credentials are verified.
4. Sent invalid IDs and wrongly typed POST data to check error handling and input validation.
5. Reviewed response headers for rate limiting, caching and security settings.
6. Classified each finding as Low / Medium / High and wrote the business impact and a fix.

## Summary of findings
| Risk | Count |
|---|---|
| High | 3 |
| Medium | 3 |
| Low | 3 |
| Informational | 1 |

Main findings: no authentication required, full personal records returned, any record readable by changing the ID (High); whole list in one request, no input validation, unencrypted HTTP accepted (Medium).

## Repository contents
- `API_Security_Risk_Analysis_Report.pdf`: final report
- `01_…` to `12_…` screenshots: Postman requests and responses as evidence

## References
- OWASP API Security Top 10: https://github.com/OWASP/API-Security

## Note
This was a demo API with fake data, so the behaviour found is expected. Two items, HTTP-to-HTTPS redirection and cross-origin restrictions, were not confirmed.
