# Cross-Site Scripting (XSS)

## Stored XSS PoC (DVWA)
- Insert `<script>alert('XSS')</script>` into a comment field (Low security).
- Mitigation: Output encoding, Content Security Policy (CSP), input validation.

## Reflected XSS using query parameters
- Example payload: `?q=<script>alert(1)</script>`
