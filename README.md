# Agent Evaluation Learning Path

A hands-on path from understanding AI fundamentals to building, evaluating, and securing
agent systems.

This is a learner portal, not a fourth course. It has five stages, one production
bridge, and connects three
public repositories. Each linked repository remains the canonical source of truth—the
authoritative location for the lessons, code, fixtures, and analysis it owns.

**Path:** 🟨 Foundations → 🟦 Build → 🟧 Production bridge → 🟩 Check the workflow → 🟪 Check the measurement → 🟥 Secure

## Learning path at a glance

```mermaid
flowchart LR
    F["0. Foundations<br/>compute → data → AI"] --> B["1. Build<br/>agent systems"]
    B --> P["1.5 Production bridge<br/>deploy · operate · recover"]
    P --> W["2. Check<br/>workflow evidence"]
    W --> M["3. Check<br/>measurement validity"]
    M --> S["4. Secure<br/>the workflow"]

    F -.-> Fx["systems · data · ML · AI"]
    B -.-> Bx["loops · tools · context"]
    W -.-> Wx["transport vs. task success"]
    M -.-> Mx["bounds · strata · repeatability"]
    S -.-> Sx["injection · permissions · approval"]
    P -.-> Px["data · telemetry · recovery"]

    classDef foundation fill:#fefce8,stroke:#ca8a04,color:#422006
    classDef build fill:#e8f1ff,stroke:#2563eb,color:#0f172a
    classDef workflow fill:#ecfdf5,stroke:#16a34a,color:#0f172a
    classDef measure fill:#f5f3ff,stroke:#7c3aed,color:#0f172a
    classDef secure fill:#fff1f2,stroke:#dc2626,color:#450a0a
    classDef detail fill:#f8fafc,stroke:#94a3b8,color:#334155

    class F foundation
    class B build
    class W workflow
    class M measure
    class S secure
    class P detail
    class Fx,Bx,Wx,Mx,Sx,Px detail
```

The colors are navigation cues, not maturity ratings: yellow means foundations, blue
means build, green means check the workflow, purple means check the measurement, and red
means secure the workflow.

## Start here

This path is for developers, technical enablement practitioners, evaluators, and builders
who want to understand how to build an agent workflow, test its failure boundaries, and
decide whether an evaluation supports a real decision.

### Complete beginner: start with research and evaluation foundations

If you are new to both research and evaluation, begin with
[Research & Evaluation Foundations](RESEARCH_EVALUATION_FOUNDATIONS.md). It explains how
research engineers and evaluation engineers approach their work, then gives you a small
question, protocol, case set, benchmark audit, evidence comparison, and interview memo
before the advanced agent path.

The foundations guide uses the same learner signals as the connected courses:

- 📘 core ideas and vocabulary;
- 🧪 learner practice;
- 🎤 interview tips;
- 🧨 measurement attacks that expose false confidence;
- ⚠️ evidence limits; and
- 🧭 handoffs to the next path.

The benchmark-audit exercise is deliberately safe and bounded. It asks you to test a
synthetic or public measurement for shortcuts, leakage, missing case families, judge bias,
repeatability problems, and partial-progress false passes. It does not ask you to alter a
benchmark to obtain a better score.

For the foundations guide, you need only a browser and a willingness to write
short notes. Markdown familiarity is helpful but not required. The later
technical path needs:

- a terminal;
- basic Python familiarity;
- `uv`, the Python environment and package runner used by these projects; and
- no API credentials for the required path.

The required exercises are offline or synthetic. The optional judge stage in Part 3 is
the only step that can spend money, and it is not required.

## Feedback

If you use this learning path, use the public
[learner feedback issue form](https://github.com/julie-elkins/agent-evaluation-learning-path/issues/new?template=learner-feedback.yml).
Feedback is used to improve route clarity, accessibility, and links to the
canonical course repositories. Do not include personal, confidential, private
learner, exam, provider, credential, or secret information in a public issue.

Follow the parts in order.

For a focused evaluation-engineering route, use the
[AI Evaluation Engineer Learning Path](EVAL_ENGINEER_LEARNING_PATH.md). It connects
the statistics lab, human-grounded judge calibration, RAG failure decomposition,
ESAC-Bench recovery evidence, and a final bounded decision report.
The [Evaluation Engineer Capstone](CAPSTONE.md) provides the synthetic scenario,
evidence map, report contract, and reviewer rubric for that final decision.
The [Customer-Proxy Build and Defense](CUSTOMER_PROXY_BUILD_AND_DEFENSE.md)
extension adds a fictional stakeholder brief, change request, build evidence,
and final defense without requiring live customer access.

### Why the path is structured this way

This portal records the route; the linked repositories record the implementations. The
full design reasoning is in
[DESIGN_DECISIONS.md](DESIGN_DECISIONS.md), using the shared
[decision-reasoning template](https://github.com/julie-elkins/agent-systems-design-guide/blob/main/DESIGN_DECISION_TEMPLATE.md).

The important choice is to teach the chain from official guidance and system context to
design decision, runnable exercise, verification, production implication, and
limitation. That gives newer engineers something they can inspect and challenge instead
of asking them to copy a command whose scope they cannot yet judge.

Use the [evaluation-layer guide](https://github.com/julie-elkins/agent-systems-design-guide/blob/main/EVALUATION_LAYERS.md)
as the map for the path: research measurement, application or agent evaluation,
production assurance, and monitoring answer different questions and require
different evidence. The linked repositories remain authoritative for their own
implementation, study, or learner material.

Use the [AI Teaching Strategies](https://github.com/julie-elkins/ai-teaching-strategies)
repository as the teaching layer for the path. It helps a facilitator choose
the audience entry point, demonstrate a positive and degraded workflow, assess
learner evidence, calibrate delivery, and interpret adoption signals without
turning views or completion clicks into learning claims.

For facilitators, use the [Trainer Resource Hub](https://julie-elkins.github.io/trainer-hub.html)
as the catalog for the full design guides, strategy cards, delivery checklists,
and preparation resources. The hub points to the owning repositories; this
learner portal stays a curated route with learner-facing actions and checkpoints
instead of becoming a second copy of the trainer guidance.

### New learner: the shortest technical route

After the foundations guide, if you are also new to AI systems, use this sequence:

1. Read Part 0's **Minimum path** and trace the synthetic request shown there.
2. Open the [Claude Architect Lab learning path](https://github.com/julie-elkins/claude-architect-lab/blob/main/LEARNING-PATH.md),
   then use its [whole-course guide](https://github.com/julie-elkins/claude-architect-lab/blob/main/GUIDE.md)
   as the single reading path.
3. Run the Course Doctor check from Part 1.
4. Run the [Production AI Engineering Bridge Lab](https://github.com/julie-elkins/agent-assurance-harness/blob/main/examples/production-ai-engineering-bridge-lab/README.md).
5. Continue to workflow evidence, measurement validity, and security.

You do not need to understand the repository folders before starting. The portal gives
you the route; each repository remains the authoritative source for the material it
owns.

### Facilitator diagnostic

Before assigning the full path, use the teaching-strategy cards to ask the
learner to name the decision, failure cost, and evidence they expect to inspect.
Use that response to choose the minimum route and one optional depth branch.
This diagnostic improves discoverability; it does not score the learner or
predict completion.

### Facilitator handoff

Use the [Trainer Resource Hub](https://julie-elkins.github.io/trainer-hub.html)
when you need to prepare or adapt delivery. Use this portal when you need to
sequence learner work. The [AI Teaching Strategies](https://github.com/julie-elkins/ai-teaching-strategies)
repository and [Agent Systems Design Guide](https://github.com/julie-elkins/agent-systems-design-guide)
remain the canonical content sources; the hub is the trainer-facing catalog,
and this repository owns the learner route.

### Recent research reading

Use these papers after the required path. They are not additional dependencies
and they do not turn the synthetic labs into long-horizon or production
benchmarks.

- [Measuring AI Ability to Complete Long Software Tasks](https://arxiv.org/abs/2503.14499)
  — human-anchored task duration and 50%/80% reliability horizons.
- [A Live Benchmark and Automated Evaluation for Generative Research Synthesis](https://arxiv.org/abs/2508.20033)
  — synthesis quality, retrieval quality, and citation verifiability.
- [Do Agent Benchmarks Measure Capability?](https://arxiv.org/abs/2607.22368)
  — protocol validity and shortcut-resistant scoring.
- [Towards a Science of AI Agent Reliability](https://arxiv.org/abs/2602.16666)
  — reliability as separate properties including consistency, robustness,
  predictability, and safety.
- [GDPval](https://openai.com/index/gdpval/)
  — a contrast between professional-task quality and bounded synthetic
  assurance evidence.

The current research project in
[LLM Eval Validity](https://github.com/julie-elkins/llm-eval-validity) remains
narrow: it compares provider output conditions against a local evidence
contract. It does not claim long-horizon capability, professional-task quality,
research-synthesis quality, or real-user outcomes.

For the next research direction, watch
[Stanford CS329A Part 9: Future Research Areas](https://www.youtube.com/watch?v=AyO6wyu4DEg&list=PLangBM27OtEA&index=9).
Use it as optional context for:

- diversity in generated reasoning and candidate trajectories;
- verifier and meta-verifier validity;
- self-generated task curricula and reward-hacking controls;
- continual-learning boundaries between memory, context, and weight updates; and
- quality, latency, cost, energy, privacy, and local/cloud routing tradeoffs.

These are future research surfaces. They are not required prerequisites and
they do not expand the claims of the current paper or synthetic labs.

## Part 0 — Build the foundations

**Objective:** Build the technical layers underneath AI systems before choosing
frameworks or writing agent code.

AI is not a single layer. A useful learner map is:

1. **Computing and systems:** operating systems, processes, memory, storage,
   virtualization (isolated computing environments), and containers.
2. **Networking and distributed systems:** DNS, HTTP, TLS, APIs, latency, retries,
   queues, identity, and failure across service boundaries.
3. **Cloud and operations:** shared responsibility, isolation, observability, cost,
   backup, rollback, and recovery.
4. **Data engineering:** schemas, storage, pipelines, data quality, lineage, access
   control, and reproducibility.
5. **Statistics and machine learning:** train/test splits, leakage, overfitting,
   uncertainty, metrics, and error analysis.
6. **AI and model systems:** search, planning, neural networks, embeddings,
   transformers, retrieval, and generation.
7. **Agent assurance:** context, tools, evaluation, security boundaries, approval, and
   incident response.

Data engineering is foundational to production machine learning. Machine learning is a
major foundation of modern applied AI, but not the whole of AI: search, planning, and
symbolic reasoning also matter.

**Minimum path:** Study systems, networking, data, ML, and AI vocabulary before Part 1.

**Depth branches:** HPC (high-performance computing, parallel compute for large-scale
training and inference), GPUs and accelerators, distributed training, cloud operations,
security, and evaluation can be studied alongside or after the first lab.

**Start with existing learning material:**

1. Watch the [AWS Fundamentals playlist](https://www.youtube.com/playlist?list=PLP_7utpX7Z569VCiEQvUDGZyMio6dnsM8)
   for cloud and shared-responsibility basics.
2. Use the [Networking Fundamentals — AWS course](https://www.youtube.com/playlist?list=PLP_7utpX7Z55Ln61iRVtDqXM_UGmRgTkS)
   for the network path behind clients, services, and tools.
3. Browse [Brain Bites: AI Engineering](https://www.youtube.com/playlist?list=PLBejoz8Hp_sE)
   for short AI engineering examples.

**Vocabulary to learn:** model, prompt, context, tool, workflow, agent, eval
(evaluation), guardrail (a protective check that restricts model or tool behavior), and
human approval.

**Learner exercise:** Trace one synthetic request through this sequence:

```text
request → model → context → tool → result → evidence → completion or escalation
```

**Expected result:** You can explain how a request moves through the systems, network,
data, ML, and AI layers, then identify where an apparently successful response could
still fail.

**Learner checkpoint:** Explain the difference between a chatbot, a workflow, and an
agent; why adding a tool increases both capability and risk; and why data quality,
network behavior, and resource limits can become AI failures.

**Limitation:** These materials provide foundations; they do not replace hands-on
implementation or prove that a particular model is safe or accurate.

## Part 1 — Build the system

**Repository:** [Claude Architect Lab](https://github.com/julie-elkins/claude-architect-lab)

**Objective:** Understand how agentic loops, tools, MCP (Model Context Protocol),
configuration, structured output, context management, and human escalation fit together
in one working system.

**Start:**

1. Read the [three-part learning path](https://github.com/julie-elkins/claude-architect-lab/blob/main/LEARNING-PATH.md).
2. Read the [whole-course guide](https://github.com/julie-elkins/claude-architect-lab/blob/main/GUIDE.md)
   from top to bottom. It contains the 29 lessons in dependency order.
3. Run the local Course Doctor lab:

```bash
uv venv --python 3.12
uv pip install -e '.[test]'
./scripts/run-tests.sh
```

**Expected result:** The course test script completes with all tests passing and no
skipped tests. The Course Doctor lab demonstrates that cited material, verified material,
and material requiring human review are different states.

**Learner checkpoint:** Explain why a citation is not the same thing as verification,
what the Course Doctor refuses to claim when it cannot fetch or match evidence, and why
the lesson files are edited while `GUIDE.md` is generated.

**Limitation:** Completing this course does not grant a certification or predict an exam
score.

## Production bridge — Deploy and operate the system

**Objective:** Connect a locally working agent workflow to the operational controls
needed to observe, evaluate, contain, and recover it. **LLMOps** means the operational
practices for monitoring, evaluating, versioning, cost-controlling, and recovering
large-language-model systems.

**Read:** [Production AI Engineering Bridge](https://github.com/julie-elkins/agent-assurance-harness/blob/main/docs/PRODUCTION_AI_ENGINEERING_BRIDGE.md)

**Run:** Open the
[Production AI Engineering Bridge Lab](https://github.com/julie-elkins/agent-assurance-harness/blob/main/examples/production-ai-engineering-bridge-lab/README.md)
and run:

```bash
uv run python examples/production-ai-engineering-bridge-lab/run_lab.py
```

**Expected result:** The synthetic workflow records its data contract and access check,
detects an empty semantic result despite transport success, blocks an external write
without execution authority, preserves bounded evidence, contains the incident, and
stages recovery for human review. It also reports bounded synthetic retry, cost, and
latency controls rather than implying that a successful run is automatically ready for
production.

**Learner checkpoint:** Explain what evidence would reconstruct the run, why the
external action is blocked, which boundary is outside the model, and what regression
test should run before recovery. Identify which guardrails apply at input, agent,
handoff, tool, and external-action boundaries, and explain what happens if the
guardrail or approval check is unavailable.

**Advanced continuation:** Read the
[Advanced Production Operations lesson](https://github.com/julie-elkins/agent-assurance-harness/blob/main/docs/ADVANCED_PRODUCTION_OPERATIONS.md)
to study the organizational decisions around an incident. Assign an incident
commander, technical lead, security/privacy lead, product owner, communications lead,
scribe, and change approver. Then return to the
[AI Incident Response Tabletop Lab](https://github.com/julie-elkins/agent-assurance-harness/blob/main/examples/ai-incident-response-lab/README.md)
and decide who owns containment, what the first bounded update says, whether recovery
is a standard or emergency change, what canary scope is safe, and what evidence permits
broader restoration.

**Capstone review:** Use the
[Production AI Agent Readiness Checklist](https://github.com/julie-elkins/agent-assurance-harness/blob/main/docs/PRODUCTION_AI_AGENT_READINESS_CHECKLIST.md)
to cross-check the evidence across ownership, delivery path, authorization,
observability, evaluation, guardrails, human approval, change management, incident
response, and recovery. Treat `missing`, `refused`, and `not_established` as visible
review results, not as green status.

**Limitation:** This is an offline synthetic lab. It does not establish live model
quality, production observability, security approval, rollback capability, or business
impact.

## Part 2 — Check the workflow

**Repository:** [Agent Assurance Harness](https://github.com/julie-elkins/agent-assurance-harness)

**Objective:** Learn to distinguish transport success from task success and require
evidence before an agent reports completion.

**Start:** Open the
[Agent Workflow Teaching Lab](https://github.com/julie-elkins/agent-assurance-harness/blob/main/examples/agent-workflow-teaching-lab/README.md)
and run this from the repository root:

```bash
uv run python examples/agent-workflow-teaching-lab/run_lab.py
```

**Expected result:**

- the naive path is `failed`;
- the guarded path is `completed`;
- both paths report transport status `ok`;
- the naive path retries three times and exceeds its synthetic ceilings; and
- the guarded path records a semantic outcome and escalates for human approval.

**Learner checkpoint:** Explain why an HTTP-success response is not enough to prove task
success, what retry and cost ceilings protect against, and why the breaker must be
independent of the component it evaluates.

**Limitation:** This is an offline synthetic control. It does not establish live model
quality, production monitoring, or business impact.

### Controlled harness comparison

A **harness** is the surrounding workflow that gives an agent its prompts,
tools, permissions, limits, state, and evidence capture. To learn whether a
harness changes the result, compare a minimal harness with a feature-rich
harness while holding the model, task set, evaluator, permissions, and budget
fixed.

Run repeated trials and report task success, partial progress, repeated-run
reliability, safety, cost, latency, recovery, and unintended repository changes
separately. Preserve the run identity, revision, and metadata needed to
reconstruct each comparison. A richer harness may improve control or
observability without improving decision validity—the evidence that the result
supports the decision being made.

## Part 3 — Check the measurement

**Repository:** [LLM Eval Validity](https://github.com/julie-elkins/llm-eval-validity)

**Objective:** Learn to ask whether an evaluation measures what it claims to measure,
rather than accepting a green pass rate as sufficient evidence.

**Start:** Open the repository and run:

```bash
make analyse
```

This runs the offline analyses only. Do not run `make judge` for this path; that is the
optional model-judge stage and can incur provider cost.

**Expected result:** The analyses complete from the checked-in fixture without network
access or credentials. The reports show why sample size, stratification, confidence
bounds, rater agreement, and evaluator repeatability can change a deployment decision.

### Evidence-to-claim discipline

**Epistemology** means asking what we are justified in concluding from the evidence we
actually observed. Use three labels when reviewing an evaluation:

- **Observed:** what the fixture, trace, test, or report directly records;
- **Inferred:** what those observations support within the tested task, population, and
  revision scope; and
- **Unestablished:** what was not tested or cannot be concluded from the available
  evidence.

A passing score can support a scoped claim about the tested evaluation. It cannot, by
itself, prove broad capability, stable behavior under unseen inputs, or the system's
underlying state. The cost of skipping this distinction is a report that is numerically
correct and still makes a claim the evidence cannot carry.

**Learner exercise:** Choose one result from the study and write:

1. the observation;
2. the narrowest inference it supports;
3. the assumptions that connect the observation to that inference; and
4. one claim that remains unestablished.

**Learner checkpoint:** Explain why a point estimate can look safe while its confidence
bound is not, why pooled results can hide a high-consequence failure family, why an
evaluation needs evidence about its own repeatability, and how the evidence-to-claim
boundary limits what you may conclude about the system.

**Limitation:** This study uses a fixed historical fixture and one human reference pass.
It demonstrates evaluation reasoning; it does not establish general model quality or
production safety.

**Advanced measurement note:** Before expanding the case count, ask whether the
protocol is valid for the intended claim. A long-horizon study would need a
human-professional time baseline, multiple reliability thresholds, trajectory
failure locations, recovery evidence, and controls for tools, context, and the
environment. More cases do not repair a scoring rule that allows a false pass.

For a runnable, provider-neutral example of measuring recovery separately from
task outcome, use the
[ESAC-Bench Recovery Track](https://github.com/julie-elkins/esac-bench/blob/main/docs/benchmark-spec.md#recovery-track).
It uses seven synthetic cases and reports restoration, side-effect integrity,
recovery evidence, and bounded recovery separately; it does not establish
production resilience.

## Part 4 — Secure the workflow

**Repository:** [Agent Assurance Harness](https://github.com/julie-elkins/agent-assurance-harness)

**Objective:** Identify how untrusted content, excessive permissions, unsafe tool use,
and missing approval boundaries can turn a capable AI workflow into a security problem.

**Security prerequisites:**

- [AWS Security Group Essentials](https://www.youtube.com/watch?v=JrZO80qMRWc)
- [AWS Security Specialty exam tips](https://www.youtube.com/watch?v=c1Jkg4RcEVw)

These videos provide cloud and network security context. They are prerequisites, not
AI-agent security training.

**Read current first-party guidance:**

- [OpenAI Agent Builder safety](https://developers.openai.com/api/docs/guides/agent-builder-safety)
- [OpenAI deep research safety](https://developers.openai.com/api/docs/guides/deep-research)
- [Anthropic trustworthy agents](https://www.anthropic.com/research/trustworthy-agents)
- [Anthropic Claude Code sandboxing](https://www.anthropic.com/research/claude-code-sandboxing)

**Learner exercise:** Create a threat model—a map of assets, trust boundaries, and
attacker paths—for a synthetic agent that reads a document and can call a tool.

Identify:

- where prompt injection could enter;
- which content is untrusted;
- which tool permissions are broader than necessary;
- where data could be exfiltrated; and
- which action requires human approval;
- whether every agent handoff and tool boundary has the required guardrail;
- what happens if a guardrail, approval service, or telemetry path is unavailable; and
- what data should be retained, deleted, or shown to a reviewer.

**Expected result:** You can describe a guarded path that validates tool arguments and
outputs, limits access, records the decision, blocks unsafe actions, fails closed when
the required control is unavailable, and escalates when evidence is insufficient. You
can also state how the workflow protects privacy and makes AI-influenced decisions
visible to the appropriate reviewer.

**Learner checkpoint:** Explain why a model's ability to follow instructions is also a
security risk when the instructions come from an untrusted document, webpage, email, or
tool result.

**Continue with the AI incident-response guide:**

- Read the [AI Incident Response Guide](https://github.com/julie-elkins/agent-assurance-harness/blob/main/docs/AI_INCIDENT_RESPONSE.md).
- Run the [AI Incident Response Tabletop Lab](https://github.com/julie-elkins/agent-assurance-harness/blob/main/examples/ai-incident-response-lab/README.md).
- Read [Developer Workflow Assurance](https://github.com/julie-elkins/agent-assurance-harness/blob/main/docs/DEVELOPER_WORKFLOW_ASSURANCE.md)
  to examine the delivery path—the code, dependencies, permissions, and CI checks that
  enforce the security controls.

The guide preserves the familiar preparation, identification, containment,
investigation, eradication, recovery, and follow-up lifecycle, then adds AI-specific
questions about model revisions, context, tools, execution authority, retries, and
evidence preservation.

**Limitation:** The current portal exercise is tool-agnostic and synthetic. The
tabletop lab is also synthetic. No real secrets, external destinations, or production
telemetry belong in the exercise.

## Completion check

You have completed the path when you can:

1. explain the foundational components of an AI system;
2. describe the agent workflow you would build;
3. explain how data, access, telemetry, evaluation, and recovery connect in a
   production-shaped workflow;
4. identify evidence that would make the workflow abstain or escalate;
5. explain why the evaluation method itself may be too weak to support the decision;
6. identify untrusted inputs, excessive permissions, and approval boundaries; and
7. identify where guardrail coverage, privacy, transparency, and delivery-path evidence
   can fail; and
8. state what each repository does not prove.

## More learning

For additional technical walkthroughs and enablement material, visit
[Julie Elkins on YouTube](https://www.youtube.com/@JulieElkins). The channel is
supplementary learning; the three repositories remain the evidence for this path's
exercises and claims.

## Repository boundaries

The three linked repositories remain separate and continue to own their own material.
This portal contains navigation and learner expectations only. It intentionally does not
copy lessons, code, fixtures, or analysis, so updates remain in one authoritative place.
Part 4's future executable security lab will belong in the Agent Assurance Harness, not
in this portal.

If a link or command becomes outdated, update this portal's README; do not duplicate the
underlying course content here.
