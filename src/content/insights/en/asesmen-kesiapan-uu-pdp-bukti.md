---
title: "PDP Law Readiness Assessment: The Evidence You Need"
slug: pdp-law-readiness-assessment-evidence
date: 2026-12-24T21:42:03.072+07:00
author: Tim Grintec
category: security
tags:
  - PDP Law
  - personal data compliance
  - security assessment
  - data governance
  - audit
excerpt: A PDP Law readiness assessment is not about good intentions; it is about artifacts someone can open on screen. Here are the governance, technical, vendor and incident evidence assessors ask for first, plus how to store it so nothing goes missing under pressure.
draft: true
---
A PDP Law readiness assessment is an evidence-based check: for every obligation in Indonesia's Personal Data Protection Law (UU PDP), the company must be able to show a document, a configuration, or a record proving that the obligation is met today. A claim that the work is done, with no artifact anyone can open on screen, counts as not done. The two-year transition period under UU No. 27 of 2022 ended on 17 October 2024, so the question is no longer whether to prepare but which evidence an assessor, auditor, or enterprise customer will request first.

What follows is that list in the order requests usually arrive, with what a durable answer looks like at each stage.

## A PDP Law readiness assessment checks evidence, not intentions

Assessors do not score good intentions. For each obligation they ask three questions: who owns it, where the control actually runs, and how the company knows the control still worked last month. Evidence fails fastest when it is a screenshot with no date, a policy nobody signed, or a verbal answer from whichever person happened to be in the room.

| Obligation | Weak evidence | Evidence that holds |
|---|---|---|
| Privacy notice | A page on the website, no version | Versioned document, effective date, change history |
| Access control | Screenshot of an admin menu | Exported role configuration and quarterly access review |
| Staff training | Attendance list | LMS records, scores, and the list of people who failed |
| Vendors | A signed cooperation contract | Signed data processing agreement plus vendor evaluation records |

One file can answer several articles at once. What cannot happen is an article with no clear owner. The table above is also the fastest way to find controls that exist on paper only.

## Map obligations first: what data, which role, which article

Before collecting anything, map the personal data you actually process. Trace every system that stores names, contact details, ID numbers, health data, biometrics, or financial data: ERP, CRM, HRIS, the online store, internal tools, and the spreadsheets the sales team keeps. For each system record the data categories, the lawful basis, the retention period, and who can see the data.

The second step is fixing roles. A controller decides why and how data is processed and carries the main obligations; a processor acts only on the controller's instructions. Companies routinely get this wrong with cloud providers, treating them as controllers when they are processors, which means the split of responsibility has to be written into the contract. The map becomes the skeleton of the assessment: every row needs evidence, and every piece of evidence must trace back to a row.

Sensitive data such as health and biometric data carries heavier obligations, including a data protection impact assessment before processing starts. Plan that work before the system goes live, not after.

## Governance evidence: policies, processing records, and the DPO

The first group of evidence is documentary, and it is usually requested first.

- **A personal data protection policy** approved by management, dated, and versioned. A draft in a shared folder does not count.
- **Records of processing activities**: each processing operation, its purpose, data categories, recipients, retention period, and security measures.
- **The DPO appointment**, with the letter of appointment, scope of authority, and published contact details. Appointment is mandatory only under specific conditions, but if you appoint one the paperwork must be complete.
- **A data subject request procedure**: intake channel, identity verification, deadlines, and a few completed tickets as samples.
- **Retention and destruction rules**, including proof that old data was actually deleted rather than moved to an archive.

Companies that want to align this with a broader framework get real overlap from [ISO 27001 certification support](https://grintecs.com/en/services/cyber-security-implementation/iso-27001-certification/): asset inventory, risk management, and management review serve both programmes.

## Technical evidence: access control, encryption, and logs

This section fails assessments most often, because written policy is tidier than practice. Expect requests for the list of privileged accounts with the business reason for each, multi-factor authentication on administrative access, encryption of data at rest and in transit, key management, and separation between production and test environments.

Logs are the main proof that a control keeps working. Show the access log for personal data, who opened it, when, and how long logs are retained. Without an agreed retention period, a log is useful for a day. Test data needs masking too; production database copies used for testing are among the most repeated findings in audits.

A more durable answer is [Zero Trust and IAM implementation](https://grintecs.com/en/services/cyber-security-implementation/zero-trust-iam/): access granted by role, reviewed on a schedule, and revoked automatically when someone leaves. Evidence then comes from an export instead of a manual collection exercise before every review, and the audit trail of privilege changes stays in one place.

## Third-party and supply chain evidence

Personal data almost always passes through vendors: cloud providers, couriers, call centers, marketing agencies, ERP integrators. For each vendor that touches personal data, keep a register with the name, data categories, purpose of the engagement, and relationship owner. Every vendor needs a data processing agreement covering confidentiality, limits on use, incident notification duties, and audit rights.

Assessors also check vendor evaluation, not only the contract. You need to show that a vendor was assessed before selection and reassessed periodically, and that any subcontractors it uses sit under the same terms. A register nobody updates is as good as no register, so give each row an owner and a review date.

For integrations you build yourself, such as an online store connected to an ERP or an API to a logistics partner, include data flow diagrams and security test records at each point where data changes hands.

## Incident evidence: plan, test, and report

Readiness does not stop at prevention. Expect a request for the incident response plan naming who decides, who contacts outside parties, and how notifications to data subjects and the supervisory authority are drafted. Breach notification has a short clock, so the letter template and contact route should exist before anything goes wrong.

The strongest evidence here is a test record. A tabletop exercise documenting the scenario, participants, decisions, and the fixes promised shows the plan has been used rather than filed. Keep the notification evidence together as well: the draft, the approval chain, and the log of who was informed and when.

After a real incident, include a post-incident report covering cause, impact, and remediation actions with their completion status. A plan with no test date and no named incident lead reads as unfinished work.

## Build an evidence index you can open in minutes

Evidence spread across folders is the same as having none. Build one index mapping every obligation to its file, with the owner, effective date, and next review date. Name files consistently, for example article number, evidence type, and period. Mark expired items so they do not go out by mistake, and keep a short log of what was sent to whom.

A practical first step, and how [PDP and GDPR readiness services](https://grintecs.com/en/services/cyber-security-implementation/pdp-gdpr-readiness/) usually start, is to review the data map, gather the evidence that already exists, and show the gaps. If nobody owns personal data yet, start there: one person or one committee accountable for the index, with a quarterly review in the calendar. The next PDP Law readiness assessment then becomes an update exercise rather than a build from zero.

Agree the scope in writing before work starts, including what will not be covered. A short, honest scope holds up better under questioning than a broad one nobody can defend.

## FAQ

### How long does a readiness review usually take?

For a mid-sized company with a handful of core systems, gathering evidence and completing the initial review generally takes four to six weeks. How tidy the existing documents and configurations are matters more than how many articles get checked.

### Does the assessment have to be done by a third party?

No. A company can assess itself, but an independent reviewer is usually more willing to say which parts are not ready and more familiar with the evidence formats that get asked for.

### What happens if a company is not ready when checked?

UU PDP provides for administrative sanctions, including fines calculated against annual revenue, and possible suspension of data processing. Preparing the evidence index early is cheaper than repairing it after findings are issued.

### Do small companies need records of processing activities too?

Yes, as long as they process personal data belonging to other people. The scale can be simpler, for example one spreadsheet listing systems, purposes, and retention periods, provided it is updated when a new system or process appears.
