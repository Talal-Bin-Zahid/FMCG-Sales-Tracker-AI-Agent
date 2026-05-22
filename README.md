# FMCG-Sales-Tracker-AI-Agent

<img width="1261" height="398" alt="FMCG Sales Tracker Workflow" src="https://github.com/user-attachments/assets/17229652-f467-4491-b2c3-55a9146ebb4e" />

This workflow automatically collects daily field sales data, calculates team performance metrics, ranks sales representatives, generates a professional HTML performance report, and emails it to management — without any manual intervention.

---

# Overview

Most FMCG sales teams still rely on manual Excel consolidation, WhatsApp follow-ups, and late-night reporting.

This automation replaces that entire process.

At a scheduled time every day, the system:

- Reads sales data from Google Sheets
- Filters only today’s submissions
- Calculates KPIs and target achievement
- Ranks sales representatives
- Flags underperformers automatically
- Generates a fully formatted HTML report
- Sends the report to management via Gmail
- Logs the report activity for auditing

The entire process completes in under a minute.

---

# Key Features

## Automated Daily Reporting
Runs automatically every day at a predefined time using the n8n Schedule Trigger.

## Google Sheets Integration
Uses Google Sheets as a lightweight operational database for field sales submissions.

## Real-Time KPI Calculations
Automatically computes:

- Total Sales
- Daily Target Achievement %
- Orders Taken
- Outlets Visited
- New Outlets Opened
- Team Performance Metrics

## Sales Rep Ranking System
Ranks all sales representatives from highest to lowest performer.

## Underperformance Alerts
Flags reps below a configurable achievement threshold.

## Professional HTML Email Reports
Builds management-ready reports with:

- Summary cards
- Team rankings
- Performance badges
- Alerts section
- Star performer highlight

## Audit Logging
Every report delivery is logged into Google Sheets for operational tracking.

---

# Workflow Architecture

```text
Schedule Trigger
      ↓
Read Sales Data (Google Sheets)
      ↓
Filter Today's Records
      ↓
Check If Data Exists
      ↓
Calculate KPIs
      ↓
Rank Sales Representatives
      ↓
Generate HTML Email
      ↓
Read Configuration
      ↓
Send Email via Gmail
      ↓
Write Audit Log


---

Tech Stack

Component	Technology

Automation Engine	n8n
Database	Google Sheets
Email Delivery	Gmail
Logic Layer	JavaScript
Report Format	HTML
Authentication	Google OAuth2



---

Use Cases

This workflow is suitable for:

FMCG Companies

Distribution Networks

Pharmaceutical Sales Teams

Retail Field Operations

Territory Sales Management

Sales Supervisors

Regional Managers



---

Business Impact

Metric	Impact

Reporting Time	Reduced from hours to minutes
Manual Errors	Eliminated
Report Consistency	Standardized
Operational Visibility	Improved
Management Response Time	Faster
Daily Administrative Work	Automated



---

Project Structure

FMCG-Sales-Report-Automator/
│
├── README.md
├── workflow/
│   └── sales-report-workflow.json
│
├── docs/
│   ├── setup-guide.md
│   ├── architecture.md
│   └── screenshots/
│
├── templates/
│   └── email-template.html
│
└── assets/
    └── workflow-diagram.png


---

Google Sheets Structure

Sheet 1 — Daily Sales Data

Column	Description

Date	Submission date
Rep_Name	Sales representative name
Territory	Assigned territory
Outlets_Visited	Number of outlets visited
Orders_Taken	Orders booked
Sales_Value_PKR	Total sales value
Daily_Target_PKR	Daily target
New_Outlets	Newly onboarded outlets
Notes	Optional notes



---

Sheet 2 — Report Log

Stores workflow audit logs:

Report Date

Timestamp

Total Sales

Number of Reps

Delivery Status



---

Sheet 3 — Targets & Config

Stores configurable settings:

Recipient emails

Alert thresholds

Company name

Currency

Report title



---

Installation

1. Clone the Repository

git clone https://github.com/yourusername/fmcg-sales-report-automator.git
cd fmcg-sales-report-automator


---

2. Setup n8n

Option A — n8n Cloud

Use:

https://app.n8n.cloud


Option B — Self Hosted

Install Node.js first, then:

npm install n8n -g
n8n start

Open:

http://localhost:5678


---

Google API Setup

Enable the following APIs inside Google Cloud Console:

Google Sheets API

Google Drive API

Gmail API


Create OAuth2 credentials and connect them inside n8n.


---

Gmail Setup

Use a dedicated Gmail account for automation.

Recommended:

yourcompany.reports@gmail.com

Enable:

2-Step Verification

App Passwords


Use the generated App Password inside n8n.


---

Import Workflow

1. Open n8n


2. Click "Import Workflow"


3. Upload the workflow JSON file


4. Configure credentials


5. Update Sheet IDs


6. Activate the workflow




---

Environment Variables

Optional variables for self-hosted deployments:

N8N_HOST=localhost
N8N_PORT=5678
N8N_PROTOCOL=http
TZ=Asia/Karachi


---

Sample Report Features

The generated email includes:

Executive summary

Team sales totals

Performance leaderboard

Achievement percentages

Risk alerts

Daily highlights

Color-coded performance indicators



---

Error Handling

The workflow includes safeguards for:

Empty submissions

Missing sheet rows

Invalid date formats

Gmail authentication failures

API connection errors



---

Common Issues

Workflow Runs at Wrong Time

Cause: Timezone mismatch.

Fix:

Set timezone to Asia/Karachi


---

Gmail Authentication Fails

Cause: Using normal Gmail password.

Fix: Use Google App Password instead.


---

No Data Appears in Report

Cause: Incorrect date formatting.

Required format:

YYYY-MM-DD


---

Future Improvements

Potential upgrades:

WhatsApp reporting

Telegram alerts

AI sales forecasting

Power BI integration

Multi-region reporting

PDF report export

Dashboard analytics

Voice summary generation

OpenAI-generated insights



---

Screenshots

Recommended screenshots to include:

n8n Workflow Canvas

Google Sheet Layout

Email Report Preview

Performance Dashboard

Gmail Delivery Example



---

Security Considerations

Never expose OAuth credentials publicly

Use environment variables for secrets

Restrict Google Sheet permissions

Use dedicated automation accounts

Rotate credentials periodically



---

Performance

Metric	Value

Average Runtime	< 60 seconds
Workflow Nodes	10
Cost	Near zero
Deployment Complexity	Beginner Friendly



---

Learning Outcomes

This project demonstrates:

Workflow automation

API integrations

Business process automation

Data transformation

HTML email generation

Google OAuth authentication

Operational analytics

No-code/low-code engineering



---

Ideal Portfolio Use

This is a strong portfolio project for:

Automation Engineers

Operations Analysts

AI Automation Consultants

n8n Developers

Business Process Engineers

Sales Operations Specialists



---

Contributing

Pull requests are welcome.

For major changes:

1. Fork the repository


2. Create a feature branch


3. Commit changes


4. Open a pull request




---

License

MIT License


---

Author

Talal Bin Zahid

Sales Automation & AI Workflow Development


---

Acknowledgements

Built using:

n8n

Google Sheets API

Gmail API

JavaScript

HTML Email Templates



---
