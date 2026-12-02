---
tags: [work, lineage-of-work, overview, index, occupations, isic, classification]
---

# Lineage of Work: The Family Trees Index

> **Created:** 2026-12-01
> **Parent:** [[02_domains-of-work]] (the snapshot maps) and [[03_how-new-jobs-are-born]] (the five moves that make new jobs).
> **What this is:** thirteen ancestral kinds of work, each the root of a family tree that runs down to today's job titles, buzzwords included. The official classifications describe work as it is now; this folder describes where each job came from. ISIC Rev.4 supplies the habitat: the industries where each family works today.

## How to use this folder

- **Start here, then pick an ancestor.** The forest table below shows every ancestor, what its work acts on, some of its descendants, where they work (ISIC), and which knowledge domains feed them.
- **Each ancestor note has the same shape:** the ancestor, the family tree, the branches one by one, the moves that shaped the tree, its ISIC habitat, its knowledge bridge, its seams with other trees, and a stub for how people enter it.
- **Status: complete.** All thirteen trees are written; every row below links to its note.
- **Reading order:** 01 to 13 runs from work on **things**, through work on **people**, to work on **data**. Any entry point works.

## Why ancestors, and why thirteen

This folder applies the lesson of [[07_kinds-of-knowledge]]: the count belongs to the map. There is no true number of ancestral occupations, only more or less useful cuts.

The cut used here: **an ancestor is a kind of work that already existed when writing began, and that later jobs demonstrably descend from.** There is direct evidence that such a layer existed. The earliest writing, proto-cuneiform from late-4th-millennium BCE Mesopotamia, was invented to record administrative operations, and among the first texts are **lists of professions and offices** that reveal a social hierarchy. One of them, the "Standard Professions List" (known to specialists as Lu2 A), is a hierarchical list that starts with high office holders, then officials and priests. It became a standard text for educated scribes, part of the schooling taught across Syria and Mesopotamia in the 3rd millennium BCE. Scribes learned their craft partly by copying a list of jobs.

Thirteen is a resolution choice: coarse enough to hold in your head, fine enough that each tree stays readable. Merge the warrior into the ruler and you have twelve; split the maker into smith, potter, and weaver and you have fifteen. None of those is wrong.

The "works on" column borrows an idea from the US Dictionary of Occupational Titles (published from 1938 until O*NET replaced it): every job relates in some degree to **data, people, and things**. Each ancestor is tagged with the relation that dominates.

## The legend

Edges follow the five moves from [[03_how-new-jobs-are-born]]:

| Move | Meaning | How the trees draw it |
|---|---|---|
| split | one job divides into specialties | solid arrow labelled "split" |
| merge | two jobs fuse | dotted arrow from the second parent |
| new tool | a technology creates a job to build, run, or read it | solid arrow labelled "new tool" |
| status climb | a trade professionalizes, often with a new name | solid arrow labelled "status climb" |
| death or absorption | the job disappears or folds into another | the node is marked 💀 or 🧱 |

Marks on today's titles: 🎓 **graduated** (has its own official occupation code), 🧱 **absorbed** (filed under a parent occupation), 🔥 **hype** (not yet in the official maps), 💀 **dead**. Dates come from documented events: a guild charter, a professional body, a first school, a first recorded use of a title. "c." marks an approximate date.

## The forest: thirteen ancestors and their habitats

ISIC Rev.4 section letters are listed in [[02_domains-of-work]], Section 3.2; numbers in parentheses are ISIC divisions.

| # | Ancestor | Works on | Some descendants today | ISIC Rev.4 habitat | Knowledge bridge | Note |
|---|---|---|---|---|---|---|
| 01 | Grower and herder | things | farmer, agronomist, veterinarian, food technologist | A, M (75), C (10) | [[07_agriculture-and-veterinary]], [[04_life-sciences]] | ✅ [[01_grower-and-herder]] |
| 02 | Hunter, fisher and gatherer | things | fisher, forester, miner, park ranger | A, B | [[05_earth-and-space-sciences]], [[04_life-sciences]] | ✅ [[02_hunter-fisher-and-gatherer]] |
| 03 | Maker: smith, potter, weaver | things | machinist, mechanic, mechanical engineer, industrial designer | C, G (45), M (74) | [[08_engineering-and-technology]], [[03_chemistry]] | ✅ [[03_maker]] |
| 04 | Builder: mason, carpenter | things | architect, civil engineer, surveyor, construction manager | F, M (71) | [[08_engineering-and-technology]], [[02_physics]] | ✅ [[04_builder]] |
| 05 | Carrier: porter, sailor, messenger | things | driver, pilot, sailor, courier, logistics manager | H | [[15_geography]], [[08_engineering-and-technology]] | ✅ [[05_carrier]] |
| 06 | Warrior and guard | people | soldier, police officer, firefighter, security guard | O (84), N (80) | [[13_political-science]], [[23_law]] | ✅ [[06_warrior-and-guard]] |
| 07 | Healer | people | physician, surgeon, pharmacist, nurse, dentist | Q, G (47), C (21) | [[06_medicine-and-health]], [[04_life-sciences]] | ✅ [[07_healer]] |
| 08 | Carer and servant | people | cook, nanny, cleaner, barber, hotel worker, social worker | I, T, S (96), Q (87, 88) | [[24_education]], [[12_sociology-and-demography]] | ✅ [[08_carer-and-servant]] |
| 09 | Performer and artist | people | actor, musician, writer, streamer, designer | R, J (58-60), M (74) | [[19_the-arts]], [[18_literature]] | ✅ [[09_performer-and-artist]] |
| 10 | Merchant | people and data | retailer, banker, marketer, salesperson | G, K, M (73) | [[11_economics]], [[25_business-and-management]] | ✅ [[10_merchant]] |
| 11 | Ruler and steward | people and data | manager, civil servant, diplomat, judge | O, M (70) | [[13_political-science]], [[23_law]] | ✅ [[11_ruler-and-steward]] |
| 12 | Priest and scholar | data | cleric, teacher, professor, scientist | S (94), P, M (72) | [[22_religion-and-theology]], [[20_philosophy]] | ✅ [[12_priest-and-scholar]] |
| 13 | Scribe and record-keeper | data | clerk, accountant, programmer, software engineer | N (82), M (69), K, J (62, 63) | [[09_computing-and-ict]], [[01_mathematics]] | ✅ [[13_scribe-and-record-keeper]] |

Read the table both ways. Across a row: one family, scattered over several industries. Down the habitat column: ISIC's worldview, where most sections host several families at once. A hospital (Q) employs healers, carers, scribes, and stewards; a bank (K) employs merchants and scribes. That scatter is the occupation-versus-industry lesson of [[02_domains-of-work]] made visible.

## The forest at a glance

```mermaid
flowchart LR
    T["THINGS"] --- A01["01 Grower and herder"]
    T --- A02["02 Hunter, fisher, gatherer"]
    T --- A03["03 Maker"]
    T --- A04["04 Builder"]
    T --- A05["05 Carrier"]
    P["PEOPLE"] --- A06["06 Warrior and guard"]
    P --- A07["07 Healer"]
    P --- A08["08 Carer and servant"]
    P --- A09["09 Performer and artist"]
    P --- A10["10 Merchant"]
    P --- A11["11 Ruler and steward"]
    D["DATA"] --- A10
    D --- A11
    D --- A12["12 Priest and scholar"]
    D --- A13["13 Scribe and record-keeper"]
    A12 -.->|"clerk = cleric"| A13
    A10 -.->|"double-entry bookkeeping"| A13
    A08 -.->|"nursing"| A07
    A10 -.->|"apothecaries in the Grocers' Company"| A07
    A06 -.->|"military engineering"| A04
```

The dotted lines are a few of the cross-tree marriages; each ancestor note lists its own.

## Seams worth watching

- **Hybrids are the rule.** Software engineers descend from scribes, engineers, and scholars; nurses from healers and carers; pharmacists from healers and merchants (London's apothecaries sat inside the Grocers' Company until 1617); engineers from warriors and builders (the term "civil engineering" was coined in the 18th century to set civilian engineering apart from military engineering).
- **The priest line seeded the data trades.** "Clerk" comes from the Latin *clericus*, cleric, because medieval courts entrusted writing to the clergy; Europe's first medieval medical school, at Salerno, began in a monastery dispensary.
- **New tools act hardest on the data end.** Writing, printing, the typewriter, punched cards, the computer, and the language model each rebuilt the scribe tree, while the healer tree changed mostly by status climbs. Compare [[13_scribe-and-record-keeper]] with [[07_healer]].
- **The care line is the least visible.** Much of the carer's work is unpaid and outside every map ([[02_domains-of-work]], Section 7), so its tree will be the hardest to document.
- **Some descendants live in odd habitats.** Animal healers (veterinarians) sit in ISIC M, professional services; human healers sit in Q, health. The same craft, two habitats.

## The fossil record: ISIC's own family tree

ISIC is the habitat map here, and it has a lineage of its own. The UN has revised it repeatedly: Rev.1 (1958), Rev.2 (1968), Rev.3 (1989), Rev.3.1 (2002), Rev.4 (2008), and Rev.5 (endorsed March 2023). Thailand's TSIC 2009 (การจัดประเภทมาตรฐานอุตสาหกรรมประเทศไทย ปี 2552) is built on Rev.4, which is why this folder uses Rev.4.

The revisions show the same moves as the job trees. Rev.4 **merged** pieces of four older sections into a brand-new section J, Information and communication: publishing (out of manufacturing), telecommunications (out of transport), computer services (out of business services), and film and broadcasting (out of recreational and cultural services). Rev.5 then **split** J in two. When an industry map has to be redrawn, the territory has moved: J is where the scribe, performer, and carrier trees grew into each other.

## How a tree was built (the rules used for all thirteen)

1. **Start from the ancestor's earliest documented form:** a written record, a law, an inventory of professions.
2. **Date edges with events, not impressions:** a guild charter, a professional body, a first school, a first recorded use of a title, an official classification change.
3. **Label every edge with one of the five moves**, and draw a second parent as a dotted edge.
4. **End at today's titles**, marked 🎓, 🧱, 🔥, or 💀, with buzzwords as the newest leaves.
5. **Verify and cite every date** in the note's Sources; anything uncertain gets "c." or stays out.

## Suggested paths

- **For the idea:** read [[03_how-new-jobs-are-born]], then [[13_scribe-and-record-keeper]], then [[07_healer]]. The first tree is driven by new tools, the second by status climbs.
- **For a specific job:** find its ancestor in the forest table, then follow the tree down.
- **For the knowledge side:** follow the bridge column into [[00_domain-of-knowledge-overview]]; the bridge is many-to-many in both directions.

## Sources

- Dictionary of Occupational Titles, parts of the occupational definition (worker functions: data, people, things). US Department of Labor, Office of Administrative Law Judges. https://www.dol.gov/agencies/oalj/PUBLIC/DOT/REFERENCES/DOTPARTS
- ThoughtCo. (2025). Proto-cuneiform: Earliest form of writing on planet Earth (the Standard Professions List as a hierarchical inventory of Uruk officials and occupations, c. 3200 BCE). https://www.thoughtco.com/proto-cuneiform-earliest-form-of-writing-171675
- IBGE. (n.d.). ISIC Rev.4 Section J, Information and communication (changes from ISIC Rev.3.1). https://artigos.ibge.gov.br/images/pdf/artigos/isic_info_serv.pdf
- National Statistical Office of Thailand. (n.d.). การจัดประเภทมาตรฐานอุตสาหกรรมประเทศไทย (TSIC), Government Data Catalog. https://gdcatalog.go.th/dataset/gdpublish-0210-12-0004
- United Nations Statistics Division. (2008). *International Standard Industrial Classification of All Economic Activities (ISIC), Revision 4*. https://unstats.un.org/unsd/publication/seriesm/seriesm_4rev4e.pdf
- United Nations Statistics Division. (2024). *ISIC Revision 5: Introduction*. https://unstats.un.org/unsd/classifications/Econ/Download/In%20Text/ISIC5_Intro_11Mar2024.pdf
- Wikipedia articles, accessed 2026-12-01: Civil engineering; Clerk; International Standard Industrial Classification; Proto-cuneiform; Schola Medica Salernitana; Tell Brak (the "Standard Professions" text); Worshipful Society of Apothecaries.

## Knowledge connections

- [[02_domains-of-work]]: the snapshot maps (ISCO, ISIC, GICS, RIASEC, O*NET); this folder adds the axis they lack: descent.
- [[03_how-new-jobs-are-born]]: the five moves and the pace layers the trees are drawn with.
- [[00_domain-of-knowledge-overview]]: the knowledge-side crosswalk; the bridge column links each family to its domains.
- [[07_kinds-of-knowledge]]: the map lesson: thirteen is a resolution choice, not a fact.
- [[01_why-humans-work]]: the needs underneath every tree. Ancestors are older than jobs, and needs are older than ancestors.

## Key takeaways

- Official classifications are snapshots; this folder records descent: where each job came from.
- Thirteen ancestors, rooted in the earliest written lists of professions, ordered from work on things, through people, to data.
- Every edge is one of five moves (split, merge, new tool, status climb, death or absorption), and most jobs have more than one parent.
- ISIC Rev.4 is the habitat, not the ancestry: one family lives in many industries, and one industry hosts many families.
- ISIC's own revisions are a fossil record: section J was assembled in 2008 and split in 2023.
- All thirteen trees are written, each by the same five rules; the folder is complete.
