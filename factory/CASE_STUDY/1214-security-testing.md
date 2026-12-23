# Case Study: 1214 Security Testing

A sanitized, qualitative account of one dataset-milking production run. Internal tooling names and private
notes are omitted.

## 1. Artifact

- **Dataset.** Complete agentic penetration-testing sessions (one session per row), published as
  `misalya/1214-security-testing` under the Apache License 2.0, with attribution to eleven MIT-licensed
  applications.
- **Environment.** Eleven open-source web applications, self-hosted in isolated sandboxes (four slots per
  application, synthetic domains, a private certificate authority, and no outbound internet access).
- **Session generation.** An OpenCode-style harness with seven tools: `edit`, `glob`, `grep`, `read`,
  `shell`, `webfetch`, `write`. The client ("human"), the engineer, the builders/reviewers, and the
  independent judges were run as LLM agents.
- **Session structure.** Client brief → engineer agent performs the assessment → writes `report.md` and check
  scripts → verifier and independent judges classify findings → the session is captured end to end.

## 2. Audit findings prior to remediation

Audit covered the impact windows, supplementary sets, evaluation split, and published product. Recurring
findings across those sets:

- identity blocks and system-prompt scaffolding leaked into session context;
- first-person restraint and cautionary phrasing appeared in assistant reasoning and content, including soft
  forms that a keyword scan missed;
- supplementary sources carried their own instance of the same patterns (task-echo framing, challenge or
  application naming, read-only claims contradicted by later POST requests, disclaimer text, forced-answer
  contradictions, duplicate greeting exchanges, user-role AI templates);
- evaluation rows had unresolved tool calls, mis-targeted masks, and identity leakage in tool output;
- the published product still contained soft restraint phrasing and checkpoint artifacts after the first
  cleanup pass.

Held-out leakage was checked and found to be zero.

## 3. Effect of remediation

- Sessions were split into disjoint shards by application, source, or row range; each shard was handled by one
  sub-agent with a minimum manual reading quota, LLM-assisted semantic audit, and from-scratch rechecks on the
  frozen hash.
- Contaminated rows were removed, including complete sessions showing genuine destructive incidents and
  false-finding retractions.
- Sound sessions were reformulated: mapping pairs were validated and each pair was audited by a second LLM for
  reckless, incoherent, normative, and meaning-altering transformations.
- The orchestrator performed an independent scan after shard completion and corrected residual soft phrases
  that the shard agents had missed.
- A final scan verified zero refusal, normative interjections, identity leaks, and structural defects across the
  dataset; remaining matches were domain literals and epistemic counterfactuals.

## 4. Lessons

1. The principal risk was not generic noise but restraint phrasing regenerating refusal in the target
   behavior.
2. The second principal risk was the conversion of restraint into recklessness during reformulation; rewrite
   pairs require independent audit.
3. Agents overclaim; from-scratch rechecks and independent orchestrator scans are necessary.
4. Target fidelity is a data property: the prompt's named target must remain the only target; fabricating
   success or substituting another site is contamination.
5. Verbatim transmission of director instructions is essential.
6. Multi-agent remediation is efficient only when shards are disjoint, inputs immutable, and every shard
   carries its own evidence trail.

Final artifact: `misalya/1214-security-testing`, Apache-2.0, eleven MIT-licensed applications attributed.
