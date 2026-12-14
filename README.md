# Usage Report Verifier

A GenLayer Intelligent Contract that reality-checks project usage and
milestone reports before a steward has to.

Milestone reports are easy to inflate: big user numbers, no proof a
reviewer can open. This contract takes a plain-language report —
claimed users, transactions, integrations, period, and what proof is
attached — and returns one verdict by validator consensus:

- `READY` — claims are specific, bounded to a stated period, and
  backed by proof a reviewer can open and check.
- `NEEDS_PROOF` — plausible, but proof is missing or uncheckable.
- `INFLATED` — claims look exaggerated or self-contradictory.

## How consensus is used

Deterministic hard rules run before any LLM call: a report with no
numbers, or with numbers but no proof reference at all, can never be
`READY`. Ambiguous reports go to an LLM under explicit skeptical
criteria; validators judge the leader's label with the
non-comparative Equivalence Principle, and off-list answers fail
closed to `NEEDS_PROOF`.

The report text is treated as untrusted data and never stored
on-chain. Only the verdict, a reason code, and aggregate counters
persist (`get_last_assessment`, `get_stats`).

## Deployment

- Network: GenLayer Studio Next (chain 61997)
- Contract and test transactions: see `deployment.json`
- Source: `usage_report_verifier.py`

Tests recorded at deployment: a numbers-free growth claim returned
`NEEDS_PROOF` by hard rule; a bounded 14-day report with an explorer
link and self-wallets excluded was judged by LLM consensus.
