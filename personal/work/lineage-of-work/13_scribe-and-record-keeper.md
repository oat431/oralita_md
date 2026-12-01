---
tags: [work, lineage-of-work, scribe, clerical, accounting, computing, software-engineering]
---

# Scribe and Record-Keeper: From Clay Tablets to Software Engineers

> **Created:** 2026-12-01
> **Part of:** [[00_lineage-of-work-overview]] (the family-trees index): ancestor 13 of 13, works on **data**.
> **The question:** Where do clerks, accountants, programmers, and software engineers come from, and why is the software engineer's oldest ancestor the scribe rather than the engineer?

## TL;DR

The scribe is the ancestor of all work done in symbols. Writing itself was invented for administration: the earliest Mesopotamian tablets, from the late 4th millennium BCE, record administrative operations, and among them are lists of professions. From the scribe descend the **clerk** (whose name comes from *clericus*, cleric), the **bookkeeper** and the **accountant**, and the human **computer**, whose job title the machine later took. Through the human computer run the **programmer** and the **software engineer**.

Two moves drive this tree. **New tools** (writing, printing, the typewriter, punched cards, the electronic computer, the language model) each killed one branch and grew another. **Status climbs** (the chartered accountant in 1854, the software engineer from 1968) turned trades into professions. Today's newest leaves, the AI engineer, the forward deployed engineer, and the vibe coder, grow on the oldest branch of symbolic work.

## 1. The ancestor: a person who makes marks that others rely on

The scribe's work is to turn activity into durable symbols: who owes what, who did what, what the rule is. Nothing about that is specific to clay.

- **Mesopotamia.** Proto-cuneiform, the earliest writing (late 4th millennium BCE), was created to record administrative operations in the first cities. Among the earliest tablets are lists of professions and offices; one of them, the "Standard Professions List", became a standard school text for scribes across Syria and Mesopotamia.
- **Egypt.** *The Satire of the Trades*, a Middle Kingdom text, presents a scribe named Kheti advising his son Pepi to become a scribe, while mocking the drudgery of every other trade. It may be the oldest surviving career advice, and it is already a status argument: symbolic work is cleaner, safer, and closer to power.
- **Thailand.** Thai keeps two layers of the word: อาลักษณ์ (the royal scribe of the court) and เสมียน (the clerk).

What makes someone part of this family is not the medium but the relationship: the scribe's marks are **trusted by people who were not there**. Ledgers, contracts, census returns, and source code all share that property, and all descend from this line.

## 2. The family tree

```mermaid
flowchart TD
    S["SCRIBE<br/>writing for administration, c. 3200 BCE"] -->|"split"| CL["Clerk<br/>from Latin clericus"]
    S -->|"split"| BK["Bookkeeper"]
    S -->|"split: calculation; 'computer' recorded 1613"| HC["💀 Human computer"]
    S -->|"split: book copying"| CO["💀 Copyist<br/>declined after the printing press, c. 1440"]
    PRI["Priest and scholar<br/>(ancestor 12)"] -.->|"merge: writing entrusted to the clergy"| CL
    MER["Merchant<br/>(ancestor 10)"] -.->|"merge: double entry, 13th c."| BK
    CL -->|"new tool: typewriter, 1874"| TY["🧱 Typist<br/>absorbed into office work"]
    CL -->|"split"| AA["Secretary and administrative assistant"]
    BK -->|"status climb: royal charter, 1854"| CA["Chartered accountant"]
    CA -->|"split"| AU["Auditor, controller, CFO"]
    HC -->|"new tool: tabulators, 1890 census"| OP["Machine and computer operator"]
    OP -->|"split"| SA["System administrator"]
    HC -->|"new tool: ENIAC, 1945-46"| PR["Programmer"]
    PR -->|"status climb: NATO conference, 1968"| SE["Software engineer"]
    ENG["Engineering line<br/>(warrior and builder)"] -.->|"second parent"| SE
    CSC["Computer scientist<br/>(scholar line, 1962)"] -.->|"third parent"| SE
    SE -->|"merge: Google, 2003"| SRE["🧱 Site reliability engineer"]
    SA -.->|"merge"| SRE
    SE -->|"merge: DevOpsDays, 2009"| DO["🧱 DevOps engineer"]
    SA -.->|"merge"| DO
    SE -->|"merge: title coined 2008"| DS["🎓 Data scientist"]
    STA["Statistician<br/>(scholar and ruler lines)"] -.->|"merge"| DS
    SE -->|"new tool: language models"| AIE["🧱 AI engineer"]
    SE -->|"new tool: language models, 2023"| PE["💀 Prompt engineer"]
    SE -->|"split: work at the customer's site"| FDE["🔥 Forward deployed engineer"]
    MER -.->|"merge: solutions selling"| FDE
    PR -->|"new tool: code generation, 2025"| VC["🔥 Vibe coding<br/>a practice, not a job"]
```

## 3. The branches

### 3.1 The clerk: when writing belonged to the clergy

"Clerk" comes from the Latin *clericus*, "cleric" or "clergyman". In medieval courts, writing was entrusted to the clergy because most laymen could not read, so the scribe and the priest merged into one figure, and the word survived long after the clergy left the office. The office clerk, the secretary, and the administrative assistant all inherit the role.

A new tool reshaped the branch in the 19th century: Remington put the Sholes and Glidden typewriter on the market on 1 July 1874, and typing became a distinct job. The typist and the typing pool later dissolved into general office work as typing became everyone's skill: a clean case of absorption.

### 3.2 The bookkeeper and the accountant: the merchant's scribe

Double-entry bookkeeping was invented in the 13th century and used among northern Italian merchants, which is why this branch has a second parent in the merchant line. Luca Pacioli's *Summa de arithmetica* (Venice, 1494) contains the first published description of it. The status climb came later: accountants in Edinburgh organized in 1853, and their body received a Royal Charter in 1854, making it the world's first professional body of accountants and creating the title "chartered accountant". Auditors, controllers, and chief financial officers are its descendants.

### 3.3 The human computer: the job that gave the machine its name

"Computer" first meant a person: "one who computes", recorded in writing from 1613. For three centuries, calculation was a clerical trade: people working through tables for astronomy, navigation, engineering, and war.

New tools split the branch. Herman Hollerith's tabulating machines processed the 1890 US census, starting a line of machine operators that runs through computer operators to today's system administrators. Then the electronic computer arrived. The six people who set up problems on ENIAC (1945-46), Kay McNulty, Betty Jennings, Betty Snyder, Marlyn Wescoff, Fran Bilas, and Ruth Lichterman, were drafted from a corps of human computers, so the world's first professional programmers were women from a calculating trade. The human computer then died as an occupation, absorbed by the machine that took its name.

### 3.4 The programmer becomes a software engineer

In 1968 a NATO conference in Garmisch, Germany, adopted the then almost unknown phrase "software engineering" as its deliberately provocative title: programming, it argued, should be run like an engineering discipline. That is a status climb by renaming, and it worked: "software engineer" is now the standard title for the job.

The climb also attached two more parents. The **engineering line** (from the warrior and builder trees, through civil, mechanical, electrical, electronics, and computer engineering, whose first accredited US degree came in 1971) supplied methods and prestige. The **scholar line** supplied the science: Purdue split computer science out of its mathematics division in 1962. [[03_how-new-jobs-are-born]], Section 6, draws all three lines. This note keeps software engineering under the scribe because the daily work is still the scribe's: writing exact symbols that others, now machines, execute and trust.

### 3.5 The newest leaves

| Title | Born | How | Status |
|---|---|---|---|
| Site reliability engineer | Google, 2003 (Benjamin Treynor Sloss and a team of seven production engineers) | merge: software engineering applied to operations | 🧱 no official code of its own |
| DevOps engineer | first DevOpsDays, Ghent, 2009 | merge: developers and operations | 🧱 absorbed (O*NET returns Software Developers) |
| Data scientist | title attributed to DJ Patil and Jeff Hammerbacher, 2008 | merge: statistics and programming | 🎓 own US code since SOC 2018 (15-2051) |
| Prompt engineer | the hot AI job of 2023 | new tool: language models | 💀 as a title, "already obsolete" by 2025; the skill lives on |
| AI engineer | 2020s | new tool: language models | 🧱 absorbed, yet LinkedIn's fastest-growing US title for 2026 |
| Forward deployed engineer | popularized by Palantir; postings up more than 800% in 2025 | split, plus a merge with solutions selling | 🔥 not yet in the official maps |
| Vibe coder | coined by Andrej Karpathy, February 2025 | new tool: code generation | 🔥 a practice, not a job |

For how each of these was placed, see the decoder in [[03_how-new-jobs-are-born]], Section 7.

### 3.6 The loop: the scribe returns to the clinic

The scribe line keeps reappearing inside other trees. In the electronic health record era, physicians handed documentation to **medical scribes**, who follow a doctor through the working day and chart each patient encounter in the record. Now automated "AI scribes", running in the background on the clinician's device, are taking over that work. A new tool created the branch, and a newer tool is absorbing it, within one generation. See [[07_healer]].

## 4. The moves in this tree

| Move | Cases in this tree |
|---|---|
| **New tool** | writing (c. 3200 BCE), the printing press (c. 1440: the long decline of the copyist), the typewriter (1874), the tabulator (1890), ENIAC (1945-46), language models (2020s) |
| **Status climb** | bookkeeper to chartered accountant (1854); programmer to software engineer (from 1968) |
| **Merge** | scribe and cleric (the clerk); merchant and scribe (the bookkeeper); developers and operations (SRE 2003, DevOps 2009); statistics and programming (data scientist, 2008) |
| **Split** | clerk, bookkeeper, and computer from the scribe; system administrators from machine operators |
| **Death or absorption** | the copyist, the human computer, the typing pool, the prompt engineer title; the medical scribe, now in progress |

The pattern: this is the tree most exposed to new tools, because its raw material, symbols, is exactly what each new tool processes. Every tool that reads or writes symbols faster kills one branch and grows another. The surviving branches are the ones that moved up to judgement: deciding what the records mean, what the system should do, and who can trust it.

## 5. Habitat: where the scribe's descendants work (ISIC Rev.4)

| ISIC Rev.4 | Division | Descendants found there |
|---|---|---|
| N | 82: Office administrative, office support and other business support activities | clerks, administrative assistants, data entry staff |
| M | 69: Legal and accounting activities | accountants, auditors, bookkeepers |
| K | 64-66: Financial and insurance activities | accountants, analysts, back-office clerks, in-house engineers |
| J | 62: Computer programming, consultancy and related activities; 63: Information service activities | programmers, software engineers, data professionals |
| O | 84: Public administration and defence | the civil service: the state's scribes |

Two habitat facts are worth noticing. First, software work sits in J only when the employer is a software company: the same engineer at a bank sits in K, which is the occupation-versus-industry lesson of [[02_domains-of-work]]. Second, J itself is new. ISIC created it in Rev.4 (2008), moving computer services out of business services, and Rev.5 has already split it. The habitat map is being redrawn around this family.

## 6. Knowledge bridge

The scribe family draws on more knowledge domains than its "clerical" image suggests:

- [[17_language-and-linguistics]]: writing systems, documents, and formal languages.
- [[01_mathematics]]: calculation, from accounts to algorithms.
- [[09_computing-and-ict]]: the domain where the newest branches live.
- [[11_economics]] and [[25_business-and-management]]: what the accounts are for.
- [[23_law]]: contracts, records, and the evidential weight of a document.

## 7. Seams with other trees

- **Priest and scholar (12):** the clerk was a cleric; computer science split from mathematics.
- **Merchant (10):** double-entry bookkeeping came from merchants' needs, and the forward deployed engineer borrows the merchant's solution selling.
- **Ruler and steward (11):** bureaucracy is the scribe working for the state.
- **Healer:** the medical scribe, and the documentation half of medicine ([[07_healer]]).
- **Warrior and builder (06, 04):** the engineering parent of software engineering.
- **Performer and artist (09):** writers and journalists stand between the scribe and the storyteller.

## 8. How people enter it

> Status: STUB. The full treatment waits for a future note on entry paths across the families.

The entry path has always been a school of symbols. Scribes trained by copying standard lists, the professions list among them; clerks learned on the job; accountants trained as apprentices before professional examinations; programmers came first from human computing, then from degrees, bootcamps, and self-taught portfolios. The constant is a long drill in precision, because this family's product is a record that strangers must be able to trust.

## Sources

- Case Western Reserve University. (n.d.). History, Computer and Data Sciences. https://case.edu/engineering/computer-data-sciences/about/history
- Davenport, T. H., & Patil, D. J. (2012). Data scientist: The sexiest job of the 21st century. *Harvard Business Review*.
- Financial Times. (2025, November). The new hot job in AI: forward-deployed engineers. https://www.ft.com/content/91002071-7874-4cb7-9245-08ca0571c408
- LinkedIn News. (2026, January 7). LinkedIn Jobs on the Rise 2026: The 25 fastest-growing roles in the U.S. https://www.linkedin.com/pulse/linkedin-jobs-rise-2026-25-fastest-growing-roles-us-linkedin-news-dlb1c
- Pacioli, L. (1494). *Summa de arithmetica, geometria, proportioni et proportionalita*. Venice: Paganino Paganini.
- Purdue University, Department of Computer Science. (n.d.). History of the department. https://www.cs.purdue.edu/history/index.html
- Randell, B. (n.d.). The 1968/69 NATO Software Engineering Reports. Newcastle University. http://homepages.cs.ncl.ac.uk/brian.randell/NATO/NATOReports/
- United Nations Statistics Division. (2008). *ISIC Rev.4*. https://unstats.un.org/unsd/publication/seriesm/seriesm_4rev4e.pdf
- Wall Street Journal. (2025, April 25). Prompt engineer, the hottest AI job of 2023, is already obsolete. https://www.wsj.com/articles/the-hottest-ai-job-of-2023-is-already-obsolete-1961b054
- Wikipedia articles, accessed 2026-12-01: Clerk; Computer (occupation); Data science; DevOps; ENIAC; Herman Hollerith; Institute of Chartered Accountants of Scotland; Medical scribe; Printing press; Proto-cuneiform; Sholes and Glidden typewriter; Site reliability engineering; Summa de arithmetica; Tell Brak; The Satire of the Trades.

## Knowledge connections

- [[00_lineage-of-work-overview]]: the family-trees index and the legend used here.
- [[03_how-new-jobs-are-born]]: the five moves, the three-parent diagram of software engineering, and the title decoder.
- [[07_healer]]: the companion tree, driven by status climbs rather than tools, and home of the medical scribe.
- [[02_domains-of-work]]: the snapshot maps where the scribe's descendants sit today (ISCO group 4 clerks, group 2 professionals).
- [[09_computing-and-ict]]: the knowledge domain of the newest branches.
- [[02_ai-buzzword-map-2026]]: vibe coding and the rest of the AI vocabulary behind the newest leaves.

## Key takeaways

- The scribe is the ancestor of symbolic work; writing itself was invented for administration, and the first texts include lists of jobs.
- Clerk comes from cleric, the bookkeeper from the merchant's needs, and the programmer from the human computer: three branches, three second parents.
- Software engineering sits under the scribe because its daily work is the scribe's; engineering and mathematics are its other parents.
- New tools drive this tree: each one that processes symbols faster kills a branch (copyist, human computer, typist) and grows another.
- Status climbs turn the survivors into professions: the chartered accountant (1854) and the software engineer (from 1968).
- Today's buzzwords (AI engineer, FDE, vibe coder) are the newest leaves on the oldest branch; the medical scribe shows the same cycle running inside another tree.
