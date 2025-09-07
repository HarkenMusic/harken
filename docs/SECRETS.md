
# Secrets & 3rd‑Party API Setup

## Local development
1. Create a `.env` file (gitignored):
   ```bash
   cp .env.example .env
   # fill in real keys locally
   ```

2. Never commit `.env` or raw keys. For Node apps, load with `dotenv`:
   ```js
   // index.js
   import 'dotenv/config';
   const apiKey = process.env.MY_API_KEY;
   ```

## GitHub Actions
- Add keys in **Settings → Secrets and variables → Actions**.
- Reference in workflows as `${{ secrets.MY_API_KEY }}`.

## Client vs Server
- Do **not** place secrets in client-side JS/HTML. Use a server (or serverless function) to call 3rd‑party APIs, then return safe results to the browser.

## Rotation
- Prefer short-lived tokens where possible.
- Rotate credentials after incidents or leaks.
