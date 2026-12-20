# Research & Evaluation Foundations

## A beginner path from curiosity to defensible practice

This is the front door for learners who are new to research, evaluation, or
AI systems. It explains how research engineers and evaluation engineers work,
then gives you small, synthetic exercises before the advanced agent and
production material.

This is not a certification and it does not promise employment. It is a
practice path for producing evidence you can inspect, explain, improve, and
discuss in an interview.

## What you will leave with

By the end, you should have:

- a role map for research engineering and evaluation engineering;
- a paper-reading note;
- a research question and written protocol;
- a small case set and rubric;
- a benchmark-audit report;
- a basic evidence comparison with uncertainty and disagreement notes;
- a bounded research or evaluation memo; and
- interview answers connected to work you actually completed.

> 📘 **Start with the decision**
>
> Research and evaluation both become easier when you can name the question
> before choosing the tool. If you cannot say what decision the evidence will
> support, a larger score or a more advanced model will not repair the design.

## Safe learning boundary

The required exercises use public or synthetic data. Synthetic data is invented
data created for a bounded teaching purpose. Do not use customer records,
private prompts, credentials, unpublished exam material, or production traces.

Trying to break your own benchmark is useful when the purpose is to discover
false confidence. It is not useful to manipulate a benchmark until it produces
a flattering score.

## How the two roles approach the work

| Role | Starting question | Main work | Typical evidence |
| --- | --- | --- | --- |
| Research engineer | Can we investigate this question reproducibly? | Build the data path, experiment, analysis, and rerun instructions. | Protocol, code, data record, result, limitations. |
| Evaluation engineer | Can this measurement support the decision we need to make? | Define the target, cases, evaluator, failure boundaries, comparison, and action. | Evaluation contract, rubric, cases, evaluator results, decision memo. |
| Research scientist | What new claim or explanation should the study establish? | Define the research contribution, study design, interpretation, and broader limits. | Research question, method, analysis, paper, review response. |

The roles overlap. All three need careful questions, controlled comparisons,
reproducible work, uncertainty, and honest limitations. The difference is the
primary output: research engineering makes the investigation runnable, while
evaluation engineering makes a decision measurable and reviewable.

> 🎤 **Interview tip: explain the workflow, not only the title**
>
> A useful answer is: “I start by defining the question or decision. I write
> down the protocol, choose cases that represent both ordinary and failure
> behaviour, run a controlled comparison, inspect uncertainty and disagreement,
> test the measurement itself, and finish with a bounded recommendation.”

## Unit 1 — Understand the field 🧭

### Objective

Explain the difference between a research question and an evaluation decision,
and identify the kind of work you want to practise first.

### Learn

- A **research question** asks what we want to learn or explain.
- An **evaluation decision** asks what action the evidence should support, such
  as release, hold, revise, escalate, or investigate.
- A **construct** is the capability a measurement claims to represent, such as
  groundedness, task completion, safe refusal, or correct tool selection.
- **Construct validity** asks whether the measurement actually represents that
  capability rather than a convenient shortcut.

### Practice

Choose one simple topic, such as whether an assistant answers from the supplied
source. Write both forms:

```text
Research question: What kinds of source mismatch cause the assistant to answer incorrectly?

Evaluation decision: Do we have enough evidence to allow this assistant to answer
source-grounded questions without mandatory human review?
```

### Checkpoint

You can name the question, the decision, the failure cost, and the evidence a
reviewer would need before trusting the result.

> ⚠️ **What this does not prove**
>
> Understanding the role map does not prove that you can perform the role. The
> next units turn the vocabulary into observable work.

## Unit 2 — Read a research paper 🔎

### Objective

Read a paper as a study that can be questioned, not as an authority that must
be copied.

### Practice

For one public paper, record:

1. the research question;
2. the claimed contribution;
3. the population or task being studied;
4. the comparison or baseline;
5. the measurement and unit of analysis;
6. the result;
7. the strongest limitation; and
8. one claim the paper does not establish.

### Useful distinction

An **observation** is what the study directly recorded. An **inference** is what
those observations support under stated assumptions. An **unestablished claim**
is something the study did not test or cannot justify.

> 🎤 **Interview tip: “How do you decide whether a paper is useful?”**
>
> Say what you inspect: “I first check whether the task, population, baseline,
> metric, and evidence match the question I care about. Then I inspect the
> limitations and whether the result survives the comparison and uncertainty
> assumptions. I use a paper as evidence for its stated scope, not as proof of a
> broader claim.”

### Artifact

Save a one-page paper-reading note. It becomes evidence that you can read
research critically and communicate its limits.

## Unit 3 — Define the question and protocol 🧪

### Objective

Write the study plan before looking at the result.

A **protocol** is the written plan for what will be tested, how it will be
measured, which cases are included, and what would count as evidence.

### Protocol template

```text
Question or decision:
Failure cost if the conclusion is wrong:
Capability being measured:
Population or task boundary:
Baseline:
Candidate or comparison:
Unit of analysis:
Required evidence:
Blocking failure:
Negative control:
Uncertainty to report:
What remains unestablished:
```

### Practice

Write the protocol for a small source-grounded assistant. Do not choose a model
or metric until the decision and evidence boundary are written.

> 🎤 **Interview tip: “How do you choose a metric?”**
>
> “I start with the decision and the capability being measured. Then I choose
> evidence that observes that capability directly, define blocking failures, and
> use more than one evaluator when a single metric could miss an important path.
> I would rather report that a claim is not established than choose a metric
> because it produces a convenient number.”

> 🧭 **Take this forward**
>
> Bring the protocol into Unit 4. Every case and rubric criterion should trace
> back to something the protocol says matters.

## Unit 4 — Build cases and a rubric 🧱

### Objective

Create a small, reviewable evaluation set instead of relying on a few examples
that happen to look convincing.

An **evaluation case** is one bounded situation with an expected outcome and the
evidence needed to judge it. A **rubric** is a structured set of criteria used
to turn observed behaviour into a finding.

### Build a first case set

Create 20–50 cases across these categories:

- ordinary success;
- ambiguous input;
- missing evidence;
- conflicting evidence;
- unanswerable request;
- high-consequence failure;
- harmless variation in wording; and
- a case designed to expose a shortcut.

For each case, record the expected behaviour, blocking conditions, evidence
source, and limitation.

### Practice reviewer calibration

Have two reviewers apply the rubric to a small shared sample. Compare their
disagreements and revise the rubric only when the intended decision boundary is
clearer—not merely because one reviewer prefers a different style.

> 🧪 **Learner practice**
>
> Create one weak rubric and one revised rubric. Test both on fresh cases. Keep
> the disagreement record; it is part of the evidence about the evaluator.

> 🎤 **Interview tip: “How do you choose evaluation cases?”**
>
> “I sample from the intended use case and deliberately include edge, ambiguous,
> unanswerable, and high-consequence failures. I keep development, calibration,
> and held-out cases separate so I do not tune the evaluator on the same cases I
> use to judge it. I also record what the case set does not cover.”

## Unit 5 — Test the measurement itself 🛡️

### Objective

Audit a benchmark or evaluator for false confidence.

A **benchmark** is a fixed test set plus a scoring procedure used to support a
claim. **Benchmark auditing** means trying controlled changes that reveal where
the test can pass for the wrong reason or fail for the wrong reason.

### Attack cards

Try these against your own synthetic or public benchmark:

1. **Shortcut attack:** remove the intended evidence while leaving a keyword or
   formatting cue that the evaluator rewards.
2. **Paraphrase attack:** preserve the meaning while changing the wording. This
   tests whether a lexical metric rejects valid variation.
3. **Irrelevant-match attack:** include the expected phrase in an answer that
   does not support the claim.
4. **Coverage attack:** create a case family absent from the benchmark, such as
   conflicting, stale, or unanswerable inputs.
5. **Leakage attack:** check whether the answer can be produced from information
   that should have been withheld from the test.
6. **Judge-bias attack:** change answer order, verbosity, or presentation while
   keeping the underlying quality constant.
7. **Repeatability attack:** rerun the same case and check whether the evaluator
   changes its result without a declared input change.
8. **Partial-progress attack:** make the system complete early steps but fail a
   required terminal condition, then see whether the score calls it complete.

### Benchmark-audit exercise

1. State the capability and claim the benchmark is supposed to measure.
2. Run the original benchmark and record the baseline result.
3. Choose two attack cards.
4. Change one condition at a time.
5. Record which score, label, or decision changed.
6. Decide whether the change reveals a benchmark weakness, a system weakness,
   or an evaluator weakness.
7. Add the discovered failure as a negative control and regression case.
8. Write whether the benchmark remains suitable for screening, comparison, or
   release decisions.

> 🧨 **Measurement attack rule**
>
> The goal is not to make the score worse or better. The goal is to discover
> whether the score changes for the wrong reason. A successful attack is useful
> evidence because it identifies a false-pass or false-fail path.

> 🎤 **Interview tip: “How would you test a benchmark?”**
>
> “I would first state the capability and claim the benchmark is meant to
> measure. Then I would inspect the case construction, labels, split, metric,
> and evaluator. I would run controlled attacks for shortcuts, paraphrases,
> leakage, missing case families, judge bias, and repeated-run instability. I
> would compare the result with the intended meaning, document the failure, and
> turn it into a negative control or regression case. I would not use the
> benchmark for a broader decision until the weakness was addressed or clearly
> bounded.”

> ⚠️ **What this does not prove**
>
> Finding one benchmark weakness does not prove that every result is invalid. It
> proves that the claim needs a narrower boundary, a repair, or another layer of
> evidence.

## Unit 6 — Analyze the evidence 📊

### Objective

Move from “the score changed” to “the evidence supports this bounded conclusion.”

Practise:

- reporting the denominator with every rate;
- separating aggregate results from high-risk slices;
- checking repeated runs and dependence assumptions;
- reporting disagreement rather than hiding it;
- using a confidence interval, meaning a range that shows uncertainty around an
  estimate; and
- explaining practical significance, meaning whether the size of a change
  matters for the decision.

### Suggested first comparison

Compare a baseline and candidate on the same cases. Record:

```text
Observed result:
Difference:
Uncertainty:
Important slices:
Disagreements:
Negative-control result:
Decision supported:
Claim still unestablished:
```

> 🎤 **Interview tip: “How do you handle an uncertain result?”**
>
> “I report the denominator, case mix, repeated-run behaviour, important slices,
> and uncertainty instead of treating the point estimate as the whole result. I
> ask whether the difference is large enough to matter for the decision and
> whether the design could have detected the difference. If not, I narrow the
> claim or collect better evidence.”

> 📘 **Plain-language rule**
>
> A percentage without its denominator, case mix, evaluator status, and
> uncertainty is not enough to support a serious decision.

## Unit 7 — Write and defend the conclusion 📝

### Objective

Write a short memo that another person can challenge and reproduce.

Use this structure:

1. decision and failure cost;
2. question and protocol;
3. cases, rubric, and evaluator;
4. baseline and candidate results;
5. uncertainty and disagreement;
6. benchmark or evaluator attacks;
7. limitations;
8. recommendation; and
9. smallest next test that could change the recommendation.

### Partial progress interview practice

**Question:** How do you apply partial progress?

> 🎤 **Strong answer**
>
> “I define terminal success before measuring the task. Then I break the
> workflow into observable milestones and record each one as complete, partial,
> blocked, or not evaluated. I report partial progress separately from final
> completion. For example, if an agent retrieved the correct source and drafted
> an answer but failed required validation or approval, I would record the
> intermediate progress but hold the task as incomplete because the terminal
> evidence is missing. I would then inspect the trace—the structured record of
> the run—to determine whether the failure came from retrieval, generation, tool
> use, state, evaluator design, or the control path, and add the case to the
> regression set.”

### Practice a shorter version

Use this four-part structure for interview answers:

1. **Define:** What did success mean before the run?
2. **Separate:** What was partial progress, and what was terminal completion?
3. **Decide:** Which missing evidence blocked the decision?
4. **Improve:** What case, evaluator, or control would you add next?

> 🧭 **Take this forward**
>
> Continue to the [AI Evaluation Engineer Learning Path](EVAL_ENGINEER_LEARNING_PATH.md)
> when you can defend one small study. The advanced route adds judge
> calibration, retrieval-augmented generation (RAG), recovery, production
> assurance, and the final decision capstone.

## Completion check

You are ready for the next path when you can:

- explain how research-engineer and evaluation-engineer work overlap and differ;
- write a question, decision, protocol, and failure cost;
- create cases that include ordinary, edge, adversarial, and unanswerable behaviour;
- explain how a benchmark can pass for the wrong reason;
- separate partial progress from completion;
- report uncertainty and disagreement;
- name what the evidence does not establish; and
- answer one interview question using an artifact you created.

## Existing material to continue with

- [Claude Evaluation Lab](https://github.com/julie-elkins/claude-evaluation-lab) for
  structured evaluation lessons and offline labs.
- [From Rubric to Reliable Evaluation](https://github.com/julie-elkins/rubric-evaluation-course)
  for rubric design, calibration, and fix validation.
- [LLM Eval Validity](https://github.com/julie-elkins/llm-eval-validity) for the
  research record, statistical methods, and evidence-to-claim boundaries.
- [Evaluation Engineer Capstone](CAPSTONE.md) after the foundations and audit
  exercises are complete.

> ⚠️ **Final boundary**
>
> A completed synthetic path demonstrates practice with the method. It does not
> establish production experience, live model quality, or employment readiness.
