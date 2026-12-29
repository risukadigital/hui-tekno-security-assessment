# Security Assessment Methodology

## Project
HUI TEKNO Hotel Tech

## Assessment Type
Limited External Black-Box Security Assessment

## Objective
Identify publicly observable security weaknesses, configuration issues,
and potential attack surfaces in the assessed web application.

## Testing Approach
The assessment was performed externally without access to application
source code or internal infrastructure.

## Testing Activities

### 1. Reconnaissance
- Identify publicly accessible application routes.
- Review robots.txt and sitemap.xml.
- Inspect publicly exposed JavaScript resources.
- Identify visible technologies and application behavior.

### 2. HTTP Security Configuration
- Review HTTP response headers.
- Inspect supported HTTP methods.
- Review CORS response behavior.
- Observe cache-related response behavior.

### 3. TLS and Network Exposure
- Review TLS configuration.
- Inspect DNS records.
- Review IPv4 and IPv6 exposure.
- Check basic direct-IP and Host-header behavior.

### 4. Automated Security Checks
- Perform limited common-path discovery.
- Run automated checks for common web misconfigurations.
- Crawl publicly accessible routes.
- Review scan results manually.

### 5. Basic Request Behavior
- Observe application responses to selected test requests.
- Perform limited checks of request handling and server behavior.
- Avoid destructive testing and unauthorized data access.

## Tools Used
- curl
- FFUF
- Nuclei
- testssl.sh
- Katana
- Browser Developer Tools
- Manual HTTP request inspection

## Limitations
- Limited external assessment.
- No source-code review.
- No authenticated deep testing.
- No comprehensive infrastructure assessment.
- No guarantee that all vulnerabilities were identified.

## Reporting
Observed issues and recommendations are documented in the assessment report.

## Ethical Statement
Testing was conducted against an application owned by the assessor.
The assessment was limited in scope and intended to improve security.
