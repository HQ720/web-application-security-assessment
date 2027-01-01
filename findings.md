# Security Findings

No findings have been validated yet.

For each finding, record:

1. Finding reference.
2. Title.
3. Affected functionality.
4. Description.
5. Reproduction methodology.
6. Evidence.
7. Impact.
8. Severity and justification.
9. Recommended remediation.
10. Validation status.

## Finding 1: SQL Injection in Login (Authentication Bypass)

**Severity:** High
**Affected endpoint:** POST /rest/user/login

**Description:**
The login endpoint builds a SQL query directly from the submitted
email and password, without sanitising the input. This allows the
query's logic to be altered.

**Reproduction steps:**
1. Intercept the login request in Burp.
2. Set the email field to: admin@juice-sh.op'--
3. Set the password field to any value.
4. Send the request.

**Evidence:**
- evidence/06-intercepted-login-request.png
- evidence/07-send-to-repeater.png
- evidence/08-payload-in-repeater.png
- evidence/09-successful-bypass-response.png

**Impact:**
An attacker can log in as any known user, including an administrator,
without knowing their password.

**Recommended remediation:**
Use parameterised queries or an ORM, so user input is never
concatenated directly into SQL.

**Validation status:** Confirmed. The application itself acknowledged
the exploit via its "Login Admin" challenge message.
