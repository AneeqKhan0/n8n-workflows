# Personalized Outreach Message Automation

Turns a list of websites or LinkedIn URLs into ready-to-send, AI-personalized cold outreach messages. The workflow finds a contact email for each prospect, writes a short tailored message with GPT-4, and saves the result to Google Sheets.

It contains two independent pipelines, each on its own schedule trigger.

## Pipeline 1 – Website email scraping

1. **Campaign variables** – set your company name, value proposition, target role/industry and a list of website URLs.
2. **Email scraping** – an Apify actor crawls each website and extracts any email addresses it finds.
3. **Contact inference** – GPT-4o infers a likely name, role and company for each email from its address and domain.
4. **Message generation** – GPT-4 Turbo writes a personalized message (under 100 words, soft CTA) for each contact with an email.
5. **Save** – the website, email, company and message are appended to Google Sheets.

## Pipeline 2 – LinkedIn profiles and company pages

1. **Campaign variables** – the same settings, with a list of LinkedIn URLs.
2. **Classification** – GPT-3.5 decides whether each URL is a personal profile or a company page.
3. **Company pages** – an Apify actor scrapes the company profile, the domain is extracted, Hunter.io domain search finds company emails, and GPT picks the generic company address.
4. **Personal profiles** – an Apify actor scrapes the person's profile, and Hunter.io Email Finder looks up their work email from name + company domain.
5. **Message generation** – GPT-4 Turbo writes a personalized message using the scraped industry, headline and location.
6. **Save** – the LinkedIn URL, found email, company and message are appended to Google Sheets.

Both pipelines loop through items one at a time with waits between calls to respect rate limits.

## Stack

n8n · OpenAI (GPT-4 Turbo, GPT-4o, GPT-3.5) · Apify · Hunter.io · Google Sheets

## Setup

1. Import `personalized-outreach-message-automation.json` into n8n.
2. Replace the placeholders:
   | Placeholder | Where |
   |---|---|
   | `YOUR_APIFY_API_TOKEN` | `apify amazon scraper3`, `scrap company profile`, `scrap personnel profile` (Authorization header) |
   | `YOUR_HUNTER_API_KEY` | `Find Company Email (Hunter.io)2` and `find email` (URL query) |
   | `YOUR_GOOGLE_SHEET_ID` | All Google Sheets nodes |
3. Connect your own **OpenAI** and **Google Sheets** credentials on the matching nodes.
4. Edit the `Set Campaign Variables` nodes with your company, value proposition and target URLs.
5. Sheet columns: `website url`, `linkedIn url`, `company name`, `value_proposition`, `Found email`, `Found Company Name`, `Personalised messages`.

> API keys, sheet IDs and test data have been removed.
