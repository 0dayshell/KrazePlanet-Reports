## Open Redirect in Logout & Login

## Description
**Affected URL:** `https://expedia.pwnedbox.site/`

An Open Redirect vulnerability exists in the logout functionality of the application. After logging into the admin dashboard with default admin credentials and logging out, the application processes a `logout` parameter and redirects the browser without validating the destination against an allowlist of trusted domains. As a result, an attacker can craft a logout link that redirects the victim's browser to an arbitrary external website.

This is a security issue because the trusted domain name in the crafted link can lend credibility to a phishing attempt, making victims more likely to trust and follow the link to an attacker-controlled destination.

## Steps to Reproduce
1. Open the application in a browser: `https://expedia.pwnedbox.site/`
2. Log in to the admin dashboard using default admin credentials.
3. Click "Logout" and observe the resulting URL: `https://expedia.pwnedbox.site/?logout=1`
4. Intercept the request and modify it to include a protocol-relative external URL: `https://expedia.pwnedbox.site/?logout=1&redirect=//bing.com` (or append the payload to the relevant redirect parameter used by the logout flow).
5. Forward the request and observe that the browser redirects to the external domain (bing.com), confirming the open redirect.

## POC

Step 1: Log in with default admin credentials and log out, observing the `https://expedia.pwnedbox.site/?logout=1` URL.

<img width="717" height="565" alt="image" src="https://github.com/user-attachments/assets/ee4b36de-c41d-430e-b47c-d900e43c549c" />

Step 2: Modify the request with the payload `//bing.com` and forward it.

<img width="714" height="526" alt="image" src="https://github.com/user-attachments/assets/81cdc25d-d09e-423c-a28f-da133a92fc1d" />

**Result:** The `//bing.com` protocol-relative payload is accepted without validation, and the browser redirects to the external domain, confirming an open redirect vulnerability.

## Impact
1. Attacker can craft a trusted-looking logout link that redirects victims to a phishing site.
2. Victims may be tricked into entering credentials on a fake login page, especially damaging given this occurs in the admin logout flow.
3. Default admin credentials being usable compounds risk, as the admin panel itself may be easily accessible.
4. Victims can be redirected to sites serving malware or exploit kits.
5. The vulnerability can be chained with session-related flows to steal tokens or credentials.

## Remediation
1. Reject redirect values that are protocol-relative (`//`) or point to external hosts; validate against an allowlist of permitted internal paths.
2. Change all default admin credentials immediately and enforce strong, unique credentials.
3. Avoid user-controlled redirect destinations entirely; use indirect reference maps (e.g., an ID mapped server-side to a fixed URL).
4. If external redirects are required, display an interstitial warning page before redirecting.
5. Log and monitor redirect parameter usage for anomalous external domains.
