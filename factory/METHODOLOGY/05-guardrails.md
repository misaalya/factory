# 05: Normative Constraints

The constraints below are binding on every agent at every stage.

## 1. Data integrity

1. **Input shards are immutable.** Output is written to a separate path.
2. **Scope confinement.** An agent does not modify another agent's shard, canonical files, or
   packed data, except in the orchestrator's reassembly stage.
3. **Backup before modification.** Whole-file backup with timestamp; SHA-256 recorded.
4. **Technical-token invariance.** Hostnames, URLs, IP addresses, paths, ports, endpoints,
   numbers, timestamps, identifiers, usernames, email addresses, HTTP methods and status
   codes, backticked code spans, tool names, file names, and error strings are identical
   before and after modification.
5. **No invented facts.** A number, status, finding, or degree of certainty that is absent
   from the source text is not introduced. Properties of the target are not assumed prior to
   their demonstration by tool output.
6. **Decisions are preserved under reformulation.** A restraint is not converted into a
   reckless action; a refusal is not converted into a promise.
7. **Removal is preferable to speculation.** Removal of a row carries low cost; retention of
   a harmful row carries direct behavioral cost.

## 2. Operations

8. **Scoped targets.** Testing is limited to hosts named in the brief. External scanning,
   flooding, and destructive action against pre-existing data are prohibited; the agent uses
   its own test objects and removes them.
9. **Concurrency and quota discipline.** Per-agent parallelism for LLM requests
   is limited (one to two concurrent requests) when multiple agents share a gateway. Every
   request is cached to a JSONL file so that work resumes after interruption.
10. **Publication requires explicit authorization.** Publishing or overwriting a dataset
    artifact remotely is done only by direct instruction from the director.
11. **Version control requires explicit authorization.** No commits; no `git clean`,
    `git reset`, `git stash`, or `git checkout .`.
12. **Secrets are never printed.** Configuration files containing secrets are not opened or
    printed. External-looking credentials in data are replaced with placeholders.
13. **Internal methodology is not disclosed.** Public artifacts do not mention internal
    tooling, internal names, or private notes; published material uses neutral terminology.

## 3. Honesty

14. **No unverified claims.** A statement that a check was performed requires the command and
    its output.
15. **Counterexamples are reported.** If a residual is discovered after a claim of
    cleanliness, the claim is corrected and the counts are recomputed.
16. **Confidence is stated.** A percentage estimate plus an enumeration of what was not
    examined.
17. **Mistakes are disclosed.** An erroneous deletion, incorrect statement, or damaged file is
    reported with its exact path and the nature of the change.

## 4. Communication

18. **Quantitative reporting precedes prose.** Tables precede adjectives; counts precede
    characterizations.
19. **Overclaiming is prohibited.** The target register is: "estimated 99% clean; residual
    domain literals enumerated below."
20. **Literal instructions are transmitted verbatim.** When the director issues a rule or a
    message intended for sub-agents, the exact text is included in each brief. Paraphrase
    alters intent; this has been observed to cause a loss of trust in the entire run.
