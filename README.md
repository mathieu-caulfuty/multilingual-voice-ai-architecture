# Multilingual Voice AI Order & Operations Platform (Architecture Showcase)

> **Note:** This repository documents the system architecture, data model, and automation workflows of a production-grade multilingual AI voice ordering platform I engineered. Proprietary client source code, prompts, and credentials are intentionally omitted.

## Overview

Built a repeatable, multi-tenant **AI Voice Ordering System** supporting **French, English, and Hebrew** inbound phone calls. The goal was to let non-technical operators onboard new venues, upload raw menus, and track call/order performance entirely from **Airtable**, while a **FastAPI + Supabase** backend handles real-time voice webhooks and structured database storage.

---

## System Architecture

```mermaid
flowchart LR
    Caller[Inbound Phone Call<br/>FR / EN / HE] --> Twilio[Twilio Telephony]
    Twilio --> Retell[Retell AI Voice Agent]
    Retell <-->|Webhooks & Tool Calls| API[FastAPI Backend<br/>Railway]
    API <--> DB[(PostgreSQL / Supabase)]
    API <-->|Sync, Onboarding & Stats| Airtable[Airtable Ops Hub]
    Operator[Operations Team] -->|Menu Deposit & Config| Airtable