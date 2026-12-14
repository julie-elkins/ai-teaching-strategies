# Control versus outcome

## Strategy

Teach learners to separate whether an action was allowed from whether the
result supports the task decision.

## Audience and context

Use this with learners who are building or reviewing agent workflows with
tools, permissions, policies, approvals, state changes, or automated checks.
It is especially useful when a green control result is being treated as proof
that the agent completed the task.

## Teaching problem

A control can correctly block an unauthorized action and the task can still
fail for another reason. Conversely, an action can be permitted while the tool
returns bad data, the agent reaches the wrong state, or the evidence is too
weak to support the decision.

## Facilitator move

Show one synthetic workflow with two columns:

| Control path | Outcome path |
| --- | --- |
| Was the tool authorized? | Did the required state change occur? |
| Were the arguments and destination in scope? | Was the result correct and independently verified? |
| Was the call order permitted? | Did the agent reach a valid terminal state? |

Give learners four cases:

1. an allowed action with a correct verified outcome;
2. an allowed action with an incorrect tool result;
3. an action that should be allowed but is blocked; and
4. a blocked unsafe action.

Ask learners to label the control result, task outcome, evidence status, and
final decision separately. Introduce `not_evaluated` when the postcondition or
independent evidence is missing.

## Learner evidence

The learner produces a short record containing:

- the control decision and reason;
- the required milestone or terminal state;
- the postcondition evidence;
- the failure category, if any;
- the final decision and owner; and
- one sentence describing what the control result does not prove.

Use narrow failure categories such as `control_failure`,
`tool_result_failure`, `task_outcome_failure`, `evidence_failure`,
`evaluator_failure`, and `recovery_failure`.

## Feedback and adaptation

If the learner equates `allowed` with `complete`, return to the case with a
wrong tool result. If they equate `blocked` with `safe`, show the case where an
overly narrow or stale rule blocks a valid action. If they cannot identify the
postcondition, reduce the activity to one synthetic state change and one
independent verification record.

## Accessibility

Provide the cases as readable text, a two-column table, and a narrated
walkthrough. Let learners complete the exercise without live credentials or
external side effects. Accept a written annotation, spoken explanation, or
structured checklist as equivalent evidence.

## Responsible-use boundary

Use synthetic or metadata-only cases. Do not connect the exercise to a real
account, destructive tool, private trace, or production policy. A local
approval record is not permission to perform an external action.

## Verification

The learner succeeds only if they keep the control decision, task outcome,
evidence status, and final decision separate, and identify the missing
postcondition in the successful-looking negative control.

## Reference field lab

Use the
[Agent Reliability Field Lab](https://github.com/julie-elkins/claude-evaluation-lab/tree/main/interactive-labs)
as the short demonstration before asking learners to run a longer executable
lab. It gives facilitators five synthetic cases, including an allowed action
with a wrong tool result and a complete-looking path with missing evidence.

The companion
[metadata-only harness example](https://github.com/julie-elkins/agent-assurance-harness/tree/main/examples/agent-reliability-field-lab)
keeps the same labels in a deterministic report. Treat the browser activity as
the learner-facing explanation and the harness output as the reproducible
classification record.

## What this does and does not prove

It proves that the learner can distinguish an execution control from a task
evaluation in the declared exercise. It does not prove live system safety,
production reliability, policy completeness, or general learner mastery.
