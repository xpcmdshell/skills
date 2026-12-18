---
name: agent-harness-engineering
description: "Build, extend, and improve AI agents, including the skills, prompts, tools, and integrations they use. Use when writing or revising agent skills or system prompts; creating or improving agent tools, plugins, or extensions; adding capabilities to an existing agent or harness; designing subagent delegation or coordination; designing execution loops, agent workflows, fan-out and result collection, group chat, termination or artifact validation; implementing tool discovery, programmatic tool calling, context management, compaction, prompt caching, memory, or execution recovery; or choosing SDKs and model providers for an agent application. Applies to individual improvements in existing systems as well as new agents and custom harnesses."
---

# Agent harness engineering

**Design from the receiving agent's perspective.** It can act only on the context and capabilities it actually receives—not the developer's understanding of the system. Shape the design around its job and desired outcome, whether adding one tool to an existing harness or building a new agent application.

Tools, prompts, skills, and subagent coordination are parts of that same design. Their contracts must agree: instructions cannot rely on context the agent never receives or capabilities the harness does not provide.

For a new agent, start with a representative assignment and the outcome its caller needs. Trace how the work can proceed:

- **Decisions:** Which steps can the application specify already? Where does the next action depend on judgment about new evidence?
- **Perception and action:** What does the agent know at each decision? What can it do, and how can it observe the consequences?
- **Completion:** What ends the run? What evidence, if any, does the caller require before accepting the result?

Apply these questions at each level. An application can dispatch a fixed set of assignments while each worker freely investigates its own task.

For new agents, read [Agent execution](references/agent-execution.md) first, even when the user has selected an SDK. Establish real model access and prefer a suitable existing harness. Build a custom harness when requirements exceed existing options and their extension points.

Read the references that match the work before designing or making changes. Load multiple references when needed, not the whole collection by default.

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
