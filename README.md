# Political News Automation — n8n

Automated political news social media posting system built with n8n.

## What It Does
- Reads political figures from Google Sheets
- Searches real-time news via Serper.dev
- AI evaluates story quality
- Generates branded image with real photo background
- Sends approval email
- Auto-publishes to Telegram on approval
- Logs everything to Google Sheets

## Tools Used
- n8n
- Serper.dev
- Google Sheets
- Telegram Graph API
- Gmail

## Setup Instructions
1. Import `workflows/main-workflow.json` into n8n
2. Add your API keys to environment variables
3. Connect your Google account
4. Add your political figures to Google Sheets
5. Run the workflow

## Environment Variables Required
SERPER_API_KEY=your_key
Telegram_ACCESS_TOKEN=your_token

## Author
Abdul Jalil Sherani — AI Automation Engineer
