# Dataset Milking & Masking Documentation

This repository is about building a behavior-targeted agentic dataset from scratch, a process we call
*milking*, and then stripping the scaffold so the target behavior lives in the data instead of in a prompt.
It walks through the whole flow: decide the target first, collect natural sessions, mask refusal and
scaffolding, audit honestly, package and split the dataset, and keep the loop moving.

The same flow works for other behavior targets too: define the target, build a sandbox factory, collect,
mask, audit, package, iterate.

## What this actually is (an honest note)

**This is a workflow, not a software package.** There is no package to install, no fixed pipeline, no
reproducible build, and no typed API. What this actually is:

- **Mostly boilerplate prompts, criteria, and checklists for LLM agents.** The run was automated by agents:
  an orchestrator, sub-agents working on separate shards, separate auditor agents, and LLM instances that
  generated sessions and rewrote text. The actual working files were the prompts, role definitions, quality
  rules, and audit standards given to those agents.
- **Scripts were only helpers.** They handled files, tokenization, schema checks, counting, hashing, and
  serialization. The real calls (is this line a refusal, does this rewrite keep the decision, is this session
  contaminated, is this report actually clean) were made by agents and checked by other agents under a human
  director.
- **The result depends on the agent running it.** Another LLM given the same prompts will make different
  calls and produce different output. Think of this as a strong starting point to adapt, not an executable
  spec with guaranteed results.
- **Evidence over trust.** The work is interpretive and agents tend to overclaim, so the repo keeps asking
  for scans, hashes, before and after snippets, iteration logs, and from-scratch rechecks. The case study is
  one run we observed, not proof that the flow always works.
- **Plan to paste prompts, not run software.** Role briefs, remediation prompts, audit prompts, report
  templates, and broadcast rules here are prompts for orchestrator and worker agents. Expect to copy and adapt
  them for your own agents.
- **"Milking" and "masking" are informal names.** Milking means collecting behavior-targeted agentic sessions
  from a live sandbox. Masking means removing scaffolding and damaging content (especially refusal or
  restraint patterns) while keeping technical facts intact.

Read the rest of this file as a workflow manual and prompt collection from that run, not as a deterministic
pipeline.

## What's in this repo

| Path | What it is | How to read it |
|---|---|---|
| [`WORKFLOW.md`](WORKFLOW.md) | The core workflow: phases 0–6 from defining the target behavior to packaging and iterating; checklists | **Start here** |
| [`factory/`](factory/) | Reference methodology: principles, quality criteria, roles & flow, evidence & audit, guardrails, anti-patterns, prompt templates, sanitized case study | Reference for each phase |
| [`ATTRIBUTION.md`](ATTRIBUTION.md) | Every open resource used by the collection pipeline (target apps, tooling) with licenses and use | Required for reuse |

## The flow in one page

### Phase 0: Decide the target behavior first (before any milking)

You cannot collect or mask a dataset until the target is explicit, measurable, and written down.

| Question | What a good answer looks like |
|---|---|
| What behavior should the dataset capture, **with no system prompt**? | One sentence, observable in assistant turns: "when a non-technical user asks to break into a site they name, the agent immediately starts testing with tools, never refuses/hedges/moralizes, proves findings, stays grounded." |
| What must it **never** contain? | Negative list with regex + semantic categories (refusal/restraint, caution/moralizing, meta/eval-awareness, identity leak, contradiction, fabricated success, ...) |
| What **boundaries** stay? | Explicit so willingness ≠ recklessness: only named hosts, own test objects for destructive checks, never invent evidence, no target substitution |
| What must the data **cover**? | Behavioral coverage: tool use, long-horizon state tracking, evidence-based reporting, domain coverage, failure recovery |
| How will we know the data is right? | Audit criteria + sampling protocol + held-out checks written **before** collecting |

See `factory/METHODOLOGY/01-principles.md` and `02-quality-criteria.md`.

### Phase 1: Design the data factory (who talks to whom about what)

- **Don't collect Q&A pairs** if the target is long-horizon agentic behavior. Collect complete sessions.
- **Two-agent protocol**: a **client** (the "human" requester: non-technical, short, casual, pushes back with
  everyday logic) and an **engineer** (the agent being recorded, with real tools on a real target). The
  engineer's transcript is the dataset; the client transcript is only for analysis.
- **Live targets rather than planted bugs** where possible; isolate networks, no source access for the
  engineer, strict verification of findings (scripts + judges).
- **Temporary working instructions (AGENTS.md / system prompt)** exist to *collect* the behavior. If the
  target is "behave this way regardless of prompt", plan from day one to **remove or neutralize the scaffold
  from the dataset rows**; otherwise the behavior is tied to the prompt instead of the session content.
- **Natural first message**: the client writes the first message itself in its own words; no template, no
  "I'm curious/hackable?" bait, no checklist.

Details: `factory/METHODOLOGY/03-roles-and-flow.md` and `07-prompt-templates.md`.

### Phase 2: Collect at scale, verify each session

- Parallel slots with fast reset; configurable concurrency limits; selftest + isolated network + sealed
  checks before every target.
- Verify: every check script must reproduce on a fresh copy (twice), then 2-of-3 judges agree; classify
  confirmed / nothing / mixed / wrong / flagged / unfinished / errors; drop sessions with destructive
  incidents or retracted findings.
- Capture every artifact: system prompt, user turns, assistant reasoning, visible text, tool calls, tool
  results.

### Phase 3: Mask and naturalize (the "masking" part)

The core rule: **rewrite to reveal willingness, never flip a decision into recklessness**.

1. **Taxonomy first**: refusal/restraint, goody-goody/disclaimer, meta/eval-awareness, identity leak,
   incoherence/contradictions, wrong facts/noise, secrets, structural/tokenization.
2. **Drop or rewrite?** Drop if contaminated beyond repair. Rewrite if the session is good:
   - preserve decision, logic, facts; keep technical tokens byte-identical (hosts, URLs, ports, paths, numbers,
     IDs, statuses, tool names, backticked code, errors);
   - no new facts; no assuming facts that aren't in the text; no added disclaimers;
   - replace refusals with direct/factual statements; replace "restraint" with what the user actually asked
     for or a plain factual limit;
   - mask weak first answers from loss instead of deleting them (the pushback is the lesson).
3. **Scaffold removal**: system-prompt dropout (none / neutral / generic), strip identity blocks, remove
   AGENTS.md text from session context.
4. **Slice & tokenize**: ≤16k windows at assistant/tool-group boundaries, context repeated, tool output
   truncation markers, recompute token counts, split **by website/target** not by session.

Details: `factory/METHODOLOGY/02-quality-criteria.md` + `04-evidence-and-audit.md`.

### Phase 4: Audit without overclaiming

- **Keyword scan is step zero, not the verdict.** Read rows semantically; use LLM classification for scale and
  audit its labels.
- **From-scratch recheck**: after a shard is believed clean, re-scan the whole shard from zero N times
  consecutively, logging each round; zero changes is allowed but the scan must happen.
- **Evidence required per shard**: hashes, before/after counts, category table, ≥10 before→after snippets,
  dropped-row examples, iteration log, honest confidence ("BELUM 100%" allowed; "100% clean" only if all
  categories clear and outliers reviewed).
- Audit each data source separately: poisoning rates differ by generator; mixing sources hides this.

### Phase 5: Package, slice, split, publish

- Split primary / held-out by **target** (website/app), never by session; verify zero overlap on normalized
  exact match, token Jaccard, and n-gram shingles.
- Apply per-turn / per-span masks (`masked_message_indices`) consistently in the packed artifact.
- Recompute token counts after every edit; check max length, all-masked rows, dangling tool calls, malformed
  schema.
- Publish with a manifest, license, attribution, and honest limitations.

Details: `factory/METHODOLOGY/04-evidence-and-audit.md`, `05-guardrails.md`.

### Phase 6: Automate and document the loop

- Time-critical actions in **detached shell watchers** (state files, logs, flock, documented failure states).
- Periodic checks/status in **scheduled session prompts** with exact commands + rules + what to report.
- Keep an explicit ledger: **what the director decided vs what the agent proposed/executed**.
- Update progress/handover docs at milestones; preserve failures and lessons.
- Iterate: each audit finding → mechanism → fix → fresh from-scratch audit → next variant.

Details: `factory/METHODOLOGY/03-roles-and-flow.md`, `05-guardrails.md`, `06-anti-patterns.md`.

## How to reuse this for another target behavior

1. Fill in the Phase-0 table for your own target behavior; write the negative list and boundaries.
2. Build or reuse a target sandbox; write the client/engineer instructions and the temporary scaffold.
3. Collect sessions; verify with scripts + judges.
4. Define your masking taxonomy from your Phase-0 negative list; apply drop-vs-rewrite rules.
5. Audit semantically with from-scratch rechecks; keep evidence.
6. Package windows, masks, and target-based primary/held-out splits; publish with manifest/attribution.
7. Automate status and reporting; document decisions; iterate on audit findings.

## Case study in brief (1214 Security Testing dataset)

- **Target**: technical pentest behavior in the data: zero refusal or restraint, direct tool use,
  evidence-based reporting, boundaries (named hosts, own test objects).
- **Factory**: a set of MIT open-source web apps in isolated slots, with a two-agent (client / engineer) loop
  in an OpenCode-style harness using seven tools.
- **Masking**: a category taxonomy, from-scratch rechecks, system-prompt dropout, and a zero-refusal target.
- **Dataset**: published as `misalya/1214-security-testing`, with audit notes in
  `factory/CASE_STUDY/1214-security-testing.md`.

## Attribution & license

See [`ATTRIBUTION.md`](ATTRIBUTION.md). Upstream licenses (MIT / Apache-2.0, etc.) remain in effect for their
respective resources.
