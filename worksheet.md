# Week 3 · Lab 2: Find and Repair an Ownership Check

Learner name: Emmanuel Afunanya
Date: 2026-12-30

## Write the intended access matrix

Evidence file and row ID: accounts.csv (rows 2–4) and scope.txt
Observation: learner_a owns INV-101, learner_b owns INV-202, and admin_c has role administrator with owned_invoice none; policy lets learners read own invoices and administrators read all synthetic invoices.
Interpretation: Ownership is mapped per learner account, while administrators have a cross-account read exception.
Uncertainty: Whether additional synthetic roles exist outside the supplied snapshot.
Recommended action and owner: Enforce object-level ownership checks on invoice reads and verify administrator exception tests (Engineering / Lab Owner).

- Which invoice belongs to learner_a?
  My answer and reasoning: INV-101, listed under owned_invoice for learner_a in accounts.csv.
- Who owns INV-202?
  My answer and reasoning: learner_b, listed as the owner of INV-202 in accounts.csv.

## Find the policy violation

Evidence file and row ID: before.csv (row B02) and accounts.csv (row 3)
Observation: B02 shows learner_a requesting INV-202 and receiving HTTP 200 with returned_owner learner_b.
Interpretation: Broken Object Level Authorisation (IDOR / missing ownership check) allowed cross-account invoice disclosure before repair.
Uncertainty: None in the offline snapshot; B03 (anonymous -> INV-202) properly returned 401.
Recommended action and owner: Patch the invoice lookup handler to validate invoice.owner before returning data (Backend Owner).

- Which before-test demonstrates a cross-account disclosure?
  My answer and reasoning: B02, where learner_a accessed INV-202 owned by learner_b.
- What HTTP status did that vulnerable response return?
  My answer and reasoning: 200 (OK).

## Explain the server-side repair

Evidence file and row ID: pseudocode.txt (AFTER block) and scope.txt
Observation: After require_authenticated(user) and lookup_invoice(requested_id), the repaired logic returns 403 if invoice.owner != user.id and user.role != administrator.
Interpretation: Authentication alone is no longer sufficient; unauthorised cross-account reads are explicitly denied.
Uncertainty: Ensure user.role comparison uses strict server-side role claims rather than client-supplied input.
Recommended action and owner: Deploy the ownership guard and add unit/integration tests for 403 and administrator reads (Backend Owner).

- What status should the repaired server return for an authenticated but unauthorised learner?
  My answer and reasoning: 403 (Forbidden).
- Which role has the explicit ownership exception?
  My answer and reasoning: administrator.

## Retest allowed and denied paths

Evidence file and row ID: after.csv (rows F01–F04)
Observation: F01 (learner_a -> INV-101) returned 200 (learner_a); F02 (learner_a -> INV-202) returned 403 (none); F03 (anonymous -> INV-202) returned 401 (none); F04 (admin_c -> INV-202) returned 200 (learner_b).
Interpretation: The repair blocks cross-account learner access while preserving own-account reads, unauthenticated rejections, and administrator access.
Uncertainty: None in the supplied regression transcript.
Recommended action and owner: Keep B01/F01, B02/F02, B03/F03, and F04 in CI regression checks (QA / Security).

- Which after-test verifies denial of learner_a’s cross-account request?
  My answer and reasoning: F02 (status 403, returned_owner none).
- Which after-test confirms own-account access still works?
  My answer and reasoning: F01 (status 200, returned_owner learner_a).