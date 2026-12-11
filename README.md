# Incident Response Playbook

A structured playbook for responding to IT incidents — from the first alert to the post-incident review. The goal is simple: restore service safely, communicate clearly, and learn from every incident.

## Who this is for

- Service desk and operations teams
- Incident managers and on-call responders
- Delivery managers accountable for service recovery

## Incident lifecycle

1. **Detect** — an alert, a user report or monitoring flags a problem.
2. **Triage** — confirm the impact, set the severity and assign an owner.
3. **Respond** — contain the impact, restore service and communicate.
4. **Resolve** — confirm the fix with affected users and close the incident.
5. **Review** — run a blameless post-incident review and track actions.

## Severity levels

| Severity | Meaning | Example (illustrative) | Initial response target |
| --- | --- | --- | --- |
| SEV 1 — Critical | Service unavailable or data at risk for many users | Core service down | Immediate, all hands |
| SEV 2 — Major | Service degraded for many users | Major feature unusable | Within 1 business hour |
| SEV 3 — Minor | Limited impact, workaround available | Single team affected | Within 4 business hours |
| SEV 4 — Low | No service impact | Question or cosmetic issue | Next business day |

> Targets are examples. Use the response and resolution targets agreed in your own SLAs.

## Roles

| Role | Responsible for |
| --- | --- |
| Incident manager | Coordination, decisions, timeline and communication |
| Technical lead | Diagnosis, workaround and fix |
| Communications lead | User and stakeholder updates |
| Service desk | Intake, triage, ticket ownership and user follow-up |
| Service owner | Business impact decisions and approval of workarounds |

One person, one role at a time — and the incident manager is not also the technical lead on a SEV 1.

## First 30 minutes checklist

- [ ] Confirm the impact: who is affected, what is not working, since when?
- [ ] Set the severity and assign an incident manager.
- [ ] Open a single incident ticket and a single communication channel.
- [ ] Notify affected users with what is known, what is unknown, and when the next update will come.
- [ ] Start a timeline: every material event gets a timestamp.

## Communication templates

**Initial update (example):**

> We are investigating an issue affecting [service]. Some users may experience [symptom]. We will update you again by [time]. No action is needed from you at this time.

**Resolved (example):**

> The issue affecting [service] is resolved. Service was restored at [time]. If you still experience problems, please contact the service desk and reference ticket [number].

Replace the bracketed fields; never invent a cause or a time before it is confirmed.

## Post-incident review

Hold the review within five business days, while memories are fresh. Cover:

- Timeline: what happened, when, and what was decided
- Impact: users, services and duration (from monitoring, not memory)
- What went well and what slowed the response down
- Root cause and contributing factors
- Action items with an owner and a date — and a follow-up check

Reviews are blameless: the aim is to fix the system, not to assign fault.

## Common pitfalls

- Multiple tickets and chat threads for the same incident
- Silent work: fixing without telling users what is happening
- Declaring "resolved" before confirming with affected users
- Reviews that produce actions nobody tracks

## How to use this playbook

1. Adapt the severity table and roles to your team.
2. Keep the checklists and templates where responders can reach them during an incident.
3. Practise with a tabletop exercise before a real SEV 1 tests the playbook.

## A note on data

This repository contains templates, examples and checklists only. It contains no client names, real incident data, credentials or confidential information.

---

*Maintained by Marcelo Almeida Pires — Delivery Manager, IT Operations & Service Delivery.*
