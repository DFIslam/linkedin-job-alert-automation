# LinkedIn Job Alert Automation

An automated n8n workflow that scrapes LinkedIn job listings using the Apify API and stores the results in Google Sheets.

## 🚀 Features

- Webhook Trigger
- HTTP Request to Apify API
- Wait for Actor completion
- Retrieve dataset results
- Save job listings to Google Sheets

## 🛠️ Technologies Used

- n8n
- Apify API
- Google Sheets API
- LinkedIn Jobs Scraper

## Workflow

Webhook
↓
HTTP Request (Start Apify Actor)
↓
Wait
↓
HTTP Request (Get Run Status)
↓
HTTP Request (Get Dataset)
↓
Google Sheets (Append Rows)

## Output

The workflow stores the following information in Google Sheets:

- Job Title
- Company Name
- Location
- Posted Date
- Job URL
- Company LinkedIn URL

## Files

- `linkedin-job-alert-automation.json` — n8n workflow export
- `README.md` — Project documentation

## Author

**Md. Fakrul Islam**
