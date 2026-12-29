# EV-01 — HTTP Security Headers

## Target
https://hui-tekno-hotel-tech.netlify.app/

## Test
HTTP response header inspection using curl.

## Command
curl -sS -D evidence/EV-01-HTTP-HEADERS.txt -o /dev/null https://hui-tekno-hotel-tech.netlify.app/

## Observed Headers
- Strict-Transport-Security
- X-Content-Type-Options
- Cache-Control
- Content-Type
- X-Powered-By

## Positive Security Observations
- HSTS is enabled with a one-year max-age.
- includeSubDomains directive is present.
- X-Content-Type-Options is set to nosniff.

## Hardening Opportunities
The inspected response did not include:
- Content-Security-Policy
- Referrer-Policy
- Permissions-Policy
- X-Frame-Options or CSP frame-ancestors

## Risk Context
Missing headers are configuration hardening opportunities.
Their absence alone does not prove an exploitable vulnerability.

## Evidence
See EV-01-HTTP-HEADERS.txt.

## Assessment Limitation
This observation reflects the response captured at the assessment date.
