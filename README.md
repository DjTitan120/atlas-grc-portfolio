# Atlas Manufacturing: Mock GRC Portfolio

**Mock portfolio project. Atlas Manufacturing is a fictional 50 person PC case manufacturer.** No real client, employer, or production system is described here. Built by Dylan Jenkins, cybersecurity senior at Grand Canyon University with a Governance, Risk, and Compliance focus, December 2026.

Three linked pieces, in order:

## 1. Risk assessment
[01-risk-assessment/](01-risk-assessment/) NIST CSF 2.0 assessment: 14 assets, 12 scored risks, 33 control mappings (1 implemented, 19 partial, 13 planned), heat map, and a 30, 90, and 180 day roadmap. Report in Markdown and PDF, with asset inventory, risk register, and control mapping as CSVs.

## 2. Mock audit report
[02-mock-audit/](02-mock-audit/) Six High findings, F-01 to F-06, each with severity, owner, due date, evidence status, and management response. Severity, owner, and due date calls were mine, including holding network segmentation design at 60 days and MFA enforcement at 30 days with no access until enrolled. Overall opinion: needs improvement.

## 3. Security control assessment and findings tracker
[03-control-assessment/](03-control-assessment/) Six control areas rated from evidence: MFA, access and segmentation, logging and monitoring, and vulnerability management rated Not effective. Backups and change control rated Partial. Every rating carries my reasoning, a required action, an owner, a due date, and the evidence needed to close it, tracked in a spreadsheet and CSV.

Headline judgment: a control only counts if it works for everyone. MFA on admin accounts only still leaves everyone else exposed, even the receptionist. Logs nobody reviews and backups never restore tested are claims, not proof.

## Skills shown
Security control assessment, risk registers, NIST CSF 2.0 control mapping, mock audit findings, evidence tracking, remediation owners and due dates.

## Limits
Mock work on invented evidence. It shows method, scoring, mapping, judgment, and writing. It is not client work and does not claim production GRC experience.
