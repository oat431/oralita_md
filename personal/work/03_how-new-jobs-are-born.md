---
tags: [work, career, new-work, occupations, job-titles, lineage, labor-market]
---

# How New Jobs Are Born, and How to Place Any New Title

> **Created:** 2026-12-01
> **Why this note exists:** [[02_domains-of-work]] mapped the kinds of work as they stand today. But the list will not hold still: three years ago almost nobody hired a "vibe coder" or a "forward deployed engineer". If new jobs are invented every year, is there any stable map at all? And when a new title appears, where does it belong?
> **Part of:** [[00_work-overview]] (the work series). The concrete layer is the family-trees folder: [[00_lineage-of-work-overview]].
> **Builds on:** [[02_domains-of-work]] (the snapshot maps), [[07_kinds-of-knowledge]] (the count belongs to the map), [[01_why-humans-work]] (the needs underneath every job).

## TL;DR

New jobs really are born all the time: roughly **60% of US employment in 2018 was in job titles that did not exist in 1940** (Autor et al., 2024). But almost none of them come from nowhere. A new job is an old job that **split**, two old jobs that **merged**, an old job rebuilt around a **new tool**, or an old job that **climbed in status** and renamed itself. The losers **die** or are **absorbed**. Those five moves are enough to trace almost any title back to its ancestors, which is what [[00_lineage-of-work-overview]] does, one family tree at a time.

The second idea: work changes at different speeds. **Titles** change in months, **occupations** in about a decade (the official lists are revised on roughly that cycle), **families of work** over generations, and the **needs** work serves almost never. A buzzword is a fast-layer event on top of slow-layer work. So the useful question is never "is this a new job?" but "**which old work is this, rearranged how?**"

## 1. The evidence: new work is constant, not exceptional

The best measurement comes from David Autor and colleagues ("New Frontiers", *Quarterly Journal of Economics*, 2024). They built a database of new job titles spanning eight decades, linked it to US census microdata and to patents, and asked three questions: what is new work, where does it come from, and what does it do to the demand for labour?

What they found:

- **Most of today's work is new work.** The majority of current employment is in job specialties introduced after 1940: roughly 60% of employment in 2018 was in titles that did not exist in 1940.
- **New work follows innovations that augment people, and demand that grows.** New titles emerge where technology complements what an occupation produces, and where demand for that occupation rises. Innovations that automate tasks, or shrink demand, slow new work down. The authors show these effects are causal, not just correlations.
- **The birthplace moved.** From 1940 to 1980, new work appeared mostly in middle-paid production and clerical occupations. Since 1980 it has appeared mostly in high-paid professional work and, secondarily, in low-paid services.
- **The balance is getting harder.** Over the last four decades, the demand-eroding effect of automation has intensified, while the demand-raising effect of augmentation has not.

Two cautions. The data are American, and a "new title" includes small specialties (a new kind of technician counts). Neither weakens the main point: the labour market is not a fixed list with occasional additions. It rewrites itself continuously, mostly at the level of titles and specialties.

## 2. The five moves: how a job is born, and how it dies

If new jobs are constant, they need a mechanism. In documented job histories, almost every birth is one of four moves, plus one way out:

| Move | What happens | Documented example |
|---|---|---|
| **Split** | One job divides into specialties as the work grows | Civil engineers named themselves apart from military engineers (Smeaton's society, 1771); mechanical engineers formed their own institution (1847) |
| **Merge** | Two jobs fuse into one | Developers and operations staff became DevOps (first DevOpsDays, Ghent, 2009); statistics plus programming became "data scientist" (title attributed to DJ Patil and Jeff Hammerbacher, 2008) |
| **New tool** | A technology needs people to build, run, or read it | ENIAC (1945-46) turned human computers into programmers; X-rays (1895) created radiology |
| **Status climb** | A trade professionalizes and often renames itself | Surgeons left the barbers' company in 1745; "software engineering" was chosen in 1968 as a deliberately provocative title, to pull programming towards engineering |
| **Death or absorption** | The job disappears, or folds into another | The human "computer" was replaced by the machine that took its name; the "prompt engineer" title faded within about two years while the skill moved into other jobs |

Three classic thinkers stand behind this table:

- **Adam Smith** (*The Wealth of Nations*, 1776) explained the split: dividing work into narrower tasks multiplies output, so markets keep dividing it.
- **Émile Durkheim** (*The Division of Labour in Society*, 1893) explained why splitting accelerates: as societies grow denser, specialization is how people avoid competing for the same work.
- **Andrew Abbott** (*The System of Professions*, 1988) explained the status climbs and the deaths. Occupations compete for **jurisdiction**, the recognized right to do a kind of task. When one occupation wins, loses, or abandons a jurisdiction, its neighbours expand, retreat, or split in response. The system moves as a whole.

Abbott's insight is why a family tree is the right picture. A job is rarely born alone: it is carved out of a neighbour's territory, or fills a gap a neighbour left. It is also why most of the trees are really networks: many jobs have two parents.

## 3. The speed problem: pace layers

Stewart Brand's "pace layering" (*The Clock of the Long Now*, 1999) describes civilization as layers that change at different speeds: fashion fastest, then commerce, infrastructure, governance, culture, and nature slowest. The fast layers experiment; the slow layers remember. Work has the same structure:

| Layer | Changes every | Example | Who keeps the map |
|---|---|---|---|
| **Needs** | millennia | income, structure, belonging, status, purpose | psychology: [[01_why-humans-work]] |
| **Families of work** | generations | the healer line, the scribe line | history: [[00_lineage-of-work-overview]] |
| **Occupations** | about a decade | software developers, registered nurses | official lists: ISCO, SOC, O*NET, ESCO ([[02_domains-of-work]]) |
| **Tasks and skills** | years | "integrate software inside a customer's systems" | skills lists: O*NET work activities, ESCO skills |
| **Titles** | months | vibe coder, forward deployed engineer | job boards and the news; nobody official |

The rule this gives the vault: **notes for the slow layers, examples for the fast ones.** A buzzword appears as a leaf on a family tree, marked with its status. It earns more space only if it survives.

## 4. A title's life cycle, tested live

The [[02_ai-buzzword-map-2026]] note gives the life cycle of AI vocabulary: coin, hype, overuse, cool, then standardize or die. Job titles follow a similar path, with three possible endings:

```mermaid
flowchart LR
    C["Coined"] --> H["Hype"]
    H --> G["🎓 Graduates<br/>gets its own official code"]
    H --> A["🧱 Absorbed<br/>filed under a parent occupation"]
    H --> D["💀 Dies<br/>the title disappears"]
```

You can watch the endings in official data. On 2026-12-01, each title below was typed into the keyword search of O*NET OnLine, the US Department of Labor's occupation database (1,016 occupations):

| Title | O*NET's top results | Ending so far |
|---|---|---|
| data scientist | #1 Data Scientists (15-2051) | 🎓 graduated: coined around 2008, own code since SOC 2018 |
| DevOps engineer | #1 Nuclear Engineers, #2 Software Developers | 🧱 absorbed into software developers |
| AI engineer | #1 Computer and Information Research Scientists | 🧱 absorbed, although LinkedIn ranked it the fastest-growing US title for 2026 |
| prompt engineer | Entertainers and Performers, gambling supervisors; first IT job at #46 | 💀 dying as a title: "already obsolete" (WSJ, 2025) |
| vibe coder | #1 Medical Records Specialists (medical "coders"), #2 Computer Programmers | 🔥 too new: "vibe coding" was coined in February 2025 |
| forward deployed engineer | Command and Control Center Officers, Freight Forwarders, Infantry | 🔥 too new: the map reads "forward deployed" as military |

The search matches keywords literally, so a nonsense answer is itself the finding: the official map has not absorbed the title yet. Data scientist shows the slow route to graduation: from coinage (2008) to a "sexiest job" headline (2012) to its own government code (2018) took a decade.

## 5. How the official maps catch up

Official classifications are snapshots, revised on long cycles:

| Map | Current edition | Next step |
|---|---|---|
| **SOC** (US occupations) | 2018 | the 2028 revision is underway; public comment opened in 2024 |
| **ISCO** (international occupations) | ISCO-08 | revision underway at the ILO; target: "ISCO-28", for adoption at the 22nd International Conference of Labour Statisticians in 2028 |
| **ISIC** (international industries) | Rev.4 (2008) | Rev.5 endorsed by the UN Statistical Commission in March 2023 |
| **O*NET** (US skills detail) | O*NET-SOC 2019 taxonomy: 1,016 titles | updated continuously, inside the SOC frame |
| **ESCO** (EU occupations and skills) | v1.2 (May 2024): 3,039 occupations, 13,939 skills | minor releases since (v1.2.1, December 2025) |

Two consequences:

1. **The lag is years to a decade.** A title born today will not get an official code before the next revision cycle, if ever.
2. **The only lineage the official maps keep is in their correspondence tables**, the crosswalks from old codes to new ones. Read them as fossil records. ISIC Rev.4 assembled a brand-new section J (Information and communication) from publishing (taken out of manufacturing), telecommunications (out of transport), computer services (out of business services), and film and broadcasting (out of recreational and cultural services). Rev.5 has already split J in two. The industry map shows the same moves as the job map: merge, then split.

## 6. Degree lineage is not job lineage

A common way to trace a job is through university degrees: software engineering comes from computer engineering, which comes from electrical engineering. In Thailand that chain feels like the whole story, because computer engineering sits inside the Faculty of Engineering (คณะวิศวกรรมศาสตร์). It is a true chain, but it is the family tree of the **degree**. The **job** has three parents (the engineering line below is simplified: each branch also had other parents, such as physics for electrical engineering):

```mermaid
flowchart TD
    W["Military engineer<br/>(warrior line)"] -->|"split, 18th c.: 'civil' vs military; Smeaton's society 1771"| CE["Civil engineer"]
    CE -->|"split, 1847: own institution"| ME["Mechanical engineer"]
    ME -->|"new tool: electric power and telegraph; AIEE 1884"| EE["Electrical engineer"]
    EE -->|"new tool: radio; IRE 1912"| EL["Electronics engineer"]
    EL -->|"split: first accredited degree, 1971"| CPE["Computer engineer"]
    S["Scribe and clerk<br/>(scribe line)"] -->|"split: calculation; 'computer' recorded 1613"| HC["💀 Human computer"]
    HC -->|"new tool: ENIAC, 1945-46"| PR["Programmer"]
    SC["Mathematician<br/>(scholar line)"] -->|"split: Purdue, 1962"| CS["Computer scientist"]
    PR -->|"status climb: NATO conference, 1968"| SE["Software engineer"]
    CPE -.->|"second parent"| SE
    CS -.->|"third parent"| SE
```

- **The engineering line** (the degree's line) gave software engineering its title, its methods, and its status. In 1968 a NATO conference adopted "software engineering", then an almost unknown phrase, as its deliberately provocative title: programming, it argued, should be run like an engineering discipline.
- **The job line** gave it the work itself. "Computer" was a job title for people who calculated, recorded in writing from 1613. The six people who first set up problems on ENIAC (1945-46) were drafted from a corps of human computers, which made the world's first professional programmers women from a calculating trade.
- **The theory line** gave it its science: Purdue split computer science out of its mathematics division in 1962, creating the first computer science department in the US.

This is why the family trees keep software engineering under the **scribe** ([[13_scribe-and-record-keeper]]): the daily work is writing precise symbols that others execute and trust. The engineering and scholar lines are its other parents. A degree tells you where the teaching lives; a job lineage tells you where the work came from.

## 7. The decoder: placing any new title

When a new title appears, ask five questions, then name its kind:

1. **Tasks:** what does this person do on an ordinary Tuesday? Use verbs, not nouns.
2. **Parent occupation:** which existing occupation already does most of those tasks? Give its official code if it has one.
3. **What is genuinely new:** a tool, a context, or a new combination of old tasks?
4. **Knowledge:** which of the 25 knowledge domains ([[00_domain-of-knowledge-overview]]) does it draw on?
5. **Life stage:** coined, hype, graduated, absorbed, or dying?

Then the question that removes most hype: **is it a new occupation, a specialization, a practice, or a rename?** New occupations are rare. Most titles are specializations of an old job, ways of working that spread across many jobs, or old jobs with new names.

Two worked examples:

| Question | Forward deployed engineer | Vibe coder |
|---|---|---|
| Tasks | build and integrate software inside a customer's systems; turn field problems into product changes | describe intent to an AI model, accept and iterate its code, ship prototypes |
| Parent occupation | software developer, plus tasks from sales and solutions engineering | programmer; often not a developer at all |
| What is new | the context: AI products that only work after per-customer integration | the tool: code generation by large language models |
| Knowledge | [[09_computing-and-ict]], [[25_business-and-management]] | [[09_computing-and-ict]], [[17_language-and-linguistics]] |
| Life stage | hype: monthly postings up more than 800% between January and September 2025 (Indeed data, via the Financial Times) | coined by Andrej Karpathy in February 2025; Collins Word of the Year 2025 |
| Kind | **specialization** of the software developer, popularized by Palantir | **practice**, not a job: a way of working that spreads across many roles |

## 8. What this means for a working life

- **Invest in the slow layers.** Tasks, skills, and the family of work outlive any title. A title is a label on a bundle; learn the bundle.
- **Read a hot title as a demand signal, not an identity.** It says which tasks are scarce right now. Ask which of those tasks you can already do.
- **Expect hybrids.** Many new jobs are merges, so a second family of skill (customer-facing work, a business domain, data) is the cheapest hedge against your own title fading.
- **Be careful with titles built on one tool.** When the tool becomes normal, the title is usually absorbed: "prompt engineer" lasted about two years as a headline job.
- **Use both names.** The hot title helps people find you; the parent occupation tells them what you can be trusted with.

## 9. Sources

- Abbott, A. (1988). *The System of Professions: An Essay on the Division of Expert Labor*. University of Chicago Press. https://press.uchicago.edu/ucp/books/book/chicago/S/bo5965590.html
- Autor, D., Chin, C., Salomons, A., & Seegmiller, B. (2024). New frontiers: The origins and content of new work, 1940-2018. *The Quarterly Journal of Economics, 139*(3), 1399. https://academic.oup.com/qje/article-abstract/139/3/1399/7630187 (working paper: NBER w30389, 2022, https://www.nber.org/papers/w30389)
- BBC News. (2025, November 6). 'Vibe coding' named word of the year by Collins Dictionary. https://www.bbc.com/news/articles/cpd2y053nleo
- Brand, S. (1999). *The Clock of the Long Now*. Basic Books. See also Brand, S. (2018). Pace layering: How complex systems learn and keep learning. *Journal of Design and Science*. https://jods.mitpress.mit.edu/pub/issue3-brand
- Case Western Reserve University. (n.d.). History, Computer and Data Sciences (1971: first accredited computer engineering program in the US). https://case.edu/engineering/computer-data-sciences/about/history
- Davenport, T. H., & Patil, D. J. (2012). Data scientist: The sexiest job of the 21st century. *Harvard Business Review*.
- Durkheim, É. (1893). *The Division of Labour in Society*.
- European Commission. (2024). ESCO v1.2. https://esco.ec.europa.eu/en/about-esco/escopedia/escopedia/esco-v12
- Financial Times. (2025, November). The new hot job in AI: forward-deployed engineers. https://www.ft.com/content/91002071-7874-4cb7-9245-08ca0571c408
- International Labour Organization. (2022). Revision of the International Standard Classification of Occupations (ISCO-08). UN Expert Group on International Statistical Classifications. https://unstats.un.org/unsd/classifications/Meetings/UNCEISC2022/UNCEISC_2022_meeting_Session_7b3_ISCO-08_Revision.pdf
- LinkedIn News. (2026, January 7). LinkedIn Jobs on the Rise 2026: The 25 fastest-growing roles in the U.S. https://www.linkedin.com/pulse/linkedin-jobs-rise-2026-25-fastest-growing-roles-us-linkedin-news-dlb1c
- O*NET Resource Center. (n.d.). O*NET-SOC taxonomy (1,016 occupational titles). https://www.onetcenter.org/taxonomy.html. Keyword searches run on O*NET OnLine, 2026-12-01: https://www.onetonline.org/
- Purdue University, Department of Computer Science. (n.d.). History of the department. https://www.cs.purdue.edu/history/index.html
- Randell, B. (n.d.). The 1968/69 NATO Software Engineering Reports. Newcastle University. http://homepages.cs.ncl.ac.uk/brian.randell/NATO/NATOReports/
- Smith, A. (1776). *An Inquiry into the Nature and Causes of the Wealth of Nations*, Book I, chapter 1.
- United Nations Statistics Division. (2008). *International Standard Industrial Classification of All Economic Activities (ISIC), Revision 4*. https://unstats.un.org/unsd/publication/seriesm/seriesm_4rev4e.pdf
- United Nations Statistics Division. (2024). *ISIC Revision 5: Introduction*. https://unstats.un.org/unsd/classifications/Econ/Download/In%20Text/ISIC5_Intro_11Mar2024.pdf
- US Bureau of Labor Statistics. (n.d.). 2028 SOC revision. https://www.bls.gov/soc/2028/2028_soc_revision.htm
- Wall Street Journal. (2025, April 25). Prompt engineer, the hottest AI job of 2023, is already obsolete. https://www.wsj.com/articles/the-hottest-ai-job-of-2023-is-already-obsolete-1961b054
- Wikipedia articles, accessed 2026-12-01: Civil engineering; Computer (occupation); Data science; DevOps; Institution of Mechanical Engineers.

## Knowledge connections

- [[02_domains-of-work]]: the snapshot maps; this note adds time to them.
- [[00_lineage-of-work-overview]]: the concrete layer: thirteen family trees drawn with the five moves.
- [[13_scribe-and-record-keeper]]: the full tree behind the software engineer example.
- [[07_healer]]: the tree where status climbs dominate (barber-surgeons, apothecaries, nurses).
- [[07_kinds-of-knowledge]]: the count belongs to the map; here, the title belongs to the layer.
- [[01_why-humans-work]]: the slowest layer, the needs every job bundles.
- [[02_ai-buzzword-map-2026]]: the life cycle of AI vocabulary; this note applies it to job titles.

## Key takeaways

- New work is constant: roughly 60% of US employment in 2018 was in titles that did not exist in 1940 (Autor et al., 2024), and it grows where innovation augments people and demand rises.
- Almost every new job comes from five moves: split, merge, new tool, status climb, and the exit, death or absorption.
- Work changes at different speeds: titles in months, occupations in a decade, families in generations, needs almost never. Buzzwords live on the fastest layer.
- Official maps lag by years to a decade (SOC 2028, ISCO-28, ISIC Rev.5); their correspondence tables are the only lineage they keep.
- Degree lineage is not job lineage: software engineering has three parents (engineering, the scribe's calculating trade, and mathematics), and its daily work descends from the scribe.
- To place any new title: tasks, parent, what is new, knowledge, life stage; then ask whether it is an occupation, a specialization, a practice, or a rename.
