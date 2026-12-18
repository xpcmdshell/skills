---
name: agent-harness-engineering
description: "Build, extend, and improve AI agents, including the skills, prompts, tools, and integrations they use. Use when diagnosing unexpected agent behavior, repeated actions, missing evidence, or premature completion; writing or revising agent skills or system prompts; creating or improving agent tools, plugins, or extensions; adding capabilities to an existing agent or harness; designing subagent delegation or coordination; designing execution loops, agent workflows, fan-out and result collection, group chat, termination or artifact validation; implementing tool discovery, programmatic tool calling, context management, compaction, prompt caching, memory, or execution recovery; or choosing SDKs and model providers for an agent application. Applies to individual improvements in existing systems as well as new agents and custom harnesses."
---

# Agent harness engineering

## Reason from inside the agent's room

Imagine the agent in a closed room. It has the material on its desk, controls for acting outside the room, and displays showing selected observations. Walk through its assignment from inside that room. Which different outside states look identical to the agent but require different decisions?

For example, a search displays “no matches” both when every source was checked and when one source was inaccessible. The agent cannot tell whether to report an absence or a gap in coverage. Telling it to search more carefully won't reveal which sources were checked.

Trace a representative assignment from the caller's request to the result:

- **Decisions:** Which steps can the application specify already? Where does the next action depend on judgment about new evidence?
- **Perception and action:** What does the agent know at each decision? What can it do, and how can it observe the consequences?
- **Completion:** What ends the run? If work is suspended, what resumes it?
- **Acceptance:** What work could satisfy the literal instructions while missing the objective? What evidence would distinguish it from success?

Explain the procedure in the prompt. Enforce critical constraints in code. For example, the refund tool must check approval for the order and amount. Call it directly with an unapproved amount and confirm rejection before payment. A compliant model run never exercises that guard.

## Start with the assignment

Read the references for the work below before designing or changing the agent. Combine routes when the assignment spans them.

- **Build a new agent**, even with a specified SDK: read [execution](references/agent-execution.md), [perception](references/context-and-perception.md), and [termination and acceptance](references/termination-and-acceptance.md). Establish real model access. Prefer an existing harness unless its extension points cannot meet the requirements.
- **Diagnose or improve behavior:** read [execution](references/agent-execution.md) and [perception](references/context-and-perception.md) before choosing a fix. Locate the decision where behavior diverged from the goal. Compare what the model received, what it requested, what happened, and what it saw next. If the user suggests a prompt fix, first check whether the agent could have made the intended decision with the evidence and tools it had.
- **Add or change a capability:** use the component index below. Trace how the agent discovers the capability, invokes it, and interprets success, partial results, and failure.
- **Write or revise instructions:** read [prompt writing](references/prompt-writing.md). For a skill, also read [writing skills](references/writing-skills.md). Check the instructions against the inputs and tools the recipient actually receives.
- **Coordinate multiple agents:** read [orchestration](references/orchestration-patterns.md). If a model manages children, also read [subagent architectures](references/subagent-architectures.md). Apply the new-agent route to workers you build, even when application code dispatches them.

## Follow the evidence to the component

For example, if an agent repeats a search, check whether the result omitted the evidence ([tool design](references/tool-design.md)), a later summary dropped it ([compaction](references/compaction.md)), or the second search tested a different claim. Repetition alone doesn't establish a defect.

Load the references that match the decisions you face, not the entire collection.

| When working on | Read |
| --- | --- |
| New agents, execution loops, application control versus model judgment, and diagnosing unexpected behavior | [Agent execution](references/agent-execution.md) |
| Initial context, agent-directed retrieval, runtime observations, and feedback from actions | [Context and perception](references/context-and-perception.md) |
| Workflows, dispatch, fan-out and collection, handoffs, group chat, and evaluation loops | [Orchestration patterns](references/orchestration-patterns.md) |
| Run termination, idle events, submission, validation, and resuming incomplete work | [Termination and acceptance](references/termination-and-acceptance.md) |
| Choosing an agent SDK, harness, inference provider, or model gateway | [Choose an agent stack](references/choosing-an-agent-stack.md) |
| Individual tools: contracts, schemas, descriptions, results, and errors | [Tool design](references/tool-design.md) |
| Programmatic tool calling: batching, loops, structured results, and reusable implementations | [Code mode](references/code-mode.md) |
| Large tool catalogs: on-demand discovery, intent matching, and schema loading | [Tool discovery](references/tool-discovery.md) |
| System prompts, task instructions, and subagent briefs | [Prompt writing](references/prompt-writing.md) |
| Skills: authoring, expertise transfer, and reference organization | [Writing skills](references/writing-skills.md) |
| Subagents: framework integration, parent instructions, child profiles, model selection, and management tools | [Subagent architectures](references/subagent-architectures.md) |
| Prompt caching: stable prefixes, invalidation, diagnostics, and optional warming | [Prompt caching](references/prompt-caching.md) |
| Compaction: continuation checkpoints, coherent history, and transition failures | [Compaction](references/compaction.md) |
| Durable execution: worker loss, long waits, and recovery through existing frameworks | [Durable execution](references/durable-execution.md) |
| Optional long-term recall: retention, history recovery, and memory design references | [Memory and history](references/memory-and-history.md) |
