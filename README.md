# MSME CashFlow Guardian

MSME CashFlow Guardian is an n8n workflow that processes invoice PDFs,
stores invoice records in PostgreSQL, identifies overdue payments, sends
AI-assisted reminders, escalates unresolved cases, and sends a recovery report.

## Features

- Monitors Gmail for emails with PDF attachments and `invoice` in the subject.
- Downloads the invoice attachment and extracts text with Google Gemini.
- Uses a Groq chat model to convert extracted text into structured invoice data.
- Upserts records in PostgreSQL using `invoice_number` as the matching key.
- Calculates overdue days at workflow execution time.
- Sends a polite customer reminder for overdue invoices.
- Escalates invoices overdue by seven or more days.
- Sends an overdue invoice report to the configured owner address.
- Sends a thank-you confirmation for invoices that are not overdue.

## Implemented Architecture

```text
Gmail Trigger
    |
    v
Download Invoice Message
    |
    v
Gemini Document OCR
    |
    v
Groq Information Extractor
    |
    v
PostgreSQL Invoice Upsert
    |
    +-----------------------------+
    v                             v
Invoice Branch                 Scheduled Daily Branch
    |                             |
    v                             v
Calculate Overdue Days     Fetch Overdue Invoices
    |
    v
Overdue?
    |
    +-- Yes --> AI Reminder --> Gmail Reminder --> 7+ Days? --> Escalation
    |                                                         |
    |                                                         v
    |                                                   Recovery Report
    |
    +-- No --> Thank-you Email --> Recovery Report
```

The repository contains one combined n8n workflow. Its scheduled branch runs
daily at 9:00 and queries the `public.invoices` table for unpaid invoices that
are past their due date.

### Workflow Screenshot

<img src="screenshots/workflow.png" alt="MSME CashFlow Guardian n8n workflow" />

## Technology Stack

| Technology | Use |
| --- | --- |
| n8n | Workflow orchestration |
| Gmail | Invoice-trigger email and outgoing notifications |
| Google Gemini | OCR and document transcription |
| Groq | Invoice field extraction and reminder generation |
| PostgreSQL | Invoice and chat-memory storage |

## Actual Workflow Nodes

The workflow includes:

1. Gmail Trigger
2. Gmail Get Message
3. Google Gemini Analyze Document
4. Groq Information Extractor
5. PostgreSQL Invoice Upsert
6. Schedule Trigger
7. PostgreSQL Overdue Invoice Query
8. Overdue-days calculation
9. Groq AI Agent reminder generation
10. Gmail reminder and escalation emails
11. JavaScript overdue report generation
12. Gmail recovery report delivery

The workflow configuration is stored in
[`workflows/msme-cashflow-guardian.json`](workflows/msme-cashflow-guardian.json).

## Database Setup

Create the invoice table with:

```sql
\i database/schema.sql
```

The workflow creates or updates records in `public.invoices`. The table must
include at least:

| Column | Description |
| --- | --- |
| `id` | Primary key |
| `invoice_number` | Unique invoice identifier |
| `customer_name` | Customer name |
| `customer_email` | Customer email address |
| `invoice_date` | Invoice date |
| `due_date` | Payment due date |
| `total_amount` | Invoice amount |
| `gst_number` | GST number |
| `payment_status` | Payment status, such as `paid` or `unpaid` |
| `created_at` | Record creation timestamp |

PostgreSQL chat memory may require a table for n8n's LangChain memory node.
Create or let n8n manage the chat-memory table as part of configuring that node.

## Setup

### Prerequisites

- n8n Cloud or a self-hosted n8n instance
- Gmail account
- Google Gemini API credentials
- Groq API credentials
- PostgreSQL database

### Steps

1. Import `workflows/msme-cashflow-guardian.json` from n8n using
   **Import from File**.
2. Create the table using `database/schema.sql`.
3. Configure a Gmail OAuth credential and replace the workflow's sample recipient
   addresses with the intended customer and business-owner addresses.
4. Configure Google Gemini credentials for the Analyze Document node.
5. Configure Groq credentials for the Information Extractor and AI Agent nodes.
6. Configure PostgreSQL credentials for the upsert, overdue query, and chat-memory
   nodes.
7. Activate the workflow.

Before using the workflow, review these values in the exported JSON:

- Gmail search filter: `filename:pdf subject:invoice`
- Attachment property: `attachment_0`
- Schedule: 9:00
- Escalation threshold: 7 overdue days
- Payment status filter: any status other than `paid`
- Recipient addresses in the Gmail send nodes

No credential values or API keys should be committed to the repository.

## Testing

A sample invoice is available at:

```text
input-data/sample_invoice_msme_cashflow_guardian (1).pdf
```

To test:

1. Send or place the sample invoice in the Gmail inbox matching the trigger
   filter.
2. Execute the workflow manually or wait for the Gmail trigger.
3. Confirm that one record is inserted or updated in `public.invoices`.
4. Change or configure a record with a past due date and run the schedule.
5. Confirm reminder, escalation, and report behavior with test mail accounts.

## Repository Structure

```text
msme_agent/
|
|-- README.md
|-- workflows/
|   `-- msme-cashflow-guardian.json
|-- database/
|   `-- schema.sql
|-- screenshots/
|   `-- workflow.png
|-- input-data/
|   `-- sample_invoice_msme_cashflow_guardian (1).pdf
```

## Current Limitations

- The workflow sends reminder and escalation emails to addresses configured in
  the workflow, rather than consistently using `customer_email`.
- Invoice status is not verified through a payment gateway.
- The workflow is a combined implementation, so future invoice-processing,
  reminder, escalation, and reporting functions may be easier to maintain as
  separate workflows.
- The exported workflow contains n8n credential references and instance IDs.
  Keep credentials outside source control.

## Future Enhancements

- Add payment-gateway status verification.
- Split the combined workflow into separate invoice, reminder, and reporting
  workflows.
- Use dynamic customer and owner addresses.
- Add invoice attachment validation and multi-PDF handling.
- Add a database migration system.
- Build an interactive dashboard.
- Add WhatsApp reminders and accounting-system integration.

## Project Information

- Project name: MSME CashFlow Guardian
- Project type: n8n workflow automation
- Domain: FinTech / invoice recovery
- OCR provider: Google Gemini
- Language-model provider: Groq
- Database: PostgreSQL
- Email provider: Gmail

This project is intended for educational and demonstration use.
