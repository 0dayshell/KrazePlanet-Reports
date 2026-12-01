## Open Redirect - Omise

## Description
**Affected URL:** `https://links.pwnedbox.site/`

An Open Redirect vulnerability exists in the "Read More" feature of the application. The application attempts to restrict redirect destinations by rejecting a directly appended external hostname (e.g. `/bing.com`), but it does not properly validate protocol-relative paths. Appending `//bing.com` after the base path is interpreted by the browser as a protocol-relative URL pointing to an external domain, allowing an attacker to redirect victims off the trusted site.

This is a security issue because the trusted domain name in the crafted link can lend credibility to a phishing attempt, making victims more likely to trust and follow the link to an attacker-controlled destination.

## Steps to Reproduce
1. Open the application in a browser: `https://links.pwnedbox.site/`
2. Hover over the "Read More" option and observe it links to `/index.php?category=all&page=1`.
3. Intercept the request and click on the link. Observe that the browser redirects normally within the application.
4. Attempt to append an external URL directly, e.g. `https://links.pwnedbox.site/bing.com`, and observe that this returns an error.
5. Send the multiple payload variations of the path.
6. Confirm that the payload `//bing.com` appended after the path triggers the open redirect: `https://links.pwnedbox.site//bing.com`
7. Forward the request and observe that the browser redirects to the external domain (bing.com), confirming the open redirect.

## POC

Step 1: Attempt a direct append `/bing.com`, which returns an error.

<img width="959" height="565" alt="image" src="https://github.com/user-attachments/assets/e1ff0d73-93bb-4abe-b985-a0227a7fbb46" />

Step 2: Brute-force path append payloads via Intruder.

<img width="713" height="501" alt="image" src="https://github.com/user-attachments/assets/ff4d0138-34ad-4d49-9b5f-d389b6eea68b" />

<img width="678" height="142" alt="image" src="https://github.com/user-attachments/assets/5aa09d4b-4853-4720-ac47-9932342aa253" />

Step 3: Confirm the working payload:
```
https://links.pwnedbox.site/index.php?category=all&page=1//bing.com
```

<img width="715" height="556" alt="image" src="https://github.com/user-attachments/assets/7e235394-587b-4b78-bde3-abdc49df85f1" />

**Result:** The `//bing.com` protocol-relative payload bypasses the application's redirect restriction, and the browser redirects to the external domain, confirming an open redirect vulnerability.

## Impact
1. Attacker can craft a trusted-looking link that redirects victims to a phishing site.
2. Victims may be tricked into entering credentials on a fake login page.
3. The restriction bypass shows the filter is incomplete and may have further bypasses.
4. Victims can be redirected to sites serving malware or exploit kits.
5. The vulnerability can be chained with OAuth/SSO flows to steal authorization tokens.

## Remediation
1. Reject any path containing `//` immediately after the application's own path, as this is interpreted by browsers as a protocol-relative external URL.
2. Validate the final redirect destination against an allowlist of permitted internal paths/domains rather than filtering specific substrings.
3. Avoid user-controlled redirect destinations entirely; use indirect reference maps (e.g., an ID mapped server-side to a fixed URL).
4. If external redirects are required, display an interstitial warning page before redirecting.
5. Log and monitor redirect parameter usage for anomalous external domains or path patterns.
