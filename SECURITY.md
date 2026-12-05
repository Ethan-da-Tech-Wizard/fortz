# Security Policy

## Supported Versions

Security fixes are applied to the latest commit on the `main` branch.

| Version | Supported          |
| ------- | ------------------ |
| `main`  | :white_check_mark: |

## Reporting a Vulnerability

If you discover a security vulnerability in **Fort Builder**, please report it responsibly via GitHub's private security advisory feature:

1. Go to the **Security** tab of the repository (`https://github.com/Ethan-da-Tech-Wizard/fortz/security`).
2. Click **Report a vulnerability** to open a private security advisory.
3. Provide a clear description of the issue, steps to reproduce, and any potential impact.

Please do not open public GitHub issues for undisclosed security vulnerabilities.

## Security Design Notes

- Fort Builder is a static, client-side HTML5/CSS3/JavaScript application with zero runtime external dependencies.
- `index.html` enforces a restrictive `Content-Security-Policy` meta tag (`connect-src 'none'`, `object-src 'none'`, `default-src 'self'`).
