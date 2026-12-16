# YojnaMitra

**Multilingual Agentic AI Navigator for Government Schemes & Legal Aid**

> Project status: planning stage. Development has not started yet.

## The Problem

India has thousands of central and state welfare schemes and legal-aid programs, such as PM-KISAN, Ayushman Bharat and NALSA free legal services. Yet millions of eligible citizens never receive these benefits because of three barriers:

1. **Language barrier:** most portals are not conversational, and they handle Hindi, Hinglish and romanized queries poorly. Rural users also face digital-literacy challenges.
2. **Complex eligibility rules:** eligibility often depends on several factors together, such as age, income, landholding and category, which is hard for a citizen to work out alone.
3. **Tedious application process:** long forms and missed deadlines mean lost financial support.

Existing portals like MyScheme list schemes, but they offer only static search, with no vernacular guidance and no eligibility pre-screening.

## Our Solution

YojnaMitra is a multilingual AI assistant that guides a citizen from "what schemes exist for me?" to "my application is ready". A user will be able to ask in **Hindi, Hinglish or English**, and the system will:

- **Find the right scheme** by retrieving information from official government documents
- **Check eligibility using deterministic rules**, not AI guesswork. If information is missing, it says so instead of guessing
- **Prepare application forms**, which are filled only after the user previews and confirms their details
- **Say "cannot verify"** with a source citation when it is not sure of an answer
- **Send deadline alerts** so users don't miss out

## What Makes It Different

| Feature | Why it matters |
| --- | --- |
| Hinglish-aware search | Understands how people actually type and speak |
| Rule-based eligibility | Decisions are verifiable and don't hallucinate |
| Human confirmation | Nothing is submitted without the user's approval |
| Source-cited answers | Users can trust and check every answer |

## Planned Scope

- Starting with 5 schemes (PM-KISAN, PM-JAY, PMAY-G, NSAP pensions, NALSA legal aid), growing to 15
- Text interaction first, with voice input as a stretch goal

## Planned Tech Stack

FastAPI, LangGraph, Qdrant, Bhashini / IndicTrans2, Playwright, Celery + Redis, Twilio / WhatsApp

## Team

Department of Computer Science and Engineering, Pranveer Singh Institute of Technology (Team ID: 28_CS_4A_02)

- Nehal Verma
- Maahi Chaurasiya
- Khushi Burman
- Malishka Chawdhery
- Janhvi Chaurasia

**Supervisor:** Dr. NK Sharma, Associate Professor

## Disclaimer

This is an academic project. Eligibility results will be informational only, so users should always confirm details on the official scheme portal before applying.

## Team Collaboration

All team members work on separate feature branches.
Changes are reviewed through pull requests before merging.