# JobPilot — Job Alert Triage & Workflow Automation

Built JobPilot, a local Dockerized workflow automation tool (n8n, FastAPI, React) that organizes job alerts into a human-in-the-loop triage board with rule-based filtering, data-integrity checks, and anti-spam safety guardrails.

![JobPilot workflow overview](workflow.svg)

## Why I built it

Job alerts are noisy and high-volume. Relevant openings get buried, and blind auto-apply tools create more problems than they solve. JobPilot sorts alerts into clear queues so a human reviews every decision.

## How it works

- **Intake:** job alerts are ingested and deduplicated into one review board.
- **Filtering:** rule-based role and location filters prioritise Business Analysis, Business Operations, Product Operations, MIS/Reporting, and Healthcare/TPA Operations in Kolkata and Remote India, while excluding marketing and insurance sales.
- **Triage queues:** listings are split into **Ready / Verified** and **Alerts / Needs Review**, with clear "Why Matched / Next Action" tags.
- **Human-in-the-loop guardrails:** no auto-apply, no guessed email addresses, no spam. A person approves every application.
- **Reliability:** API endpoint checks, pytest regression suites, and protected-record integrity audits keep the system dependable as it evolves.

## Tools

Docker, n8n, FastAPI, React, REST APIs, pytest.

## About this page

This is a showcase page only. The source code is kept private. I am happy to walk through the workflow and design decisions in an interview.

— Soumyadip Dutta, MBA 2025, Kolkata. Interested in business operations, MIS/reporting, and healthcare operations roles.
