## Basic URL Parameter Redirect

## Description
**Affected URL:** `https://redirect.pwnedbox.site/`

An Open Redirect vulnerability exists in the "Read Article" feature of the application. The destination URL is taken from the `url` query parameter without validating it against an allowlist of trusted domains. As a result, an attacker can craft a link to the vulnerable application that redirects the victim's browser to an arbitrary external website.

This is a security issue because the trusted domain name in the crafted link can lend credibility to a phishing attempt, making victims more likely to trust and follow the link to an attacker-controlled destination.

## Steps to Reproduce
1. Open the application in a browser: `https://redirect.pwnedbox.site/`
2. Hover over the "Read Article" option and observe it links to a URL containing a `url` query parameter.
3. Intercept the request and click on the link. Observe that the browser redirects to `https://www.postgresql.org/about/news/`.
4. Modify the `url` query parameter to an external domain and forward the request: `https://redirect.pwnedbox.site/?url=https://bing.com`
5. Confirm that the application redirects the browser to the supplied external destination (bing.com), confirming the open redirect.

## POC

Step 1: Intercept the "Read Article" request and observe the legitimate redirect to `https://www.postgresql.org/about/news/` via the `url` parameter.

<img width="716" height="561" alt="image" src="https://github.com/user-attachments/assets/7e4fba0b-cc19-425a-a789-6ea42ab2bb66" />

Step 2: Modify the `url` parameter and forward the request:

<img width="713" height="560" alt="image" src="https://github.com/user-attachments/assets/16aae7d7-91aa-495e-bbb0-1c5899d8e35b" />
<img width="710" height="557" alt="image" src="https://github.com/user-attachments/assets/f4fdd282-5d40-4b83-be5f-73f3945b5c7e" />


<img width="713" height="557" alt="image" src="https://github.com/user-attachments/assets/f7d067df-cfa4-4ee0-9402-efef250c2ae4" />

**Result:** The application redirects the browser to the attacker-supplied external URL (bing.com) without any validation, confirming an open redirect vulnerability.

## Impact
1. Attacker can craft a trusted-looking link that redirects victims to a phishing site.
2. Victims may be tricked into entering credentials on a fake login page.
3. The redirect can be used to bypass URL allowlists or filters that only check the initial trusted domain.
4. Victims can be redirected to sites serving malware or exploit kits.
5. The vulnerability can be chained with OAuth/SSO flows to steal authorization tokens.

## Remediation
1. Validate the `url` parameter against an allowlist of permitted internal paths/domains.
2. Avoid user-controlled redirect destinations entirely; use indirect reference maps (e.g., an ID mapped server-side to a fixed URL).
3. If external redirects are required, display an interstitial warning page before redirecting.
4. Reject redirect values that are absolute URLs or that specify a different host than the application's own.
5. Log and monitor redirect parameter usage for anomalous external domains.
