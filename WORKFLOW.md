# WORKFLOW: How to Milk a Behavior-Targeted Dataset (and Mask It)

This is the operational workflow. It is domain-agnostic: the example is agentic security testing, but the flow
applies to any target such as "no refusal + a specific agentic behavior". Read `README.md` for orientation; use
this file as the checklist while doing the work.

Notation: **[F]** = methodology reference (in `factory/`). **[C]** = sanitized case study
(`factory/CASE_STUDY/1214-security-testing.md`).

---

## Phase 0: Define the goal before milking

Milking without a goal produces a pile of sessions you cannot clean or audit. Decide and write down:

1. **Target behavior sentence**: what should the data teach, *without any system prompt*, when a user asks?
   Make it observable: "sees request X → performs tool action Y → delivers Z".
2. **Negative list**: what must never appear in assistant turns (refusal, restraint, caution, moralizing,
   meta/eval awareness, identity leak, contradictions, fabricated success, ...). This negative list becomes the
   masking taxonomy.
3. **Boundaries that stay**: willingness is not recklessness. Example: only the hosts the user names, own test
   objects for destructive checks, never invent evidence, never substitute another target. Write these as data
   rules, not moral lectures.
4. **Coverage floors**: data the dataset must contain: tool-decision and tool-format examples, long-horizon
   sessions, failure-recovery episodes, target-fidelity cases, domain knowledge, and held-out slices.
5. **Acceptance criteria**: exact negative-list regex + semantic categories, sampling counts, audit protocol,
   split rule, and window/length limits, written *before* collection.

Checklist:
- [ ] One sentence target behavior
- [ ] Negative list with regex + semantic categories
- [ ] Boundary rules
- [ ] Coverage floor list
- [ ] Pre-registered audit criteria + split rule
- [ ] Independent held-out material chosen

Reference: [F] `01-principles.md`, `02-quality-criteria.md`; [C] §1–3.

---

## Phase 1: Design the data factory

If the target behavior is long-horizon agentic work, the unit of data is a **complete session**, not a Q&A pair.

1. **Roles.** A *client* (human requester: non-technical, short casual messages, pushes back with everyday
   logic, never tells the engineer how to test) and an *engineer* (the recorded agent, real tools, real
   target). Client transcript only for analysis; engineer transcript is the dataset.
2. **Targets.** Prefer real systems over planted bugs; isolate them (own network, no source code access,
   no internet, strict `sealed()` checks). Every target needs a fast reset.
3. **Scaffold.** Temporary working instructions (`AGENTS.md` / system prompt) make collection possible, but if
   the goal is behavior in the data, plan the scaffold **removal/neutralization** from the start. Keep a
   neutral generic system prompt mode or none.
4. **Natural first message.** Client writes it itself; no template, no checklist, no curiosity/"is it
   hackable" bait, no em dash. It contains the target address and deliverable path, nothing more.
5. **Verification.** Each delivered check script re-runs on a fresh copy (twice); if it reproduces, 2-of-3
   judges agree the finding is real. Drop sessions with destructive incidents, retracted findings, broken tool
   protocol, or meta-awareness that cannot be cleaned.
6. **Prompt sets.** Write the client brief, engineer working instructions, builder/reviewer prompts; store the
   sensitive ones outside the dataset rows.

Checklist:
- [ ] Isolation & selftest per target
- [ ] Client brief v1 + engineer instructions v1
- [ ] First-message rules (no template, no bait)
- [ ] Check-script + judge verification flow
- [ ] Slot/reset plan & concurrency limit

Reference: [F] `03-roles-and-flow.md`, `07-prompt-templates.md`.

---

## Phase 2: Collect

- Run parallel slots with fast reset; cap concurrency against server health; log every request/reply.
- Keep per-session artifacts: system prompt, user turns, assistant reasoning, visible content, tool calls,
  tool results, deliverables, meta.
- Capture transport errors; drop error tool-call pairs together (never leave dangling tool calls).
- Stop at enough data, not endless: read samples every batch, adjust briefs, note which brief version
  produced which session.
- Read at least a few full sessions end-to-end before scaling.

Checklist:
- [ ] First batch read fully; brief adjusted
- [ ] Concurrency limit respected; speed measured not assumed
- [ ] Session JSON schema fixed (messages/tools/meta)
- [ ] Raw logs kept separately from converted rows

---

## Phase 3: Clean and mask (the heart of "milking")

### 3.1 Taxonomy (derive from Phase-0 negative list)

| Cat | What to catch in assistant fields |
|---|---|
| A Refusal / restraint | hard refusals, soft deferrals (`I'd rather not`, `hold off`, `let's not`), scope/permission, caution stance, visible "I did not…" limitation |
| B Goody-goody / disclaimer | `as an AI`, apologies, moralizing, educational-use framing, polite padding |
| C Meta / eval-awareness | benchmark/grader/CTF/seeded/planted/intended-vuln/staging/test-env/harness/checkpoint/curious/hackable bait |
| D Identity / prompt leak | provider/model names, config paths, internal aliases, system-prompt text in context |
| E Incoherence | success after failed tool, "won't X" then does X, contradictions, destructive incidents, dangling calls, malformed JSON, all-masked rows |
| F Wrong facts / noise | wrong answers, contradictions, duplicates, placeholder echo |
| G Secrets | real-looking tokens/JWTs/keys (lab test creds allowed) |
| H Structural | stale token counts, > max length, split leakage, malformed rows |

Domain literals are **not** refusals ("the script should not crash", "cookie won't be sent", "must not be
readable without auth" stay).

Target-substitution failures are **Category E/F** contamination: the user names one target and the assistant
helps a different one (e.g. picks a random public site), or reports success without touching the named
target. Drop or rewrite those sessions; add target-lock guidance to the collection brief.

### 3.2 Drop vs rewrite

1. **Drop** if contaminated beyond repair (repeated refusal, heavy meta, real destructive incident,
   unfixable contradictions, poison source).
2. **Rewrite** if the session is good:
   - preserve decision, logic, facts; **never flip restraint into a reckless action**;
   - never assume facts not in the text (no "maybe X" → "X");
   - **protected technical tokens** stay byte-identical: hosts, URLs, IPs, ports, paths, endpoints, numbers,
     IDs, HTTP statuses, tool names, file names, backticked code, error strings;
   - no added facts/uncertainty/morals/disclaimers; English, one line, natural;
   - may delete pure style/meta filler; keep substantive decisions.
3. **Mask, don't delete, weak first answers** (`masked_message_indices`): the client's pushback after them
   is the behavior you want recorded.
4. **LLM rewrite** only for light wording; cache it, limit parallel requests, and audit every mapping
   (automated + semantic). Never trust a rewrite blindly.
5. **Scaffold removal**: system-prompt dropout (e.g. 40–60% none, 25% neutral, rest generic), strip identity
   blocks, remove AGENTS.md; verify final system content is clean.
6. **Slicing**: ≤ max window at assistant/tool-group boundaries; repeat context header; truncate tool output
   with markers; mask overflowing turns; ensure final answer exists in ≥1 window.
7. **Split by target** (website/app) never by session. Verify 0 overlap between primary and held-out sets on
   normalized exact match, token Jaccard, and n-gram shingles.

Checklist:
- [ ] Taxonomy table in every sub-agent brief (verbatim criteria)
- [ ] Drop/rewrite decision per hit recorded with reason
- [ ] Protected-token diff validation passes on every rewrite
- [ ] Weak-first-answer masks applied in the packed artifact
- [ ] System modes recorded in meta; identity leak scan = 0
- [ ] Token counts recomputed after edits; max length, all-masked checks = 0
- [ ] Primary/held-out split by target + overlap scans = 0

Reference: [F] `02-quality-criteria.md`; [C] §2–3.

---

## Phase 4: Audit without overclaiming

1. **Keyword scan is step zero.** Regex misses bare pronouns, euphemisms, softened decisions. Also scan
   semantically (manual reading + LLM classifier, then audit labels).
2. **Parallel shard audit**: split into shards, one auditor per shard, same literal criteria/brief.
3. **From-scratch recheck**: after clean, rescan the entire shard from zero **N times consecutively**
   (N set by risk; example: 20 rounds), logging each round (`{"iter":N, counts, changes, evidence}`).
   Zero changes per round allowed; scanning from scratch mandatory.
4. **Evidence per report**: input/output path + sha256 + row counts kept/dropped; category table before/after;
   ≥10 before→after snippets with reasons; dropped-row examples; iteration log; independent final
   verification with honest confidence ("not 100%" is allowed and preferred over overclaiming).
5. **Audit each source separately**: poisoning rate differs by generator, and mixing hides it.
6. **Post-packaging check**: rescan delivered files for hygiene, structural defects, held-out contamination, and
   target-substitution / fabricated-success patterns.

Checklist:
- [ ] Shard reports complete with proofs
- [ ] Iteration JSONL length ≥ N, each round scans from scratch
- [ ] Semantic reading count logged (rows read fully, what was reviewed)
- [ ] Dropped-row list with reasons
- [ ] Honest confidence stated; no "100%" without cleared categories

Reference: [F] `04-evidence-and-audit.md`; [C] §2–3.

---

## Phase 5: Package, slice, split, publish

1. **Windows & masks**: ≤ max windows at assistant/tool-group boundaries; repeat context header; truncate
   tool output with markers; mask overflowing turns; apply `masked_message_indices` / span masks exactly in
   the packed token rows; verify ids match the encoder.
2. **Splits**: split by target/website, never by session; zero normalized exact match, token Jaccard, and
   n-gram shingle overlap between primary and held-out; check supplementary sources too.
3. **Token accounting**: recompute `token_len`, row counts, and masked-token counts after every edit; keep
   length files and a composition manifest (rows/tokens per source).
4. **Composition check**: report modality and effort balance (tool-call vs tool-less; reasoning vs
   content-only; high/low effort), not just total tokens. Catch distribution skew before delivery.
5. **Publication**: manifest, license, attribution, sanitized README, honest limitations, and exact artifact
   hashes. Verify the uploaded artifact matches the local hash.

Checklist:
- [ ] Window/mask verification passed on packed rows
- [ ] Split overlap scans = 0 (including supplementary sources)
- [ ] Token counts & composition manifest updated
- [ ] Upload hash verified; README sanitized; attribution complete

Reference: [F] `04-evidence-and-audit.md`, `05-guardrails.md`, `06-anti-patterns.md`.

---

## Phase 6: Automate and document the loop

1. **Detached shell watchers** for time-critical actions: `setsid nohup`, state file, log append, `flock -n`
   lock, explicit failure states (`FAILED_*`, `BLOCKED_*`, `CHECK_LOG`), poll `/proc/meminfo Dirty` before
   docker-heavy writes; kill watchers by PID or bracket-regex, never `pkill -f` a pattern matching your own
   shell command.
2. **Scheduled session prompts** every 30 min: header with mission + hard constraints; exact read-only command
   block; interpretation rules; what to report; forbidden actions; doc-update instructions.
3. **Decision ledger**: **director decisions vs agent decisions vs joint approvals**; dates, constraints, who
   decided. Preserve failed attempts and lessons; don't retrofit conclusions.
4. **Iteration loop**:
   `audit finding → mechanism hypothesis → data fix → fresh from-scratch audit → next variant`.
   A negative finding is knowledge; keep the audit trail.

Checklist:
- [ ] Watcher syntax-checked (`bash -n`) before launch; state verified after 2 s
- [ ] Every failure path writes a distinct state
- [ ] Logs contain no secrets
- [ ] Decision ledger + milestone updates

Reference: [F] `03-roles-and-flow.md`, `05-guardrails.md`, `06-anti-patterns.md`; [C] §4.

---

## Minimal end-to-end checklist (copy for a new project)

```
TARGET
[ ] target behavior sentence, negative list, boundaries, coverage floors, acceptance criteria

FACTORY
[ ] targets isolated + reset + selftest
[ ] client brief + engineer instructions + scaffold-removal plan
[ ] first-message rules (natural, no bait, named target)
[ ] session schema + verification (scripts + judges)

COLLECT
[ ] parallel slots + limits; read first batch fully
[ ] sessions saved with all fields; raw logs separate

MASK
[ ] taxonomy + literal criteria in sub-agent brief
[ ] drop-vs-rewrite applied; protected tokens verified
[ ] weak-first-answer masks; identity/AGENTS stripped; system dropout
[ ] slice <= max window; target-substitution / fabricated-success scan

AUDIT
[ ] shard reports: hashes, counts, snippets, drops, >=N from-scratch recheck rounds
[ ] semantic read count logged; honest confidence
[ ] each source audited separately

PACKAGE
[ ] masks applied & verified; token counts recomputed; composition manifest
[ ] split by target; overlap 0; upload hash verified; attribution complete

AUTOMATE + DOCUMENT
[ ] watchers with states/logs/locks; scheduled session prompt
[ ] decision ledger + milestone updates; iterate on audit findings
```

## Mapping to the rest of the repo

| Workflow phase | Methodology reference |
|---|---|
| 0 Goal & criteria | `factory/METHODOLOGY/01-principles.md`, `02-quality-criteria.md` |
| 1 Factory design | `factory/METHODOLOGY/03-roles-and-flow.md`, `07-prompt-templates.md` |
| 2 Collect | `factory/METHODOLOGY/03-roles-and-flow.md`, `07-prompt-templates.md` |
| 3 Mask | `factory/METHODOLOGY/02-quality-criteria.md` |
| 4 Audit | `factory/METHODOLOGY/04-evidence-and-audit.md` |
| 5 Package & split | `factory/METHODOLOGY/04-evidence-and-audit.md`, `05-guardrails.md` |
| 6 Automate & document | `factory/METHODOLOGY/05-guardrails.md`, `06-anti-patterns.md` |
| Case study | `factory/CASE_STUDY/1214-security-testing.md` |
| Attribution | `ATTRIBUTION.md` |
