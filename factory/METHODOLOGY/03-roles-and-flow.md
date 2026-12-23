# 03: Roles, Division of Responsibility, and Production Flow

This section defines the actors in an agent-orchestrated production run, the decisions each
is authorized to make, and the sequence of stages through which artifacts pass.

## 1. Roles

| Role | Actor | Authorized decisions | Prohibited actions |
|---|---|---|---|
| Director | Human | Objectives, criteria, authorization of irreversible actions, final approval | None (delegates execution) |
| Orchestrator | Lead agent | Task decomposition, sub-agent assignment, backups, state documents, final reassembly | Final self-assessment without independent verification |
| Producer | Sub-agent per shard | Cleaning, auditing, and reporting its own shard | Modification of other shards, canonical files, or packed data |
| Teacher | LLM instance | Generating sessions; proposing reformulations | Deciding retention; validating its own rewrites |
| Independent judge | Separate LLM invocation | Classifying findings as real, unreal, or unusable | Access to the expected answer |
| Validator | Code combined with LLM-assisted audit | Enforcing token preservation, banned-phrase constraints, schema conformance | Substituting for human judgment on meaning |

The governing rule is **separation of production and assessment**: a producer may declare its
output clean only after a second scan, conducted from scratch, that it did not design to
favor its own output; in practice this is the orchestrator's scan.

## 2. Production stages

```
0. Definition of target and criteria            (director)
1. Environment construction                     (agents: sandboxed targets, synthetic data, isolated network)
2. Session generation                           (client brief -> engineer agent with tools -> report and checks)
3. Adjudication and deduplication               (independent judges; retain real/usable; discard wrong/unfinished)
4. Windowing and encoding                       (split long sessions; compute token lengths and selection masks)
5. Audit                                        (parallel read-only sub-agents over disjoint shards)
6. Remediation                                  (parallel sub-agents per shard; reformulate or remove)
7. Recheck                                      (N from-scratch rechecks; evidence logs)
8. Reassembly and residual correction           (orchestrator: merge shards, correct residual, recompute statistics)
9. Product preparation and publication          (whole sessions, README, manifest, license, attribution)
10. Packing and split verification              (token windows, masks, target-based primary/held-out split)
```

Stages 5 through 7 iterate until the criteria are satisfied. Iteration is intrinsic to the
methodology, not an exceptional measure.

## 3. Sharding constraints

- Each shard has exactly one owner. Input files are immutable; output is written to a
  separate path.
- Shards are disjoint by construction, whether by application, by source, or by row range.
- Each shard record comprises: input path, output path, SHA-256 of both, a report, and an
  iteration log.
- Where a shard contains a defect introduced by an earlier rewrite, correction occurs in the
  orchestrator's reassembly stage; a finished shard is not edited by a third party.

## 4. State documentation

Agent-orchestrated production must survive context resets. Four documents are maintained:

- **Critical state**: running processes, locations, expected completion times, completed
  stages, next actions.
- **Progress log**: appended at every milestone with timestamps and counts.
- **Decision log**: backups, removals, hashes, and the rationale for each.
- **Audit record**: a dedicated document updated on receipt of every sub-agent report.

If a newly instantiated agent cannot resume the work from files alone, the state is
insufficiently documented.
