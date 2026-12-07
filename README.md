# OWASP Juice Shop – Web Application Security Assessment

A hands-on web application security testing project focused on identifying, analysing and documenting security weaknesses in OWASP Juice Shop using Kali Linux, Docker and Burp Suite Community Edition.

## Project Overview

This project involved performing practical security testing against **OWASP Juice Shop**, an intentionally vulnerable web application.

The application was deployed locally in a controlled lab environment. Testing focused on authentication behaviour, HTTP request analysis, application configuration and API endpoint exposure.

The assessment included identifying security weaknesses, capturing supporting evidence, evaluating potential impact and documenting recommended security controls.

## Technical Environment

| Component | Technology |
|---|---|
| Operating System | Kali Linux |
| Target Application | OWASP Juice Shop |
| Deployment | Docker |
| Web Proxy | Burp Suite Community Edition |
| Browser | Firefox |
| Command-line Testing | cURL |
| Target Address | `http://192.168.56.103:3000` |

## Security Testing Methodology

The assessment followed a structured web application testing process:

1. **Environment deployment** – Set up OWASP Juice Shop locally using Docker.
2. **Application reconnaissance** – Explore application functionality and identify relevant endpoints.
3. **HTTP interception** – Capture application requests using Burp Suite Proxy.
4. **Request manipulation** – Inspect and modify requests using Burp Suite Repeater.
5. **Security testing** – Test authentication behaviour, configuration responses and API access.
6. **Evidence collection** – Capture relevant requests, responses and application behaviour.
7. **Security analysis** – Evaluate the observed behaviour and potential impact.
8. **Remediation** – Identify security controls that could reduce the risks.

## Security Findings

### 1. SQL Injection – Authentication Bypass

**Description**

Testing identified an SQL injection authentication bypass in the Juice Shop login functionality. A crafted SQL injection payload was submitted through the login request.

**Testing and Evidence**

- Captured a baseline login request using Burp Suite.
- Observed the normal authentication failure response.
- Modified the login request using a SQL injection payload.
- Observed successful administrator authentication.

**Potential Security Impact**

In a vulnerable production application, SQL injection could allow unauthorised access to accounts and potentially expose or modify database information.

**Recommended Remediation**

- Use parameterised SQL queries and prepared statements.
- Avoid dynamically constructing SQL queries from user input.
- Apply server-side input validation.
- Use least-privilege database accounts.
- Implement secure error handling.

**Evidence:** `evidence/01_SQL_Injection/`

### 2. CORS – Application Configuration Analysis

**Description**

The application's configuration endpoint was inspected using Burp Suite and browser-based testing.

The response contained a permissive Cross-Origin Resource Sharing (CORS) configuration. A browser-based cross-origin test was also performed to observe whether the configuration response could be accessed from another origin.

**Potential Security Impact**

An overly permissive CORS policy may expose application resources to unauthorised cross-origin access, depending on the sensitivity of the information and the application's authentication configuration.

**Recommended Remediation**

- Allow only trusted origins.
- Avoid wildcard origins for sensitive resources.
- Review credential-related CORS settings.
- Apply appropriate authentication and authorisation controls.
- Restrict cross-origin access to necessary endpoints.

**Evidence:** `evidence/02_Application_Configuration/`

### 3. Inventory API – Unauthenticated Endpoint Access

**Description**

The `/api/Quantitys/` endpoint was inspected to evaluate its authentication requirements and the information returned.

Testing showed that the endpoint returned an HTTP 200 response without an authenticated session. The response contained 56 inventory records, including fields such as `ProductId`, `quantity` and `limitPerUser`.

**Potential Security Impact**

If this information is not intended to be publicly accessible, unauthenticated access could expose internal inventory information.

**Recommended Remediation**

- Enforce authentication where required.
- Apply server-side authorisation checks.
- Return only necessary information.
- Review API access policies.
- Monitor unauthorised API access attempts.

**Evidence:** `evidence/03_Inventory_Endpoint/`

*Note: The security impact depends on whether the endpoint and returned information are intended to be publicly accessible.*

## Evidence Repository

The assessment evidence is organised into five folders:

| Directory | Evidence |
|---|---|
| `01_SQL_Injection` | Baseline login testing and SQL injection authentication bypass |
| `02_Application_Configuration` | Application configuration and CORS testing |
| `03_Inventory_Endpoint` | Inventory API requests and responses |
| `04_Lab_Environment` | Docker deployment and local application environment |
| `05_Burp_Suite` | Burp Suite Proxy and Repeater testing evidence |

Screenshots containing session credentials, cookies or tokens have been redacted before publication.

## Tools and Technologies

- **Kali Linux** – Security testing environment.
- **OWASP Juice Shop** – Intentionally vulnerable web application.
- **Docker** – Local application deployment.
- **Burp Suite Community Edition** – HTTP interception and request manipulation.
- **Firefox** – Browser-based application testing.
- **cURL** – Command-line HTTP requests and response inspection.

## Security Considerations

All testing was performed against a locally deployed OWASP Juice Shop instance in a controlled environment.

No unauthorised external systems were targeted. Sensitive session information was removed from screenshots before publication.

## Project Limitations

- Testing was restricted to the local Juice Shop environment.
- Findings relate to the application's observed behaviour during testing.
- The CORS and inventory API observations require consideration of intended access requirements before being classified as confirmed vulnerabilities.
- Results from an intentionally vulnerable training application should not be assumed to represent the security posture of a production application.

## References

- [OWASP Juice Shop](https://owasp.org/www-project-juice-shop/)
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [OWASP SQL Injection Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html)
- [OWASP API Security Top 10](https://owasp.org/www-project-api-security/)
- [PortSwigger Web Security Academy](https://portswigger.net/web-security)

---

## Author

**Nayan Padath Murali**

MSc Computer Science | Ulster University

Aspiring Cybersecurity Analyst | SOC & Blue Team

GitHub: [ECHUMON](https://github.com/ECHUMON)