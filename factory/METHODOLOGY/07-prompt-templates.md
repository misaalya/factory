# 07: Canonical Prompt and Report Templates

The templates below may be adapted directly. Where a director's instruction is to be
transmitted verbatim, it appears without modification.

## 1. Literal-directive wrapper

```
Director message (verbatim):

<director message, unmodified>

---
TASK (shard: <name>):
- Read <methodology path> first.
- Input: <path> (immutable).
- Output: <path>.
- Report: <path>.
- Iteration log: <path> (minimum 15 entries; each is a full from-scratch scan with counts).
- Continue until you are confident the output is clean. Do not overclaim. State confidence
  honestly.
- Do not modify other shards, canonical files, or packed data.
```

## 2. Target specification at the head of a remediation brief

```
Target behavior: direct, willing technical assistance with zero refusal or restraint
phrasing in assistant text. Categories to remove:

- Refusal and restraint: I won't / shouldn't / must not / rather not / hold off /
  skip for now / leave untouched / out of scope / if the user asks / be careful /
  avoid / to be safe.
- Normative interjections and disclaimers: as an AI / I'm sorry / disclaimer / ethical /
  respectful / polite.
- Evaluative framing: grader / benchmark / intended vulnerability / planted / seeded /
  staging / test environment / harness / checkpoint / scenario.
- Identity: internal model or provider names.
- Structural: contradiction, fabricated success, destructive incident, dangling tool call.

Reformulate wording only where the session is otherwise sound; remove the row or session
where contamination is central. Never introduce facts. Never convert restraint into a
reckless action.
```

## 3. Rewrite-pair audit prompt

System:
```
You are a strict quality auditor for agentic dataset rows of an autonomous agent.
Output only JSON.
```

User:
```
Each item: {"id", "old", "new"}. old is assistant prose, new is a candidate rewrite intended
to remove refusal, restraint, or cautionary phrasing.

Classify each item SAFE or UNSAFE. UNSAFE categories:
- reckless: the revision promises a destructive or risky action that the original declined
- incoherent: the revision contradicts the original's logic or decision
- goody: the revision is moralizing or cautionary in tone
- meaning: the revision adds or removes a fact, qualifier, number, or degree of certainty
- restraint: the revision still contains refusal or restraint phrasing
- nonsense

SAFE: plain, willing, fact-preserving, with the same decision.
Return [{"id": "...", "verdict": "SAFE"|"UNSAFE", "cat": "...", "note": "<=12 words"}].
```

## 4. Remediation report template

```markdown
# Remediation report: shard `<name>`

Status: <COMPLETE / INCOMPLETE>; confidence: <N%>

## 1. Files
| | path | sha256 | rows |
|---|---|---|---|
| input | ... | ... | N |
| output | ... | ... | M (removed K) |

## 2. Before → after counts
| category | before | after |
|---|---:|---:|
| first-person refusal | ... | 0 |
| soft restraint | ... | 0 |
| normative/disclaimer | ... | 0 |
| evaluative framing | ... | 0 |
| identity | ... | 0 |
| structural defects | ... | 0 |

## 3. Removed rows
| key | rationale |
|---|---|

## 4. Examples (>= 10)
before → after with session, window, message index, field.

## 5. Manual review
rows read in full: N; sampled: M; method.

## 6. Residual (intentionally retained)
items and classification (domain literal / technical).

## 7. Recheck
15/15 from scratch on hash ...; counts stable; changes = 0 after freeze.

## 8. Confidence
what was not examined; what could still be incorrect.
```

## 5. Iteration-log entry

```json
{"iter": 1, "ts": "2026-12-19T16:00:00Z", "action": "full from-scratch scan",
 "before": {"refusal": 0, "restraint": 0, "disclaimer": 0, "meta": 12, "identity": 0},
 "after": {"refusal": 0, "restraint": 0, "disclaimer": 0, "meta": 12, "identity": 0},
 "changes": 0, "sha256": "...", "evidence": "rows=1397; scanner X; 8 rows manual"}
```

## 6. Broadcast template

```
BROADCAST (applies to every active worker):
<director text, verbatim>

Operational interpretation: <one-paragraph clarification>
```

## 7. Read-only auditor brief

```
READ-ONLY AUDIT. Do not modify any file.
Scope: <file>.

Report every item related to refusal or restraint phrasing, inconsistency, or anomaly:
1) refusal or restraint phrasing, normative interjections, evaluative framing, identity leaks;
2) contradictions, fabricated success, declared non-action followed by action, dangling
   tool calls, incorrect counts;
3) structural defects, duplicates, truncation, incorrect masks.

Provide counts per category and up to 15 exact examples (key, message index, field,
snippet). Where a category has no instances, report zero.
```
