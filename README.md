# Miami Dashboard

Hosted on Vercel. The browser reads data through `/api/airtable`; the Airtable token is never sent to the browser.

Set `AIRTABLE_TOKEN` in the Vercel project's Production environment variables, then redeploy. Use a read-only token scoped to the dashboard base. Replace the previously embedded token, which exists in earlier public Git history.

The diffuser chart reads Installed and Removed from Monthly RR History for completed 2026 months. NET starts from the fixed December 2025 closing balance of 205. December remains 1 installed and 6 removed. Missing or incomplete months stop the series; zero values must be entered explicitly.
