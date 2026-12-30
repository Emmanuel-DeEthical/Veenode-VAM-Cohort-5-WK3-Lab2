# Veenode-VAM-Cohort-5-WK3-Lab2 — Find and Repair an Ownership Check

Offline evidence review notes for **Week 3 · Lab 2: Find and Repair an Ownership Check** in **VAM-Cohort-5**.

> **Ethics & Safety Notice:** All organisations, people, accounts, and events are fictional. No live testing or external requests were made.

## Access Policy & Findings

* **Intended Policy:** Learners may read their own invoices; `administrator` accounts may read all synthetic invoices.
* **Account Mapping (`accounts.csv`):** `learner_a` owns `INV-101`, `learner_b` owns `INV-202`, and `admin_c` is `administrator`.
* **Before Repair (`before.csv`):** `B01` (`learner_a` -> `INV-101`, `200`), `B02` (`learner_a` -> `INV-202`, `200`, `returned_owner: learner_b` — cross-account disclosure), `B03` (`anonymous` -> `INV-202`, `401`).
* **Repair (`pseudocode.txt`):** Enforce `if invoice.owner != user.id and user.role != administrator: return 403`.
* **After Repair (`after.csv`):** `F01` (`learner_a` -> `INV-101`, `200`), `F02` (`learner_a` -> `INV-202`, `403`), `F03` (`anonymous` -> `INV-202`, `401`), `F04` (`admin_c` -> `INV-202`, `200`).

## Evidence & Proof

![Week 3 Lab 2 Completion Proof](evidence/proof-80-80.png)

* **Evidence Folder:** `evidence/proof-80-80.png`

## Repository Contents

* `README.md` — Lab summary, ownership-check analysis, and completion proof.
* `worksheet.md` — Completed lab worksheet and structured reasoning notes.
* `evidence/proof-80-80.png` — Lab completion screenshot.

*Note: The remaining offline starter files (`README.txt`, `scope.txt`, `pseudocode.txt`, `accounts.csv`, `before.csv`, `after.csv`, `SHA256SUMS.txt`) were kept local and not committed to this repository.*
