# Three evaluation claims before one score

## Strategy

Teach learners to separate artifact quality, evidence completeness, and
evaluator validity before asking them to interpret an overall score.

## Audience and context

Use this for learners who are building or reviewing AI generators, evaluators,
agent harnesses, or benchmark comparisons. It is especially useful when a
system produces polished output and the learner is tempted to treat that output
as proof that the workflow and measurement are trustworthy.

## Teaching problem

A learner may confuse a good-looking artifact with a completed evaluation.
They may also treat missing evidence as a pass or assume that a judge score is
valid because the judge ran successfully.

## Facilitator move

Show three synthetic cases side by side:

1. a poor artifact with complete evidence;
2. a promising artifact whose required checks did not complete; and
3. a false pass from a deliberately weak evaluator.

Ask the learner to label each case on three separate dimensions:

- artifact quality;
- evidence completeness; and
- evaluator validity.

Then ask for the next action: revise the artifact, rerun the missing check,
calibrate the evaluator, or hold the decision.

Define the terms in the exercise: a **harness** is the workflow that runs and
records the evaluation; an **evaluator** judges evidence against criteria; and
a **benchmark** compares systems over a declared case set.

## Learner evidence

Collect a short decision record containing:

- the three dimension labels;
- the evidence observed and missing;
- the next action;
- the status, including `not_evaluated` where appropriate; and
- one statement of what the result does not prove.

## Feedback and adaptation

If the learner collapses the dimensions, return to the case that separates
artifact quality from evidence completeness. If the learner trusts the score
without checking the scorer, run the false-pass case and inspect the
evaluator's calibration and negative control.

If the learner can name the dimensions but cannot choose a next action, reduce
the exercise to one synthetic case and one explicit decision rule before adding
more cases.

## Accessibility

Provide the cases as readable text, a compact table, and a runnable offline
fixture. Keep the terminology in the case itself rather than requiring the
learner to remember definitions from another page. Allow written or spoken
explanations of the same decision.

## Responsible-use boundary

Synthetic cases demonstrate how to reason about evaluation evidence. They do
not authorize grading real people, exporting private prompts or traces, or
claiming that a model is safe or high quality in production.

## Verification

Use a synthetic negative control in which the evaluator reports a pass despite
an intentionally violated criterion. The learner succeeds only if they identify
the evaluator-validity failure and refuse to use the aggregate score.

## What this does and does not prove

It proves that the learner can distinguish three evidence questions in the
declared exercise and choose a bounded next action. It does not prove that the
learner can validate every evaluator, that the rubric measures all relevant
quality, or that the exercise transfers to production.
