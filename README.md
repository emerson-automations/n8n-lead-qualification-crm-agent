# AI Lead Qualification & CRM Notification Agent (n8n + GPT-4o-mini)

An automated B2B lead qualification workflow built with **n8n** and **OpenAI (`GPT-4o-mini`)**. It captures incoming webhook inquiries, scores buying intent using a structured JSON schema, logs leads in Google Sheets, and routes follow-ups based on priority.

![Workflow Architecture](assets/01-n8n-workflow-architecture.png)

## How It Works

1. **Lead Ingestion (`Webhook`):** Captures prospect details (`name`, `email`, `company`, `role`, `team_size`, `budget`, `pain_point`).
2. **AI Scoring & CRM Logging (`GPT-4o-mini` + `Google Sheets`):** Evaluates fit, assigns a `0–100` score and priority tier (`Hot`, `Warm`, `Cold`), drafts a personalized hook, and logs the record in `crm_leads`.
3. **Conditional Routing (`IF Score >= 70`):**
   * **Hot Leads (`True`):** Sends an instant alert to the sales team on **Slack** and dispatches a tailored Calendly booking email via **Gmail**.
   * **Early-Stage Leads (`False`):** Bypasses Slack to protect sales focus and sends an automated workflow guide via **Gmail**.

## Execution Screenshots

**1. Instant Slack Alert (`Hot Lead`)**
![Slack Hot Lead Alert](assets/02-slack-hot-lead-alert.png)

**2. Fast-Track Pitch Email (`Score >= 70`)**
![Gmail Fast-Track Pitch](assets/03-gmail-fast-track-pitch.png)

**3. Nurturing Guide Email (`Score < 70`)**
![Gmail Nurturing Guide](assets/04-gmail-nurturing-guide.png)

**4. Centralized CRM Log (`Google Sheets`)**
![Google Sheets CRM Log](assets/05-google-sheets-crm-log.png)

## Tech Stack

* **n8n** (Workflow Orchestration)
* **OpenAI API** (`GPT-4o-mini` + Structured Output Parser)
* **Google Sheets**, **Slack**, and **Gmail**

## Setup & Usage

1. Import [`lead-qualification-crm-agent.json`](lead-qualification-crm-agent.json) into your n8n instance.
2. Connect your **OpenAI**, **Google Sheets**, **Slack**, and **Gmail** credentials.
3. Send a `POST` request to the Webhook URL with the lead payload:

```json
{
  "name": "Sarah Jenkins",
  "email": "sarah@acmelogistics.com",
  "company": "Acme Logistics",
  "role": "VP of Operations",
  "team_size": 45,
  "budget": "$3,500",
  "pain_point": "We are struggling with manual order updates and slow response times across our regional teams."
}
