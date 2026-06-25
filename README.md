# n8n — Google Maps Lead Generator

A robust [n8n](https://n8n.io/) workflow that scrapes business leads from the **Google Places API**
and writes them straight into Google Sheets. It iterates over every combination of zip code and
business category you define, deduplicates results, and includes built-in retry/back-off handling to
respect API rate limits.

## What it does

1. **Settings** — central node defining your Google Sheet URL, category sheet, and zip-code sheet.
2. **Loop zips × subcategories** — skips zips already marked `scraped` and categories flagged `Ignore`.
3. **Google Places API (`searchText`)** — searches `"<subcategory> <zip>"` for each combination.
4. **Process results** — splits each place into its own item and removes duplicates by `place_id`.
5. **Google Sheets** — appends rich lead data (name, phone, address, rating, reviews, website,
   GPS coordinates, types, and more) into a `Results` sheet.
6. **Exponential back-off** — automatically retries on Google Sheets API limits and marks progress.

## Nodes & flow

```
Trigger → Settings → Get zips / categories → Loop
   → Google Maps API → Place array → Remove duplicates
   → Add rows to Google Sheets → Update status (with retry/back-off)
```

## Requirements

- An n8n instance (cloud or self-hosted)
- A **Google Cloud** project with the **Places API** enabled (OAuth2 credential)
- **Google Sheets** OAuth2 credential
- A Google Sheet with category, zip-code, and results tabs

## Setup

1. Import the workflow JSON into n8n.
2. In the **Settings** node, replace `YOUR_GOOGLE_SHEET_ID` with your own Google Sheet, and set the
   category/zip sheet names.
3. Connect your Google (Places API) and Google Sheets credentials.
4. Populate the category and zip-code tabs, then run manually or enable the schedule trigger.

> Based on the community template by AlexK1919 (n8n template #2605).

## Security note

All identifiers have been replaced with placeholders; supply your own credentials and sheet IDs
through n8n.
