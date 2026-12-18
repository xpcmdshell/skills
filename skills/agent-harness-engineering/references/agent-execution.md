# Agent execution

An agent receives context, chooses an action, observes its result, and decides what to do next. The application determines when that loop runs, what it can affect, and how its result is used. An SDK may implement the entire inner loop.

## Start with the caller

Identify the unit of work, who invokes it, what the caller supplies, and what the caller does with the result. Inspect an existing consumer before inventing a new output format. Ask about unresolved decisions that change the assignment.

Suppose the user wants an on-demand agent that investigates failed CI runs using an SDK they've already chosen. A diagnosis for a developer and a record consumed by a retry service are different assignments. The service needs to distinguish an established transient failure from an inconclusive investigation. A plausible explanation alone doesn't authorize a retry.

Establish real model access through the selected SDK and provider. When choosing an agent stack or resolving an integration limitation, read [the stack guide](choosing-an-agent-stack.md). Locate the SDK operations for starting a session, supplying tools and context, receiving results, and continuing or cancelling work. Check what the SDK already handles before implementing a second loop around it.

## Allocate decisions

Walk through a representative task, including a case where the expected evidence is missing. At each step, ask what determines the next action.

| Decision | Example allocation and reason |
| --- | --- |
| Which run to inspect | The caller supplied the run ID. The application resolves its commit and failed jobs. |
| Which failure to investigate first | The agent interprets the logs to distinguish a likely cause from downstream failures. |
| How to obtain all pages of a requested log | The retrieval tool follows the service protocol. The agent needs no judgment about page tokens. |
| Whether another run is relevant | The agent compares the observed failure with earlier runs and chooses what to inspect. |
| Whether a cited job belongs to the run | The application can check membership directly against the run record. |
| Whether the cited evidence explains the failure | Membership alone cannot settle this. The diagnosis needs reasoning about the evidence. |

The boundary depends on the task. If policy requires comparison with the last successful build, the application can supply it. If the goal is to find when a behavior first changed, selecting comparison runs may be the investigation itself.

Keep mandatory effects such as recording an accepted submission in application code. If a required step depends on model judgment, expose that decision and have the application enforce the conditions for acting on it.

## Trace the run through the actual integration

- Design [context and perception](context-and-perception.md) alongside [tools](tool-design.md). Trace a successful action, an empty result, and a failure through to the next model request.
- When the application coordinates multiple calls or agents, choose [how to dispatch and collect work](orchestration-patterns.md). A bounded worker need not know the surrounding workflow.
- Define [termination and acceptance](termination-and-acceptance.md) for both worker and caller. Identify who receives a pending result and what event permits continuation.
- If work must survive worker loss, establish [durable execution](durable-execution.md). A session identifier alone does not establish recovery.

Exercise the CI entry point with a run where a compiler rejected an unknown option. “The build failed because the process exited with code 1” repeats a symptom. Expect the diagnosis to name the rejected option and cite the invocation and compiler diagnostic. Then use a run where only the exit code is available. Expect the agent to identify the missing diagnostic and leave the cause unresolved. If the user wants an on-demand command, exercise that command with the configured provider and report its prerequisites.

## Diagnose unexpected behavior before changing instructions

Locate the decision where execution diverged from the intended behavior. Compare the actual model request, requested action, execution record, returned observation, and resulting external state. Use available traces within the application's data policy. Identify what cannot be established when a record is missing.

Suppose the agent searches for the same failure twice:

- Did the service return the relevant line? Did the tool include it or expose a usable way to retrieve it?
- Did the second request still contain that evidence after context assembly or compaction?
- Was the second search checking a different revision or corroborating the result?

A repeated call alone establishes none of these explanations. If the relevant information was available, compare representative runs with a targeted change to the suspected cause. Include a case where a second search is necessary. Check the resulting diagnosis, not just the call count.
