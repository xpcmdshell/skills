# Termination and acceptance

Separate three decisions: when the model yields control, when the harness stops invoking it, and when the caller accepts the work. A tool request ends a model generation but normally continues the task. An idle session may have produced a valid answer, be waiting for input, or have left work incomplete.

## Choose what ends the work

| Arrangement | When it fits | Caller behavior |
| --- | --- | --- |
| Model-directed completion | The user wants an open-ended explanation and the application has no independent acceptance procedure. | Return the agent's answer with its evidence and limitations. |
| Artifact collection | The caller wants whatever observations or candidates an investigation produced. | Collect submitted work and execution status separately. Zero findings can be a valid result. |
| Environment-detected completion | An observable external condition defines success. | Check the authoritative state for the requested target and version. Stop further actions when the goal is satisfied. |
| Validated submission | The caller requires a specific artifact or externally checkable properties. | Check the submitted version. Accept it or return actionable deficiencies for correction. |
| Validation on idle | The SDK returns control after the agent finishes a turn or session without an explicit submission operation. | Inspect the resulting state at the appropriate lifecycle event. Resume if correctable work remains. |

Check the integration's actual event semantics. A disconnected stream, cancellation, provider error, or pending approval is not evidence of normal completion. If a child finishes, evaluate its result against its assignment, not the whole parent's objective.

## Connect validation to the next action

Suppose an agent converts a transaction export. The caller requires one row per unique source ID, no extra IDs, and unchanged amounts. The application knows how to check these properties directly.

1. Keep the source snapshot and identify the candidate being checked. This conversion requires unique source IDs. If an ID repeats, report the source rows for correction instead of asking the agent to rewrite the output.
2. On submission or the relevant idle event, run the checks against that candidate. Don't validate an earlier artifact left by another run.
3. If the checks pass, return the checked version. If the candidate changes, the previous check no longer establishes acceptance.
4. If the candidate is defective, give the agent the unmet requirement, the observed discrepancy, and access to supporting detail. Resume with the ability to correct the candidate.
5. If the source is unavailable, report that comparison is blocked. Rewriting the candidate cannot restore the source.

Useful feedback for a correctable failure:

> The output is missing transaction 812. The source contains it in the February partition. Check the partition selection, regenerate the export, and submit the revised file.

If many discrepancies exist, return a summary and [accessible diagnostics](tool-design.md#bound-the-preview-preserve-the-response). Let the application rerun the checks on the revision.

## Respect the limits of a check

A parser can establish that a research report has the required fields. It cannot establish that the evidence supports its conclusions. Use a suitable domain check or reviewer when that judgment matters. Keep unresolved judgments visible to the consumer.

Do not require a positive finding to end a search that can legitimately find nothing. If the assignment requires full coverage, verify coverage separately from the number of findings.

## Handle suspension and interruption

- When waiting for a person, child, or remote job, establish what event resumes the task and how it reaches the correct session. Use [durable execution](durable-execution.md) when the wait must survive worker loss.
- Return unmet conditions the agent can address. When progress requires unavailable authority, information, or capabilities, route the blocker to whoever can resolve it.
- Honor cancellation and configured budgets. Preserve useful partial results with the reason execution ended. Don't automatically restart cancelled work through an idle handler.
- Before resuming work with uncertain external effects, [resolve the prior outcome](tool-design.md#make-external-effects-observable). A second invocation must not silently repeat an earlier submission.

## Verify the caller's decision

Run a valid submission, a correctable invalid submission followed by a revision, and a case where validation cannot run. Check which artifact the caller receives and whether the agent sees the specific deficiency. Exercise cancellation while work is pending and confirm it doesn't trigger another invocation.
