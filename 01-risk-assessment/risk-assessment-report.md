# Atlas Manufacturing: Mock Risk Assessment

Dylan Jenkins, December 2026. Fictional company, built as a GRC portfolio piece. Framework: NIST CSF 2.0.

## Executive summary

Atlas Manufacturing is a fictional 50 person manufacturer of PC cases, selling steel and aluminum chassis with tempered glass panels direct to consumers and through retail partners. This assessment inventories 14 assets, scores 12 risks on a 5 by 5 likelihood and impact scale, and maps each risk to NIST CSF 2.0 controls with an owner, an honest implementation status, the evidence that would prove the control works, and a gap note.

The headline finding is ransomware (R-01) at Critical, inherent score 20, driven by a flat network and backups that have never been restore tested. Four risks score High: phishing and business email compromise, CAD design theft, production controller disruption, and backup failure discovered during an incident. The control picture is honest for a company this size: of 33 mapped controls, 1 is implemented, 19 are partial, and 13 are planned. Gaps cluster in network segmentation, MFA coverage, restore testing, and log review. Residual scores assume the planned controls land; gap notes state plainly what does not exist yet.

Worked example, December 2026: the NemesIIS flaw (CVE-2026-142748) in ASP.NET on IIS was exploited within hours of disclosure, with follow on web shells, credential theft, and ransomware staging, and CISA set federal patch deadlines of December 12 and 13, 2026 for it and a companion IIS flaw (CVE-2026-105519). Atlas runs no public IIS server, so this is not a finding against an Atlas system. It is the pattern R-01, R-09, and R-10 are scored against: an internet facing flaw becomes initial access, stolen credentials widen it, and untested backups decide whether recovery works. The control lesson is evidence. A KEV triage record, a patch and restart log, a key rotation record, and a web shell hunt kept even when clean are what close an incident. Patching closes the hole. Evidence closes the incident.

The roadmap sequences work for a two person IT team plus an MSP. Identity and backups first, because ransomware and BEC are the top risks. Segmentation and detection second. Governance and supply chain maturity last.

## Scope and method

Assets were inventoried with owners, classification, and criticality. Threats were matched to assets and scored first as inherent risk, then as residual risk. Each risk was mapped to NIST CSF 2.0 with a control statement written as a target state, an owner, an implementation status (Implemented, Partial, or Planned), the evidence that would prove the control, and a gap note describing current reality. Shared controls that serve several risks are named once in the initiatives list. Evidence is split into what exists now and what remains to produce, so no control claims credit for proof that does not exist yet.

## Asset inventory (14 assets)

| ID | Asset | Owner | Classification | Criticality |
| --- | --- | --- | --- | --- |
| A-01 | CAD design files and product IP | Engineering Lead | Confidential | High |
| A-02 | E-commerce storefront and customer database | Sales Manager | Confidential (PII) | High |
| A-03 | Payment processing (outsourced, no card storage) | Finance Lead | Restricted (PCI scope SAQ A) | High |
| A-04 | ERP system (inventory, orders, BOMs) | Operations Manager | Internal | High |
| A-05 | Microsoft 365 tenant (email, Teams, OneDrive) | IT Manager | Internal | High |
| A-06 | Production equipment controllers (CNC, laser cutter, powder coat) | Production Supervisor | Internal | High |
| A-07 | Warehouse shipping stations and label printers | Warehouse Lead | Internal | Medium |
| A-08 | Employee laptops and workstations (50) | IT Manager | Internal | Medium |
| A-09 | File server and NAS shared drives | IT Manager | Internal | High |
| A-10 | Firewall, switches, and Wi-Fi network | IT Manager | Internal | High |
| A-11 | Supplier ordering and EDI connections | Operations Manager | Internal | Medium |
| A-12 | HR and payroll system (employee PII and banking) | HR Lead | Confidential (PII) | High |
| A-13 | Backups (NAS snapshots and cloud backup) | IT Manager | Internal | High |
| A-14 | Finished goods inventory (PC cases) | Warehouse Lead | Internal | Medium |

## Risk register (12 risks)

| ID | Risk | Inherent | Residual | Treatment | Owner |
| --- | --- | --- | --- | --- | --- |
| R-01 | Ransomware encrypts file server and ERP, halting production and shipping | 20 Critical | 12 High | Mitigate | IT Manager |
| R-02 | Phishing leads to mailbox compromise and BEC payment diversion | 16 High | 9 Medium | Mitigate | IT Manager |
| R-03 | CAD design files stolen by insider or external attacker; competitor clones product | 15 High | 8 Medium | Mitigate | Engineering Lead |
| R-04 | Customer database breach exposes PII through storefront vulnerability | 12 High | 6 Medium | Mitigate | Sales Manager |
| R-05 | Storefront skimming or payment fraud; PCI DSS noncompliance | 8 Medium | 6 Medium | Mitigate | Finance Lead |
| R-06 | Malware crosses from IT network to production controllers, stopping the line | 15 High | 8 Medium | Mitigate | Production Supervisor |
| R-07 | Supplier compromise disrupts steel or glass supply, or injects fraudulent invoice | 9 Medium | 6 Medium | Mitigate | Operations Manager |
| R-08 | Physical theft of finished inventory from warehouse | 6 Medium | 4 Low | Mitigate | Warehouse Lead |
| R-09 | Backups fail or are encrypted; failure discovered during an incident | 15 High | 6 Medium | Mitigate | IT Manager |
| R-10 | Credential reuse or password spraying takes over M365 or ERP accounts | 12 High | 6 Medium | Mitigate | IT Manager |
| R-11 | Insider manipulates ERP inventory or creates ghost shipments | 6 Medium | 4 Low | Mitigate | Operations Manager |
| R-12 | Launch day DDoS or storefront outage loses sales and reputation | 6 Medium | 4 Low | Mitigate | Sales Manager |

Residual scores assume planned controls are implemented. Gap notes in the mapping state what does not exist yet.

## NIST CSF 2.0 control mapping (33 rows)

| Risk | Subcategory | Control statement | Owner | Status | Evidence | Gap |
| --- | --- | --- | --- | --- | --- | --- |
| R-01 | PR.DS-11 | Backups are created, protected, maintained, and tested, with at least one offline or immutable copy isolated from the production network | IT Manager | Partial | Backup job logs; quarterly restore test records | Restores never tested; NAS reachable from production network |
| R-01 | PR.IR-01 | Networks are segmented so a compromise of office endpoints cannot reach the file server, ERP, or production controllers without passing a firewall rule | IT Manager | Planned | Network diagram; firewall rule export | Flat network today; segmentation project scoped but not started |
| R-01 | DE.CM-01 | Networks and endpoints are monitored for malicious activity using endpoint protection with alerts reviewed each business day | IT Manager | Partial | Antivirus console alert log; daily review checklist | Antivirus only; no EDR or central alert review |
| R-01 | RS.MA-01 | An incident response plan with a ransomware playbook defines containment, eradication, and recovery steps, roles, and decision authority, and is exercised in a tabletop at least annually | IT Manager | Planned | Approved incident response plan; tabletop exercise record | No incident response plan documented |
| R-02 | PR.AA-03 | All users authenticate with MFA before accessing email, payroll, or ERP, with phishing resistant methods for finance and executives | IT Manager | Partial | MFA enrollment report by user | MFA enforced on admin accounts only |
| R-02 | PR.AT-01 | All staff complete security awareness training at hire and annually, including phishing and payment fraud scenarios | HR Lead | Planned | Training completion records | No training program exists |
| R-02 | GV.PO-01 | A payment verification policy requires voice callback to a known number before any bank detail change or wire above threshold | Finance Lead | Partial | Signed policy; callback log | Practice is informal; policy not written |
| R-03 | PR.AA-05 | Access to the PDM vault follows least privilege by project, reviewed quarterly and removed within 24 hours of role change or departure | Engineering Lead | Partial | Access review sign offs; deprovisioning tickets | Access reviews informal; broad share access remains |
| R-03 | PR.DS-01 | Design files are encrypted at rest and in transit, and exports from the vault are logged | IT Manager | Partial | Encryption settings export; vault audit log | Encryption at rest not verified on the file server |
| R-03 | DE.CM-03 | Personnel activity on the PDM vault is monitored for bulk downloads and after hours access | Engineering Lead | Planned | Vault activity reports | No monitoring of vault activity |
| R-04 | ID.RA-01 | Vulnerabilities in the storefront and its integrations are identified through vendor advisories and quarterly configuration reviews | Sales Manager | Partial | Review checklist; vendor advisory log | Reviews happen ad hoc |
| R-04 | PR.AA-01 | Storefront admin access uses unique named accounts with MFA; shared admin accounts are prohibited | Sales Manager | Partial | Admin account list; MFA report | One shared admin account still in use |
| R-04 | PR.DS-01 | Customer data in the storefront database is encrypted at rest and in transit, with encryption settings reviewed quarterly | IT Manager | Partial | Encryption settings export; quarterly review record | Encryption at rest not verified with the platform vendor |
| R-05 | GV.SC-07 | Third party scripts and payment providers are inventoried, and PCI DSS SAQ A eligibility is reviewed annually | Finance Lead | Partial | Script inventory; SAQ A attestation | Script inventory incomplete |
| R-05 | DE.CM-06 | Checkout pages are checked weekly for unauthorized script changes using a script integrity tool, with alerts reviewed each week | Finance Lead | Planned | Weekly script integrity reports; alert review log | No script monitoring tool deployed yet |
| R-06 | PR.IR-01 | Production controllers sit on a separate OT network segment with no direct internet access and brokered access from IT | Production Supervisor | Planned | OT network diagram; firewall rules | IT and OT share one flat network |
| R-06 | PR.PS-01 | Controller configurations are backed up and changes follow a documented process with rollback | Production Supervisor | Partial | Configuration backups; change log | Backups taken manually; no change log |
| R-06 | RC.RP-01 | A production recovery plan defines manual fallback operation and restoration order for the line | Production Supervisor | Planned | Recovery plan document; tabletop record | No written recovery plan |
| R-07 | GV.SC-05 | Critical suppliers are assessed before onboarding and annually, and single source dependencies have a named alternate | Operations Manager | Partial | Supplier assessments; alternate supplier list | Tempered glass is single sourced; no alternate qualified |
| R-07 | ID.RA-09 | Supplier provided invoices and bank changes are verified against purchase orders before payment | Finance Lead | Partial | Three way match records | Verification by email only for changes |
| R-08 | PR.AA-06 | Warehouse access is badge controlled with camera coverage of dock doors, and doors are never propped during shifts | Warehouse Lead | Partial | Badge logs; camera coverage map | Dock doors propped during shifts; camera gaps |
| R-08 | DE.CM-02 | Inventory counts reconcile physical stock to ERP records monthly, with variances investigated | Warehouse Lead | Implemented | Count sheets; variance investigations | None |
| R-09 | PR.DS-11 | Restore tests run quarterly against a sample of ERP and file data, with results recorded and failures remediated | IT Manager | Planned | Restore test reports | No restore test has ever run |
| R-09 | RC.RP-01 | An incident recovery plan defines restoration priorities and target times for ERP, file services, and the storefront | IT Manager | Planned | Recovery plan; exercise records | No recovery plan documented |
| R-10 | PR.AA-03 | Conditional access blocks legacy authentication and requires MFA for remote and privileged access | IT Manager | Partial | Conditional access policy export | Legacy auth still enabled; ERP has no MFA |
| R-10 | DE.CM-01 | Sign in logs are reviewed weekly for password spray and impossible travel patterns | IT Manager | Planned | Sign in review notes | Logs not reviewed |
| R-11 | PR.AA-05 | ERP inventory adjustments require a unique login and a second approver above a set value | Operations Manager | Partial | ERP role report; adjustment approvals | Shared warehouse login still active |
| R-11 | DE.AE-02 | ERP adjustment and shipment logs are reviewed monthly for anomalies | Operations Manager | Planned | Review sign offs | No log review process |
| R-12 | PR.IR-03 | The storefront uses CDN and DDoS protection, and scaling is validated by documented load testing before each major launch, confirming the platform sustains five times normal daily traffic without degradation | Sales Manager | Partial | CDN configuration with DDoS rules active; load test report with scenario and results | Platform baseline only; no launch plan |
| R-12 | RS.CO-02 | A customer communication template and status update process exist for storefront outages | Sales Manager | Planned | Communication templates | No templates prepared |
| GV-01 | GV.RM-01 | Risk appetite and tolerance are documented and approved by ownership, and this register is reviewed quarterly | Owner / GM | Partial | Approved risk appetite statement; review minutes | Register reviewed informally; appetite not documented |
| GV-02 | ID.IM-01 | Improvements from incidents, assessments, and this mapping are tracked to completion with owners and dates | IT Manager | Planned | Improvement tracker | No tracker exists yet; this project creates it |
| GV-03 | ID.AM-01 | An inventory of hardware, software, and data assets is maintained with owners and criticality, reviewed quarterly and after major changes | IT Manager | Partial | Asset inventory with review dates | Inventory exists; review cadence not formalized |

## Shared initiatives

Four controls serve multiple risks and should be funded once, as initiatives: backups and restore testing (PR.DS-11, R-01 and R-09), network segmentation (PR.IR-01, R-01 and R-06), recovery planning (RC.RP-01, R-06 and R-09), and MFA with conditional access (PR.AA-03, R-02 and R-10).

## Evidence: exists now versus to produce

Evidence that exists now: nightly backup job logs, MFA enrollment for admin accounts, badge access logs, monthly inventory count sheets with variance investigations, vendor patching records for the storefront, and this asset inventory and risk register. Evidence still to produce: restore test reports, segmentation diagrams and firewall rule exports, EDR alert logs with daily review checklists, script inventory and integrity reports, supplier assessments, the incident response plan with tabletop record, and the approved risk appetite statement. Every Partial and Planned row in the mapping names its missing evidence in the gap note.

## Roadmap

- **0 to 30 days:** MFA for all users; remove shared admin and shared warehouse logins; first restore test; written payment callback policy. Cheap and fast, closing the easiest attack paths.
- **31 to 90 days:** Segmentation design with OT separation; EDR rollout; script inventory and SAQ A review; incident response plan and tabletop exercise. The bigger builds.
- **91 to 180 days:** PDM vault monitoring; alternate tempered glass supplier qualified; recovery exercise; documented risk appetite statement. The maturity work.

## Closing note

Atlas is fictional. The judgment is the point: honest statuses, evidence named for every control, and a sequence a small team can actually run.
