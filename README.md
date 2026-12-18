# AI Lead Qualification & Compliance-Aware CRM Router (n8n Production Workflow)

A production-grade **n8n** automation pipeline that ingests incoming leads via a secured webhook, qualifies and scores them using **Google Gemini AI** with strict JavaScript safety guardrails, logs an immutable audit trail to **PostgreSQL**, and routes leads to **HubSpot CRM** and **Slack** with built-in **GDPR compliance** and **Human-in-the-Loop** fallbacks.

## Architecture Overview

![Workflow Architecture](./architecture.png)

## Key Production Features

### 1. Secure Ingestion & Validation
* **Authenticated Webhook:** Exposes `POST /webhook/leads` protected via `X-Lead-Token` Header Authentication.
* **Normalization & Idempotency:** Cleans and standardizes incoming fields, generates a deterministic `idempotency_key`, and preserves the `raw_payload` for full auditability.
* **Early Rejection:** Validates required fields upfront and immediately returns `400 Bad Request` for malformed or incomplete payloads.

### 2. AI Scoring, Safety Guardrails & Audit DB
* **Google Gemini AI Qualifier:** Classifies leads into `HOT`, `WARM`, `MANUAL_REVIEW`, or `JUNK` with automatic retry handling for transient API errors.
* **Deterministic JS Guardrail:** Validates strict JSON output schema and enforces a minimum confidence threshold (`confidence >= 0.70`). Any low-confidence or malformed AI output is automatically downgraded to `MANUAL_REVIEW`.
* **PostgreSQL Audit Trail (`ai_leads`):** Performs a parallel, non-blocking `UPSERT` into PostgreSQL so every lead decision is safely persisted without slowing down downstream CRM routing.

### 3. Compliance-Aware CRM Router
* **HOT Leads:** Triggers an instant Senior Sales alert in **Slack** and performs a contact **Upsert** in **HubSpot CRM**.
* **WARM Leads:** Evaluates **GDPR marketing consent** before routing—splitting into CRM + Auto-Email (consented) or CRM-Only with No Email (non-consented), followed by **HubSpot CRM Upsert**.
* **MANUAL_REVIEW:** Routes uncertain leads to a Human-in-the-Loop **Slack** review channel to prevent hallucinated or incorrect CRM updates.
* **JUNK Leads:** Filters out spam silently to keep both HubSpot CRM and Slack noise-free.
* **Unified Response:** Returns a clean `200 OK` JSON response to the calling client.

## Tech Stack
* **Orchestration:** n8n (Self-hosted via Docker)
* **AI / LLM:** Google Gemini API
* **Database:** PostgreSQL (`ai_leads` table with Idempotent Upsert)
* **CRM:** HubSpot CRM
* **Alerting:** Slack
* **Custom Logic:** JavaScript (n8n Code Node)

## Quick Setup
1. Import [`workflow.json`](./workflow.json) into your n8n instance.
2. Configure the required credentials in n8n:
   * **Header Auth** (`X-Lead-Token`) for the Webhook Trigger
   * **Google Gemini API** credential
   * **PostgreSQL** database credential (with `ai_leads` table)
   * **HubSpot** & **Slack** OAuth/API credentials
3. Update the Webhook URL and Slack channel IDs to match your environment.
4. Activate/Publish the workflow and send a test `POST` request with the `X-Lead-Token` header.
