---
tags: [work, job-hunting, career, signalling, networks, personal]
---

# Job Hunting: The Search as a System

> **Created:** 2026-12-01
> **Why this note exists:** [[01_why-humans-work]] explained why the job bundle matters, and [[02_domains-of-work]] mapped the kinds of work there are. The next question is the practical one: how do you actually get one? The candidate menu named job hunting as loop engineering, and the technical implementation already exists at [[07_job-hunting-as-loop-engineering]]. This note is the career side: the decisions that loop cannot make for you.
> **Part of:** [[00_work-overview]] (the work series).
> **Builds on:** [[02_domains-of-work]] (occupation vs industry), [[01_why-humans-work]] (what a job must supply), [[NOTE_15_ikigai-reason-for-being]] (what you actually want), [[07_job-hunting-as-loop-engineering]] (the automated loop).

## TL;DR

A job search is **a funnel and a signalling problem**, not a verdict on your worth. Most rejections are information about fit, timing, and competition, not judgments about you. The levers are few and boring: **positioning** (what problem you solve, for whom), **evidence** (proof of capability, not adjectives), **network** (weak ties and referrals), and **volume with feedback** (enough attempts to learn the conversion rates). Track your own numbers, because your funnel is the only dataset that describes your market.

The technical note [[07_job-hunting-as-loop-engineering]] automates the mechanical parts: fetch, dedup, screen, tailor, verify, with a human gate before anything leaves. This note is about the human parts: what to aim at, what to show, who to talk to, and how to read rejection without breaking.

## 1. The funnel

Every hiring process is a series of filters, and each filter has its own base rate. A useful generic shape:

```mermaid
flowchart LR
    A["Applications sent<br/>many"] --> B["Recruiter screen<br/>fewer"]
    B --> C["Hiring manager<br/>fewer still"]
    C --> D["Interviews / work sample"]
    D --> E["Offer<br/>usually one or two"]
```

The numbers are not a moral scorecard; they are a **conversion problem**. If 100 applications yield 5 screens and 1 offer, your bottleneck is at the top (positioning or evidence), not at the interview (unless you also see screens converting badly). The point of tracking is diagnostic: **which filter is eating your applications?**

Three consequences:

- **Small samples lie.** Five rejections tell you almost nothing. Twenty applications with zero screens is a signal about the top of the funnel.
- **Effort should follow the bottleneck.** More applications do not fix a positioning problem; better positioning does not fix a network problem.
- **The funnel is asymmetric.** One strong referral can outperform fifty cold applications, because it moves you past the filter that is hardest to pass.

Thai vocabulary for the process: สมัครงาน (apply), สัมภาษณ์ (interview), ข้อเสนอ or ออฟเฟอร์ (offer), เงินเดือน (salary), การเจรจาต่อรอง (negotiation).

## 2. Positioning: what problem do you solve, for whom?

Positioning is the answer to one sentence: **"I help [who] with [what problem], using [what evidence]."** If you cannot fill it, the market will fill it for you, usually with "generic candidate".

A good positioning statement is:

- **Specific about the problem**, not the job title: "I reduce checkout failures in high-traffic payment systems" beats "I am a backend developer".
- **Specific about the audience**: a hospital, a bank, a startup, a government agency. The same skills read differently to each.
- **Backed by evidence**: a number, a project, a result. Adjectives are claims; evidence is proof.

The loop note makes this a hard input: the user supplies a `Positioning.md` and the screening step scores every posting against it. That is the right order. **Positioning is not something the market hands you; it is the contract you write before you start applying.**

## 3. Evidence and signals

Employers are buying under uncertainty, and they read signals because they cannot observe your future performance. Economics has a name for this: **signalling** (Spence, 1973). A credential, a portfolio, a referral, and a work sample are all signals, and they differ in cost and reliability:

| Signal | What it proves | Cost to fake | Best used for |
|---|---|---|---|
| **Credential / degree** | You completed a program; some baseline | High, but slow | Passing formal filters |
| **Work sample / portfolio** | You can do the work | High: real work is hard to fake | Roles where output is inspectable |
| **Referral** | Someone trusts you enough to stake reputation | High | Getting past the first filter |
| **Interview performance** | You can think and communicate under pressure | Medium | Final selection |
| **Resume keywords (ATS)** | You match the posting's vocabulary | Low | Surviving automated screening |

The resume is not an autobiography. It is a **one-page argument** that you match the posting, with evidence in the top third. For large employers, the first reader is often software (an applicant tracking system), so use the posting's vocabulary, plain formatting, and reverse-chronological structure. This is not deception; it is translation into the reader's language.

## 4. Networks: weak ties and the myth of the hidden market

The best-established finding in the sociology of job search is Granovetter's **strength of weak ties** (1973). In his study of 282 professional, technical, and managerial job changers, personal contacts were a major source of new jobs, and the useful contact was surprisingly often a **weak tie**: an acquaintance, a former colleague, someone you met once. Close friends know the same opportunities you do; weak ties bridge to different information.

This explains why referrals work: they are **risk reduction for the employer**, not charity for you.

Now the myth. You will hear that "80% of jobs are in the hidden market". There is no reliable source for that number; it is folklore that survives because it flatters the teller. The honest version: many roles are filled through networks before or alongside public posting, especially senior ones, and referrals improve conversion. That is enough reason to build relationships, without inventing a statistic.

Practical network moves:

- **Informational conversations**, not job requests: ask about the work, the team, the problems. People help with questions more readily than with asks.
- **Give first**: introductions, useful reading, feedback. Reciprocity is the currency.
- **Maintain weak ties**: a short message every few months to former colleagues keeps the bridge alive.
- **Communities over cold outreach**: a shared professional community gives context and trust before the ask.

## 5. The math of rejection

A job search is a **low-base-rate, high-variance process**. Even a strong candidate gets rejected most of the time, because most applications are to roles where fit is uncertain and competition is real. The healthy frame:

- **Rejection is data, not identity.** Record what happened, at which filter, and why (if known). Patterns emerge after ten to twenty attempts, not after one.
- **Expected value beats hope.** If your conversion is 2%, you need about 50 applications for one offer; if referrals lift it to 10%, you need ten. Choose where to spend effort.
- **Do not spray and pray.** Mass applications optimize for volume and destroy positioning. A smaller number of targeted applications with referrals usually beats a large cold batch.
- **Protect the psyche.** The search is a project with a funnel, not a referendum on your worth. Schedule applications, then stop for the day; the loop's "designed exits" idea from [[07_job-hunting-as-loop-engineering]] applies to humans too.

## 6. The offer: negotiate, but not before

Negotiation is a separate skill with a small number of moves (details in [[05_money-and-the-price-of-work]]):

- **Know your BATNA**: your best alternative to a negotiated agreement (Fisher & Ury, 1981). A competing offer, a current job, or the willingness to walk is leverage.
- **Let them name a number first** when you can, and anchor with a range backed by market data.
- **Negotiate total compensation**: base, bonus, benefits, flexibility, learning budget, start date. Salary is only one line.
- **Negotiate after the offer, not before.** Before the offer, you are still being evaluated; after it, you are the chosen candidate, and the power balance shifts.

## 7. The loop: what to automate, what to keep human

The technical note [[07_job-hunting-as-loop-engineering]] is the implementation: a scheduled loop that fetches postings, deduplicates, screens against your positioning document, tailors a resume from a frozen fact vault, checks honesty, builds a PDF, verifies it exists, and stops at a human gate. Its design decisions are the right ones:

| Loop part | Automate? | Why |
|---|---|---|
| Fetching, dedup, filing | Yes | Deterministic, cheap, error-prone for humans |
| Screening against positioning | Yes, with human tuning | Model judgment, but the criteria are yours |
| Resume tailoring | Partly | Selection and emphasis can be automated; facts must be frozen |
| Honesty check | Yes | Every claim traceable to the fact vault |
| Applying, emailing, uploading | **Never** | The human gate is non-negotiable |
| Story, judgment, final choice | No | The part that makes you you |

The division of labour is the same principle as [[04_craft-and-mastery]]: automate the mechanical, keep the judgment. A loop that applies for you without a gate is not efficiency; it is a liability with a schedule.

## 8. A two-week search sprint

A concrete plan, sized for a real person with a life:

| Day | Action |
|---|---|
| 1 | Write the positioning sentence and a one-page evidence inventory |
| 2 | Rewrite the resume as a match argument; check it against two real postings |
| 3-4 | Build a target list: 20 companies, the role, the problem, one contact each |
| 5-6 | Send 10 informational messages; ask for a conversation, not a job |
| 7 | Run 5 tailored applications to the best-fit roles |
| 8-10 | Have 3-5 conversations; ask what problem the team is actually hiring for |
| 11 | Update positioning and resume based on what you heard |
| 12 | Run 5 more applications, with referrals where possible |
| 13 | Review the funnel: where did it leak? |
| 14 | Decide the next sprint: same plan, or change the target market |

The sprint is deliberately small. It produces **data** (conversion, objections, language) faster than it produces an offer, and the data is what makes the next sprint better.

## 9. Sources

- Bolles, R. N. (annual editions). *What Color Is Your Parachute?* Ten Speed Press. (The classic job-search manual; useful on positioning and self-inventory.)
- Fisher, R., & Ury, W. (1981). *Getting to Yes: Negotiating Agreement Without Giving In*. Houghton Mifflin.
- Granovetter, M. S. (1973). The strength of weak ties. *American Journal of Sociology, 78*(6), 1360-1380. https://doi.org/10.1086/225469
- Spence, M. (1973). Job market signaling. *The Quarterly Journal of Economics, 87*(3), 355-374.
- Your own implementation: [[07_job-hunting-as-loop-engineering]] (loop-engineering template with fetch, screen, tailor, verify, and a human gate).

## Knowledge connections

- [[01_why-humans-work]]: the job is a bundle of six functions; the search is how you choose which bundle to accept.
- [[02_domains-of-work]]: the maps that tell you what the role is called, which industry it sits in, and what it requires.
- [[05_money-and-the-price-of-work]]: the negotiation section in full.
- [[04_craft-and-mastery]]: the evidence you show in a search is built long before the search starts.
- [[07_job-hunting-as-loop-engineering]]: the automated implementation and its five design decisions.
- [[NOTE_15_ikigai-reason-for-being]]: the compass question that should come before the funnel.

## Key takeaways

- A job search is a funnel, not a verdict: track your conversion rates and fix the filter that is leaking.
- Positioning is the contract you write before applying: who you help, with what problem, backed by evidence.
- Employers read signals (credentials, portfolios, referrals, interviews); the resume is a one-page match argument, not an autobiography.
- Weak ties and referrals move you past the hardest filter; the "80% hidden job market" number is folklore without a source.
- Rejection is data at low base rates: expect many attempts, protect your psyche, and never spray and pray.
- Automate the mechanical parts (fetch, dedup, screen, tailor, verify), keep the human gate and the judgment; a loop that applies without you is a liability.
- A two-week sprint produces data faster than it produces an offer, and the data is the point.
