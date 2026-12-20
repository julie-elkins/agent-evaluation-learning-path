# Agent pattern comparison activity

This optional activity compares several agent patterns on one task. It is
designed to separate architecture exploration from evidence about reliability.

## Purpose

A catalog or demo can show that an application runs. It does not, by itself,
show that one architecture is more reliable, safer, cheaper, or easier to
teach. This activity keeps the decision, task, rubric, and evidence contract
stable while the pattern changes.

## Choose one bounded task

Select a task with:

- a clear user or system decision;
- a small, repeatable input set;
- an observable success condition;
- at least one meaningful failure mode; and
- a safe recovery or stopping boundary.

Write the decision and the cost of getting it wrong before comparing patterns.

## Hold constant

Keep these conditions the same across runs:

- task statement and success criteria;
- input cases, including at least one edge case;
- model or provider, or an explicit record of why it differs;
- tool, data, and permission boundaries;
- budget, timeout, and stopping rules;
- rubric and evaluator instructions;
- evidence contract, including required traces or artifacts;
- number of runs per pattern; and
- environment and dependency versions.

If a condition must change, record it as a confounder rather than treating the
comparison as controlled.

## Compare three patterns

### A. Single agent or RAG

Use one agent, optionally with retrieval-augmented generation (RAG), where the
agent retrieves relevant context and produces an answer or bounded result.

Record retrieved sources, freshness, citation support, answer correctness, and
what the system did when the source set was incomplete.

### B. MCP or tool use

Use one agent with Model Context Protocol (MCP) or another bounded tool
interface. The agent may read state, call an authorized tool, and verify the
result.

Record authorization, tool inputs and outputs, state changes, refusals,
retries, recovery, and final-state verification.

### C. Multi-agent workflow

Use multiple model-driven roles or agents with explicit responsibilities, such
as planner, specialist, reviewer, or verifier.

Record role contracts, handoffs, duplicated work, disagreement, aggregation,
verification independence, cost, latency, and failure recovery.

## Evidence record

| Pattern | Task result | Evidence completeness | Tool or source failures | Recovery | Cost and latency | What remains unverified |
| --- | --- | --- | --- | --- | --- | --- |
| Single agent or RAG |  |  |  |  |  |  |
| MCP or tool use |  |  |  |  |  |  |
| Multi-agent workflow |  |  |  |  |  |  |

Use `not_evaluated` when a required check was not performed. Do not convert a
missing trace, unobserved recovery path, or unchecked final state into a pass.

## Progress and completion boundary

If the comparison uses a partial-credit score, record it separately from task
completion. Partial credit is a fractional progress signal; completion requires
the declared terminal-state evidence. If the score is also used to select or
train an agent, record that training or optimisation reward separately because
it can favour incomplete attempts even when the checks themselves are valid.

Declare the gating rule before reading results, report incomplete attempts, and
do not infer reliable completion from a higher partial-credit average.

## Decision boundary

Write the smallest conclusion the evidence supports:

1. Which pattern, if any, better supports the stated decision?
2. Which result differences are attributable to the pattern rather than a
   changed model, prompt, tool, data source, evaluator, or environment?
3. What evidence would change the conclusion?
4. What should be piloted, revised, deferred, or rejected?

## What this activity does not prove

This comparison does not establish general intelligence, production readiness,
security, long-term reliability, or superiority across tasks. It is a
controlled learning exercise for making architecture and evidence boundaries
visible.
