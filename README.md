# Dukaan Assistant (Next.js)

A small shop-ledger demo converted from the supplied Assignment 3 project. The source archive is `Dukaan-Assistant-Nextjs-source.zip`; download and extract it to inspect the Next.js app.

## Run locally

1. Install Node.js 20.9 or newer.
2. Run `npm ci` and `npm run dev`.
3. Copy `.env.example` to `.env.local` and set `REPORT_ACCESS_TOKEN` before using the protected report endpoint.

The ledger uses in-memory demo data and resets when the process restarts. It has no WhatsApp or AI provider integration, production database, or full user session system. The report archive is separate and remains in the student submission ZIP.
