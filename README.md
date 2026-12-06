# nidavellir.sh

Static website for **Nidavellir** (`https://nidavellir.sh`), deployed on Cloudflare Pages.

- **Stack:** Plain semantic HTML5, CSS, and SVG (zero JavaScript, zero frameworks, zero external requests).
- **Security Headers:** Configured in [`public/_headers`](public/_headers) (`CSP`, `HSTS`, `X-Content-Type-Options`, `Referrer-Policy`, `Permissions-Policy`).
- **RFC 9116 Disclosure:** [`public/.well-known/security.txt`](public/.well-known/security.txt).

## Local Preview

```bash
python3 -m http.server -d public 8080
```

## License

Licensed under the [Apache License, Version 2.0](LICENSE).
