# Support Ticket Triage & Resolution Engine

An event-driven, Retrieval-Augmented Generation (RAG) customer support automation system built with **n8n**, **Google Gemini**, **PostgreSQL**, and a custom **Operator Triage Console**. Designed for production reliability, the platform validates incoming payloads before LLM invocation, classifies support tickets against local documentation into strict JSON schemas, triggers real-time Discord escalations for critical issues, and maintains an immutable relational audit trail for ticket resolutions.

---

## Table of Contents

1. [Project Overview & Business Importance](#project-overview--business-importance)
2. [Visual Showcase](#visual-showcase)
3. [System Architecture & Workflow Explanation](#system-architecture--workflow-explanation)
4. [Technology Stack](#technology-stack)
5. [Project Directory Structure](#project-directory-structure)
6. [Database Schema](#database-schema)
7. [Step-by-Step Setup & Replication Guide](#step-by-step-setup--replication-guide)
8. [Testing & Verification](#testing--verification)

---

## Project Overview & Business Importance

Manual customer support triage often suffers from slow response times, inconsistent categorization, missed high-priority incidents, and a lack of traceability once tickets are resolved. Furthermore, sending unvalidated user input directly to Large Language Models (LLMs) wastes API tokens and increases the risk of hallucinated responses.

This project solves these challenges through three core engineering pillars:

- **Cost-Efficient Pre-LLM Guardrails:** Lightweight JavaScript validation filters out malformed email addresses and empty or trivial messages at the ingestion layer before any LLM API call is made.
- **Grounded RAG Classification:** Rather than relying on generic model assumptions, the workflow reads a local `knowledge_base.txt` policy file at runtime to produce accurate categories, urgency levels, confidence scores, escalation flags, and grounded draft replies.
- **Closed-Loop Human-in-the-Loop Auditability:** Tickets requiring human intervention automatically alert support engineers on Discord, while the Operator Console (`triage-ui.html`) enables agents to resolve tickets and record permanent audit entries in PostgreSQL.

---

## Visual Showcase

> **Note:** Replace the placeholder paths below with your captured screenshots inside a `screenshots/` directory.

### 1. Operator Triage & Resolution Console (`triage-ui.html`)
![Operator Console Screenshot](./screenshots/image.png)
*Live ticket submission, AI classification breakdown, Discord escalation status banner, and one-click resolution logging.*

### 2. Primary Triage Workflow (`Support_Ticket_Triage_Engine`)
![n8n Triage Workflow Screenshot](./screenshots/n8n-triage-workflow.png)
*End-to-end n8n pipeline showing webhook ingestion, pre-LLM validation, file-mounted RAG extraction, Gemini classification, PostgreSQL storage, and conditional Discord routing.*

### 3. Resolution & Audit Logger Workflow (`Ticket_Action_Logger`)
![n8n Action Logger Screenshot](./screenshots/n8n-action-logger.png)
*Dedicated webhook endpoint executing an atomic Common Table Expression (CTE) to update ticket status and log audit notes.*

### 4. Relational Database & Audit Trail (`pgAdmin 4`)
![PostgreSQL Join Query Screenshot](./screenshots/pgadmin-relational-audit.png)
*Relational join between `support_tickets` and `ticket_actions` verifying resolved ticket states and operator audit notes.*

---

## System Architecture & Workflow Explanation

The system operates through two decoupled, webhook-driven n8n workflows backed by a shared PostgreSQL database (`n8n_db`).

```text
┌──────────────────────────────────────────────────────────────────────┐
│                   Operator Console (triage-ui.html)                  │
└───────────────┬──────────────────────────────────────┬───────────────┘
                │                                      │
                ▼                                      ▼
  POST /webhook/triage-ticket            POST /webhook/ticket-action
                │                                      │
                ▼                                      ▼
┌───────────────────────────────┐      ┌───────────────────────────────┐
│ Support_Ticket_Triage_Engine  │      │     Ticket_Action_Logger      │
├───────────────────────────────┤      ├───────────────────────────────┤
│ 1. Validate Ticket Payload    │      │ 1. Validate Action Payload    │
│ 2. Read knowledge_base.txt    │      │ 2. Atomic SQL CTE:            │
│ 3. Extract Text Context       │      │    - Update support_tickets   │
│ 4. Gemini Chat Model (JSON)   │      │    - Insert ticket_actions     │
│ 5. Parse & Sanitize Output    │      │ 3. Return JSON Confirmation   │
│ 6. Insert support_tickets     │      └───────────────────────────────┘
│ 7. Respond to Webhook (UI)    │
│ 8. If needs_human == true ────┼──► Discord Webhook Escalation Alert
└───────────────────────────────┘

```

### Workflow 1: `Support_Ticket_Triage_Engine`

1. **Webhook Ingestion (`POST /webhook/triage-ticket`):** Receives JSON payloads containing `email` and `message` from the frontend console or external API clients.
2. **Pre-LLM Input Guardrail (`Validate Ticket Payload`):** Trims input strings, enforces valid email formatting via regex, and requires a minimum message length of 3 characters. Invalid requests fail immediately without consuming Gemini API quota.
3. **Knowledge Base Retrieval (`Read/Write Files from Disk` & `Extract from File`):** Loads the mounted `knowledge_base.txt` file from the local Docker volume so the LLM answers strictly within documented company policies.
4. **AI Classification & Drafting (`AI Agent` + `Google Gemini Chat Model`):** Evaluates the customer message alongside the retrieved knowledge base and outputs structured fields: `category`, `urgency`, `confidence_score`, `needs_human`, and `draft_reply`.
5. **Output Normalization (`Code in JavaScript`):** Parses and sanitizes the model output into clean types ready for SQL insertion.
6. **Database Persistence (`Execute a SQL query`):** Inserts the ticket record into `public.support_tickets` with an initial status and returns the generated `ticket_id`.
7. **Synchronous UI Response (`Respond to Webhook`):** Sends the structured triage result and `ticket_id` back to `triage-ui.html` for immediate display.
8. **Conditional Escalation (`If` & `HTTP Request`):** Evaluates `needs_human === true`. If true, posts a formatted alert to a Discord channel via webhook so a human specialist can intervene.

### Workflow 2: `Ticket_Action_Logger`

1. **Action Webhook (`POST /webhook/ticket-action`):** Accepts `ticket_id`, `action_type` (`resolved`, `reopened`, `escalated`, `note_added`), `actor`, and `notes`.
2. **Payload Validation (`Validate Action Payload`):** Ensures `ticket_id` is a positive integer and `action_type` belongs to the allowed state transitions.
3. **Atomic CTE Execution (`Update Ticket & Log Audit Action`):** Uses a single PostgreSQL `WITH` query to update `support_tickets.status` and insert a linked audit record into `ticket_actions` simultaneously.
4. **Confirmation Response (`Respond to Webhook`):** Returns `{ ok, ticket_id, status, action_id, action_type }` to update the UI state in real time.

---

## Technology Stack

| Layer | Technology | Role in System |
| --- | --- | --- |
| **Workflow Orchestration** | **n8n** (Self-Hosted) | Visual event-driven automation, webhook routing, and node execution |
| **AI / LLM Engine** | **Google Gemini API** | Grounded ticket classification, urgency scoring, and reply drafting |
| **Relational Database** | **PostgreSQL** (`n8n_db`) | Persistent storage for tickets (`support_tickets`) and audit logs (`ticket_actions`) |
| **Database Administration** | **pgAdmin 4** | Schema management, SQL querying, and relational data inspection |
| **Containerization** | **Docker & Docker Compose** | Reproducible local runtime with shared volume mounts for RAG files |
| **Frontend Console** | **HTML5, CSS3, Vanilla JS** | Glassmorphic operator interface (`triage-ui.html`) for triage and resolution |
| **Alerting & Notifications** | **Discord Webhooks** | Real-time escalation notifications when human review is required |

---

## Project Directory Structure

```text
ai-automation-lab/
└── n8n-local/
    ├── docker-compose.yml                  # Container definitions for n8n, PostgreSQL, and pgAdmin
    ├── knowledge_base.txt                  # Local policy/FAQ document used for RAG grounding
    ├── triage-ui.html                      # Self-contained glassmorphic Operator Console
    ├── screenshots/                        # Visual documentation assets for README & portfolio
    │   ├── triage-ui-console.png
    │   ├── n8n-triage-workflow.png
    │   ├── n8n-action-logger.png
    │   └── pgadmin-relational-audit.png
    └── workflows/
        ├── Support_Ticket_Triage_Engine.json   # Exported primary triage & escalation workflow
        └── Ticket_Action_Logger.json           # Exported resolution & audit logging workflow

```

---

## Database Schema

Execute the following SQL statements inside your PostgreSQL database (`n8n_db`) via **pgAdmin 4** or `psql` to initialize the required tables and foreign-key constraints:

```sql
-- 1. Primary table storing triaged customer support tickets
CREATE TABLE IF NOT EXISTS support_tickets (
  id SERIAL PRIMARY KEY,
  sender_email VARCHAR(255) NOT NULL,
  raw_message TEXT NOT NULL,
  category VARCHAR(50),
  urgency VARCHAR(20),
  confidence_score NUMERIC(4,2),
  needs_human BOOLEAN DEFAULT FALSE,
  draft_reply TEXT,
  status VARCHAR(32) NOT NULL DEFAULT 'open',
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- 2. Relational audit log tracking every operator or system action on a ticket
CREATE TABLE IF NOT EXISTS ticket_actions (
  id SERIAL PRIMARY KEY,
  ticket_id INTEGER NOT NULL REFERENCES support_tickets(id) ON DELETE CASCADE,
  action_type VARCHAR(50) NOT NULL,
  actor VARCHAR(120) NOT NULL DEFAULT 'triage-ui',
  notes TEXT,
  created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);

-- 3. Helpful index for fast audit trail lookups by ticket
CREATE INDEX IF NOT EXISTS idx_ticket_actions_ticket_id ON ticket_actions(ticket_id);

```

---

## Step-by-Step Setup & Replication Guide

### Prerequisites

* **Docker** and **Docker Compose** installed on your machine
* A valid **Google Gemini API Key** (from Google AI Studio)
* A **Discord Server Webhook URL** for escalation alerts

### Step 1: Start the Local Infrastructure

1. Navigate to the `n8n-local` directory:
```bash
cd ai-automation-lab/n8n-local

```


2. Ensure your `docker-compose.yml` mounts the local directory containing `knowledge_base.txt` into the n8n container (for example, `/data/kb/knowledge_base.txt`).
3. Start all services in detached mode:
```bash
docker compose up -d

```


* **n8n Editor:** `http://localhost:5678`
* **pgAdmin 4:** `http://localhost:5050`



### Step 2: Initialize PostgreSQL Tables

1. Open **pgAdmin 4** (`http://localhost:5050`) and connect to your PostgreSQL instance (`n8n_db`).
2. Open **Tools > Query Tool**, paste the SQL from the [Database Schema](https://www.google.com/search?q=%23database-schema) section, and execute it.

### Step 3: Prepare the Grounding Knowledge Base

1. Create or edit `knowledge_base.txt` inside your mounted directory with your product policies (refund windows, billing rules, SLA timelines, troubleshooting steps).
2. Verify that n8n's **Read/Write Files from Disk** node points to the exact container path of `knowledge_base.txt`.

### Step 4: Import & Configure Workflows in n8n

1. Open n8n (`http://localhost:5678`) and import both JSON files from `workflows/`:
* `Support_Ticket_Triage_Engine.json`
* `Ticket_Action_Logger.json`


2. Configure credentials inside n8n:
* **PostgreSQL Credential:** Connect to `n8n_db` using your database host, user, and password.
* **Google Gemini Credential:** Add your Gemini API key to the **Google Gemini Chat Model** node.
* **Discord Webhook URL:** Paste your Discord webhook URL into the **HTTP Request** node in `Support_Ticket_Triage_Engine`.


3. **Publish / Activate** both workflows so the production webhook endpoints (`/webhook/triage-ticket` and `/webhook/ticket-action`) are live.

### Step 5: Launch the Operator Console

1. Open `triage-ui.html` directly in any modern web browser.
2. Confirm that `WEBHOOK_URL` and `ACTION_WEBHOOK_URL` inside `triage-ui.html` point to:
* `http://localhost:5678/webhook/triage-ticket`
* `http://localhost:5678/webhook/ticket-action`



---

## Testing & Verification

1. **Pre-LLM Guardrail Test:**
* Submit an invalid email (e.g., `invalid-email`) or a 2-character message (e.g., `hi`) in `triage-ui.html`.
* **Expected Outcome:** The request is rejected before reaching the Gemini node, preserving API quota and keeping `support_tickets` clean.


2. **Grounded Triage & Escalation Test:**
* Submit a valid billing issue (e.g., *"My card was charged twice for the monthly plan and I need a refund."*).
* **Expected Outcome:** The UI displays structured classification metadata, a grounded draft reply, an escalation banner (`needs_human: true`), and a Discord alert arrives in your configured channel.


3. **Resolution & Audit Trail Verification:**
* Enter a resolution note in `triage-ui.html` and click **Mark Resolved & Log Action**.
* Run the following query in pgAdmin 4 to verify relational integrity:
```sql
SELECT
  t.id AS ticket_id,
  t.sender_email,
  t.category,
  t.urgency,
  t.status AS ticket_status,
  a.id AS action_id,
  a.action_type,
  a.actor,
  a.notes,
  a.created_at AS action_at
FROM support_tickets t
LEFT JOIN ticket_actions a ON a.ticket_id = t.id
ORDER BY t.id DESC, a.id DESC;

```