# INSTRUCTION — VendorSaathi (HIGHEST PRIORITY)

> **Priority: P0.** This is the single source of truth for the guide's directions. If anything here conflicts with `README.md` or `PROJECT_PLAN.md`, follow this file.
>
> **Source of directions:** Guide (semester project review). **Recorded by:** Molla Rahil Ajam. **Date recorded:** 2026-11-29. **Submission deadline:** 2026-11-30 (tomorrow).
>
> **Team:** Amogh D, Abhishek P Y, Molla Rahil Ajam, Karn D. **Guide:** fifth member of the group.
>
> **How to maintain this file:** Append a dated entry with the person's name for every action. Never delete earlier entries. Paste/upload this file into the shared Google Drive Word document so everyone sees the same version.

---

## 1. Guide's directions — status tracker

| # | Direction | Owner | Status | Proof / location |
| --- | --- | --- | --- | --- |
| 1 | Create a WhatsApp group with all 4 members and the guide | Team (Amogh to coordinate) | **Pending** — external action, cannot be done from this repo | Record group name, creation date and member names here (no phone numbers in the shared doc) |
| 2 | Maintain a Word document on Google Drive; update everything with date and each person's name | Karn D (documentation); all members contribute | **In progress** — this file is the local source; paste into the Drive doc | Link to Drive doc: `[TO FILL]` |
| 3 | Study currently available applications on the problem statement; propose one innovation per member (one application per member) | All 4 members — see §3 | **Done** — four verified app studies assigned in §3 | §3 Application study |
| 4 | Set a threshold | Molla Rahil Ajam (loan/repayment logic) | **Proposed** — see §4; needs team sign-off | §4 Threshold |
| 5 | Study a research paper from 2025–2026 on the topic (one paper per person) | All 4 members — see §5 | **Done** — four verified papers assigned in §5 | §5 Research papers |
| 6 | Document everything in the doc file before tomorrow | Karn D + all members | **In progress** — deadline 2026-11-30 | Checklist in §7 |

---

## 2. Activity log (append-only)

| Date | Person | Direction # | What was done | Link / proof |
| --- | --- | --- | --- | --- |
| 2026-11-29 | Molla Rahil Ajam | 2, 6 | Cloned the team repository and read `PROJECT_PLAN.md` and `README.md` to align documentation with Problem Statement 52. | Local repo: `community-project-sem-3-` |
| 2026-11-29 | Molla Rahil Ajam | 1–6 | Recorded the guide's six directions as P0 tasks and created this highest-priority instruction document with status tracker, thresholds, app study and paper study sections. | This file |
| 2026-11-29 | Molla Rahil Ajam | 3, 5 | Started web research for real existing applications and verified 2025–2026 papers. | §3 and §5 |
| 2026-11-29 | Molla Rahil Ajam | 4 | Checked `index.html` and marked which proposed thresholds are already implemented in the app. | §4 |
| 2026-11-29 | Molla Rahil Ajam | 3 | Completed competitive scan of 6 khata/udhaar apps using official sites and app-store listings; assigned one app and one innovation per member. | §3 |
| 2026-11-29 | Molla Rahil Ajam | 5 | Verified 2025–2026 papers via Crossref/OpenAlex/DOI resolution and assigned one per member, plus a backup list. | §5 |

> Each member: add your own rows here with the date and your name. Example: `2026-11-30 | Amogh D | 3 | Studied OkCredit and noted ... | <link>`.

---

## 3. Application study — one application per member

Goal: understand what already exists, then state one concrete innovation we can add to VendorSaathi. Keep the prototype scope from `PROJECT_PLAN.md`: no payment processing, no automated credit decisions.

| Member | Application studied | What it does | Strength | Gap / limitation | Our innovation | Verified source | Date |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Amogh D | **OkCredit** | Digital khata for customer/supplier dues, balances, reminders, payment links, offline use and web app | Ledger-first UX, reminders, offline + web, large adoption | Running-ledger/collections focus, not a per-loan register with due dates and partial-repayment allocation; several features paid | **Loan-first khata**: one record per udhaar with its own due date, partial repayments, running balance and follow-up notes — no lending or payments | [okcredit.in](https://www.okcredit.in/) · [pricing](https://www.okcredit.in/pricing) · [web app](https://web.okcredit.in) | 2026-11-29 |
| Abhishek P Y | **Vyapar** | GST/non-GST billing, inventory, cash/UPI/card entries, party balances, due dates and reports | Full accounting suite with mobile and desktop; strong sales reporting | Heavier than a simple udhaar ledger; per-loan partial repayment schedules not clearly exposed | **Lightweight daily-sales + udhaar view**: cash/digital split and a compact due/repayment summary on one dashboard instead of a full ERP | [vyaparapp.in](https://vyaparapp.in/) · [Play listing](https://play.google.com/store/apps/details?id=in.android.vyapar&hl=en_IN) | 2026-11-29 |
| Molla Rahil Ajam | **Bahi Khata: Digital Udhar Book** | Customer/supplier jama-udhar entries, auto balances, reminders, PDF/Excel reports, cash book | Closest simple digital bahi khata; offline, multi-language, low-friction entry | No explicit loan records with due dates and partial/full repayment tracking verified; small install base | **Structured loan cards**: due date, repayment history, recalculated balance and clean CSV export while keeping the simple khata UX | [Google Play listing](https://play.google.com/store/apps/details?id=com.prerevise.bahikhata&hl=en_IN&gl=IN) | 2026-11-29 |
| Karn D | **Khatabook** | Credit/debit khata, balances, bulk SMS/WhatsApp reminders, bills, inventory and partner-loan marketplace | Huge reach, many languages, mature khata + billing + collections bundle | Loan offering is a partner marketplace, not shopkeeper-managed udhaar records; loan telemarketing complaints in user reviews | **Quiet, record-only alternative**: due date, promised amount, follow-up note and running balance — no loan marketing, AI calls or credit scoring | [khatabook.com](https://khatabook.com/en/) · [Play listing](https://play.google.com/store/apps/details?id=com.vaibhavkalpe.android.khatabook&hl=en_IN&gl=IN) | 2026-11-29 |

**Also studied (backups):** myBillBook ([site](https://mybillbook.in/)) — strong collections and credit-limit workflow, but subscription-led and not a detailed informal-loan ledger; Marg ERP / MargBooks ([site](https://margcompusoft.com/)) — powerful ERP for distributors, but complex for a single shopkeeper.

**Bottom line — the gap we are filling:** a **record-only udhaar/loan ledger** with due dates, partial and full repayments, running balances, daily cash/digital sales, human follow-ups and CSV export, deliberately excluding payments and credit scoring. CSV export and strict no-loan-marketing positioning were the most consistently unverified or weakly served differentiators in the apps reviewed; do not claim a competitor lacks a feature just because we could not verify it.

---

## 4. Threshold — app rule / limit

Decision owner: Molla Rahil Ajam. Recorded: 2026-11-29. Status: **proposed — confirm with team and guide**.

These are the numeric rules that decide when a loan appears in follow-ups and what entries are valid. They are prototype rules, not financial advice.

| Rule | Threshold value | Where it applies in VendorSaathi | In code? | Reason |
| --- | --- | --- | --- | --- |
| Due-soon follow-up window | **7 days** before the agreed repayment date | Only loans due within the next 7 days appear in the "Repayments to Follow Up" list | **Proposed** — current list shows all open loans, sorted by due date | Gives the vendor a small, actionable window without flooding the list |
| Overdue flag | **1 day past** the agreed repayment date (and balance > ₹0) | Loan status becomes "Overdue" in the follow-up list and dashboard count | **Yes** — `isOverdue()` in `index.html` | Makes a missed date visible immediately |
| Minimum loan / repayment / sale entry | **₹1** (amount must be greater than zero) | Input validation on money fields | **Yes** — `min="1"` on amount inputs | Prevents empty or zero-value records from polluting totals |
| Maximum single repayment | **Outstanding balance** (cannot exceed it) | Repayment entry | **Yes** — submit validation rejects a larger amount | A repayment cannot close more than what is owed; partial and full repayments stay consistent |
| Prototype demo ceiling (optional) | **₹1,00,000 per loan** | Fictional demo data only | **Proposed** — not enforced in code | Keeps sample data realistic for a small-vendor scenario; not a real lending limit |

**Notes:** The 7-day window is the main new threshold we can add to the existing prototype; the other rules are already partly implemented. Values can be changed in one place in the code after team discussion. Record any change here with date and the person who changed it.

---

## 5. Research papers (2025–2026) — one paper per person

Goal: one verified paper per member, relevant to informal loans/udhaar, repayments, small-vendor record keeping or digital financial inclusion.

| Member | Paper title | Authors | Year / venue | Key finding useful to us | Link / DOI | Date |
| --- | --- | --- | --- | --- | --- | --- |
| Amogh D | Uncovering the Key Drivers of Microfinance Repayment Challenges: A Regional Study of Microfinance Operations in India | Pranav Viswanathan, Anshita Jaiswal | 2025 · *Open Journal of Business and Management* | Interviews with MFI staff identify field-level causes of missed payments; useful for deciding which loan/borrower fields a repayment tracker should capture. | [10.4236/ojbm.2025.135171](https://doi.org/10.4236/ojbm.2025.135171) | 2026-11-29 |
| Abhishek P Y | Impact of Digital Payment Systems on Accounting and Financial Record-Keeping Practices of Small Businesses in India | Dr. Ganatra Kashyap A. | 2025 · *International Education and Research Journal* (Zenodo) | Survey of 150 small businesses: digital payments reduce manual errors but create duplicate cash/digital reconciliations; supports our cash-vs-digital sales split and simple reports. | [10.5281/zenodo.22975087](https://doi.org/10.5281/zenodo.22975087) | 2026-11-29 |
| Molla Rahil Ajam | Between Trust and Trade: on Informal Credit Networks in India | Layane Alhorr, Kartik Srivastava, Alp Sungu | 2025 · SSRN working paper | Randomised study of grocery-shop "buy now, pay later"/udhaar credit; tracks repayment, repeat purchases and vendor lending decisions — directly relevant to khata balances and follow-ups. | [10.2139/ssrn.5392415](https://doi.org/10.2139/ssrn.5392415) · [AEA RCT registration](https://doi.org/10.1257/rct.12890) | 2026-11-29 |
| Karn D | From Credit History to Credit Potential: Alternative Data, Algorithmic Credit Scoring, and New-to-Credit Lending in India | Aniket Bhushan | 2026 · *Economic & Political Weekly*, 61(22) | Uses Global Findex 2025 to show how transaction histories can help new-to-credit micro-enterprises, while warning about opacity and bias; frames our ledger as a usable record, not automated credit scoring. | [10.71279/epw.v61i22.47881](https://doi.org/10.71279/epw.v61i22.47881) | 2026-11-29 |

**Verification note:** DOIs were checked against Crossref/OpenAlex. For "Between Trust and Trade", the SSRN PDF is bot-blocked, so its summary was cross-checked against the AEA RCT registration. The digital-payment record-keeping paper has a canonical Zenodo DOI 22975087 (an older index entry points to 22975086).

**Backup verified papers** (swap in if a member prefers a different angle):

- Digital financial inclusion beyond repayment: trust, task diversity and borrower autonomy in Indian microfinance — Yadav & Choudhury, 2026, [10.64149/edm.v36i2.1173](https://doi.org/10.64149/edm.v36i2.1173) — survey of 662 borrowers; trust in the MFI exceeded trust in technology. *Metadata differs between indexes — verify on the journal site before citing.*
- Digital Payments and MSME Credit Access in India: UPI, Data Trails and the Formalisation of Small Business Finance — Eric Thomas Joseph, 2026, [10.63090/ijamrs/3107.9695.0036](https://doi.org/10.63090/ijamrs/3107.9695.0036).
- Public Administration Digitalisation and Microenterprise Productivity in India — Sharma & Ueda, 2026, IMF Working Paper, [10.5089/9798229040952.001](https://doi.org/10.5089/9798229040952.001).
- Informal credit systems and women traders in Manipur — Robinson & Khundrakpam, 2026, [10.66856/ijhssr.2026.12.2.12219](https://doi.org/10.66856/ijhssr.2026.12.2.12219) — daily-collection informal finance; DOI resolves but not Crossref-registered.

---

## 6. WhatsApp group — action required

- [ ] Create the group with exactly these participants: Amogh D, Abhishek P Y, Molla Rahil Ajam, Karn D, and the guide (5 total).
- [ ] Set a clear group name, e.g. `VendorSaathi — Team 06`.
- [ ] Record here: group name, creation date, member names. **Do not put phone numbers or personal screenshots in the shared document.**
- [ ] Use the group to confirm the threshold values in §4 and each member's app/paper assignment before the deadline.

**Status:** Pending. Group name: `[TO FILL]`. Created on: `[TO FILL]`.

---

## 7. Before-tomorrow checklist (2026-11-30)

- [ ] Direction 1: WhatsApp group created, details recorded in §6.
- [ ] Direction 2: Google Drive Word doc created and linked in §1; every entry in §2 has a date and a name.
- [x] Direction 3: Four application studies completed with verified links in §3, each with one innovation.
- [ ] Direction 4: Threshold values in §4 confirmed by the team (and guide, if available).
- [x] Direction 5: Four 2025–2026 papers recorded with verified links in §5.
- [ ] Direction 6: This document pasted/uploaded to the Drive doc and shared with all members.

---

## 8. Priority note

All items in §1 are **P0 (guide's directions)** and must be documented before the deadline. Items marked `TO FILL` are the only remaining gaps. When in doubt, append an entry with today's date and your name rather than leaving work undocumented.
