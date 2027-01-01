# UAE Real Estate Lead Automation & CRM-to-BI System (Al Noor UAE)

**Author:** MD AKIF AZAD

## Project Overview
An end-to-end business automation and analytics system designed for a UAE luxury real estate workflow (**Al Noor Luxury Properties, Abu Dhabi**). It captures website leads via a HubSpot form, routes data through **Make.com** webhooks, updates **Google Sheets** and **HubSpot CRM**, triggers **Gmail** alerts, and visualizes sales KPIs in a live **Looker Studio CEO Dashboard**.

## Tools & Technologies
- **Make.com** (Custom Webhooks, Router, Filters, HTTP POST JSON)
- **HubSpot CRM & Forms** (Lead capture and contact sync)
- **Google Sheets** (Automated lead logging)
- **Gmail** (Automated VIP email alerts)
- **Looker Studio** (Interactive CEO Dashboard)

## Key Workflows Included
1. **VIP Lead Routing:** Custom Webhook -> Router with two filtered routes: `VIP_Clients_Only` (Google Sheets `Add a row`) and `VIP_Email_Alert` (Gmail `Send an email`).
2. **Webhook-to-HTTP POST Integration:** Sends JSON payload via `HTTP POST` to `jsonplaceholder.typicode.com/posts` and parses the response (`Status Code: 201`, sample UAE payload: `Ahmed | Abu Dhabi | 85000`).
3. **Multi-App CRM Sync:** `Integration Webhooks` scenario routing leads to Google Sheets, HubSpot CRM (`Create or Update a Contact`), and Gmail in parallel.

## End-to-End Pipeline & Dashboard Highlights
- **Live Video Walkthrough:** A 55-second voice-over demo covering live HubSpot Form lead capture (`KHALID AL ZAABI` — `Yas Island 4BHK Villa - 4.5M AED`), Dify RAG Chatbot pricing & deposit verification (`2.5M AED` + `10%` refundable deposit), automatic HubSpot CRM contact sync, and Looker Studio dashboard filtering is linked in the repository **About -> Website** section.
- **Looker Studio CEO Dashboard:** Interactive `AL NOOR UAE - CEO DASHBOARD` with City filter:
  - **All Cities:** `96.00M dh` total revenue, `36` deals, `2.7M` avg deal value (`Dubai 48.2%`, `Abu Dhabi 46.7%`, `Sharjah 5.1%`)
  - **Filtered — Abu Dhabi:** `44.00M dh` total revenue, `20` deals, `2.2M` avg deal value
  - **Top Property & Agents:** `Yas Island 4BHK Villa (26.4M dh)` | Top agents `Fatima Al Mansoori (29.7M dh)` & `Aarav Mehta (21.9M dh)`
- **Full Dashboard Report:** [View Al Noor UAE CEO Dashboard (PDF)](Al-Noor-UAE-CEO-Dashboard.pdf)

## Workflow Screenshots
![VIP Lead Routing](Screenshot_20261212_204442.jpg)
![HTTP POST Flow](Screenshot_20261212_205101.jpg)
![HTTP POST Output 201](Screenshot_20261212_205118.jpg)
![Multi-App HubSpot CRM Sync](Screenshot_20261216_211023.jpg)
