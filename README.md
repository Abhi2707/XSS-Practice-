# XSS Cookie Demo

Local demo of how cross-site scripting (XSS) can expose browser cookies.

> **For learning only.** Run this on your own computer. Never use it on a website or account without permission.

## What it shows

If a site lets attackers add their own scripts, those scripts can read any cookie that JavaScript can access. This demo runs entirely on `localhost`.

| File | Role |
|---|---|
| `index.html` | Page with the example script |
| `hack.php` | Local page that receives the demo cookie |
| `log.txt` | Local demo output |

## How to prevent it

- Escape user input when displaying it, for example with PHP's `htmlspecialchars()`
- Set the `HttpOnly`, `Secure` and `SameSite` flags on session cookies
- Add a Content Security Policy
- Validate input on the server

## Learn more

- [OWASP: Cross-site scripting](https://owasp.org/www-community/attacks/xss/)
- [OWASP XSS Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html)
