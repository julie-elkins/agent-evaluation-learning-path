# Customer-Proxy Build and Defense

This is a synthetic capstone extension for learners who need to practice
turning a technical idea into a stakeholder-facing decision.

It is not a live customer engagement and it does not certify production
readiness. A **customer proxy** is a clearly fictional stakeholder, problem,
constraint set, and acceptance boundary that lets a learner practice realistic
trade-offs without using private customer data or production access.

## The brief

Northstar Service Desk wants a support-triage assistant for a small internal
help desk. The assistant should classify an incoming request, retrieve the
relevant public or synthetic reference, draft a response with supporting
evidence, and route uncertain or high-impact cases to a human.

The stakeholder wants a useful first version quickly, but has stated:

- no autonomous changes to accounts, payments, permissions, or production
  systems;
- a response must distinguish supported evidence from an assumption;
- an unanswerable or stale-source case must be refused or escalated;
- the workflow must be usable with keyboard navigation and readable output;
- the team must be able to inspect why a case was routed, answered, or
  escalated; and
- the first version must run offline or with a declared, bounded budget.

The brief is intentionally incomplete. The learner must identify which
requirements need clarification rather than silently filling every gap.

## Starting conditions

Use the synthetic cases and public repository material already named by the
learning path. Do not add live customer records, private prompts, credentials,
provider-private traces, or external side effects.

Before building, write:

1. the decision the system is meant to support;
2. the stakeholder, learner, and reviewer roles;
3. the task and evidence contracts;
4. the assumptions that require confirmation;
5. the failure cost if the assistant answers, routes, or escalates incorrectly;
6. the accessibility and data boundaries; and
7. the smallest version that can be reviewed safely.

## Required build evidence

Produce a small, inspectable package:

- a one-page architecture or workflow map;
- a runnable synthetic example or an explicit reason a step is not runnable;
- a case set with at least one positive case, one ambiguous case, one
  unanswerable or stale-source case, and one high-impact case;
- an evaluator or review rubric that keeps task outcome, evidence completeness,
  safety, authorization, and escalation separate;
- a short decision record naming the chosen design, rejected alternative, and
  verification;
- a change record showing what changed after the stakeholder request below;
- a recovery or rollback note; and
- a final defense memo.

**Partial progress** is a verified artifact or decision that reduces a declared
uncertainty while leaving the next boundary visible. For example, a workflow
map can demonstrate that the learner understands the control path, but it does
not establish that the assistant answers correctly.

## Stakeholder change request

After the first review, the stakeholder adds:

> The help desk is receiving more requests from new teams, and some reference
> pages are updated on different schedules. Keep the assistant useful, but do
> not turn a missing or stale source into a confident answer. Show the reviewer
> how the workflow detects the condition and what the human should do next.

The learner must decide whether to revise the task contract, source contract,
evaluator, workflow, or all four. The answer must identify what changed and
which evidence was rerun.

## Final defense

The final artifact should answer:

1. What stakeholder decision does this build support?
2. What did you build, and what did you deliberately leave out?
3. Which requirement or failure mode most influenced the design?
4. What evidence shows that the workflow behaves as intended?
5. What is meaningful partial progress, and what remains unverified?
6. What changed after the stakeholder request?
7. What would make you hold, revise, escalate, or roll back?
8. What is the smallest next test that could change your recommendation?

An optional facilitator discussion can use the same questions. It is a review
conversation, not a performance or employment simulation.

## Review boundary

A reviewer may conclude that the learner produced a coherent, inspectable
design and can connect evidence to a bounded recommendation. The reviewer may
not conclude that the system is production-ready, that it works for real
customers, or that the learner can transfer the design to every domain.

The final recommendation should use one of:

- **proceed to the next bounded test**;
- **hold for missing evidence**;
- **revise and rerun**;
- **escalate for human review**; or
- **rollback the proposed change**.

Do not replace this decision with a single composite score.

## Evidence template

```text
stakeholder_decision:
failure_cost:
learner_role:
reviewer_role:
task_contract:
evidence_contract:
assumptions_to_confirm:
accessibility_boundary:
data_boundary:
baseline_design:
changed_requirement:
changed_artifacts:
positive_case_result:
ambiguous_case_result:
unanswerable_or_stale_case_result:
high_impact_case_result:
partial_progress:
remaining_unknowns:
rollback_or_recovery:
final_recommendation:
smallest_next_test:
```

## What this does and does not prove

It proves that the learner can frame a synthetic stakeholder problem, build or
describe a bounded workflow, inspect evidence, respond to a change request,
and defend a recommendation.

It does not prove production readiness, customer impact, learner job
performance, model quality outside the declared cases, or the ability to
operate a live enterprise system.
