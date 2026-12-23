<div align="center">

# Mohammad Althaibi

### Workflow Automation Developer | n8n · AI Agents · Python · API Integrations

I build automation systems that connect business workflows, APIs, AI models, and structured data.

[LinkedIn](https://www.linkedin.com/in/mohammad-al-thaibi-51738b453/) · [Email](mailto:althaibimohammad@gmail.com) · [Repositories](https://github.com/althaibimohammad-afk?tab=repositories)

</div>

---

## About Me

I am a **Cybersecurity bachelor's student at Jordan University of Science and Technology (JUST)**, developing practical skills in workflow automation, software development, and AI integrations.

My portfolio focuses on end-to-end automation: receiving data, validating and transforming it, connecting external services, handling exceptions, and producing traceable results. The projects below are **portfolio and demonstration builds** using sample or synthetic data; they are not presented as production deployments.

## Technical Skills

| Area | Tools and concepts |
|---|---|
| Workflow automation | n8n, workflow orchestration, triggers, routing, scheduling, error workflows |
| Programming & data | Python, JavaScript, JSON, CSV, data cleaning and validation |
| Web development | HTML, JavaScript, responsive interfaces, API integration |
| Database & storage | PostgreSQL, SQLite, relational data modeling, SQL operations, persistent storage |
| APIs & integration | REST APIs, WhatsApp Cloud API, HTTP requests, Webhooks, OAuth2, Basic Authentication, CORS |
| AI integration | AI Agents, Google Gemini, structured data extraction, classification, confidence-based routing |
| Google Workspace | Google Sheets, Gmail, Google Drive |
| Reliability patterns | Duplicate detection, validation, appointment availability and conflict checks, human review, execution logs, error handling |
| Development environment | Docker Desktop, Windows, Cloudflare Tunnel |

## Featured Projects

### [Clinic Lead-to-Booking on WhatsApp](https://github.com/althaibimohammad-afk/clinic-whatsapp-booking)

[![WhatsApp booking for clinics](https://raw.githubusercontent.com/althaibimohammad-afk/clinic-whatsapp-booking/main/docs/screenshots/cover-en.png)](https://github.com/althaibimohammad-afk/clinic-whatsapp-booking)

A WhatsApp assistant for a sample dental clinic. It answers patients in Arabic, books real free times, and hands the chat to staff when needed.

- Books, moves, and cancels appointments, while PostgreSQL rejects overlapping bookings.
- Uses Gemini only to understand messages; times, prices, and answers come from the database.
- Sends medical questions to a staff desk, where replies reach the patient's WhatsApp.
- Accepts only messages signed by Meta, and drops duplicates.
- Passed 14 of 14 end-to-end tests with simulated Meta and Gemini services; booking and cancelling also worked over real WhatsApp.

**Stack:** n8n · PostgreSQL · WhatsApp Cloud API · Google Gemini · JavaScript · Docker  
**Demo:** [65-second video](https://github.com/althaibimohammad-afk/clinic-whatsapp-booking/blob/main/docs/video/demo-en.mp4)

### [APM — Smart Appointment Management System](https://github.com/althaibimohammad-afk/APM-Smart-Appointment-System)


An appointment booking and management system with a customer portal and a separate, protected admin dashboard. n8n orchestrates booking operations and API requests, while SQLite stores the system records.

- Supports service browsing, availability checks, appointment creation, owner lookup, and cancellation.
- Provides admin appointment and service management, customer records, reports, and activity logs.
- Demonstrates scheduling rules, relational data handling, authentication, and workflow error handling.

**Stack:** n8n · SQLite · HTML · CSS · JavaScript · Docker  
**Skills demonstrated:** Workflow orchestration · Webhook/API integration · SQL and relational data · Booking validation · Access separation · Error handling

### [Medical Document Intelligence & Workflow Automation](https://github.com/althaibimohammad-afk/medical-document-intelligence)
AI-assisted document intake and processing using n8n and Google Gemini.

- Accepts PDF and image uploads through an n8n form.
- Validates file types and size, and detects duplicate files using SHA-256.
- Extracts text and classifies documents with a confidence score.
- Routes low-confidence results for human review.
- Stores files in Google Drive and records metadata and decisions in Google Sheets.

**Stack:** n8n · Google Gemini · Google Drive · Google Sheets · Gmail

### [AI Invoice Processing Automation](https://github.com/althaibimohammad-afk/ai-invoice-processing-n8n)
An invoice-processing demonstration combining AI extraction, validation, human review, and expense reporting.

- Extracts structured invoice fields from PDF attachments.
- Validates extracted values and checks for duplicate invoices.
- Routes exceptions to a human-review workflow.
- Generates weekly expense summaries grouped by currency.
- Includes a separate workflow for error logging.

**Stack:** n8n · Google Gemini · Gmail · Google Sheets

### [Inventory Data Quality & Reorder Assistant](https://github.com/althaibimohammad-afk/inventory-data-quality-reorder-assistant)
A Python and n8n pipeline for cleaning and analyzing inventory data.

- Cleans and validates CSV records with Python and pandas.
- Detects duplicate product IDs and rejects invalid records.
- Calculates inventory value and identifies low-stock products.
- Sends processed data to n8n through a webhook.
- Organizes valid, rejected, low-stock, and summary data in Google Sheets.

**Stack:** Python · pandas · n8n · Webhooks · Google Sheets

### [NOVA Commerce AI](https://github.com/althaibimohammad-afk/nova-commerce-ai)
An AI-assisted customer-support workflow for a sample Jordan-based electronics and accessories store.

- Connects an AI Agent to Gmail and Google Sheets.
- Looks up sample product, customer, and order information.
- Supports configured Arabic and English customer responses.
- Creates support tickets when needed.
- Includes a separate error-logging workflow.

**Stack:** n8n · AI Agent · Google Gemini · Gmail · Google Sheets

## What I Can Build

- **Appointment and booking systems:** customer booking flows, availability checks, schedule management, and separate administrative operations.
- **Business workflow automation:** connect forms, spreadsheets, email, and APIs to reduce repetitive manual work.
- **AI-assisted document processing:** extract, classify, validate, and route information from business documents.
- **Customer-support workflows:** automate inquiry intake, information lookups, and support-ticket creation.
- **Data quality pipelines:** clean datasets, detect invalid or duplicate records, and generate structured reports.
- **API and webhook integrations:** connect services using authenticated requests and structured JSON payloads.
- **Workflow reliability:** design validation paths, error handling, execution logs, duplicate checks, and human-review steps.

## Current Learning Focus

- Advanced n8n workflow design and error handling.
- REST API and webhook integration patterns.
- Python and JavaScript for data processing and automation.
- More reliable AI-agent workflows with validation and human oversight.

## Education

**Bachelor's Degree in Cybersecurity**  
Jordan University of Science and Technology (JUST)

## Contact

- **Email:** [althaibimohammad@gmail.com](mailto:althaibimohammad@gmail.com)
- **LinkedIn:** [LinkedIn](https://www.linkedin.com/in/mohammad-al-thaibi-51738b453/)
- **Location:** Amman, Jordan

---

<div align="center">

*Building practical automation systems through continuous learning and portfolio projects.*

</div>
