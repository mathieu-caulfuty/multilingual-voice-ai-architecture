# Multilingual Voice AI Ordering Platform (Architecture Showcase)

> **Note:** This repository documents the system architecture, relational schema, multi-agent tool design, and Airtable-to-PostgreSQL automation workflows of a repeatable, multi-tenant AI voice ordering platform I engineered. Proprietary client code, brand names, production prompts, and credentials are intentionally omitted.

## Business Problem & Goal

Small and mid-sized restaurants need multilingual phone ordering that handles complex menus, options, and prep times without requiring a developer to onboard every new client.

I engineered a **repeatable, multi-tenant platform** with a clear separation of concerns:
- **Airtable** serves as the non-technical Operations Control Plane (one-click venue provisioning, PDF menu uploads, hours/payment config, and daily KPIs).
- **FastAPI (Python)** on **Railway** acts as the orchestration layer—handling real-time voice tool calls, Claude-powered PDF menu parsing, and authenticated sync webhooks.
- **PostgreSQL (Supabase)** is the single source of truth for real-time call sessions, relational menus, and orders.
- **Retell AI + Twilio** power a multi-agent voice layer (Dispatcher + dedicated **FR / EN / HE** ordering agents).

---

## System Architecture

```text
  [ Inbound Phone Call (FR / EN / HE) ]
                    │
                    ▼
        [ Twilio Telephony & SMS ]
                    │
                    ▼
      [ Retell AI Dispatcher Agent ]
                    │
                    ▼
   [ Language Ordering Agent (EN / FR / HE) ]
                    │
         14 Real-Time Tool Calls
                    ▼
     ┌──────────────────────────────┐        PDF Parsing & QA        ┌───────────────────────┐
     │   FastAPI Backend (Railway)  │ ─────────────────────────────► │  Anthropic Claude API │
     └──────────────┬───────────────┘                                └───────────────────────┘
                    │
          ┌─────────┴─────────┐
          ▼                   ▼
┌───────────────────┐  ┌─────────────────────────────────────────┐
│    PostgreSQL     │  │          Airtable Ops Hub               │
│ (Supabase - 8 tbl)│  │   (7 Tables & 4 Automated Webhooks)     │
└───────────────────┘  └───────────────────▲─────────────────────┘
                                           │
                               Checkboxes & PDF Menu Upload
                                           │
                                    [ Operations Team ]