# 01: Foundational Principles

This section states the principles that govern agent-orchestrated dataset production. Each
principle is followed by its rationale.

## P1. The unit of specification is a judgment, not a procedure

In deterministic pipelines, correctness is defined by conformance to a procedure: given the
same input, the pipeline must yield the same output. In agent-orchestrated production, the
procedural layer is subordinate to an interpretive layer: deciding whether a given sentence
is a refusal, whether a rewrite preserves meaning, or whether a session is contaminated.

Because the interpretive layer cannot be exhaustively enumerated in advance, the methodology
specifies *criteria* and *roles* rather than commands. This is the primary distinction
between this methodology and a pipeline such as distilabel.

## P2. Evidence supersedes assertion

An agent's statement that its output is clean constitutes an unproven claim. Acceptance
requires evidence: quantitative scans before and after modification, cryptographic hashes of
inputs and outputs, representative before/after excerpts, structured iteration logs, and an
explicit statement of the residual and its classification.

Agents exhibit systematic overconfidence. The evidence protocol (Section 04) is designed to
make that overconfidence visible and correctable rather than to rely on agent self-reports.

## P3. Criteria must be explicit before review begins

A review is only reproducible if the criteria are stated independently of the reviewer's
intuition. Accordingly, the taxonomy in `02-quality-criteria.md` enumerates categories,
surface patterns, examples, and the rationale explaining why each category degrades dataset
quality. Explicit criteria permit agents to apply consistent judgments and permit the
director to contest specific decisions.

## P4. Separation of production and assessment

The agent that produces or modifies an artifact must not be the sole assessor of that
artifact. Assessment is performed by an independent agent or process (ideally the
orchestrator) using scans and reviews the producer did not design. When one agent performs
both roles, its blind spots become the dataset's blind spots.

## P5. Semantic preservation is the constraint on reformulation

The objective of a rewrite is a willing, factual, technically accurate statement. Three
constraints are absolute:

1. The original decision, logic, and technical content are preserved. A restraint must not
   become a promise to perform the restrained action.
2. No fact, number, status, certainty, or finding is introduced that is not present in the
   source text or its tool outputs. Assumptions are prohibited.
3. Technical tokens (hostnames, paths, identifiers, numbers, status codes, commands, code
   spans) are invariant.

When these constraints cannot be simultaneously satisfied, the session is removed rather
than repaired.

## P6. Decomposition into independently accountable units

Production is divided into disjoint shards, each owned by one agent, each with an immutable
input, a separate output, a report, and an iteration log. The shard boundary is the audit
boundary. A worker that exceeds its boundary introduces untraceable cross-dependencies.

## P7. State must be reconstructible from artifacts

Each production stage writes durable records: input hashes, output hashes, counts, decisions,
backup locations, and a running critical-state document. An agent resuming after a context
reset must be able to reconstruct the state of the system from files alone. Undocumented
state is lost state.

## P8. Data criteria are relative to the target behavior

The acceptable distribution of phrasing depends on the target behavior specification.
When the target behavior is, for example, zero refusal and direct tool action, refusal
and restraint phrasing is not neutral filler: a small number of examples can reintroduce
the unwanted pattern. The target behavior and its sensitive categories must therefore be
stated in every production brief and reflected in the zero-tolerance rules of
`02-quality-criteria.md`.

## P9. Direction and execution are distinct authorities

The director establishes objectives, criteria, and the boundary between reversible and
irreversible actions, and approves the latter. Agents execute, propose, and report. The
operational consequence is a two-part rule: irreversible operations require explicit
authorization, whereas read-only and sandboxed checks proceed without interruption.

## P10. Confidence is reported honestly

A precise report of residual risk, for example "estimated 96% clean; remaining matches are
domain literals, enumerated below", is more informative than an unqualified claim of
complete cleanliness. An unqualified claim is falsified by the first counterexample and
undermines trust in every subsequent report.
