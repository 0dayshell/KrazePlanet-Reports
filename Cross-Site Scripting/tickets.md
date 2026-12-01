## Reflected XSS - Event Handler Filter

## Description
**Affected URL:** `https://tickets.pwnedbox.site/`

A reflected Cross-Site Scripting (XSS) vulnerability exists in the application's input form. The `fname` parameter is sanitized, but the `lname` parameter is not, reflecting user input directly into the page response without input validation or output encoding, allowing a crafted script payload to execute directly in the browser.

This is a security issue because the injected script runs with the same privileges as the legitimate site's own code, and inconsistent validation between parameters leaves the application exploitable.

## Steps to Reproduce
1. Open the application in a browser: `https://tickets.pwnedbox.site/`
2. Locate the First Name and Last Name fields.
3. Enter the payload `navi'"<>` into the Last Name field and submit. Inspect the source code and observe the payload is reflected unsanitized, while the First Name field is sanitized.
4. Modify the payload in the Last Name field to `navi'"<><ScRiPt>\u0063onfirm("navi")</ScRiPt>` and submit.
5. Observe that a `confirm("navi")` dialog is displayed, confirming successful reflected XSS execution via the `lname` parameter.

## POC

Step 1: Enter `navi'"<>` into the Last Name field, submit, and inspect the source code to confirm the payload is reflected unsanitized.

<img width="791" height="124" alt="image" src="https://github.com/user-attachments/assets/0d3c3856-18dc-4e66-a5c9-4d1429037687" />

Step 2: Submit the payload `navi'"<><ScRiPt>\u0063onfirm("navi")</ScRiPt>` into the Last Name field.

<img width="955" height="317" alt="image" src="https://github.com/user-attachments/assets/43c851e0-d6d6-4660-bb42-2170317b74b2" />

**Result:** The payload is returned unsanitized in the response and executed by the browser, displaying a `confirm("navi")` dialog, confirming reflected XSS via the `lname` parameter.

## Impact
1. Attacker-controlled script executes in the victim's browser session.
2. Session cookies/tokens can be stolen if not `HttpOnly`.
3. Victim accounts can be taken over via session hijacking.
4. Fake login forms can be injected to phish credentials.
5. Victims can be redirected to malicious or attacker-controlled sites.

## Remediation
1. Apply consistent output encoding to all parameters, including `lname`.
2. Validate input against an allowlist of expected characters and length on the server side.
3. Avoid inserting unsanitized input into the DOM via unsafe sinks.
4. Enforce a strict CSP to block inline script execution.
5. Set `HttpOnly`, `Secure`, and `SameSite` flags on session cookies.
