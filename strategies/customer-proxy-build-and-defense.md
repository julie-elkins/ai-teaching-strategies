# Customer-proxy build and defense

## Strategy

Use one fictional stakeholder problem to move learners from a boot camp
exercise to a build they can explain, inspect, revise, and defend.

## Audience and context

Use this with learners building AI workflows, evaluations, agent systems, or
technical training artifacts when a live customer, production environment, or
large instructor team is not available. It is especially useful as a
capstone or as the bridge between a runnable lab and a professional review.

## Teaching problem

Feature-focused training can produce a working demo without teaching learners
how to clarify an ambiguous request, make constraints visible, respond to a
change, or explain what the evidence supports. A large corporate program may
provide live engagements and apprenticeship support that a small public course
cannot reproduce.

## Facilitator move

Provide one clearly fictional customer proxy with:

- a stakeholder brief and an incomplete request;
- technical, safety, privacy, accessibility, cost, and reliability constraints;
- acceptance criteria and a failure cost;
- one positive case, one ambiguous case, one unanswerable or stale-source case,
  and one high-impact case;
- a change request after the first review; and
- a final defense prompt.

Ask the learner to write the decision, task contract, evidence contract,
assumptions, and review boundary before building. During review, ask what
changed, which evidence was rerun, and what would cause a hold, revision,
escalation, or rollback.

Use the shared
[Customer-Proxy Build and Defense](https://github.com/julie-elkins/agent-evaluation-learning-path/blob/main/CUSTOMER_PROXY_BUILD_AND_DEFENSE.md)
case when possible so the teaching strategy and the runnable course material
do not drift.

## Learner evidence

The learner produces:

- a stakeholder and decision brief;
- a workflow or architecture map;
- a runnable synthetic example or an explicit non-runnable boundary;
- a small evidence and review record;
- a change record after the stakeholder request;
- a limitation and recovery note; and
- a written defense memo.

Partial progress means a verified artifact that reduces a declared uncertainty
while leaving the next boundary visible. A working demo alone is not evidence
that the design supports the stakeholder decision.

## Feedback and adaptation

If the learner jumps to implementation, return to the decision and failure
cost. If the learner fills gaps with guesses, ask which requirement needs
confirmation. If the learner reports a single score, ask for task outcome,
evidence completeness, safety, authorization, escalation, and evaluator
validity separately. If the change request cannot be traced to a rerun or
review, keep the recommendation in `not_evaluated` or hold it for more evidence.

## Accessibility

Offer the brief, evidence template, and defense questions as structured text,
readable documents, and an equivalent spoken or discussion format. Do not
require a live presentation, camera, timed response, or audio-only activity.
Use meaningful headings, keyboard-accessible materials, readable contrast, and
flexible pacing.

## Responsible-use boundary

The customer proxy is fictional. Do not use private customer data, unpublished
exam material, production traces, credentials, provider-private prompts, or
external side effects. Do not describe completion as customer impact,
production readiness, or job performance. Keep coaching separate from grading
and human approval.

## Verification

Review the learner artifact against a rubric that checks:

- decision and failure cost;
- task and evidence contracts;
- assumptions and clarification needs;
- positive, ambiguous, unanswerable or stale, and high-impact cases;
- change attribution and rerun evidence;
- accessibility and data boundaries;
- partial progress and remaining uncertainty; and
- final recommendation and next test.

Include a negative control where a plausible-looking result should be held or
escalated.

## What this does and does not prove

It proves that the learner can frame a synthetic stakeholder problem, connect
a build to observable evidence, respond to a change request, and defend a
bounded recommendation.

It does not prove production readiness, customer impact, model quality outside
the declared cases, or the learner's ability to operate a live enterprise
system.
