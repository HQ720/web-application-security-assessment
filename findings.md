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

## Finding 2: Broken Access Control on Basket (IDOR)

**Severity:** High
**Affected endpoint:** GET /rest/basket/<id>

**Description:**
While logged in, my own basket was accessible at ID 6. I took that
request into Burp Repeater and changed the ID in the URL to 7,
without changing anything else about the request (same session,
same Authorization header). The server returned a 200 OK instead
of rejecting it.

**Reproduction steps:**
1. Log in and open your basket to capture the GET /rest/basket/<id> request.
2. Send it to Repeater.
3. Change the ID in the URL to a different number.
4. Send the request.

**Evidence:**
- evidence/10-own-basket-request.png
- evidence/11-send-to-repeater.png
- evidence/12-id-changed-to-7.png
- evidence/13-basket-view-response.png
- evidence/14-challenge-confirmed.png

**Observation:** the basket contents shown didn't visibly change
in the response I captured, but Juice Shop's own challenge tracker
confirmed the access control bypass directly, flagging it as
"View Basket (View another user's shopping basket.)" solved. I'm
noting this honestly rather than claiming I definitely saw another
user's items, since the visible evidence didn't make that obvious
on its own.

**Impact:**
If basket IDs aren't checked against the logged-in user, any user
could potentially view, and likely modify, another user's basket
just by changing a number in the request.

**Recommended remediation:**
On every basket request, verify server-side that the basket ID
belongs to the authenticated user's session, not just that a
valid session exists.

**Validation status:** Confirmed by the application's own challenge
tracker. Visual confirmation of another user's specific basket
contents was not independently captured in my evidence.
