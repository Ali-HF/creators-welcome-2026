# Creators Welcome 2026 — Event Pass & Gate Operations

A serverless event pass generator, operations dashboard, and live QR door-scanning web application for **Creators Welcome 2026**, powered by static HTML/CSS/JS and a **Google Sheets + Google Apps Script** backend.

## Features

- **Operations Dashboard (`index.html`)**: Monitor issued passes and live check-in status.
- **Pass Generator (`generate.html`)**: Issue digital event QR passes.
- **Live Gate Scanner (`scan.html`)**: Browser-based QR code door scanner for check-in staff.
- **Zero-Server Backend (`backend/Code.gs`)**: Uses Google Sheets as a live database via Google Apps Script Web App deployment.

## Prerequisites

- A modern browser (and Python 3 or Node.js for local static serving)
- A Google account if connecting a live Google Sheet backend

## Quick Start (Local Preview)

```bash
# 1. Clone the repository
git clone https://github.com/Ali-HF/creators-welcome-2026.git
cd creators-welcome-2026

# 2. Serve locally (pick one)
python -m http.server 8000
# or: npx serve .
```

Open [http://localhost:8000](http://localhost:8000) in your browser.

## Connecting Google Sheets Backend

Follow [`GOOGLE_SHEETS_SETUP_GUIDE.md`](GOOGLE_SHEETS_SETUP_GUIDE.md) and [`backend/README.md`](backend/README.md) to deploy `backend/Code.gs` as a Google Apps Script Web App and link its URL in the dashboard settings modal.

## Project Structure

```text
├── index.html                    # Operations dashboard
├── generate.html                 # Digital QR pass generator
├── scan.html                     # Live gate QR scanner
├── assets/                       # Stylesheets (css/) and client scripts (js/)
├── backend/
│   ├── Code.gs                   # Google Apps Script REST endpoint
│   └── README.md                 # Apps Script deployment instructions
└── GOOGLE_SHEETS_SETUP_GUIDE.md  # Spreadsheet setup guide
```
