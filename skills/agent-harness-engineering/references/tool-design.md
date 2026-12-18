# Tool design

## Complete meaningful operations

- Design tools around the agent's job-to-be-done domain, not the implementation behind it.
- Give the agent a simple interface to a useful workflow.
- Encapsulate known mechanical steps inside the tool.
- Do not make the agent drive an internal state machine to accomplish one domain operation.
- Return a useful work product, not merely confirmation that an internal flag changed.
- Keep choices that require the agent's judgment visible.
- A tool can complete one coherent part of a task without completing the entire assignment.
- A small schema is not enough if using it requires implementation knowledge and repeated bookkeeping calls.

Hide implementation complexity. Keep accepted inputs, public behavior, and outcomes explicit.

## Ask for domain knowledge, not internal bookkeeping

- Require arguments that represent information the agent knows or decisions it must make for its task.
- When the harness already knows an identity, do not require the agent to copy it into tool arguments.
- When the harness manages records and their relationships, keep that work inside the implementation.
- Do not make the agent learn internal storage conventions merely to submit its domain work.
- Apply this distinction by responsibility, not by field name.
- An identifier can be appropriate when the agent must choose a resource.
- The same identifier is unnecessary when the runner already knows the resource.

## Keep schemas simple and accepted values explicit

- Use the simplest schema that accurately represents the operation.
- When a parameter accepts a fixed set of values, express those values as an enum.
- Do not advertise an unrestricted string when backend validation accepts only specific strings.
- Express input types, required fields, and accepted values in the agent-visible schema.
- Keep backend validation consistent with the advertised schema.
- Do not compensate for hidden input constraints by teaching implementation details in the agent's prompt.
- Simplify the caller's responsibility, not just the number of fields.

### Example: expose accepted values before the call

Suppose `record_assessment` records whether evidence supports an investigated claim. The agent chooses the outcome and explains its reasoning.

**Poor agent-visible schema:**

```json
{
  "type": "object",
  "properties": {
    "outcome": { "type": "string" },
    "reason": { "type": "string" }
  },
  "required": ["outcome", "reason"],
  "additionalProperties": false
}
```

The backend accepts only `supported`, `contradicted`, or `inconclusive`, but this schema also advertises `confirmed` as valid input.

**Corrected agent-visible schema:**

```json
{
  "type": "object",
  "properties": {
    "outcome": {
      "type": "string",
      "enum": ["supported", "contradicted", "inconclusive"],
      "description": "Choose supported if the evidence establishes the claim, contradicted if it establishes the claim is false, and inconclusive if it establishes neither. Missing support alone is not a contradiction."
    },
    "reason": {
      "type": "string",
      "pattern": "\\S",
      "description": "Cite the evidence that establishes or contradicts the claim. If inconclusive, identify what is missing or unresolved."
    }
  },
  "required": ["outcome", "reason"],
  "additionalProperties": false
}
```

- An enum restricts vocabulary, not interpretation. “Unsupported” could mean contrary evidence or simply no evidence. Name the distinct outcomes and explain how to distinguish them.
- Backend validation still enforces the contract. It no longer contains a secret part of that contract.
- The reason remains freeform because the agent must explain its evidence, not select from a fixed vocabulary.

## Return useful results without flooding context

Design both what the result communicates and how much enters the agent's context. A large response can be legitimate; its size alone is not a reason to discard it or fail the operation.

### Make the result actionable

- Return the work product and evidence needed for the agent's next decision, not an internal backend dump.
- Keep operation status, partial failures, and important limitations visible separately from the bulk output.
- Preserve provenance so the agent can trace observations to their sources.
- Distinguish exact excerpts from generated summaries. A summary can orient the agent but does not replace source evidence.

### Bound the preview, preserve the response

- Preserve the complete authorized result before shortening what enters context. Use an existing immutable source when it supports reliable follow-up. Otherwise spill oversized output to an accessible file or managed artifact.
- Pagination can divide a collection, but a page, record, or single line can still exceed the inline budget. Preserve that output too. A cursor for the next page cannot recover the omitted part of this one.
- Return a useful preview, label its coverage, and give the exact path, handle, or continuation operation needed to inspect the rest. A query against changing data may not reproduce the original result.
- Provide bounded follow-up access, such as search, field selection, or byte ranges. A scoped artifact reader can serve this purpose without granting general filesystem access.
- Reuse the harness's output budget and artifact facilities. Verify the agent can retrieve the evidence with its own permissions for the promised lifetime.
- Surface preservation failures separately from the operation's outcome. Never claim omitted evidence is accessible when saving it failed.

### Example: a large test run

Suppose a test tool finishes successfully, but one test fails and the run produces a megabyte of diagnostics.

```json
{
  "executionStatus": "completed",
  "testOutcome": "failed",
  "failedTests": ["refund completes after settlement"],
  "diagnostics": {
    "preview": "FAIL refund completes after settlement\nExpected: completed\nReceived: pending",
    "previewComplete": false,
    "fullOutputPath": "/artifacts/test-run-184.log",
    "nextRead": "Search this file for the failed test name, then read the surrounding lines."
  }
}
```

The tool executed, the tests failed, and the preview is partial. These are three separate facts. The agent can investigate the failure without loading a megabyte of diagnostics.

## Make external effects observable

Design the result around what the agent can decide or do. Suppose an expense agent has only report tools. After submission it sees “connection lost.” The transport diagnostic neither establishes whether the report was submitted nor gives this agent a way to find out.

| What the tool establishes | Useful behavior |
| --- | --- |
| Rejected before submission | Identify the missing receipt and say that no report was submitted. |
| Accepted for processing | Return the report reference and how to check its status. |
| Submission confirmed | Return the receipt identifying the accepted report. |
| Response lost after sending | Reconcile against the service when possible. Otherwise report the outcome as unknown and provide an available recovery path. |

If the tool can resolve the uncertainty mechanically, do that inside the tool. When the service supports idempotent retries, reuse the identity of the same logical submission. A fresh model call ID need not identify the same operation.

If the agent must check status after a lost response, can it identify the submission without that response? A lookup requiring a receipt ID returned only on success is unusable here. Use a report ID known before submission if the service can look up that submission by report ID. Otherwise use a service-supported client reference recorded before sending.

Without lookup or safe retry, tell the agent the outcome is unknown and not to resubmit. Preserve the report ID, timestamp, request reference if available, and transport diagnostics for operator investigation.

If duplicates are forbidden and the service cannot deduplicate, atomically reserve the submission before sending. Keep that reservation across restarts. Block repeat sends unless the first attempt is known to have had no effect. Return the existing receipt on confirmed success.

Simulate a lost response after acceptance. Repeat the call with a new call ID and confirm the service received only one request. See [durable execution](durable-execution.md) for replay.

## Make recoverable failures actionable

Return correctable errors to the agent rather than terminating the harness. Identify the failed operation, the offending input or condition, any known effects, and how to recover. For an invalid enum, name the parameter and list its accepted values. Never disguise a failed operation as success.

For the `record_assessment` example, a rejected call with `outcome: "confirmed"` can return:

```json
{
  "status": "error",
  "code": "invalid_argument",
  "parameter": "outcome",
  "received": "confirmed",
  "acceptedValues": ["supported", "contradicted", "inconclusive"],
  "message": "Choose the outcome that matches your evidence and resubmit. No assessment was saved."
}
```

The agent can correct the call without guessing values or wondering whether the rejected submission created a record.

## Describe tools for selection and use

A tool description explains:

- What the tool does and what useful result it returns.
- When the agent should use it.
- When the agent should not use it.
- Any important conditions needed to use it correctly.
- For potentially large results, the preview behavior and how to access complete output.

Include a brief example when it resolves a likely misunderstanding. Keep the description consistent with the schema and behavior.

## Domain interface examples

### Web search: a useful workflow behind a small interface

The agent gives `web_search` a research objective, keyword queries, and optional constraints such as domain restrictions or a publication cutoff. It gets source URLs and Markdown evidence. The agent decides whether to answer, refine the search, or investigate conflicting evidence.

A poor interface makes the agent coordinate the search service:


```text
create search request
  → configure request
  → start search
  → poll status
  → collect result IDs
  → retrieve results
```

Keep those steps inside the tool. Polling adds no research judgment. Deciding whether the evidence answers the question does.

### Finding submission: domain work instead of database records

Suppose a research runner already knows the target and manages its database records.

The poor tool requires:

- Build and service IDs that the runner already knows.
- An internal evidence-strength classification.
- Evidence record IDs that the runner manages.
- An unrestricted `outcome` string, although hidden backend validation accepts only four values.

The agent attempts submission 14 times. Each rejection omits the accepted values.
Each rejection omits the accepted values. The agent spends 14 attempts guessing how to submit its work.

Ask for the finding, report, and exact source locations. The runner already knows the target and manages citations and review state. Moving database IDs into the report would shrink the schema without removing any bookkeeping.
An agent-visible input schema for this corrected `submit_finding` tool:

```json
{
  "type": "object",
  "properties": {
    "title": { "type": "string", "pattern": "\\S", "description": "Name the finding." },
    "report": { "type": "string", "pattern": "\\S", "description": "Explain the finding and its supporting evidence." },
    "locations": {
      "type": "array",
      "minItems": 1,
      "description": "Provide at least one supporting code location relative to the target repository.",
      "items": {
        "type": "object",
        "properties": {
          "path": { "type": "string", "pattern": "\\S" },
          "startLine": { "type": "integer", "minimum": 1, "description": "First line, counted from 1." },
          "endLine": { "type": "integer", "minimum": 1, "description": "Last line, inclusive, at or after startLine." }
        },
        "required": ["path", "startLine", "endLine"],
        "additionalProperties": false
      }
    }
  },
  "required": ["title", "report", "locations"],
  "additionalProperties": false
}
```

Required fields can still be empty. Reject blank text and missing locations in the backend even when provider schemas cannot express those constraints. Check each path and line range against the target revision. Valid coordinates do not prove the cited code supports the finding.

Keep classifications the agent must decide and explain their allowed values. Let the runner create citation records and manage review state.
