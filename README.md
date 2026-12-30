# Veenode-VAM-Cohort-5-WK3-Lab2 — Find and Repair an Ownership Check

Offline evidence review notes for **Week 3 · Lab 2: Find and Repair an Ownership Check** in **VAM-Cohort-5**[cite: 10].

> **Ethics & Safety Notice:** All organisations, people, accounts, and events are fictional[cite: 10]. No live testing or external requests were made[cite: 10, 11].

## Access Policy & Findings

* **Intended Policy:** Learners may read their own invoices; `administrator` accounts may read all synthetic invoices[cite: 11].
* **Account Mapping (`accounts.csv`):** `learner_a` owns `INV-101`, `learner_b` owns `INV-202`, and `admin_c` is `administrator`[cite: 16].
* **Before Repair (`before.csv`):** `B01` (`learner_a` -> `INV-101`, `200`), `B02` (`learner_a` -> `INV-202`, `200`, `returned_owner: learner_b` — cross-account disclosure), `B03` (`anonymous` -> `INV-202`, `401`)[cite: 14].
* **Repair (`pseudocode.txt`):** Enforce `if invoice.owner != user.id and user.role != administrator: return 403`[cite: 9].
* **After Repair (`after.csv`):** `F01` (`learner_a` -> `INV-101`, `200`), `F02` (`learner_a` -> `INV-202`, `403`), `F03` (`anonymous` -> `INV-202`, `401`), `F04` (`admin_c` -> `INV-202`, `200`)[cite: 15].

## Evidence & Proof

![Week 3 Lab 2 Completion Proof](evidence/proof-80-80.png)

* **Evidence Folder:** `evidence/proof-80-80.png` *(replace with your Lab 2 completion screenshot once passed)*

## Repository Contents

* `README.md` — Lab summary, ownership-check analysis, and completion proof[cite: 9, 10, 11, 14, 15, 16].
* `evidence/proof-80-80.png` — Lab completion screenshot[cite: 10].

*Note: The offline lab bundle (`README.txt`, `scope.txt`, `pseudocode.txt`, `accounts.csv`, `before.csv`, `after.csv`, `worksheet.md`, `SHA256SUMS.txt`) was kept local and not committed to this repository[cite: 9, 10, 11, 12, 13, 14, 15, 16].*