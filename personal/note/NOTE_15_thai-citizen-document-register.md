---
tags: [documents, thai-citizen, personal-records, health-book, estate-planning, admin, thailand]
---

# The Thai Citizen Document Register: What to Keep, Renew, and Hand Over

> **Created:** 2026-11-29
> **Why this note exists:** The health book at `F:\obsidian_note\oralita_health` records what happened to my body: Type 1 diabetes, insulin, the leg implant, five insurance policies, SSO ม.33. A record is not a claim, though. A claim needs a document that proves who I am, what I am entitled to, what was done, and who receives the money if I die. This note is the document layer behind the health book: the inventory, the expiry calendar, and the register I can actually maintain.
> **Sources:** กรมการปกครอง (BORA and 1548), กรมการกงสุล, สำนักงานประกันสังคม, กรมสรรพากร, สภากาชาดไทย, สำนักงานคณะกรรมการสุขภาพแห่งชาติ, and the health book's own insurance and SSO notes. References at the bottom; rules checked 2026-11-29.

## TL;DR

A Thai citizen does not need to track every piece of paper. Four jobs cover almost all of it: **identity** (who I am), **entitlement** (what I can use), **evidence** (what happened), and **transfer** (what happens on a claim or death). Most document systems fail because they are organized by issuer (government, hospital, bank), not by the job the document does.

For the health book, the core set is eight documents: national ID, house registration, SSO entitlement (the national ID plus SSO Connect/e-Self Service), private insurance cards and policies, a diagnosis letter and current prescription, lab and screening results, itemised receipts plus medical reports, and the two decision documents: a living will and beneficiary designations.

The shortest fuses are not medical. The national ID lasts **8 years** and expires on my birthday; the passport lasts 10 years for adults and cannot be renewed; the private driving licence lasts **5 years**; vehicle tax and insurance run on a **1-year** cycle. Medical evidence has no expiry, but the hospital's copy may be destroyed after **5 years**, so the archive has to be mine.

The highest-risk failure is not losing a document. It is arriving at a claim, a hospital transfer, or a job change with the right story and the wrong paper. Thai services are digitizing quickly (ThaID, ทางรัฐ, SSO Connect), but claims still run on itemised receipts, medical reports, referral slips, and signed policies.

The decision is in section 10: fill the register, request the T1 continuity pack, close the three insurance gaps, write the living will, and put the whole thing on a birthday review. One register that is reviewed beats a perfect folder that is never opened.

### The minimum viable set

If I track only the essentials, start here. Everything else in this note is an elaboration.

| Job | Minimum documents |
|---|---|
| Identity | บัตรประจำตัวประชาชน, ทะเบียนบ้าน, หนังสือเดินทาง |
| Entitlement | SSO right, the five insurance policies (one file) |
| Evidence | diagnosis letter + current prescription, latest labs, 50 ทวิ + tax return |
| Transfer | พินัยกรรม, beneficiary forms, living will |

## 1. Four jobs, not four folders

| Job | Question it answers | Examples | Failure mode |
|---|---|---|---|
| Identity | Who am I, and what is my legal status? | บัตรประชาชน, ทะเบียนบ้าน, สูติบัตร, หนังสือเดินทาง | Expired ID blocks every other transaction |
| Entitlement | What care, money, or permission can I use? | SSO right, insurance policy, ใบขับขี่ | Coverage exists but cannot be accessed |
| Evidence | What happened, when, and what did it cost? | ใบรับรองแพทย์, lab results, ใบเสร็จ, ใบส่งตัว | Claim rejected or care restarts from zero |
| Transfer | Who receives what when I die or cannot decide? | พินัยกรรม, beneficiary forms, ใบมรณบัตร | Money goes to the estate or the wrong person |

```mermaid
flowchart TB
    subgraph L1["1. Identity: who I am"]
        A1[บัตรประชาชน]
        A2[ทะเบียนบ้าน]
        A3[สูติบัตร]
        A4[หนังสือเดินทาง]
    end
    subgraph L2["2. Entitlement: what I can use"]
        B1[สิทธิประกันสังคม]
        B2[กรมธรรม์และบัตรประกัน]
        B3[ใบขับขี่]
    end
    subgraph L3["3. Evidence: what happened"]
        C1[ใบรับรองแพทย์]
        C2[ผลตรวจและใบสั่งยา]
        C3[ใบเสร็จและใบส่งตัว]
        C4[สลิปเงินเดือนและ 50 ทวิ]
    end
    subgraph L4["4. Transfer: what happens next"]
        D1[พินัยกรรม]
        D2[ผู้รับผลประโยชน์]
        D3[ใบมรณบัตร]
        D4[หนังสือรับรองการเป็นทายาท]
    end
    L1 --> L2 --> L3 --> D1
```

A document can serve two jobs. The national ID is identity and entitlement at the same time: it is the key to SSO care, bank accounts, and the passport queue. That is why the ID is the first thing to renew and the first thing to scan.

## 2. Identity and civil status: the root layer

| Document | Issuer | Validity or trigger | What it unlocks | How to keep it |
|---|---|---|---|---|
| บัตรประจำตัวประชาชน | District office (ที่ว่าการอำเภอ/สำนักงานเขต) | **8 years**, expires on my birthday; renew 60 days before or after | Every government service, hospital, bank, SIM, passport | Original + scan; calendar reminder 90 days before |
| ทะเบียนบ้าน (ทร.14) | District office | No expiry; update when I move | Proof of address, family links, school, bank, visa | Original with the household; certified copy for me |
| สูติบัตร | District office | Permanent | Proof of birth and parentage; passport; marriage; inheritance | Certified copy + scan |
| ใบสำคัญการสมรส | District office | Permanent until divorce | Marital status, property rights, inheritance, visa | Original + scan |
| ใบสำคัญการหย่า or court judgment | District office / court | Permanent | Remarriage, property split, custody | Copy + scan |
| ใบรับรองการตาย (hospital) and ใบมรณบัตร (district) | Hospital / district office | Permanent | Inheritance, insurance, SSO death benefit, closing accounts | Request 5 to 10 certified copies at the time |
| หนังสือเดินทาง | Department of Consular Affairs | **10 years** for adults 20+, **5 years** under 20; no renewal, new book only | Travel, ID abroad, some KYC | Original + scan; start the new book 9 months before expiry |
| ใบขับขี่ | Department of Land Transport | **2 years** temporary, then **5 years**; expires on my birthday | Driving, ID, insurance, some employment | Original + scan; renew up to 3 months early |
| ใบรับรองการเปลี่ยนชื่อ or นามสกุล | District office | Permanent | Linking old and new names across documents | Copy + scan |

Two details are easy to get wrong. The Thai ID card is valid for **8 years**, not 10, and it expires on the birthday after issuance, so the expiry date is predictable even when the card is not in hand (Paperlock, 2026a). A passport is not extended: the Department of Consular Affairs issues a new book, and many destinations require at least six months of remaining validity at entry (Department of Consular Affairs, n.d.-b; Paperlock, 2026b). The normal passport fee is 1,000 THB for a 5-year book and 1,500 THB for a 10-year book (Department of Consular Affairs, n.d.-a).

Births and deaths are civil-registration events, not just hospital events. A birth should be reported within 15 days; a death within 24 hours, with the hospital's death certificate and the house registration (BORA, n.d.). The ใบมรณบัตร from the district is the document banks, insurers, and the SSO will ask for. The hospital's ใบรับรองการตาย is not a substitute.

## 3. Health and coverage: the health-book layer

| Document | Who issues it | Why I need it | Keep |
|---|---|---|---|
| National ID + SSO right | District office + SSO | Access at the designated hospital; the SSO stopped printing a separate entitlement card in 2018, so the national ID is the key (The Standard, 2017) | Original + SSO Connect screenshot |
| Insurance card and policy schedule | CHUBB, FWD | Private care and claims; policy number, sum insured, exclusions | Original card + full policy PDF |
| ใบรับรองแพทย์ | Hospital or clinic | Sick leave, employment, driving licence, insurance | Original; scan |
| ใบส่งตัว | Designated hospital / SSO | Referral to another hospital under SSO | Original + scan |
| ใบสั่งยา and current insulin boxes | Prescribing doctor / pharmacy | Continuity when changing hospital or pharmacy; insurance | Original prescription + photo of the box |
| Lab results and screening reports | Hospital lab | HbA1c trend, kidney function, eye and foot screening | PDF + printed copy |
| Itemised receipt (ใบเสร็จรายละเอียด) | Hospital | The claim's price evidence; a summary receipt is not enough | Original, stamped if another payer paid first |
| Medical report (ใบรับรองแพทย์ for the claim) | Treating doctor | Diagnosis, treatment, and causation for insurance | Original + scan |
| Discharge summary and implant record | Hospital | Surgery history, hardware, future MRI or surgery decisions | Copy + scan |
| Vaccination record | Hospital / clinic | Travel, employment, school, booster timing | Booklet + scan |
| หนังสือแสดงเจตนา (living will) | Me, with witnesses; under National Health Act s. 12 | States what I do not want at the end of life; can name a decision-maker | Original with family + copy in the hospital file |
| บัตรบริจาคอวัยวะ | Thai Red Cross Society | Organ donation intention; family still needs to know | Card + tell my mother (Thai Red Cross Society, n.d.) |

### 3.1 What the health book already covers

The health book is strong on the narrative. Paths here are relative to `F:\obsidian_note\oralita_health`: `Health/00-Health-Book.md` has identity, allergies, Type 1 diabetes, insulin, surgery history, vaccination table, vitals, symptoms, screening history, mental health, and a document-pointer table with many `[fill]` fields. `insurance/00-Insurance-Overview.md` has the five policies, the claim order, and the open questions. `insurance/08-SSO-Benefits.md` has the seven-case SSO menu and the 1506 hotline. SSO contribution and benefit records are available through e-Self Service (Social Security Office, n.d.).

What it does not yet have is the **document layer**: which paper proves each entry, where the original is, when it expires, and who else can find it. That is the gap this note fills.

### 3.2 The Type 1 continuity pack

This is the highest-value set in the whole register. It is the difference between "I have diabetes" and "here is the evidence a new doctor, a new employer, or a claims officer needs."

| Item | Why it matters | Where it should live |
|---|---|---|
| Diagnosis letter from the treating doctor | Proves Type 1, date, and insulin dependence | `Health/01-T1-Care.md` + scan |
| Current prescription and insulin regimen | Prevents a gap when the hospital or pharmacy changes | `Health/00-Health-Book.md` §4 + photo |
| Latest HbA1c, glucose, creatinine/eGFR | Shows control and baseline for future comparison | `Health/00-Health-Book.md` §8 + PDF |
| Eye and foot screening reports | Standard T1 follow-up; complications evidence | `Health/00-Health-Book.md` §8 + PDF |
| Discharge summary and implant details | Surgery history; the right-leg plate affects future imaging and claims | `Health/00-Health-Book.md` §3 + copy |
| Insurance disclosure evidence | Shows Type 1 was declared; protects claims | `insurance/00-Insurance-Overview.md` + policy file |
| SSO chronic-illness documentation | Supports the 365-day sick-pay case if complications force long leave | `insurance/08-SSO-Benefits.md` + SSO records |

The pack is not a new folder for its own sake. It is the minimum that lets care continue when the setting changes. A new doctor cannot prescribe from memory, and an insurer cannot pay from a story.

### 3.3 The claim packet

```mermaid
flowchart LR
    A[Receive care] --> B[Use SSO at the designated hospital]
    B --> C{Claim or continuity}
    C -->|SSO| D[ID + referral + hospital records]
    C -->|Private insurance| E[Itemised receipt + medical report + policy]
    E --> F[Submit within the policy window]
    F --> G[Keep the payout letter and a copy of everything]
    D --> G
```

For a private claim, the health book already states the order: SSO first at รพ.กล้วยน้ำไท, then CHUBB for the shortfall, with original itemised receipts and a medical report that names symptoms, diagnosis, and treatment. Accident claims add a police daily record; death claims add the death certificate and autopsy report. The document habit that saves the claim is boring: ask for the itemised receipt and the medical report **before leaving the hospital**, and keep a copy of the submission.

## 4. Work, tax, and money: the evidence of income

| Category | Documents to keep | Why | Retention |
|---|---|---|---|
| Employment | สัญญาจ้าง, หนังสือรับรองการทำงาน, สลิปเงินเดือน, ใบลาออก/ใบผ่านงาน | Next job, visa, loan, rental, SSO disputes | While employed + 5 years |
| Tax | ใบ 50 ทวิ, ภ.ง.ด.90/91 and receipt, deduction receipts (insurance, medical, donation, mortgage interest, SSF/RMF), TIN | Annual filing and any later assessment | 5 years minimum; 10-year margin |
| Social security | SSO Connect/e-Self Service records, payslips showing contributions, หนังสือรับรองการเป็นผู้ประกันตน, ใบส่งตัว | Pension, sick pay, unemployment, hospital access | Working life + 5 years |
| Private insurance | Policy, schedule, premium receipts, beneficiary endorsement, claim correspondence | Claim, cancellation, tax deduction | Life of policy + 2 years |
| Banking and credit | Passbook/statements, loan contracts, credit card statements, payoff letters, NCB summary | Loan application, dispute, debt cleanup | 5 years after account closes |
| Retirement and savings | กองทุนสำรองเลี้ยงชีพ statement, SSF/RMF tax certificates, life insurance | Tax deduction, retirement, estate | Until paid out + 5 years |

The 50 ทวิ is the document that turns salary into a tax return: the employer must issue it, and it is the evidence for withholding tax (Revenue Department, n.d.). The annual return and the receipts behind every deduction should stay together; a return without its evidence is a number with no defence. Five years is the working minimum for personal tax files, and ten years is the safe margin (PEAK, n.d.; Revenue Department, 2021).

For credit, the National Credit Bureau summary is available free through ทางรัฐ and other channels. It is worth checking once a year, before applying for a loan, because the report is what the lender sees, not what I remember (NCB, n.d.; DGA, 2026).

## 5. Assets, life events, and transfer

| Area | Documents | Why they matter |
|---|---|---|
| Property | โฉนดที่ดิน or หนังสือกรรมสิทธิ์ห้องชุด, sale and purchase contract, mortgage or loan contract, land-tax and common-area receipts | Ownership, sale, refinance, inheritance |
| Vehicle | สมุดทะเบียนรถ, พ.ร.บ., comprehensive policy, annual tax receipt, inspection certificate (ตรอ.) | Driving legally; claim after an accident; sale |
| Marriage and children | ใบสำคัญการสมรส, สูติบัตร, child's house registration, school records | Marital property, custody, inheritance, visas |
| Estate | พินัยกรรม, beneficiary designations, heir certificate (หนังสือรับรองการเป็นทายาท), court order appointing an estate administrator, death certificates | Who receives what, and who can act |
| Digital | Account recovery map, password manager emergency access, subscription list | Access after death or incapacity; not a place for passwords in the vault |

Two documents in this layer are chronically postponed. The first is the **will**. Under the Civil and Commercial Code s. 1656, the ordinary written will must be dated and signed by the testator in front of at least two witnesses; a holograph will has its own form. A will directs the estate but does not remove the legal process. The second is the **beneficiary designation**. The health book already flags that the two FWD policies have no named beneficiary, so the payout would go to the estate (กองมรดก) and through probate; the SSO death benefit also has a default order unless a หนังสือระบุบุคคลผู้รับผลประโยชน์ is filed (health book, `insurance/00-Insurance-Overview.md`, `insurance/08-SSO-Benefits.md`). These are one-form fixes with outsized consequences.

The living will is the third. Under the National Health Act B.E. 2550 (2007), s. 12, a person may make a written directive refusing public-health services that merely prolong dying or end suffering, and may name a trusted person to decide. The directive can be changed at any time; the latest version prevails (NHCO, n.d.). It is not euthanasia and it is not a substitute for a will; it governs care, not property.

## 6. The expiry calendar: what fails silently

| Document | Cycle | Start action | If missed |
|---|---|---|---|
| บัตรประจำตัวประชาชน | **8 years**, expires on birthday | 60 days before expiry | Expired ID blocks banks, hospitals, travel; late renewal fine up to 100 THB (Paperlock, 2026a) |
| หนังสือเดินทาง | 5 or 10 years, no renewal | 9 months before expiry | Many countries require 6 months' validity; a new book takes time (Paperlock, 2026b) |
| ใบขับขี่ | 2 years temporary, then 5 years | 3 months before expiry | Driving on an expired licence risks a fine up to 1,000 THB |
| ภาษีรถประจำปี | Every year | Up to 90 days before due | Fine and potential plate/registration issues |
| พ.ร.บ. รถ | Continuous while using the vehicle | 6 weeks before renewal | Fine up to 10,000 THB; no cover for road victims |
| Private insurance | Annual or per period | 6 weeks before renewal | Automatic renewal at a worse price, or a lapse |
| Tax return | Annual (usually by 31 March) | January | Late filing penalty and interest |
| Screening and prescriptions | Per doctor's order | At each visit | Care gap, not a fine |

The pattern: **the documents with the shortest cycles are the ones nobody puts on a calendar** (Paperlock, 2026c). The ID, licence, passport, vehicle tax, and insurance renewals belong in one calendar with 90/60/30-day reminders. The medical cycle belongs in the health book, because it is driven by the doctor, not by a statute.

## 7. How long to keep it

| Category | Keep | Why | When to destroy |
|---|---|---|---|
| Identity and civil status | Forever | Never expires as proof of an event | Never |
| Medical records and reports | Forever (my copy) | Lifelong condition, future claims, new doctors | Never; the hospital may destroy its copy |
| Insurance policies and claim files | Life of policy + 2 years | Claim windows and proof of cover | After the claim window closes |
| Tax returns and receipts | 5 years minimum, 10-year margin | Assessment and audit | After the margin |
| Employment records | While employed, then 5 years after leaving | Pension, SSO, reference | After 5 years, or 10 if a dispute |
| Property and vehicle | Ownership + 5 years | Sale, inheritance, dispute | After sale and the claim window |
| Wills and beneficiary forms | Forever | The original is the operative document | Replace, do not destroy the old one without legal advice |
| Education and professional licences | Forever | Employment, visa, professional registration | Never |
| Daily receipts | 1 to 2 years | Warranty, expense claim | After the warranty or claim |
| Passwords and recovery codes | Never in the vault | Security | Rotate; use a password manager |

The asymmetry is the point. Identity and medical records are cheap to keep and expensive to lose. Daily receipts are expensive to keep and cheap to lose. Most people invert the two.

The medical row deserves a warning. At least one Thai hospital group announces destruction of both OPD and IPD files after **5 years**, and clinic rules set a 5-year floor for medical records (Bangpakok Hospital 3, 2026; JERA Cloud, 2026). The hospital is a service, not an archive. If a report matters for a claim, a visa, or a future specialist, ask for a copy before the file is destroyed.

## 8. The one-page register

This is the artifact to maintain. Fill the blanks once, then update on the birthday review and after any life event.

| Layer | Document | Original location | Digital copy | Next action |
|---|---|---|---|---|
| Identity | บัตรประจำตัวประชาชน | [fill] | [fill] | Expiry: [fill]; renew 60 days before |
| Identity | ทะเบียนบ้าน (ทร.14) | [fill] | [fill] | Update after any move |
| Identity | สูติบัตร | [fill] | [fill] | Copy for passport or marriage |
| Identity | หนังสือเดินทาง | [fill] | [fill] | Expiry: [fill]; start 9 months before |
| Identity | ใบขับขี่ | [fill] | [fill] | Expiry: [fill]; renew 3 months before |
| Entitlement | SSO right (national ID + SSO Connect) | National ID | `oralita_health/Health/` screenshot | Confirm designated hospital: รพ.กล้วยน้ำไท |
| Entitlement | CHUBB AYCAP | `F:\books\Sahachan_Insurance` | [fill] | Confirm current period; T1 exclusion |
| Entitlement | CHUBB Pitak | `F:\books\Sahachan_Insurance` | [fill] | Verify start date and T1 disclosure |
| Entitlement | CHUBB SCB Protect | `F:\books\Sahachan_Insurance` | [fill] | Verify T1 disclosure |
| Entitlement | FWD 25/15 and 20/10 | `F:\books\Sahachan_Insurance` | [fill] | Name beneficiaries; verify installments |
| Entitlement | Beneficiary forms (SSO and insurers) | [fill] | [fill] | File and tell my mother |
| Evidence | Diagnosis letter (Type 1) | [fill] | [fill] | Request at next visit |
| Evidence | Current prescription and insulin | [fill] | [fill] | Photograph the box and pen |
| Evidence | HbA1c and lab results | [fill] | [fill] | Add each result to the health book §8 |
| Evidence | Eye and foot screening | [fill] | [fill] | Ask for the report, not just the verbal result |
| Evidence | Discharge summary and implant record | [fill] | [fill] | Request from the hospital |
| Evidence | Vaccination record | [fill] | [fill] | Ask for a printed record |
| Evidence | Insurance claim files | [fill] | [fill] | Keep the submission and payout letter |
| Transfer | พินัยกรรม | [fill] | [fill] | Draft, sign before 2 witnesses |
| Transfer | Living will (s. 12) | [fill] | [fill] | Sign, give a copy to my mother |
| Transfer | Organ donation card | [fill] | [fill] | Tell my mother either way |
| Transfer | หนังสือรับรองการเป็นทายาท | [fill] | [fill] | Needed only when the event occurs |

The register is deliberately short. A 60-row inventory is a graveyard; 22 rows with owners, locations, and next actions is a working document. The health book's §10 pointer table can link to this note by path, and this note can point back to the specific health-book sections.

## 9. Storage, privacy, and the annual review

**The three-copy rule.** Keep the original in one fireproof place, a scan in one encrypted folder, and a copy with one trusted person (my mother). The vault holds the **index** and the minimum screenshot the health book already uses (for example the SSO right), not full ID or policy scans. Full ID numbers, policy numbers, and medical reports do not belong in an unencrypted Obsidian vault.

**Naming.** Use `YYYY-MM-DD_Issuer_DocumentType.pdf`, for example `2026-11-21_SSO_Right-Confirmation.pdf` or `2025-09-21_Hospital_Discharge-Summary.pdf`. A name that starts with the date sorts itself.

**Scanning.** 300 dpi PDF, colour for stamped or signed documents, and keep the original if it has a stamp, signature, or wet seal. A phone photo is a fallback, not an archive.

**Privacy.** PDPA applies to clinics and hospitals as data controllers, but the practical rule for me is simpler: share the minimum, write the purpose on a copy ("ใช้สำหรับ..."), and never send a full ID photo in a chat. The note can say where a document is without reproducing its number.

**The annual review.** Put it on the birthday (9 November), because the ID and driving licence expire on that date. Four checks: (1) all expiry dates in the next 12 months, (2) beneficiaries and emergency contact, (3) insurance periods and premiums, (4) one document that is still missing. After any life event (job change, move, marriage, birth, death, new diagnosis, hospital transfer, claim), update the register within 7 days.

## 10. What I will do next

1. **This week:** copy the section 8 table into the health book as `Health/04-Document-Register.md` (or keep it here and link it from §10), and fill every `[fill]` I can answer without leaving the desk. The register is the deliverable; the rest is notes.
2. **Within 30 days:** request the Type 1 continuity pack from the treating hospital: diagnosis letter, latest HbA1c and kidney results, eye and foot screening, discharge summary, and implant record. Add each to `Health/00-Health-Book.md` §3 and §8.
3. **Within 30 days:** close the three insurance gaps already listed in `insurance/00-Insurance-Overview.md`: confirm the AYCAP current period, verify Type 1 disclosure on Pitak and SCB, and name beneficiaries on the two FWD policies.
4. **Within 90 days:** sign a living will under s. 12, give a copy to my mother, and decide on organ donation. These are one-page documents that remove a decision from a crisis.
5. **Before 2027-11-09:** check the ID, passport, and licence expiry dates and set 90/60/30-day calendar reminders. A passport needs 9 months of runway; an ID needs 60 days.
6. **Every year on 9 November:** review the register, shred what is past its retention, and replace the emergency copy. A register that is not reviewed is just another file.

## 11. Limits

- This is a personal inventory, not legal or financial advice. Rules, fees, and validity periods change; confirm the current rule with the issuing agency before relying on a date.
- The Thai ID, passport, licence, and vehicle rules were checked against the issuing agencies and current explainers on 2026-11-29. The 8-year ID validity and the birthday expiry are the two facts most often repeated incorrectly.
- A will and an estate with land or a business need a lawyer. The note tells you which document to ask for; it does not draft it.
- The health book's insurance figures marked `[verify]` remain unverified; this note does not upgrade them.

## Knowledge Connections

- [[NOTE_11_health-awareness-checklist]]: the screening and awareness side; this note is the paperwork that makes the screening usable.
- [[03-Health-Wishes]]: the personal preferences behind the living will; the legal instrument is the s. 12 directive.
- [[NOTE_04_why-100-before-you-die-lists-exist]]: the mortality lens; a will and beneficiary forms are the practical version of the same question.
- [[baseline-assessment]]: the fitness baseline logic; both notes depend on a known starting point and a dated record.
- [[06_medicine-and-health]]: the domain map for health knowledge; this note supplies the document layer under it.
- [[23_law]]: the law domain map; identity, marriage, and estate documents are legal instruments, not admin clutter.
- [[Financial-checklist]]: the financial-document overlap (insurance, tax, estate); use it with section 5 of this note.

## Key Takeaways

- Four jobs cover the document system: identity, entitlement, evidence, and transfer. Organize by job, not by issuer.
- The shortest fuses are the ID (8 years), passport (10 years, no renewal), licence (5 years), and the annual vehicle and insurance cycle.
- For Type 1 diabetes, the continuity pack is the highest-value set: diagnosis letter, current prescription, labs, screening reports, discharge summary, and insurance disclosure evidence.
- Hospitals are not archives: OPD and IPD files can be destroyed after 5 years, so keep the reports that matter.
- Claims are won on paper: itemised receipts, medical reports, referral slips, and signed policies. Ask before leaving the hospital.
- A will and beneficiary designations are one-form fixes with outsized consequences; the living will covers care, not property.
- One register, one annual review, one emergency contact. A perfect folder nobody opens is worse than a short register that is current.

## References (APA)

- Bangpakok Hospital 3. (2026, June 29). *ประกาศ เรื่อง การทำลายเวชระเบียนประวัติการรักษาผู้ป่วย ประจำปี 2569* [Notice on the destruction of patient medical records, 2026]. https://bangpakok3.com/news/view/340
- Bureau of Registration Administration. (n.d.). *คู่มือการบริการ* [Service guide]. https://www.bora.dopa.go.th/callcenter1548/guidebook
- Civil and Commercial Code, B.E. 2468 (1925), s. 1656 (Thailand). https://www.drthawip.com/civilandcommercialcode/228
- Department of Consular Affairs. (n.d.-a). *ค่าธรรมเนียม ระยะเวลาการผลิตและจัดส่งหนังสือเดินทาง* [Fees, production, and delivery times for passports]. https://consular.mfa.go.th/th/publicservice/ค่าธรรมเนียม-ระยะเวลาการผลิตและจัดส่งหนังสือเดินทาง
- Department of Consular Affairs. (n.d.-b). *เอกสารทำหนังสือเดินทาง* [Documents for a passport]. https://consular.mfa.go.th/th/publicservice/doc4passport
- Digital Government Development Agency. (2026). *ทางรัฐ: ติดต่อรัฐ ง่ายแค่ปลายนิ้ว* [Thang Rath: Reach the state in one place]. https://www.thangrath.go.th/
- JERA Cloud. (2026, September 25). *PDPA คลินิก เก็บข้อมูลคนไข้แบบไหนเสี่ยงผิดกฎหมาย!* [Clinic PDPA: which patient-data practices are risky]. https://www.jeracloud.com/post/pdpa-clinic
- National Credit Bureau. (n.d.). *บริการฟรี ตรวจเครดิตบูโรแบบสรุป* [Free summary credit report]. https://www.ncb.co.th/ncb-infographic/credit-bureau-check-service-free-4/
- National Health Commission Office. (n.d.). *หนังสือแสดงเจตนาเกี่ยวกับการรักษาพยาบาลในวาระสุดท้ายของชีวิต* [A directive on medical treatment at the end of life]. https://www.thailivingwill.in.th/content/%E0%B8%AB%E0%B8%99%E0%B8%B1%E0%B8%87%E0%B8%AA%E0%B8%B7%E0%B8%AD%E0%B9%81%E0%B8%AA%E0%B8%94%E0%B8%87%E0%B9%80%E0%B8%88%E0%B8%95%E0%B8%99%E0%B8%B2%E0%B9%80%E0%B8%81%E0%B8%B5%E0%B9%88%E0%B8%A2%E0%B8%A7%E0%B8%81%E0%B8%B1%E0%B8%9A%E0%B8%81%E0%B8%B2%E0%B8%A3%E0%B8%A3%E0%B8%B1%E0%B8%81%E0%B8%A9%E0%B8%B2%E0%B8%9E%E0%B8%A2%E0%B8%B2%E0%B8%9A%E0%B8%B2%E0%B8%A5%E0%B9%83%E0%B8%99%E0%B8%A7%E0%B8%B2%E0%B8%A3%E0%B8%B0%E0%B8%AA%E0%B8%B8%E0%B8%94%E0%B8%97%E0%B9%89%E0%B8%B2%E0%B8%A2-%E0%B8%82%E0%B8%AD%E0%B8%87%E0%B8%8A%E0%B8%B5%E0%B8%A7%E0%B8%B4%E0%B8%95
- Paperlock. (2026a, October 9). *บัตรประชาชนหมดอายุ: ต้องทำใหม่ภายในกี่วัน ค่าปรับเท่าไร ใช้เอกสารอะไร* [Expired national ID card: deadlines, fines, and documents]. https://getpaperlock.com/th/country/bat-prachachon-mod-ayu
- Paperlock. (2026b, October 9). *ต่อพาสปอร์ต: ทำเล่มใหม่ใช้เอกสารอะไร ค่าธรรมเนียมเท่าไร จองคิวออนไลน์ที่ไหน* [Passport renewal: documents, fees, and booking]. https://getpaperlock.com/th/country/tham-passport-tor-ayu
- Paperlock. (2026c, September 5). *วันหมดอายุทุกอย่างที่ควรติดตาม* [Every expiry date worth tracking]. https://getpaperlock.com/th/guides/document-expiration-dates-to-track
- PEAK. (n.d.). *เอกสารบัญชี มีอะไรบ้าง เก็บกี่ปี พร้อมวิธีจัดเก็บและทำลายที่ถูกต้อง* [Accounting documents: what to keep, for how long, and how to destroy them]. https://www.peakaccount.com/blog/accounting/business-document/how-many-years-keep-accounting-documents
- Revenue Department. (n.d.). *การออกหนังสือรับรองการหักภาษี ณ ที่จ่าย* [Issuing withholding tax certificates]. https://www.rd.go.th/fileadmin/images/image_law/images/guide100248.pdf
- Revenue Department. (2021). *เตรียมเอกสารให้พร้อม ก่อนยื่นแบบฯ ปีภาษี 2563* [Prepare your documents before filing for tax year 2020]. https://www.rd.go.th/fileadmin/user_upload/lorkhor/newsbanner/2021/02/content11_2_64.pdf
- Social Security Office. (n.d.). *คู่มือการใช้งานระบบ e-Self Service* [e-Self Service user manual]. https://eself.sso.go.th/assets/File/SSOeSelfUserManual.pdf
- Thai Red Cross Society. (n.d.). *การบริจาคอวัยวะ* [Organ donation]. https://redcross.or.th/donate/organ/
- The Standard. (2017, September 18). *หมดยุคพกบัตรประกันสังคม: ปี 2561 ใช้บัตรประชาชนแทน* [The end of the SSO card: national ID from 2018]. https://thestandard.co/cancelssocard/
