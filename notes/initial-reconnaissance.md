# Initial Reconnaissance

- Set up Burp Suite.
- Viewed HTTP requests from Juice Shop.
- Intercepted traffic successfully.
- No vulnerabilities have been validated yet.

## Product search
- Request: GET /rest/products/search?q=
- Changed q to apple in Burp Repeater.
- Result: 200 OK, JSON, shorter response (server-side filtering).
- Observation: Access-Control-Allow-Origin is * (not assessed as a vulnerability).
- Evidence: evidence/02 to 05.
