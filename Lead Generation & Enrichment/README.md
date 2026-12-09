# Lead Generation & Enrichment (Google Maps → Apollo → Clay)

An end-to-end B2B lead pipeline. Submit a keyword and location, and the workflow finds matching businesses on Google Maps, identifies the decision makers at each one, enriches them with verified contact details, and writes everything to Google Sheets.

## How it works

1. **Form trigger** – enter a search keyword and location in an n8n form.
2. **Google Maps scraping** – the Apify Google Maps Scraper pulls businesses matching the search; results are filtered and normalized (name, website, country, etc.).
3. **Company records** – each company is saved to the *Company details* sheet and sent to Clay for company-level enrichment.
4. **Decision-maker search** – Apollo's people search looks up managers, directors, founders and owners at each company's domain (operations, logistics, supply chain, procurement, GM, COO and similar roles).
5. **People enrichment** – Apollo bulk match enriches each person (LinkedIn, title, email), then the person is sent to Clay for work and personal email lookup.
6. **Clay callback** – a webhook receives the enriched data back from Clay and appends or updates the *Decision makers* sheet.

Batches are processed in a loop with waits between calls to stay inside API rate limits.

## Stack

n8n · Apify (Google Maps Scraper) · Apollo.io API · Clay · Google Sheets

## Setup

1. Import `lead-generation-enrichment.json` into n8n.
2. Replace the placeholders:
   | Placeholder | Where |
   |---|---|
   | `YOUR_APOLLO_API_KEY` | `Search_people1` and `enrich_people` nodes (X-Api-Key header) |
   | `YOUR_CLAY_PEOPLE_WEBHOOK_URL` | `HTTP Request` node |
   | `YOUR_CLAY_COMPANY_WEBHOOK_URL` | `HTTP Request1` node |
   | `YOUR_GOOGLE_SHEET_ID` | All Google Sheets nodes |
3. Connect your own **Apify** and **Google Sheets** credentials on the matching nodes.
4. In Clay, point your table's HTTP output at this workflow's `/clay` webhook URL.
5. Create a sheet with two tabs: *Company details* and *Decision makers*.

> API keys, webhook URLs, sheet IDs and all test lead data have been removed.
