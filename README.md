# Knowledge Management Architecture

**Miguel Cruz · mpascualcruz.com · Case Study #5**

A five-component knowledge management architecture designed to keep 
any knowledge base trustworthy over time — including for the AI systems 
that read from it. Built and documented in Notion. Platform-agnostic by design.

---

## Live pages

| Resource | URL |
|---|---|
| GitHub Pages case study | https://miguelcruz-cs.github.io/Knowledge-Management-Architecture/ |
| Notion workspace (public template) | https://mpascualcruz.notion.site/Knowledge-Management-Architecture-Miguel-Cruz-85a0f53fb1e74904abce1d65a09119c1 |
| Portfolio | https://mpascualcruz.com |

---

## What this is

Most knowledge bases fail for the same reason: the content exists, 
but no one owns it. Articles go stale. Agents stop trusting the KB. 
And when AI tools — Notion AI, Slack bots, virtual agents — pull from 
that KB, they don't know they're wrong. They just answer confidently, at scale.

This architecture solves the structural problem, not the content problem. 
Five components make any KB trustworthy over time, regardless of platform.

---

## The five components

### 01 — Content taxonomy
Tier-based structure by audience.

| Tier | Audience | Content type |
|---|---|---|
| T1 | Frontline agent | High-volume issues, self-serve resolutions, common FAQs |
| T2 | Specialist | Escalation paths, technical edge cases, integration issues |
| Internal ops | Team only | SOPs, macros, internal process guides |

### 02 — Article template
Every article uses the same required fields — no exceptions.

- **Title** — describes the reader's problem, not the feature
- **Trigger conditions** — when does a rep encounter this?
- **Resolution steps** — one step per line, written for a first-timer
- **Escalation path** — what happens if the resolution fails?
- **Review date** — when does this article expire?
- **Owner** — which SME is accountable?
- **Channel applicability** — email, chat, phone, or internal only?

### 03 — Lifecycle framework
Every article lives in exactly one stage at any given time.
Draft → Review → Active → Needs Update → Archived
| Stage | Definition |
|---|---|
| Draft | Being written — not ready for use |
| Review | Complete, pending KB Lead approval |
| Active | Published and trusted — safe for agents and AI |
| Needs Update | Flagged — do not use until corrected |
| Archived | No longer relevant — retained for reference only |

### 04 — Ownership model
Two-tier accountability structure.

| Role | Responsibility |
|---|---|
| Article owner (SME) | Maintains accuracy, responds to triggers, reviews on cadence |
| KB Lead (Support Ops) | Approves Active status, manages access, runs annual audit |

**Access rule:** Anyone can flag. Only the article owner and KB Lead 
can publish to Active.

### 05 — Article writing standards
Six principles for content that works for humans and AI alike.

1. Lead with the reader's problem
2. One step, one sentence
3. Write for the first time
4. Include what not to do
5. Show, don't just tell
6. Put a review date on every article

---

## Trigger-based review cadence

| Trigger | Window | Owner |
|---|---|---|
| QA accuracy failure flagged | 48 hours | Assigned article owner |
| Product release or feature change | 5 business days | SME + Support lead |
| Agent-reported gap (no article exists) | 2 weeks | Support lead + SME |
| Routine freshness pass | Quarterly | All article owners |
| Full KB audit | Annually | Support Ops / Enablement lead |
| AI tool connected (Notion AI, Slack bot, voice agent) | Before go-live | KB lead + IT/Ops |

---

## Workspace preview

![Knowledge Management Architecture landing page](notion-workspace-overview.png)

![Knowledge Base Article Database — all views](notion-article-database.png)

---

## Files in this repository

| File | Description |
|---|---|
| `index.html` | Full case study — GitHub Pages |
| `README.md` | This file |
| `knowledge-management-architecture.png` | Five-component architecture diagram (2x PNG) |
| `notion-workspace-overview.png` | Notion workspace landing page screenshot |
| `notion-article-database.png` | KB Article Database with all six views |

---

## Connected case studies

| Case study | Connection |
|---|---|
| [CS #2 — QA Evaluation Rubric](https://miguelcruz-cs.github.io/Quality-Evaluation-Rubric/) | QA accuracy failures trigger the Needs Update lifecycle stage |
| [CS #3 — Support Onboarding Program](https://miguelcruz-cs.github.io/Support-Onboarding-Program/) | New hires expose KB gaps during the first 30 days of onboarding |

The three case studies form a closed loop: QA catches failures → 
KB gets updated → Onboarding ramps better on accurate content → 
QA scores improve.

---

## Tools used

Notion · CleanShot X · Claude

---

## About

**Miguel Cruz** — Senior Quality & Training / Enablement professional, Montreal QC

- Portfolio: [mpascualcruz.com](https://mpascualcruz.com)
- LinkedIn: [linkedin.com/in/miguelangelpcruz](https://linkedin.com/in/miguelangelpcruz)
- GitHub org: [github.com/miguelcruz-cs](https://github.com/miguelcruz-cs)
