---
name: pr-descriptions
description: Write, revise, or review pull request titles and descriptions. Explain the change, motivation, and design for maintainers, including how to review large features. Use when preparing a PR or editing an existing one.
---

# PR descriptions

Write for a maintainer who knows the project but hasn't studied this diff. Lead with the outcome. Spend their attention on what changed, why, and what they need to judge. Skip familiar concepts, routine mechanics, and facts already clear from the title. Use declarative voice: “The parser now checks the entire buffer,” not “Check the entire buffer.”

## Establish what the PR contains

- For an existing PR, inspect its actual base, head, and changed files. For a proposed branch PR, establish the target branch and inspect the changes since the merge base (`git diff <base>...<head>`). A clean working tree says nothing about the branch diff.
- If drafting for uncommitted work, establish which staged, unstaged, and new files belong. Don't attribute unrelated local edits to the PR.
- Read the repository's contribution instructions and PR template. Trace changed behavior through callers, implementation, and tests. Use the issue or design discussion for intent. If you're missing the reason for a consequential decision, ask rather than invent a rationale.
- Match title and issue-linking conventions. Name the affected behavior and result. Don’t start with “This PR.”

## Choose what to explain

Use the questions that fit the contribution. These are not mandatory headings. A new capability does not need a fictional bug to justify it.

| Change | Questions the description should answer |
| --- | --- |
| Bug fix | What triggers the failure? What does the user observe? Why did it happen, and how does the fix prevent it? |
| Feature | What can someone do now? Show a representative use. How does it fit existing behavior? |
| Refactor | What was difficult to change or reason about? Which responsibilities moved, which stayed put, and what behavior must remain unchanged? |
| Performance | What workload improved, relative to what baseline? Give comparable measurements, the mechanism, and the cases where it doesn't help or costs more. Without measurements, describe the work avoided rather than claiming a speedup. |
| Breaking change | Who is affected? Why is the break necessary? Show the old and new usage and any migration order. |
| Security fix | What boundary failed, what consequence follows, and where is the rule now enforced? Follow the project's disclosure policy. |
| Dependency, build, or documentation | Why this change now? What changes for consumers, contributors, or readers? Mention version or setup changes they must act on. |

## Make the change easy to scan

- Keep a causal explanation together in short prose. When the paragraph switches from motivation to design, migration, or another independent concern, split it at that transition.
- Use descriptive headings for questions a reviewer will revisit. “How retries avoid duplicate charges” says more than “Implementation details.” A small fix may need no headings.
- Use bullets for independently checkable changes or guarantees. Use tables when the same comparison repeats across rows. Don't turn a single argument into sentence-by-sentence bullets.
- Show usage or migration with a small snippet. For visual changes, show the affected interaction or comparable before/after views. Never fabricate screenshots, measurements, or verification results.
- Follow required template fields. Otherwise omit file inventories, implementation chronology, routine CI output, and test diaries. Include verification when it answers a review question, such as whether rollback actually undoes an earlier write.

## Explain a large feature's design

Give the reviewer a way into a large diff, not a tour of it. Pick the path that best exposes the design decision or risk. These are drafting questions, not required sections:

1. Identify the entry point, where control or data crosses boundaries, who owns state and effects, and how the result reaches the caller.
2. Explain the consequential design choices. For a wrapper, identify what it enforces and what remains delegated. Describe the failure path that could invalidate the design. Use a short flow diagram if it makes a branch or handoff easier to follow.
3. Give a reading order through the diff. Point to actual paths or symbols and say what to establish at each stop. Integrate these pointers into the design explanation when that avoids a second list. Link a longer design document for detail without outsourcing the central argument to it.

## Worked examples

These examples are hypothetical. Derive paths, behavior, and guarantees from the actual change.

### Small fix: Preserve executable permissions when extracting releases

> The extractor now applies the executable bits stored in each archive entry. Previously, installation succeeded but the installed command failed with `Permission denied` because newly created files lacked those bits.
>
> The extractor still discards setuid and setgid bits.

### Feature: Run tool calls from agent scripts

> Agents can filter tool results in JavaScript before returning them to the model. A CI investigation can now return just the failed runs instead of putting every report in context.
>
> **Where permissions apply**
>
> Each script runs in a fresh QuickJS runtime. Its tool bindings call the existing host dispatcher with the originating session's permissions. The script never receives the service credentials.
>
> **Review path**
>
> - `runtime/toolBridge.ts`: follow `tools.getReport()` into `dispatchTool`. The key question is whether a nested call can bypass approval.
> - `tests/code-mode.integration.ts`: the denial case checks that the handler never runs, not just that the script sees an error.
>
> **Retry limitation:** An uncaught error stops the script but doesn't undo earlier writes. Retrying the whole script can repeat them.

### Refactor: Separate session persistence from model execution

> Adding a storage backend previously required changing the model loop. The loop now depends on `SessionStore`, with the existing filesystem implementation as the default.
>
> | Responsibility | Before | After |
> | --- | --- | --- |
> | Model turns and tool ordering | `AgentLoop` | `AgentLoop` |
> | Transcript encoding and atomic writes | `AgentLoop` | `FileSessionStore` |
> | Session lookup and recovery | `AgentLoop` | `SessionStore` |
>
> Existing transcripts remain readable without migration. If a write fails, the previous session remains available for recovery.

## Review the draft

Read just the title, opening, and headings. Can a maintainer identify the change and locate each major concern? Then follow the strongest claim back to the diff. For example, a new permission check on direct calls doesn't establish that nested calls pass through it. Narrow unsupported claims and restore missing reasoning. Cut anything a maintainer could skip without changing their understanding or review. Don't add a summary that repeats the body.
