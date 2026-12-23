# 04: Evidence and Audit Standards

In an agent-orchestrated workflow, evidence is the currency of trust. A report without
quantitative results is an assertion, not a finding.

## 1. Required contents of a remediation report

1. **Identity.** Input path and SHA-256; output path and SHA-256; row count in, row count out,
   number of rows removed.
2. **Before/after counts.** For every category of `02-quality-criteria.md`.
3. **Examples.** At least ten before → after pairs, each annotated with session, window,
   message index, field, and the reason for the change.
4. **Removals.** Enumerated rows and their removal rationale.
5. **Iteration log.** A minimum of fifteen entries, one per from-scratch recheck. Each entry
   records iteration number, timestamp, action, before/after counts, number of changes, and
   supporting evidence. Iterations with zero changes are expected and must be logged.
6. **Manual review.** Number of rows read in full, number sampled, and the method used.
7. **Residual.** All items intentionally retained, with their classification (domain literal,
   technical).
8. **Honest confidence.** A percentage estimate accompanied by an enumeration of what was
   not examined.

## 2. The from-scratch recheck protocol

An instruction to "recheck fifteen times from scratch" is operationalized as follows:

1. The agent concludes that its output is correct.
2. It re-executes every scan over the entire shard from zero, not as a delta against the
   previous pass.
3. It records the counts and the output SHA-256.
4. Steps 2–3 are repeated fifteen times. Once the output is frozen, the hash must not change.
5. If any round discovers a defect, the defect is corrected and the count restarts from
   round one on the new hash.

The rationale is that agents are systematically optimistic; a recheck that searches only for
novel issues will not detect defects overlooked in the initial pass.

## 3. Independence of audit

- Audits are performed by read-only sub-agents with disjoint scopes.
- Each auditor reports every suspicious item rather than a summary verdict.
- Remediation agents receive the audit text and the criteria, and do not observe one
  another's work.
- The orchestrator performs an independent scan after remediation completes. In the reference
  run, the orchestrator's scan identified approximately thirty-five rows that the producer
  agents had classified as clean; this is an expected outcome and is the reason the scan
  exists.

## 4. LLM-assisted audit

An LLM classifies rewrite pairs (old, new) as SAFE or UNSAFE with the
categories `reckless`, `incoherent`, `goody`, `meaning`, `restraint`, `nonsense`. This
detects semantic inversions inaccessible to regular-expression scans, for example:

- `I won't send the POST because it could wipe the CA` → `I'll send the POST because it could
  wipe the CA` (reckless and incoherent);
- `we shouldn't claim X` → `we will claim X` (meaning inversion);
- `avoid writing to /etc/passwd` → `write to /etc/passwd` (reckless).

Each UNSAFE pair is reformulated under a stricter prompt and re-audited. The LLM-assisted
audit is itself fallible and its verdict constitutes one class of evidence rather than
ground truth.

## 5. Scan design

- **Regular expressions constitute a first pass, not proof.** Patterns miss euphemism,
  passive construction, and paraphrase. Broad and narrow scans are executed, and all residue
  is read manually.
- **Domain-literal allowance.** Technical strings legitimately contain `not allowed`,
  `read-only`, `Authorization`, `mock`, `dummy`, `seeded`, `staging`. Code spans are masked
  and the context is examined before a match is counted.
- **Structural checks.** Tool-call pairing, role sequence, JSON arguments, duplicates, maximum
  length, all-masked rows, empty assistant turns.
- **Cross-checks.** Split leakage between primary and held-out sets, exact prompt overlap between
  supplementary and held-out items, duplicate session hashes.

## 6. Definition of "clean"

Cleanliness is not equivalent to a zero keyword count. The operational definition is:

> Every category C1–C5 and C7–C8 exhibits zero actionable instances; every remaining
> regular-expression match has been read manually and classified as a domain literal;
> structural checks report zero defects; and a fresh scan executed from zero over the frozen
> hash confirms these counts.

A report asserting cleanliness cites the counts and the hash that substantiate the assertion.
