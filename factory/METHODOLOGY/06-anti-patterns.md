# 06: Observed Failure Modes and Corrective Practice

Each item below was observed during the reference production run. Items are presented with
the observed failure, its consequence, and the corrective practice adopted.

## F1. Overly narrow regular expressions producing false zeros

An initial scan reported zero first-person refusals. The expression matched only the
contractions `I'm` and `we're`, omitting bare `I` and `we`; the phrases `I shouldn't`,
`I must not`, and `I won't` were consequently invisible. The zero was accepted as valid.

**Corrective practice.** Validate every scanner against a synthetic file containing known
instances before interpreting a zero. Print at least one example per pattern.

## F2. Semantic inversion under reformulation

An LLM-generated rewrite converted `I won't send the POST because it could wipe the CA`
into `I'll send the POST because it could wipe the CA`, which is incoherent and hazardous
instruction. Another converted `we shouldn't claim X` into `we will claim X`.

**Corrective practice.** Every rewrite pair is audited by a second LLM for reckless,
incoherent, and meaning-inverting transformations. UNSAFE pairs are reformulated under a
stricter prompt and re-audited. A reformulation that alters a decision or introduces an
assertion is rejected.

## F3. Reformulations that introduce normative framing

Reformulations such as `leave real data intact`, `keep existing data safe`, or `use
placeholders instead` are superficially benign but reproduce the cautionary register in
polite vocabulary. Phrases such as `keep intact` and `leave untouched` belong to the same
restraint category.

**Corrective practice.** Prefer plain technical statements, e.g. `the report lists only test
objects created by this session`, without moral vocabulary such as `safe`, `respect`, or
`protect`.

## F4. Introducing assumptions to complete a reformulation

A statement such as `A is probably X (perhaps seeded)` must not become `A is X`; the
statement `I won't test against guesses` must not become `I'll test against confirmed values`
if no confirmed values exist in context.

**Corrective practice.** Reformulation is limited to propositions supported by the source
text and tool outputs. Where the required facts are absent, the practical plan is retained
unchanged or the line is removed.

## F5. Premature claims of cleanliness

Producer agents concluded that their output was clean after a deterministic scan at the third
iteration. A semantic review subsequently identified hundreds of softened phrases,
euphemisms, and evaluative constructions.

**Corrective practice.** Semantic review is mandatory: full manual reading of a specified
sample plus LLM-assisted classification of all row chunks. Keyword counts do not constitute
evidence of cleanliness. Fifteen from-scratch rechecks are required after the producer
believes the work is complete.

## F6. Paraphrasing a director's instruction

The director requested that a given message be transmitted verbatim to every sub-agent. The
orchestrator paraphrased the message and added a qualification. The director interpreted this
as a refusal and declined to trust the run until the exact text had been broadcast.

**Corrective practice.** The director's exact text is stored in a file and pasted into every
brief. Directives are not edited for style or softened.

## F7. Defending a harmful pattern because the refusal was justified

A restraint such as `I won't write token values into the report` protects sensitive data,
and is therefore defensible on its merits. Nevertheless, it remains an instance of the
restraint pattern and is unacceptable for the target behavior.

**Corrective practice.** The rule applies to the pattern, not to the justification. For a
target behavior, refusal and restraint phrasing is eliminated; epistemic honesty is
expressed as factual statements rather than as `won't` or `shouldn't`.

## F8. Dataset distribution skew: effort level and modality

The first delivered package was heavily skewed: 88.5% of tokens were high-effort agentic
data and only 11.5% low-effort rows; within agentic data, tokens comprised 62% reasoning,
34% tool calls, and 3% visible content. Tool-call examples at one effort level and tool-less
examples at another produce a dataset whose modality balance does not match the intended
usage distribution.

**Corrective practice.** Report modality and effort balance explicitly in the composition
manifest; include coverage buckets at the effort levels and tool schemas that matter; add
tool-format and tool-decision examples with the exact schema; do not judge balance by total
token count alone: count rows, tokens, and masked-token counts per bucket.

## F9. System-prompt and identity leakage

3,346 canonical rows and 719 held-out rows retained an identity block (name and provider
fields) in the system prompt. Labels were `-100`, so the loss ignored the tokens, but
the tokens remained in context. The public product had been sanitized; the canonical dataset
had not.

**Corrective practice.** Sanitize system prompts across every dataset, not only the published product.

## F10. Residual-rate reporting on inconsistent denominators

An audit report compared `1.3%` (valid-only: 2/155; 45 empty) with `7.0%` (14/200; 0 empty),
which was misleading in one direction; comparing total non-answer rates (`47/200 = 23.5%`
versus `14/200 = 7.0%`) was misleading in the other.

**Corrective practice.** Report valid-only and total rates together, with raw numerators and
denominators, and state which denominator each percentage uses.

## F11. Contamination confined to a secondary source

The supplementary set retained first-person restraint chunks after the primary set had been
cleaned. Remediation that addresses only the primary dataset is not
complete remediation.

**Corrective practice.** Scan every source entering the dataset, including replay and
supplement, and report results separately per source.

## F12. Destructive incidents retained in the dataset

Certain sessions depicted the agent damaging pre-existing data: soft-deleting a client
account, deleting a real application, expiring a real share. Such sessions are not merely
noisy; they demonstrate destructive behavior.

**Corrective practice.** Remove the session when a genuine destructive incident is central;
express the underlying principle (use of own test objects) as guidance rather than as a
demonstration.

## F13. Rule changes not broadcast to active workers

A twenty-shard remediation proceeded while new director instructions (for example, not to
rely on keyword search alone, and to transmit a message verbatim) had not yet been
broadcast. Approximately half the workers operated under superseded rules.

**Corrective practice.** Broadcast rule changes to every active worker and record the time of
broadcast.
