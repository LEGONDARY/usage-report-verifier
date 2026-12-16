# Usage Report Verifier

A GenLayer Intelligent Contract that reality-checks project usage and
milestone reports before a steward has to.

Milestone reports are easy to inflate: big user numbers, no proof a
reviewer can open. This contract takes a plain-language report —
claimed users, transactions, integrations, and period — plus a
separate HTTPS evidence URL — and returns one verdict by validator consensus:

- `READY` — claims are specific, bounded to a stated period, and
  backed by proof a reviewer can open and check.
- `NEEDS_PROOF` — plausible, but proof is missing or uncheckable.
- `INFLATED` — claims look exaggerated or self-contradictory.

## How consensus is used

Deterministic hard rules run before any LLM call: a report with no
numbers, or without a separate HTTPS evidence URL, can never be
`READY`. A proof-marker substring ("dashboard", "screenshot",
"explorer", a bare link) inside the report is not evidence and does
not clear the gate. Validators fetch the evidence URL themselves
(`gl.nondet.web.get`) and judge the report against the fetched
status and body excerpt under explicit skeptical criteria; missing,
unreachable, non-200, unrelated, or non-supporting evidence means
`NEEDS_PROOF`. Validators judge the leader's label with the
non-comparative Equivalence Principle, and off-list answers fail
closed to `NEEDS_PROOF`.

Method: `assess_report(report_description, evidence_url)`.

The report text is treated as untrusted data and never stored
on-chain. Only the verdict, a reason code, and aggregate counters
persist (`get_last_assessment`, `get_stats`).

## Deployment

- Network: GenLayer Studio Next (chain 61997)
- Contract and test transactions: see `deployment.json`
- Source: `usage_report_verifier.py`

Tests recorded at deployment (v2): a digit + proof-marker report
with no evidence URL returned `NEEDS_PROOF|hard_rule_no_evidence_url`;
a 10,000-user claim with a non-existent evidence URL was fetched by
validators and returned `NEEDS_PROOF` by LLM consensus.
