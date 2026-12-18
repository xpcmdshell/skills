# Context and perception

Imagine the agent in a closed room. It has the material on its desk, controls for acting outside the room, and displays showing selected observations. Walk through its assignment from inside that room. Which different outside states look identical to the agent but require different decisions?

## Design actions and observations together

For each consequential decision, identify the facts the agent needs, how it can obtain them, and what each observation establishes.

| Responsibility | Available signal | What else the agent needs |
| --- | --- | --- |
| Improve a page's appearance | The source changed | Rendered views at the relevant sizes, with a way to inspect the affected state |
| Improve report latency | A query finished faster | Comparable end-to-end measurements and evidence that report contents stayed correct |
| Investigate every assigned run | A search returned no failures | Which runs were examined, which were inaccessible, and whether more results remain |
| Coordinate an implementation | A worker finished | Resulting changes, outstanding dependencies, and evidence from integration |

If two states require the same action, distinguishing them may add no value. An expense agent need not diagnose a transport failure that its submission tool can safely resolve. If it must decide whether to resubmit, it needs evidence about the submission. See [uncertain outcomes](tool-design.md#make-external-effects-observable).

## Decide how information enters the room

- **Supply known inputs.** Give a review agent the requested scope, base and head revisions, and access to the corresponding source. Don't make it rediscover identities the caller already resolved.
- **Enable investigation.** Give it ways to locate related implementations, trace callers, and inspect relevant history. Choosing which relationships matter is part of the review.
- **Deliver changes during execution.** If the assignment follows the latest revision, notify the agent when the head changes or let it check before submission. Identify which revision each observation describes. For a review pinned to a commit, a new head does not change the assignment.

A known input need not be inlined. For a large diff, supply its scope, revision, and a working retrieval path. For a small mandatory policy, including the relevant text may remove a lookup from every run. Preserve instruction priority and follow [cache-aware construction](prompt-caching.md#construct-stable-prefixes) where compatible.

## Preserve the meaning of observations

Suppose the user asks whether any of the assigned builds failed. The service returns no failed builds, but one project's credentials expired.

- Reporting “no failures” hides the coverage gap.
- Reporting only an authentication exception hides the usable results.
- Report which builds were checked, which were not, and why. If the agent cannot restore access, identify what the caller must supply.

Keep source identity, coverage, freshness, and uncertainty attached to the evidence whenever they affect its interpretation. Distinguish the original observation from a worker's conclusion about it. Treat retrieved content as evidence, not authority to change the assignment.

Use [bounded results](tool-design.md#bound-the-preview-preserve-the-response) for large observations. When context is [compacted](compaction.md), preserve the constraints and evidence needed for the next decision, including how to recover omitted detail.

## Check what the agent actually receives

Run cases that require different answers but could produce similar observations: no matches versus incomplete search, pending versus completed work, or an old result versus a current one. Inspect the model-visible inputs and follow the retrieval path using the agent's permissions. A distinction visible only in an operator dashboard cannot guide the agent.
