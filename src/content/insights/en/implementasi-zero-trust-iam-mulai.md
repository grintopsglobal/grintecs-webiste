---
title: "Zero Trust and IAM Implementation: Where Do You Start?"
slug: zero-trust-iam-implementation-start
date: 2026-12-20T09:34:33.271+07:00
author: Tim Grintec
category: security
tags:
  - Zero Trust
  - IAM
  - identity security
  - PDP Law
  - digital transformation
excerpt: "A workable sequence for Zero Trust and IAM: start with an identity and asset inventory, build the SSO and MFA foundation, then pilot on one application before expanding. Includes realistic timelines, the costs teams overlook, and the signs a company is not ready yet."
draft: true
---
Start with an inventory of identities and assets, not with buying new tools. A working Zero Trust and IAM implementation begins with a complete list of who holds an account, which systems those accounts reach, and what data sits inside them; access policy is written after that list exists. Without it, projects stall at the licensing stage, because nobody can say which rule has to change first.

Zero Trust is a security model that gives no automatic trust to anyone already inside the office network. Every access request is re-checked against identity, device and the context of the request. IAM (Identity and Access Management) is the set of processes and systems that govern user identities, their entitlements, and the evidence that access is legitimate. Zero Trust without IAM has nothing to decide on; IAM without Zero Trust produces tidy accounts that are still far too permissive.

What follows is the order of work, who has to be involved, what can be measured early, and when a company should postpone the project.

## The five phases of Zero Trust and IAM implementation

Run the five phases in order. Skipping one forces the next to be repeated.

1. **Inventory.** Collect every human and non-human account, including service accounts, API keys and ERP integration accounts, plus the systems they reach and the owner of each system. The output is one list agreed by IT and the business process owners.
2. **Identity foundation.** Consolidate identity sources into a single directory (Active Directory, Entra ID or LDAP), switch on single sign-on, and require MFA for any account that touches customer or financial data.
3. **Access policy.** Translate job roles into permission sets. Remove access that is no longer used and put an expiry date on privileged access.
4. **Pilot and monitoring.** Apply the policy to one application, log every access denial, and measure how much friction it creates in daily work.
5. **Expansion and governance.** Add applications one at a time, run periodic access reviews, and connect the result to network segmentation and centralised logging.

Phases one and two overlap in practice: while the account list is being assembled, the team can already prepare the directory and the MFA policy. Phase three onwards starts only once the account list is signed off, because without it every policy runs into exceptions nobody wrote down.

## Why the identity and asset inventory comes first

Access policy can only be as tight as the data behind it. If a company does not know that three administrator accounts still exist on a warehouse server, created by a staff member who left two years ago, any policy leaves that door open.

The fastest way to build the list is to pull data from the directory, the HR system and the application authentication logs, then compare them. The gaps between those sources usually hold the riskiest accounts.

The inventory also sets the scope. From the list, the team can separate systems holding personal data, systems exposed to the internet, and low-risk internal systems. That split is what makes the budget and schedule reasonable, rather than the total number of applications the company owns.

For companies processing personal data, the same list feeds a [PDP Law readiness assessment](https://grintecs.com/en/services/cyber-security-implementation/pdp-gdpr-readiness/), because the regulation requires the controller to know which personal data it holds, where it is stored, and who can reach it.

## Build access policy from job roles, not job titles

Policies written against job titles go stale quickly. A staff member who moves department carries the old access along, and new permissions get added without the previous ones being removed.

The more durable approach is to define job roles such as warehouse staff, production supervisor or financial analyst, then decide which applications and access levels each role needs. When someone changes role, only their membership changes, not a list of permissions edited one by one. A single role-to-permission matrix is enough to start, and it becomes the reference point when new applications arrive.

Three rules carry most of the weight in practice: privileged access is granted for a limited period, administrator access needs a second person's approval, and service accounts use credentials that rotate automatically instead of passwords held by a person. All three are cheap at the start and expensive to fix once hundreds of integrations are live.

## Pilot on one application: a worked example and measurable results

Pick an application many people use that holds sensitive data, but where disruption can still be managed. An HR portal or a supplier portal is usually a safer choice than a production system.

A worked example from a distribution company: week one was spent reconciling the supplier portal user list against HR records. In week two, SSO and MFA went live. In week three, permissions were grouped into four roles. In week four, access from abroad and from unmanaged devices was blocked, with a manual approval path for urgent cases. A pilot like this needs one application owner willing to make decisions, not a committee waiting for the monthly meeting.

Track numbers, not just pass or fail: inactive accounts removed, access requests denied per week, average time to grant access for a new hire, and helpdesk tickets caused by the change. Those figures are what convince management before expanding to the next application.

## The mistakes that show up most often

These failure patterns repeat in Zero Trust and IAM projects that stop halfway.

- **Starting from the tool instead of the decision.** The licence is bought first, but nobody has decided who may access what, so configuration never leaves the default settings.
- **Treating Zero Trust as a product.** Zero Trust is a way of deciding access; products are only the instruments.
- **Missing non-human accounts.** Integration accounts and automation scripts rarely make it into the inventory, yet they are the most common way in.
- **No exception path.** When access is blocked at peak hours and there is no fast approval route, operations staff will switch the policy off themselves.
- **Leaving security testing until the system is finished.** Testing after go-live demands larger fixes than testing while the design can still change.

One habit covers most of the list: every access policy change is recorded with its reason, so the team can reconstruct what happened during an incident.

## Realistic timelines, hidden costs and signs you are not ready

A realistic duration: inventory and the identity foundation usually take a few weeks to a few months, depending on the number of applications and the quality of employee data. A single-application pilot runs about four to eight weeks. Expansion across the whole estate happens over quarters, not weeks.

The largest cost is not licensing but internal time. Application owners have to decide roles and permissions, and that decision cannot be delegated to a vendor. Budget for adapting legacy applications often exceeds the early estimate, because those applications do not support modern identity protocols. Leave room for user training as well; most first-month helpdesk tickets come from old habits, not misconfiguration.

Signs a company should postpone: there is no trusted single source of employee data, management is not willing to remove unused access, and nobody owns identity. All three are cheaper to settle before the project starts.

## What to do next

Take one application, list its users, and flag the accounts that have not been used in 90 days. That work can start this week without a new budget.

If you need the full framework, [Zero Trust and IAM services](https://grintecs.com/en/services/cyber-security-implementation/zero-trust-iam/) from Grintecs cover the inventory, the identity foundation, and access policy running in production. For organisations that must prove their controls to an auditor, [ISO 27001 certification support](https://grintecs.com/en/services/cyber-security-implementation/iso-27001-certification/) provides the documentation and evidence required.

## FAQ

### Can this be deployed without replacing existing applications?

Yes. Controls sit in the identity layer and the gateway, so legacy applications keep running; what changes is how users sign in and how permissions are granted. Applications that do not support modern identity protocols are usually connected through a proxy or form-based single sign-on.

### How long before results show up?

The foundation phase is felt fastest: MFA and single sign-on cut account misuse within weeks. Rolling out across the whole estate takes longer because it depends on the readiness of each application.

### Does a small company need Identity and Access Management?

Yes, if more than one system holds customer or financial data. The scale is smaller: one directory, mandatory MFA and a quarterly access review already cover most of the risk.

### How is Zero Trust different from a VPN?

A VPN grants access to the whole network once the user connects. Zero Trust checks each request to a specific application, so one compromised account does not automatically open everything.
