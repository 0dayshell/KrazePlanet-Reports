## Reflected XSS - Equifax

## Description
**Affected URL:** `https://tracking.pwnedbox.site/`

A reflected Cross-Site Scripting (XSS) vulnerability exists in the search functionality of the application. User input submitted through the search parameter is reflected unsanitized inside an inline `<script>` block, specifically within a JavaScript string literal used to populate an analytics tracking object (`internalSearchTerm`). Because the input is placed directly inside a JavaScript string without escaping, an attacker can break out of the string context and inject arbitrary JavaScript that executes immediately on page load.

This is a security issue because the injected code runs with the same privileges as the legitimate site's own code, and the vulnerability lies in a JavaScript execution context rather than plain HTML, making it exploitable without needing HTML tags at all.

## Steps to Reproduce
1. Open the application in a browser: `https://tracking.pwnedbox.site/`
2. Locate the search field.
3. Enter the payload `navi'"<>` and submit the search.
4. Inspect the page source and observe the payload reflected unescaped inside an inline script block, inside the `internalSearchTerm` property of a JavaScript object:
   ```html
   <script type="text/javascript">
       var Analytics = {
           trackEvent: function(eventName, params) {
               console.log('[Analytics]', eventName, params);
           }
       };
       window.onload = function(e) {
           Analytics.trackEvent('searchReturned', {
               internalSearchTerm: "navi'"<>",
               numOfSearchResultsReturned: 5
           });
       }
   </script>
   ```
5. Craft a payload that closes the string literal and the surrounding object/function call, injects an executable statement, then re-opens a dummy string and number to keep the remaining JavaScript syntactically valid: `", internalSearchTerm: confirm(1), numOfSearchResultsReturned: "`
6. Submit the search with this payload and observe that a `confirm(1)` dialog is displayed on page load, confirming successful reflected XSS execution via the JavaScript context breakout.

## POC

Step 1: Enter `navi'"<>` into the search field and submit. Inspect the source to confirm the payload lands unescaped inside the `internalSearchTerm` string value in the inline script.

<img width="1918" height="957" alt="image" src="https://github.com/user-attachments/assets/42de8a44-65b7-414e-8c61-c094de8e7c54" />

<img width="869" height="262" alt="image" src="https://github.com/user-attachments/assets/fbc9e163-ea4e-4050-a826-ca5683cfeb08" />

Step 2: Submit the payload `", internalSearchTerm: confirm(1), numOfSearchResultsReturned: "` into the search field.

<img width="955" height="265" alt="image" src="https://github.com/user-attachments/assets/60a7b529-a016-49e2-9480-49517e274e64" />

**Result:** The payload closes the original string and injects a direct JavaScript statement into the object literal, which executes in `window.onload`, displaying a `confirm(1)` dialog and confirming reflected XSS via JavaScript context injection.

## Impact
1. Attacker-controlled script executes in the victim's browser session on page load.
2. Session cookies/tokens can be stolen if not `HttpOnly`.
3. Victim accounts can be taken over via session hijacking.
4. Fake login forms can be injected to phish credentials.
5. Victims can be redirected to malicious or attacker-controlled sites.

## Remediation
1. Never insert user-controlled data directly into inline JavaScript; pass it through `JSON.stringify()` or an equivalent safe serializer before embedding it in a `<script>` block.
2. Apply context-aware output encoding (JavaScript string escaping) when reflecting data inside script contexts.
3. Avoid inline scripts altogether where possible; pass server data to JS via safe mechanisms like `data-*` attributes read with `textContent`/`getAttribute`.
4. Enforce a strict CSP (e.g., disallowing inline scripts via `script-src 'self'` with nonces) to reduce the impact of this class of injection.
5. Set `HttpOnly`, `Secure`, and `SameSite` flags on session cookies.
