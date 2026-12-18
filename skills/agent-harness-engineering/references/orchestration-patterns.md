# Orchestration patterns

Start with the dependencies between assignments. Who knows what work is needed? What must each participant see before it can act? What does the caller need from the combined result?

The application can dispatch agents and collect results without exposing delegation tools to any model. When a model manages children, use [subagent architectures](subagent-architectures.md) to implement the controls, instructions, and communication it needs.

## Choose a pattern from the work

| Pattern | Use when | Decide explicitly |
| --- | --- | --- |
| Sequential processing | One stage needs another's output, such as checking claims after extraction. | Which evidence must travel with the intermediate result? Can the checker inspect the original? |
| Conditional routing | Different inputs need different capabilities. | Use known fields when sufficient. When classification takes judgment, allow ambiguous or misrouted cases to be reconsidered. |
| Fan-out and collection | Assignments can proceed independently, or you want separate attempts before comparison. | What constitutes coverage? How will results be combined? |
| Dynamic coordinator and workers | The necessary subtasks emerge during investigation. | Who discovers new work, resolves overlaps, and checks the combined result? |
| Handoff | Another participant should take over responsibility for continuing a task. | Transfer the current goal, evidence, outstanding commitments, and authority needed to continue. Establish who now answers the caller. |
| Group chat | Participants need to question or build on each other's contributions. | Who sees which messages, who speaks next, and who resolves disagreement? |
| Evaluation and revision | A check can identify deficiencies the producer can correct. | What does the check establish, what feedback reaches the producer, and who accepts the revision? |

Patterns compose. A fixed workflow can invoke a freeform investigator. A coordinator can discover a set of targets and then use ordinary application code to process them concurrently.

## Design collection before dispatch

The same parallel execution can serve different purposes:

| Reason to dispatch | What to collect and how to use it |
| --- | --- |
| Divide a dataset | Match each result to its assigned inputs. Distinguish examined inputs with no findings from missing or failed work. |
| Examine complementary concerns | Preserve each assessment and its evidence. Resolve incompatible recommendations against the shared requirements. |
| Generate alternative solutions | Evaluate candidates against the same task and select or combine them based on results. |
| Obtain independent judgments | Withhold other answers until each assessment is recorded. Preserve dissent and supporting evidence. Separate calls can still share the same mistaken assumption. |

Use a vote only when the answers are comparable and the task calls for that decision rule. A single reproducible counterexample can outweigh several reports that found nothing.

Keep assignment identity and execution status in the dispatcher. Establish whether the caller needs all results, can use partial work, or can act on one sufficient result. If collecting early, decide what happens to outstanding work and its possible effects.

### Example: investigate a batch of failed builds

The caller wants a diagnosis for every failed build in a release, grouped by common cause.

1. The application enumerates the builds and dispatches one investigation per build. Each agent can choose which logs and earlier revisions to inspect.
2. Match results to assigned builds. For a missing result, check whether the worker is still running, failed, or finished without delivering its output. Retrieve an existing result before reassigning failed work. For an inconclusive diagnosis, obtain the missing evidence or retain the unresolved case. Redispatching with the same inaccessible log does not restore access.
3. A synthesis step groups diagnoses by supported cause. Keep links to the original builds and evidence. The same error message can have different causes.
4. When evidence conflicts, send the disputed cases for further investigation. Don't replace the original reports with an unsupported consensus.
5. Check the grouped output against the release inventory. Surface outstanding gaps even when the synthesis reads like a complete report.

If the question instead asks for *one reproducible example*, a verified example may suffice. The same dispatch mechanism now has a different stopping rule.

## Choose who can see and direct the work

- **Delegation:** The parent retains responsibility. The child returns evidence or a work product for integration.
- **Handoff:** Responsibility moves. Route subsequent input to the new owner and ensure it can access the referenced material.
- **Shared discussion:** Participants see contributions in a common thread. A fixed rotation fits a prescribed review sequence. A moderator can select the participant best placed to answer a newly raised question. A shared thread by itself establishes neither agreement nor completion.

For independent review followed by discussion, collect private assessments first. Then share the evidence and disputed claims for discussion. Give the final decision to the designated reviewer, application check, or user. If the task is to surface disagreement, preserving competing explanations may be the desired result.

## Verify coordination

Exercise a missing worker result, a disagreement, and a correction that changes a downstream conclusion. Check what each participant actually received, which work the collector counted, and whether the caller can trace the combined result to evidence. For revision loops, follow [termination and acceptance](termination-and-acceptance.md).

## Study existing designs

- [Victor Dibia, Designing Multi-Agent Systems](https://victordibia.com/book/), chapters 2, 6, and 7: compare explicit workflows with participant selection and termination in autonomous orchestration. See the [companion implementations](https://github.com/victordibia/designing-multiagent-systems).
- [Anthropic, Building effective agents](https://www.anthropic.com/engineering/building-effective-agents): compare partitioning, voting, dynamic work decomposition, and evaluator feedback.
- [Microsoft, AI agent orchestration patterns](https://learn.microsoft.com/en-us/azure/architecture/ai-ml/guide/ai-agent-design-patterns): compare concurrent aggregation, group chat, sequential processing, and handoffs.
