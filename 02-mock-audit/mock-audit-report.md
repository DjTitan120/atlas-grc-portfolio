# Atlas Manufacturing Mock Audit Report

**Mock engagement. Fictional company. No real systems were tested.**



## Executive Opinion

Atlas has working pieces of a security program, meaning that backups run, admin accounts use MFA, and antivirus is in place. The audit problem is evidence, because restores have never been tested, logs are not reviewed, and key practices such as payment callbacks are informal and unwritten. Across the 33 controls mapped in the Atlas risk assessment, 1 was implemented, 19 were partial, and 13 were planned. Because of this, the honest opinion is needs improvement, not satisfactory and not unsatisfactory.


## Scope

Objective: test whether selected NIST CSF 2.0 controls at Atlas Manufacturing operate as described, using evidence rather than interviews alone.
Period: December 2026.
Criteria: the NIST CSF 2.0 subcategories named in each finding.
Method: document review, configuration exports, log samples, and walkthroughs with control owners.
Limit: mock engagement on a fictional 50 person manufacturer. No real systems were tested.


## Findings Table


F-01 | Backups run but restores have never been tested | PR.DS-11 | High | IT Manager | 30 days
F-02 | Office and production share one flat network | PR.IR-01 | High | IT Manager with Production Supervisor | 60 days for design
F-03 | MFA and shared accounts leave identity gaps | PR.AA-03 and PR.AA-01 | High | IT Manager with department managers | 30 days, with enforcement
F-04 | Logs exist but nobody reviews them | DE.CM-01 and DE.CM-03 | High | IT Manager | 60 days for review and EDR
F-05 | Payment changes rely on informal practice | GV.PO-01 and ID.RA-09 | High | Finance Lead, with IT checking email authenticity | 30 days for written policy
F-06 | No incident or recovery plan on paper | RS.MA-01 and RC.RP-01 | High | IT Manager | 30 days for plan and tabletop


## Findings F-01 To F-03



### F-01 Backups run but restores have never been tested

**Severity:** High  
**Owner:** IT Manager  
**Due:** 30 days  


**Criteria**

PR.DS-11 calls for backups to be created, protected, maintained, and tested. A backup only counts as a recovery control when Atlas can show that data comes back within a time the business can accept, meaning that a successful backup job by itself does not prove recovery works.


**Condition**

Nightly backup logs exist for the NAS and the cloud copy, so the backup jobs themselves are running. No restore test record exists for the ERP system or for file data, and the NAS is reachable from the production network. Because of this, Atlas has proof that data is being copied but no proof that the copy can be restored, and the local copy sits where an attacker on the production network could reach it.

Cause
The backup job was treated as the finished control, so nobody was assigned to test restores on a schedule or to record the result. The NAS was placed for convenience rather than protection, meaning that ease of access won over separation from the systems it is meant to recover.


**Effect**

We can say we have stuff backed up, but without testing, how will we know if everything truly was backed up or if everything even still works. What if files are corrupted. Because of this, the backup claim means very little until a restore proves the data comes back clean, and R-01 ransomware and R-09 backup failure both stay open because recovery is assumed rather than proven. If ransomware encrypts production systems and reaches the NAS, Atlas could lose the local copy at the same moment it needs it, meaning that downtime and data loss would be decided during the incident instead of by a tested plan.


**Recommendation**

Run a dated restore test for ERP data and file data and record how long each restore takes, whether the data opens cleanly, and whether any loss of data occurred. Keep one copy offline or immutable so an attacker cannot change or delete every copy at once, and remove direct reachability from the production network to the NAS. Put restore tests on a recurring schedule with the IT Manager as named owner, meaning that the test becomes a habit with evidence instead of a one time project. Thirty days is more than enough time to prove that backups are working and no loss of data occurred.

Verification
Close this finding when Atlas provides a dated restore test report for ERP and file data, proof of one offline or immutable copy, and a configuration export or network diagram showing the NAS is no longer reachable from the production network. A backup job log alone does not close it, because that was the evidence that already existed when the finding was raised.


### F-02 Office and production share one flat network

**Severity:** High  
**Owner:** IT Manager with Production Supervisor  
**Due:** 60 days for design  


**Criteria**

PR.IR-01 calls for networks and environments to be protected from unauthorized logical access and use. For a manufacturer, that means office systems and production systems should not be able to reach each other freely, meaning that a problem on a desk computer should not become a problem on the production line.


**Condition**

Office endpoints, the file server, the ERP system, and production controllers all sit on one flat network with no segmentation between them. Any device on that network can attempt to reach any other device, including the controllers that run production equipment. Because of this, the boundary between office work and production work exists on the org chart but not on the network.

Cause
The network grew around convenience and cost, so new systems were added to the network that already existed instead of being placed behind a boundary. No design step asked which systems truly need to talk to production controllers, meaning that access was granted by default to everything rather than by need to a short list.


**Effect**

This is very high risk. If a laptop is compromised, then our entire network and other computers and even servers can be at huge risk. Without permissions and segmentation and having different networks for different jobs, we can be at huge risk if one laptop is infected with something, meaning that one infected office laptop is also a path toward production controllers, the file server, and the ERP system, which is R-06. Because of this, a single bad click could stop production and expose business data in the same incident, and Atlas would have no internal boundary to slow the attacker down.


**Recommendation**

Design segmentation that separates production controllers from office endpoints, with brokered access only for the specific systems and people who need it. The IT Manager should own the design with the Production Supervisor, because a design that ignores how the line actually runs will be bypassed in practice. This needs to be a high priority fix, so the design is due in 60 days rather than 90 days. Build in phases so production is not disrupted, meaning that the safest order is design first, then separation of the highest risk paths, then the rest.

Verification
Close this finding when Atlas provides a current network diagram and a firewall rule export showing production separated from office systems with brokered access only. The design document alone closes the 60 day design milestone, but the finding itself stays open until the rule export proves the separation is real, because a drawing is a plan and a rule export is evidence.


### F-03 MFA and shared accounts leave identity gaps

**Severity:** High  
**Owner:** IT Manager with department managers as co owners for people enrollment  
**Due:** 30 days, with enforcement  


**Criteria**

PR.AA-03 calls for users, services, and hardware to be authenticated commensurate with risk, and PR.AA-01 calls for identities and credentials to be issued, managed, verified, revoked, and audited. Together they mean every person should sign in as themselves with protection that matches what their account can reach, meaning that shared logins and password only access to important systems do not meet the criteria.


**Condition**

MFA is enforced on admin accounts only, the ERP system has no MFA, and legacy authentication is still enabled. One shared storefront admin account and one shared warehouse login remain in use. Because of this, some of the most valuable access at Atlas is protected by a password alone, and actions taken through shared accounts cannot be tied back to one person.

Cause
MFA was rolled out to the accounts that looked most powerful on paper, so admin accounts were covered while everyday paths into the ERP system and the storefront were left for later. Shared accounts survived because they were convenient for shift work and storefront tasks, meaning that convenience quietly replaced accountability and nobody set a date to retire them. Enrollment also had no enforcement behind it, so finishing MFA stayed optional in practice.


**Effect**

Every account needs MFA. Even just one employee account can lead to huge compromise. If a bad actor gets access to even a receptionist account, that could be bad. There is nothing stopping a phishing email being sent to IT saying the account is not working and linking an image that shows the issue, and then it turns out to be phishing and steals higher credentials through lateral movement. So even just one account not being under MFA is a huge risk, even if it is a role or account that does not hold any real power or credentials, because there is still the risk of lateral movement or honey potting, meaning that a low power account can become the first step toward stronger access. Because of this, R-02 phishing and R-10 credential reuse keep working paths in, and Atlas also loses clean accountability, since a shared login makes it impossible to prove who changed a record or approved an action.


**Recommendation**

Enforce MFA on every account, including ERP access and every remote and privileged path, disable legacy authentication, and replace the shared storefront admin and warehouse logins with named accounts for each person. The IT Manager owns the technical enforcement, and department managers co own enrollment for their people, meaning that at least two sides share responsibility to make sure everyone is checked and good. Thirty days is the deadline, and there needs to be enforcement to enroll in MFA within those 30 days, meaning that an account without MFA after the deadline gets no access until enrollment is complete. Where shift work makes named accounts feel slow, fix the sign in experience rather than keeping the shared account, because speed problems get a usability answer and accountability stays intact. Review the full account list for dormant accounts at the same time, because cleaning identity once is cheaper than cleaning it in pieces.

Verification
Close this finding when Atlas provides an MFA enrollment report by user showing every account enrolled, a conditional access policy export showing MFA enforced, legacy authentication blocked, and access denied for accounts without MFA, plus a full account list with zero shared logins. Department manager sign off by team should confirm their people are enrolled, because the IT Manager alone cannot prove every person finished. Screenshots of settings pages do not close it on their own, because the enrollment report and account list are what prove every person is actually covered.


## Findings F-04 To F-06



### F-04 Logs exist but nobody reviews them

**Severity:** High  
**Owner:** IT Manager  
**Due:** 60 days for daily log review and EDR  


**Criteria**

DE.CM-01 calls for networks and network services to be monitored to find potentially adverse events, and DE.CM-03 calls for personnel activity and technology usage to be monitored for the same purpose. Together they mean Atlas should not only collect logs, but also watch them closely enough to catch suspicious activity while there is still time to act, meaning that a log nobody reads is evidence after the fact rather than a working detection control.


**Condition**

Atlas relies on antivirus only, with no EDR in place. EDR means endpoint detection and response, meaning that it watches behavior on laptops and servers and can alert on or stop suspicious activity, while antivirus mainly blocks known bad files. Sign in logs are not reviewed on a daily basis, and activity in the PDM vault is not monitored. Because of this, password spraying, repeated failed sign ins, and bulk CAD downloads could happen without anyone noticing until damage is already done.

Cause
Logging was treated as the finished control, so tools were left to record events without a named person checking them each day. Antivirus was also treated as enough protection for endpoints, meaning that Atlas has some blocking for known threats but very little visibility into behavior that does not match a known bad file. Nobody owned the daily review habit, and nobody set a standard for which alerts need same day follow up.


**Effect**

This is high severity. We still need people checking these logs, even if it is something small like Karen forgot her password for the fifth time. We need every event recorded and reviewed to check for suspicious activity, because sure, you will think Karen forgetting her password is a normal thing, but what about the time when we just dismiss the alert for Karen failing to log in and it is actually someone who stole her credentials. Because of this, a routine looking alert can hide credential theft, and dismissing it without review gives an attacker quiet time to keep trying, move further, or take data. The same gap affects the PDM vault, meaning that bulk CAD downloads would not be caught quickly, which feeds R-03 and R-10.


**Recommendation**

Start a daily log review habit with the IT Manager as named owner, using a short checklist that covers failed sign ins, repeated password failures, new admin activity, antivirus alerts, and PDM vault downloads. Each review should be signed by name and date, meaning that Atlas can prove a person looked rather than only proving a tool recorded something. Put EDR in place within the same 60 days, because daily review and EDR support each other: EDR watches endpoint behavior and raises better alerts, and the daily review makes sure those alerts are acted on. Sixty days covers both, so Atlas should not wait for perfect tooling before starting the review habit, and it should not treat the checklist alone as enough without better endpoint visibility.

Verification
Close this finding when Atlas provides a daily review checklist signed by name and date for a sustained period, an alert log showing suspicious events were followed up, and proof that EDR is installed and reporting on endpoints and servers. The evidence should include at least one example of a repeated failed sign in being checked and closed with a reason, because that is the exact kind of alert this finding is about. A screenshot of the EDR console by itself does not close it, because the finding is about review and response, not only about buying a tool.


### F-05 Payment changes rely on informal practice

**Severity:** High  
**Owner:** Finance Lead, with IT checking email authenticity  
**Due:** 30 days for the written policy  


**Criteria**

GV.PO-01 calls for policy for managing cybersecurity risks to be established, communicated, and enforced, and ID.RA-09 calls for the authenticity and integrity of hardware and software to be assessed before use. For payment changes, the practical meaning is that Atlas needs a written and enforced way to prove a supplier bank change is real before money moves, meaning that trust should come from a verified process rather than from an email that looks familiar.


**Condition**

The callback practice is informal and unwritten, and supplier bank changes are verified by email only. Tempered glass is also single sourced with no qualified alternate, meaning that Atlas depends on one supplier relationship for a key material. Because of this, a convincing fake email could change where a payment goes, and there is no written rule that forces a pause and a trusted confirmation before Finance acts.

Cause
The process grew from habit and trust in known suppliers, so people relied on recognizing names and email threads instead of following a written verification step. Email was treated as proof because it was fast and usually correct, meaning that speed won over verification. No policy named who must confirm a bank change, which number must be used, or what evidence must be kept after the check.


**Effect**

This is high severity. We need to call back from a trusted number and a trusted contact to confirm the account changes. Without that, an attacker only needs to fake a supplier message well enough to get Finance to send payment to the wrong account, which is R-02 payment diversion and connects to R-07 supplier fraud. Because of this, the loss would not come from breaking into a server first; it would come from a normal business process being trusted without proof. Once the money is sent, getting it back may be slow or impossible, meaning that prevention has to happen before payment, not after someone notices.


**Recommendation**

Write and enforce a payment change policy within 30 days. The Finance Lead owns the policy and the payment decision, and IT checks email authenticity, meaning that Finance owns whether payment moves and IT helps prove whether the message is real. Any supplier bank account change must be confirmed by callback to a trusted number already on file, speaking with a trusted contact, not by using a number or reply path from the email asking for the change. The policy should require the callback to be logged with the known number used, the date, the person who confirmed, and the approver, and it should state that payment is held until that log is complete. Atlas should also qualify an alternate source for tempered glass over time, because supplier dependence makes payment pressure harder to resist when production needs material.

Verification
Close this finding when Atlas provides the signed written policy and a callback log showing known number, date, trusted contact, and approver for bank changes. The log should show that payment was held until confirmation was complete, because a callback recorded after payment would not prove the control worked. Email threads alone do not close it, because email only verification is the weakness that caused the finding.


### F-06 No incident or recovery plan on paper

**Severity:** High  
**Owner:** IT Manager  
**Due:** 30 days for plan and tabletop  


**Criteria**

RS.MA-01 calls for the incident response plan to be executed with relevant third parties once an incident is declared, and RC.RP-01 calls for the recovery portion of the incident response plan to be executed once recovery is initiated. Together they mean Atlas should know, before an incident, who decides, who acts, what gets restored first, and how recovery is proven, meaning that the first real incident should not also be the first time the plan is invented.


**Condition**

Atlas has no documented incident response plan, no recovery priorities or target times, and no tabletop exercise record. Because of this, roles, contact paths, restore order, and business priorities would have to be decided under pressure. There is also no offline or paper copy ready to use if normal systems are unavailable.

Cause
Incident planning was left for later because daily operations took priority and no major incident had forced the issue yet. Knowledge sits with individuals rather than in a written plan, meaning that Atlas is depending on the right people being reachable and calm during the worst day. Recovery priorities were not tied to business impact, so technical restore order could easily miss what production and Finance need first.


**Effect**

This is high severity. We need a plan to recover from an incident, even on paper, because what would we do if our carefully laid out plan is on a hard drive that just got owned by malware. Because of this, a plan stored only on systems an attacker controls may be unavailable exactly when Atlas needs it most. Without written priorities, Atlas could restore the wrong systems first, lose time arguing over decisions, and extend downtime for production and customers. The first real incident becomes improvisation, meaning that stress makes the decisions instead of a tested plan.


**Recommendation**

Write the incident response and recovery plan within 30 days, with the IT Manager as owner. The plan should name decision makers, contact paths, containment steps, recovery priorities, target times, and how restored systems are checked before they are trusted again. Keep an offline copy and a paper copy, because the plan must survive the same malware, ransomware, or outage it is meant to handle. Run a tabletop exercise within the same 30 days, using a realistic scenario such as ransomware reaching production systems, and record lessons with owners and dates. Thirty days is the deadline because a basic usable plan and one practice run should not wait for a perfect document.

Verification
Close this finding when Atlas provides the approved incident response and recovery plan, proof of an offline copy and a paper copy, and a tabletop exercise record with lessons tracked to owners and dates. The plan should show recovery priorities and target times, because a contact list alone does not prove Atlas knows what to restore first. A file stored only on the normal network does not close it, because that was the exact weakness Dylan named in this finding.


## Evidence List Status

This status reflects the mock evidence described in the findings. Missing evidence is itself part of the finding, because an auditor can only test what Atlas can show.

1. Backup job logs for 30 days and any restore test records. Status: Partial. Backup job logs exist for the NAS and cloud copy, but no restore test record exists.
2. Network diagram and firewall rule export. Status: Partial. The current flat network can be described, but there is no firewall rule export proving separation between office and production because that separation does not exist yet.
3. MFA enrollment report, conditional access export, and full account list. Status: Partial. MFA covers admin accounts only, ERP access has no MFA, legacy authentication remains enabled, and shared accounts still appear.
4. Antivirus console alert log and sign in log sample. Status: Partial. Logs and alerts exist, but daily review records and EDR coverage are missing.
5. Payment verification policy and supplier assessment records. Status: Partial. Supplier payment practice exists informally, but the written callback policy and callback log are missing.
6. Incident response plan, recovery plan, and training completion records. Status: Missing. No documented incident response plan, recovery priorities, target times, offline copy, paper copy, or tabletop record exists.


## Management Responses


Management reviewed each finding and responded as follows. Acceptance means management agrees with the finding and commits to the owner and due date shown. Because of this, the dates below are accountability dates, not suggestions.


### F-01 Backups run but restores have never been tested. Response: Accepted. The IT Manager agreed that backup logs alone do not prove recovery, meaning that a dated restore test for ERP and file data will be completed within 30 days, with proof of one offline or immutable copy and proof that the NAS is no longer reachable from the production network.



### F-02 Office and production share one flat network. Response: Accepted with concern on timing. The IT Manager said 60 days is tight while production is running, because design work must not disrupt the line and the Production Supervisor must review how the line actually operates. Auditor response: the 60 day date stands, because it covers the design, not the full build, and segmentation is a high priority fix. One infected laptop should not be able to reach production controllers, meaning that waiting longer leaves the whole network exposed. Management accepted the 60 day design date on that basis, with build phases to follow the design.



### F-03 MFA and shared accounts leave identity gaps. Response: Accepted. The IT Manager accepted technical enforcement, and department managers accepted co ownership for enrollment of their people. Management agreed that every account needs MFA, meaning that an account without MFA after the 30 day deadline gets no access until enrollment is complete, and shared logins will be replaced with named accounts.



### F-04 Logs exist but nobody reviews them. Response: Accepted. The IT Manager accepted daily log review and EDR within 60 days, and agreed that routine looking alerts still need review, because a dismissed failed sign in alert could be stolen credentials rather than a forgotten password.



### F-05 Payment changes rely on informal practice. Response: Accepted. The Finance Lead accepted ownership of the written callback policy within 30 days, with IT checking email authenticity. Management agreed that a callback delay is minor compared with payment fraud loss, meaning that payment will be held until confirmation from a trusted number and a trusted contact is logged.



### F-06 No incident or recovery plan on paper. Response: Accepted. The IT Manager accepted the plan and tabletop within 30 days, including offline and paper copies, because a plan stored only on a drive that malware owns may be unavailable when it is needed most.



## Closing

This mock audit found working pieces of a security program at Atlas, but evidence and enforcement are where the gaps sit. Because of this, the overall opinion remains needs improvement. Each finding closes only when the verification evidence named in the finding is provided, meaning that activity alone does not close a finding. Atlas Manufacturing is a fictional company, this was a mock engagement, and no real systems were tested.