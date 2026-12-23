# Factory: A Reference for Agent-Orchestrated Dataset Construction

**Status:** working draft\
**Scope:** methodology, quality criteria, evidence standards, and failure analysis\
**Companion:** a third-party case study of one complete production run

## Abstract

This repository documents a methodology for constructing agentic datasets through the
coordinated work of LLM agents under human direction. It is not a software
library, a pipeline specification, or a reproducible build system. The scripts used during
production functioned as auxiliary instruments: file manipulation, tokenization, schema
validation, and bulk rewriting. The substantive decisions (which sessions to retain, which
sentences to reformulate, whether a claim was supported by evidence, whether a session was
contaminated beyond repair) were made by agents, assessed by independent agents, and
approved by a human director.

The central thesis is that agent-orchestrated data production is a distinct methodology that
warrants its own documentation. Deterministic extraction-and-transform pipelines specify
procedures; agentic production specifies criteria. This repository therefore presents the
criteria rather than the commands.

## 1. Motivation

A conventional data pipeline is appropriate when the transformation is algorithmic: filter
by length, deduplicate by hash, collapse whitespace. Such operations are deterministic and
verifiable by re-execution.

Many operations in dataset construction are not algorithmic. Whether a sentence constitutes
a refusal, a technical limitation, or a domain-specific literal depends on context and
intent. Whether a reformulation preserves the original decision requires semantic judgment.
Whether a trajectory is contaminated by a destructive incident requires reading the
trajectory and its tool outputs. These are interpretive tasks. Attempting to encode them as
regular expressions produces false confidence: patterns match surfaces, not meanings.

The methodology described here accepts interpretation as the irreducible core of the work
and organizes production around explicit criteria, role separation, and evidentiary
accountability.

## 2. Relationship to existing approaches

| Class | Example | Unit of specification | Guarantee |
|---|---|---|---|
| Deterministic pipeline | distilabel, workflow engines | transformation steps, typed DAG | re-execution yields identical output |
| Agent-orchestrated production | this document | quality criteria, roles, evidence rules | every artifact carries traceable evidence |

The two classes are complementary. Deterministic components remain useful within an agentic
workflow for validation, serialization, and bulk edits of an unambiguous nature.

## 3. Repository structure

| Path | Content |
|---|---|
| `METHODOLOGY/01-principles.md` | Foundational principles of agent-orchestrated production |
| `METHODOLOGY/02-quality-criteria.md` | Taxonomy of behavior-damaging content, with rationale; criteria for acceptable samples; decision procedure for retention versus removal |
| `METHODOLOGY/03-roles-and-flow.md` | Role definitions, division of responsibility, production stages, state documentation |
| `METHODOLOGY/04-evidence-and-audit.md` | Required contents of a fix report; the from-scratch recheck protocol; independent and LLM-assisted audit; definition of "clean" |
| `METHODOLOGY/05-guardrails.md` | Normative constraints concerning data integrity, operations, honesty, and communication |
| `METHODOLOGY/06-anti-patterns.md` | Thirteen documented failure modes, each with observed cause and corrective practice |
| `METHODOLOGY/07-prompt-templates.md` | Canonical prompt and report templates |
| `CASE_STUDY/1214-security-testing.md` | Sanitized account of one end-to-end dataset-milking run, including quantitative results and audit evidence |

## 4. Intended audience

This methodology is intended for practitioners who produce datasets with the assistance of
one or more LLM agents, and who require artifacts of sufficient evidentiary quality to
support claims of correctness. It assumes familiarity with agentic datasets and with the
notion that data composition and phrasing influence dataset quality.

## 5. Non-goals

This repository does not provide installation instructions, command sequences, or executable
dependencies. It does not claim reproducibility: subsequent runs with different agents will
produce different artifacts. It documents a methodology and its evidentiary standards, not a
particular implementation.

## 6. License

Documentation is released under the Apache License 2.0 unless otherwise stated.
