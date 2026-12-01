## Open Redirect - Tumblr

## Description
**Affected URL:** `https://sso.pwnedbox.site/`

An Open Redirect vulnerability exists in the logout functionality of the application. The destination URL is taken from the `redirect_to` query parameter, and the application appears to validate that the value starts with or contains a trusted domain (`tumblr.com`). However, this validation can be bypassed by appending a backslash followed by `@` and an attacker-controlled domain (`\@bing.com`). Browsers interpret everything before an `@` as userinfo, and normalize a leading backslash as a forward slash, causing the browser to treat `bing.com` as the actual host and redirect there instead of tumblr.com.

This is a security issue because the trusted domain name in the crafted link can lend credibility to a phishing attempt, making victims more likely to trust and follow the link to an attacker-controlled destination.

## Steps to Reproduce
1. Open the application in a browser: `https://sso.pwnedbox.site/`
2. Click the "Logout" option and observe it redirects via `/?action=logout&redirect_to=https://www.tumblr.com/dashboard`.
3. Intercept the request and modify the `redirect_to` parameter, appending `\@bing.com` after the trusted domain: `https://sso.pwnedbox.site/?action=logout&redirect_to=https://bing.com\@www.tumblr.com/`
4. Run a number of payload variations via Intruder to identify the bypass pattern.
5. Forward the request with the `bing.com\@` based payload and confirm that the browser redirects to the external domain (bing.com), confirming the open redirect.

## POC

Step 1: Check the logout functionality present 

<img width="714" height="561" alt="image" src="https://github.com/user-attachments/assets/d8f98832-1435-49c0-a083-437b9c81db07" />

Step 2: Intercept the logout request and observe the legitimate redirect to `https://www.tumblr.com/dashboard` via `redirect_to`.

<img width="712" height="560" alt="image" src="https://github.com/user-attachments/assets/42320daa-d9e3-41a7-971c-2f5569119978" />
<img width="689" height="203" alt="image" src="https://github.com/user-attachments/assets/e9822de2-8aa4-4d05-b386-c35ff71325cc" />

Step 3 : Modify the `redirect_to` parameter and forward the request:
```
https://sso.pwnedbox.site/?action=logout&redirect_to=https://bing.com\@www.tumblr.com/
```
<img width="715" height="502" alt="image" src="https://github.com/user-attachments/assets/11feeae5-e913-47ab-9f4a-3908afe33c70" />


<img width="712" height="536" alt="image" src="https://github.com/user-attachments/assets/a9c92577-ed94-43d0-be49-0700978952b1" />

**Result:** The backslash-`@` payload causes the browser to parse `www.tumblr.com` as userinfo and `bing.com` as the actual host, redirecting to the external domain and bypassing the application's domain validation, confirming an open redirect vulnerability.

## Impact
1. Attacker can craft a trusted-looking link that redirects victims to a phishing site.
2. Victims may be tricked into entering credentials on a fake login page, especially dangerous here since this occurs on an SSO-related flow.
3. The validation bypass shows the domain-matching filter is incomplete and may have further bypasses.
4. Victims can be redirected to sites serving malware or exploit kits.
5. The vulnerability can be chained with OAuth/SSO flows to steal authorization tokens or session identifiers.

## Remediation
1. Reject `redirect_to` values containing `@` or backslashes, as these are commonly used to spoof trusted hosts in URLs.
2. Parse and validate the destination using a proper URL parser, checking the actual resolved hostname against an allowlist rather than substring matching.
3. Avoid user-controlled redirect destinations entirely; use indirect reference maps (e.g., an ID mapped server-side to a fixed URL).
4. If external redirects are required, display an interstitial warning page before redirecting.
5. Log and monitor redirect parameter usage for anomalous characters (`@`, `\`, `//`) indicating bypass attempts.
