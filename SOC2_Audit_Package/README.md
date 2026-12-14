# SOC 2 Audit Package

A documentation set for a SOC 2 Type II examination of the Security category
(AICPA Trust Services Criteria, 2017 with 2022 points of focus), tailored to
**GitHub Enterprise Cloud, GitHub Actions and ServiceNow**. It comes with
[read-only agents](soc2-compliance-agents/) that automate the evidence
collection and monitoring.

All documents share one control set: **69 controls** across governance, HR,
risk, vendors, access, change, infrastructure, vulnerability management,
monitoring, incident response and business continuity, mapped to all 33
Common Criteria.

> This is a template. Every bracketed placeholder (company name, owners,
> dates, RTO/RPO, SLAs) must be replaced, and every control edited to describe
> what you actually do, before anything goes to an auditor. Auditors test
> controls exactly as written.

## Contents

| Folder | Documents |
|---|---|
| [`00_Package_Index.docx`](00_Package_Index.docx) | Contents, reading order and customization checklist (start here) |
| [`00_REQ-001_Subsystem_Information_Request.docx`](00_REQ-001_Subsystem_Information_Request.docx) | Questions for control and system owners about the remaining subsystems |
| [`01_Design/`](01_Design/) | DES-001 subsystem integration design; DES-002 GitHub, Actions and ServiceNow integration spec |
| [`02_System_Description/`](02_System_Description/) | SYS-001 system description for the report (DC 200, Section III) |
| [`03_Policies/`](03_Policies/) | POL-01 to POL-11: information security, access control, change management and secure SDLC, logging and vulnerability management, incident response, risk, vendors, BC/DR, data classification, HR and acceptable use, asset and configuration management |
| [`04_Procedures_Plans/`](04_Procedures_Plans/) | Incident response plan, BC/DR plan, change management and deployment procedure, access management and review procedure, evidence runbook |
| [`05_Templates/`](05_Templates/) | Audit forms and templates |
| [`06_Control_Matrix/`](06_Control_Matrix/) | Control matrix and evidence tracker (the control set everything else references) |
| [`soc2-compliance-agents/`](soc2-compliance-agents/) | Python agents on the Claude Agent SDK that check drift, reconcile changes, build access reviews and QA evidence |

## Suggested reading order

1. The control matrix in `06_Control_Matrix/`
2. DES-001, then DES-002, to see how the subsystems enforce and evidence the controls
3. REQ-001, to fill in the open questions
4. SYS-001, the description you give the auditor
5. Policies, then procedures and plans, then templates

## How the agents fit

The agents never become the control. Each run first pulls data through
read-only APIs and runs deterministic checks, which write the audit evidence.
Only then does an agent group the findings and draft tickets and reports, and
if the model is unavailable the run falls back to one ticket per failed check.
See the [agents README](soc2-compliance-agents/README.md) for the guardrails,
and [Deterministic decides, agent explains](../Deterministic-Decides-Agent-Explains/README.md)
for the reasoning behind this split.
