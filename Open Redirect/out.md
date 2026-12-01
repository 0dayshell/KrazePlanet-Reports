## Open Redirect - Semrush

## Description
**Affected URL:** `https://out.pwnedbox.site/`

An Open Redirect vulnerability exists in the "Visit Page" feature of the application. The destination URL is taken from the `url` query parameter, and while the application may filter straightforward absolute URLs (e.g. `https://bing.com`), it fails to account for alternate redirect syntaxes such as triple-slash (`///bing.com`) or backslash-based (`\\\\bing.com`) payloads, both of which browsers normalize into a redirect to the external host, allowing an attacker to redirect victims off the trusted site.

This is a security issue because the trusted domain name in the crafted link can lend credibility to a phishing attempt, making victims more likely to trust and follow the link to an attacker-controlled destination.

## Steps to Reproduce
1. Open the application in a browser: `https://out.pwnedbox.site/`
2. Click "Visit Page" and observe it navigates to `https://out.pwnedbox.site/?url=https%3A%2F%2Fwww.semrush.com%2Ffeatures%2F`.
3. Intercept the request and modify the `url` parameter value to `///bing.com`. Forward the request: `https://out.pwnedbox.site/?url=///bing.com`
4. Observe that the browser redirects to the external domain (bing.com), confirming the open redirect.
5. Repeat using the backslash variant `\\\\bing.com`: `https://out.pwnedbox.site/?url=\\\\bing.com` and confirm the same redirect behavior occurs.

## POC

Step 1: Intercept the "Visit Page" request and observe the legitimate redirect via the `url` parameter.

<img width="712" height="563" alt="image" src="https://github.com/user-attachments/assets/fcc9413d-7c28-4fe9-a6fc-c5a3b1627f30" />

Step 2: Run checks on what payload gives a redirect

<img width="713" height="559" alt="image" src="https://github.com/user-attachments/assets/b7c5fc75-393d-43ba-93d2-551587b8bd5e" />

<img width="693" height="27" alt="image" src="https://github.com/user-attachments/assets/a943d144-8e9c-4fb1-bc87-dcdae273ea8c" />

Modify the `url` parameter to the triple-slash payload and forward:
Modify the `url` parameter to the backslash payload and forward:

**Result:** Both the `///bing.com` and `\\\\bing.com` payloads are normalized by the browser into a redirect to the external domain, bypassing the application's URL filtering and confirming an open redirect vulnerability.

## Impact
1. Attacker can craft a trusted-looking link that redirects victims to a phishing site.
2. Victims may be tricked into entering credentials on a fake login page.
3. Multiple bypass variants show the filter is incomplete and likely has further bypasses.
4. Victims can be redirected to sites serving malware or exploit kits.
5. The vulnerability can be chained with OAuth/SSO flows to steal authorization tokens.

## Remediation
1. Reject `url` values starting with multiple slashes (`//`, `///`) or backslashes (`\`), as browsers normalize these into external redirects.
2. Validate the final redirect destination against an allowlist of permitted internal paths/domains rather than filtering specific substrings or exact matches.
3. Avoid user-controlled redirect destinations entirely; use indirect reference maps (e.g., an ID mapped server-side to a fixed URL).
4. If external redirects are required, display an interstitial warning page before redirecting.
5. Log and monitor redirect parameter usage for anomalous slash/backslash patterns.
