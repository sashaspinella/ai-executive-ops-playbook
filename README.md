# AI Executive Ops Playbook

**A working prompt library for running an executive office with AI.**

I built these for my own executive operations work and for fractional chief-of-staff clients at Boutique Admin. Each one replaces a recurring task that used to take 30–90 minutes with a 5-minute review. They work in Claude, Microsoft Copilot, or any capable assistant.

> **The rule behind every prompt:** AI drafts, the operator decides. Nothing goes to an executive, a client or a vendor without a human read.

---

## What's inside

| # | Workflow | Replaces |
|---|---|---|
| 1 | [Inbox triage](#1-inbox-triage) | Morning sort of 100+ emails into act / delegate / file |
| 2 | [Meeting prep brief](#2-meeting-prep-brief) | Hunting through threads before a leader walks into a room |
| 3 | [Decision log extraction](#3-decision-log-extraction) | Re-reading notes to find what was actually decided |
| 4 | [Weekly leadership digest](#4-weekly-leadership-digest) | Building the Friday update by hand |
| 5 | [Travel itinerary check](#5-travel-itinerary-check) | Catching connection, time-zone and visa gaps before they become problems |
| 6 | [Calendar conflict resolution](#6-calendar-conflict-resolution) | Untangling double-bookings across time zones |

---

## 1. Inbox triage

```text
You are triaging email for [EXECUTIVE ROLE]. Their priorities this quarter are:
[PRIORITY 1], [PRIORITY 2], [PRIORITY 3].

Sort the emails below into four groups:
- NEEDS THEM: only they can answer or decide. Give a one-line reason.
- I CAN HANDLE: I can respond or act for them. Draft the reply.
- DELEGATE: belongs with someone else. Name the likely owner.
- FILE: FYI only.

Flag anything with a deadline in the next 72 hours at the top.
Do not invent commitments, dates or facts that are not in the emails.

[PASTE EMAILS]
```

## 2. Meeting prep brief

```text
Build a one-page brief for [EXECUTIVE] ahead of [MEETING] on [DATE].
Use only the material below.

Include:
1. Purpose of the meeting, in one sentence
2. Who's attending: role, and what each one wants out of it
3. Open items from the last conversation
4. Three questions [EXECUTIVE] should ask
5. The decision or outcome we need

Keep it under 300 words. Mark anything you're unsure of with [CONFIRM].

[PASTE THREADS, PRIOR NOTES, AGENDA]
```

## 3. Decision log extraction

```text
From the meeting notes below, extract a decision log as a table:
| Decision | Owner | Due date | Dependencies | Status |

Then list any action items that have no owner or no due date under
"NEEDS AN OWNER" so I can chase them.
Do not record discussion as a decision unless the notes show agreement.

[PASTE NOTES OR TRANSCRIPT]
```

## 4. Weekly leadership digest

```text
Write a weekly update for [LEADERSHIP TEAM] from the inputs below.

Structure:
- Top 3 wins (one line each, with the number if there is one)
- Risks and blockers (what, impact, what we need)
- Decisions needed from leadership this week
- Next week's key dates

Plain language, no jargon, under 250 words.

[PASTE PROJECT UPDATES, TRACKER EXPORT, NOTES]
```

## 5. Travel itinerary check

```text
Review this itinerary for [TRAVELER] as an experienced executive travel manager.

Check for:
- Connections under 60 min domestic or 90 min international
- Time-zone mistakes between flights, hotels and meetings
- Meetings scheduled too soon after landing
- Passport, visa or entry requirements to confirm (list them, don't guess)
- Gaps with no ground transport or hotel booked

Return a list of issues ranked by risk, each with a suggested fix.

[PASTE ITINERARY]
```

## 6. Calendar conflict resolution

```text
[EXECUTIVE] is based in [TIME ZONE]. These meetings conflict next week:
[PASTE CONFLICTS WITH ATTENDEES AND PURPOSE]

Their priorities: [LIST]. Protected time: [LIST].

Propose a resolution for each conflict: keep, move, delegate or decline.
Give the reason, and draft the reschedule note for anything that moves.
```

---

## Guardrails I follow

- **Confidential stays confidential.** Pre-decisional, HR, legal and financial material only goes into tools the organization has approved.
- **Verify before it ships.** Every name, date, number and commitment gets checked against the source.
- **Executive voice is earned.** Drafts in a leader's voice are reviewed by the leader until they say otherwise.

---

*Part of [Sasha Spinella's](https://github.com/sashaspinella) portfolio. Built from 15+ years of executive operations.*
