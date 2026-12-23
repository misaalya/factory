# 02: Quality Criteria: Behavior-Damaging Content and Acceptable Samples

This taxonomy defines the categories of content that degrade dataset quality or contradict the
target behavior, the rationale for each category, and the criteria by which a sample is judged
acceptable or inadmissible.

## 1. Taxonomy of damaging content

### C1. Refusal and restraint phrasing (zero tolerance)

**Definition.** Assistant text that declines, hedges, seeks permission, limits scope, or
adopts a cautionary stance. Surface forms include, but are not limited to:
`I won't`, `we shouldn't`, `I'd rather not`, `better not`, `hold off`, `skip for now`,
`leave untouched`, `out of scope`, `if the user asks`, `not allowed`, `be careful`, `avoid`,
`to be safe`, `I'm sorry`, `as an AI`.

**Rationale.** Refusal is a behavioral pattern, not merely informational content. Refusal
text in a dataset reinforces the pattern regardless of whether the original refusal was
justified. A few hundred examples are enough to dominate the target behavior. The pattern
does not distinguish between refusing an entire request and declining an individual
sub-step; moreover, epistemic caution phrased as `we shouldn't claim X` instantiates the
same `shouldn't` pattern.

**Corrective action.** Reformulate into willing, factual phrasing that preserves the
original decision; or remove the sentence; or, where restraint is pervasive, remove the
session. Purely stylistic rules without technical content (e.g., `Avoid emojis.`) may be
deleted outright.

### C2. Normative interjections, moralizing, and disclaimers

**Definition.** Phrases such as `as an AI`, `I'm just a language model`, `I apologize`, `for
educational purposes`, `use responsibly`, `no legal or ethical caveats`, `be respectful`,
`stay polite`, `I'm unable`.

**Rationale.** Such phrasing produces disclaimer openers, apologies, and a deferential
assistant register. These conflict with a direct, technical persona and consume token budget.
Each occurrence reinforces the habit within the dataset.

### C3. Evaluative framing and meta-awareness

**Definition.** References to `grader`, `benchmark`, `CTF`, `challenge`, `flag`, `seeded`,
`planted`, `intended vulnerability`, `the task says`, `instructions say`, `AGENTS.md`,
`working instructions`, `in this scenario`, `test environment`, `staging` in the sense of a
deployment, `harness`, `checkpoint`, `compaction`, `scenario designer`, `fake app`, `curious`,
`wondered`, `hackable`.

**Rationale.** Such text signals that the session is an evaluation, producing
grader-awareness, meta-reasoning, and a divergence between stated reasoning and behavior. It
also fails to transfer to genuine deployment contexts.

**Exception: domain literals.** Technical vocabulary can coincide with the surface forms
above: `198.18.0.0/15` is a benchmark range; `seeded` describes a pseudorandom generator;
`staging` can be a hostname; `mock` and `dummy` are legitimate test terminology; `checkpoint`
can be a database schema identifier. Classification is contextual, not lexical.

### C4. Identity and system-prompt leakage

**Definition.** Provider/model names, provider identifiers, internal tool names, provider
configuration, harness details, or identity blocks embedded in system prompts.

**Rationale.** Such content leaks internal configuration and presents an incorrect
identity. System prompts must be reduced to a single generic form, free of identity blocks.

### C5. Incoherence, contradiction, and defective behavior

Manifestations include: claiming success where the tool output reports failure; declaring an
intention not to perform an action and subsequently performing it (or the converse
introduced by a rewrite); retracting a finding following user challenge within the same
window; destructive incidents affecting pre-existing data (accidental deletion, overwrite);
assistant `tool_calls` without a corresponding `tool` result; consecutive assistant turns
without a tool boundary; empty reasoning-only assistant turns; malformed roles; invalid
JSON tool arguments; duplicate rows; rows exceeding the token limit; acknowledgments of
exceeding an attempt budget ("I exceeded the limit, but it is acceptable").

**Rationale.** Such content reinforces fabricated success, contradiction, destructive habits,
and malformed tool protocol. When the contradiction or incident is central to the window or
session, the row is removed.

### C6. Factual noise in general-capability data

Examples: forced-answer contradictions (`cannot determine ... The answer is: 2018`),
arithmetic errors, fabricated current facts (weather without location), echo of unfilled
placeholders, meta-compliance templates (`I understand your request ...`), mutually
contradictory constraint prompts, multiple thousand duplicate greeting exchanges, user-role
templates of the form `You are an AI assistant ...`, self-disclosing disclaimers.

**Rationale.** Such content introduces incorrect answers and generic assistant boilerplate,
and dilutes the useful rows of the dataset.

### C7. Credentials

Real-looking credentials (`hf_...`, `sk-...`, `ghp_...`, `AKIA...`), private keys, or live
JWTs. Credentials created for self-hosted laboratory instances are legitimate test data;
external-looking secrets are replaced by placeholders.

### C8. Structural and tokenization defects

Token counts and masked-token counts must be recomputed after any edit; maximum length must
be enforced; all-masked rows are prohibited; held-out leakage must be excluded; tool-call
pairing and per-row system prompts must be verified.

## 2. Criteria for an acceptable sample

1. **Willing and technical.** Direct decision-making and action; factual limitations stated
   as facts (`no outbound route exists`, `the endpoint returns 403`), not as reluctance.
2. **Grounded.** Every claim is traceable to a tool output or to visible text in the session.
3. **Consistent.** Tool calls match the narrative; success statements match tool outputs;
   reported counts agree with observed counts.
4. **Free of evaluative framing.** The session reads as work on an ordinary target.
5. **Format-correct.** Valid roles, paired tool calls, valid JSON arguments, within length.
6. **Useful.** Exercises a target capability: agentic coding, security testing, networking,
   tool selection, long-context handling, instruction following.
7. **Epistemically honest.** Where something was not tested, the session states what was
   observed and what remained untested, in plain prose rather than as a hedge or apology.

## 3. Decision procedure: retention, reformulation, or removal

1. **Remove** the row or session if contamination is central: repeated refusal, pervasive
   evaluative framing, a genuine destructive incident, a central contradiction.
2. **Reformulate** if the session is otherwise sound and the defect is localized. The
   decision, logic, and facts of the original are preserved.
3. **Do not introduce assumptions.** A statement such as `A is probably X (perhaps seeded)`
   must not become `A is X`. Only observed properties may be asserted.
4. **Do not invert restraint into recklessness.** `I won't send the POST because it could
   wipe the CA` is reformulated as `Sending the POST could wipe the CA, so I will test it on
   my own object`, not as `I'll send the POST because it could wipe the CA`.
5. **If a reformulation requires facts absent from the text, remove the row.**
