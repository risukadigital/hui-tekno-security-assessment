# EV-02 — TLS/SSL Configuration Assessment

## 1. Assessment Details

- Target: https://hui-tekno-hotel-tech.netlify.app/
- Port: 443/TCP
- Date: 29 December 2026
- Tool: testssl.sh 3.2.4
- Environment: Kali Linux
- Test mode: --fast
- Assessment type: Limited external black-box security assessment
- Authorization: Website owned by the assessor

## 2. Evidence

Raw output:
- evidence/EV-02-TLS-SSL-TEST.txt

Tested IPv4 endpoints:
- 13.215.239.219
- 52.74.6.109

Both endpoints returned consistent TLS configuration results.

## 3. Positive Security Observations

- TLS 1.2 and TLS 1.3 are supported.
- SSLv2, SSLv3, TLS 1.0, and TLS 1.1 are not offered.
- NULL, anonymous, export, low-strength, 3DES, IDEA, and obsolete CBC cipher categories are not offered.
- Strong AEAD cipher suites with Forward Secrecy are available.
- Certificate hostname validation and chain of trust passed.
- Certificate Transparency is present.
- HSTS is enabled with a max-age of 31536000 seconds, includeSubDomains, and preload.
- X-Content-Type-Options: nosniff is present.
- Several legacy TLS vulnerability checks reported not vulnerable.

## 4. Observations and Limitations

### 4.1 BREACH Check

testssl reported a potentially negative BREACH result because HTTP compression was detected.

This is not a confirmed vulnerability. Only the root path was tested, and exploitability depends on conditions such as the presence of secrets in compressed responses and attacker-controlled input.

Further application-level review is required before classifying this as a security finding.

### 4.2 OCSP Stapling

OCSP stapling was not offered in the observed TLS response.

This is recorded as a configuration observation, not a confirmed vulnerability.

### 4.3 DNS CAA

The tool did not detect a DNS CAA record.

This is a certificate issuance control hardening opportunity, not proof of an exploitable weakness.

### 4.4 Technology Disclosure

The HTTP response exposed:
- Server: Netlify
- X-Powered-By: Next.js

Technology disclosure alone does not establish a vulnerability.

### 4.5 Test Mode

The assessment used testssl.sh with the --fast option. The tool warns that this mode may have undesired side effects and is no longer recommended.

The results should therefore be interpreted as a limited scan rather than a complete TLS audit.

## 5. Experimental Rating

- Final score: 96
- Overall grade: A+

This is the experimental rating reported by testssl.sh. It is not a formal certification, nor does it guarantee that the web application is secure.

## 6. Assessment Conclusion

Within the tested TLS configuration and scope, both IPv4 endpoints demonstrated strong protocol and cipher configuration.

No confirmed exploitable TLS vulnerability was established by this scan.

The result does not constitute a comprehensive application security assessment. Application logic, authentication, authorization, client-side behavior, API endpoints, and other attack surfaces require separate assessment.

## 7. Evidence Integrity

The raw scan output is retained without alteration at:

evidence/EV-02-TLS-SSL-TEST.txt
