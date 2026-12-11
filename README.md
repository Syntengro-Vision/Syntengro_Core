# Syntengro Vision: Client Lead Pipeline

![Microsoft Forms](https://img.shields.io/badge/Microsoft%20Forms-008272?style=flat-square) ![Power Automate](https://img.shields.io/badge/Power%20Automate-0066FF?style=flat-square&logo=powerautomate&logoColor=white) ![SharePoint Online](https://img.shields.io/badge/SharePoint%20Online-0078D4?style=flat-square&logo=microsoftsharepoint&logoColor=white) ![Microsoft Teams](https://img.shields.io/badge/Microsoft%20Teams-6264A7?style=flat-square&logo=microsoftteams&logoColor=white)

**Synthesis | Integrity | Vision**

## Overview

This repository documents the Syntengro Vision Client Lead Pipeline, the system behind the "Get Started" discovery assessment on [syntengrovision.com](https://syntengrovision.com). It turns a prospect's 2-minute assessment into a structured, prioritized lead and sends a real-time alert so every inquiry is followed up quickly.

## Architecture

The pipeline is a serverless workflow built on Microsoft Power Platform and runs inside a CMMC-aligned Microsoft 365 tenant.

| Stage | What happens | Technology |
|---|---|---|
| **1. Intake** | A prospect completes the discovery assessment on the website (or by scanning the QR code on printed collateral). | Microsoft Forms |
| **2. Retrieve** | The full response is pulled as soon as it is submitted. | Power Automate (automated cloud flow) |
| **3. Match** | The prospect's stated business need is matched to a Syntengro Vision service offer. | Power Automate expressions |
| **4. Prioritize** | Each lead is scored HIGH or MEDIUM based on its business need. | Power Automate expressions |
| **5. Store** | The lead is written to a single, access-controlled client lead list. | SharePoint Online (`SV - Client Leads`) |
| **6. Alert** | A summary of the new lead is posted to the founder in Microsoft Teams. | Microsoft Teams |
| **7. Summarize** | A scheduled morning summary of open leads is sent in Teams. | Power Automate (scheduled flow) |

## Need-to-offer routing

| Business need selected by the prospect | Matched offer | Priority |
|---|---|---|
| Reduce repetitive administrative work | **Automation Engine**: cut repetitive admin work | MEDIUM |
| Replace spreadsheets / manual tracking | **Custom Operational App**: replace spreadsheets with one app | MEDIUM |
| Improve security and compliance | **Security Hardening Sprint**: 3-day tenant lockdown for CMMC/HIPAA | HIGH |
| Process documents automatically | **Intelligent AI Processor**: AI reads, sorts and logs your documents | HIGH |
| Make company information easier to find | **Custom AI Knowledge Bot**: staff get answers from your own files | HIGH |
| Ongoing IT support | **Foundations & Elite Plans**: ongoing support | HIGH |
| Anything else | Needs Guidance (discovery call) | MEDIUM |

### Service catalog

The pipeline routes leads into the official Syntengro Vision service catalog, grouped into three pillars:

- **Automate:** Automation Engine, Custom Operational App, Intelligent AI Processor, Custom AI Knowledge Bot
- **Secure:** Security Hardening Sprint
- **Modernize:** M365 Cloud Migration, Foundations & Elite Plans

## Data captured

Business name, contact name, business email, phone number, business need, primary pain point, matched offer, lead priority, date received, record type (Inbound Lead, Prospect, or Test / Internal) and outreach status.

## Security and data handling

- Lead data stays inside the Syntengro Vision Microsoft 365 tenant. No third-party CRM is used.
- The lead list uses role-based access controls.
- Test submissions are tagged **Test / Internal** so they never count toward pipeline reporting.

## About

**Alejandro (Alex) Cortez**, Founder & Chief Solutions Architect, Syntengro Vision
San Diego, CA · [syntengrovision.com](https://syntengrovision.com)

*Syntengro Vision: synthesizing integrity into the future of operations.*
